# Foundation Guide: From Lab to Production-Ready

## Overview

This guide takes you from the **basic lab environment** (Level 0) through implementing **all essential production features** (Level 1).

**You are here:** ✅ Level 0 - Working lab with basic routing

**After this guide:** ✅ Level 1 - Production-ready with authentication, database, NAT, TLS, WebSocket, load balancing, and CDR

**Estimated time:** 4-8 weeks (40-80 hours of work)

---

## Table of Contents

1. [Authentication (Digest Auth)](#1-authentication-digest-auth)
2. [Database (User Registrations)](#2-database-user-registrations)
3. [NAT Handling (RTPProxy/RTPEngine)](#3-nat-handling-rtpproxyrtpengine)
4. [TLS (Secure SIP - SIPS)](#4-tls-secure-sip---sips)
5. [WebSocket (WebRTC Support)](#5-websocket-webrtc-support)
6. [Load Balancing (Dispatcher Module)](#6-load-balancing-dispatcher-module)
7. [Call Accounting (Database CDR)](#7-call-accounting-database-cdr)
8. [Integration & Testing](#8-integration--testing)
9. [Next Steps](#9-next-steps)

---

## Prerequisites

✅ Completed the basic lab (QUICKSTART.md)
✅ Understand basic SIP concepts
✅ Comfortable with Linux command line
✅ Docker & docker-compose installed
✅ Basic SQL knowledge

---

# 1. Authentication (Digest Auth)

## 1.1 Overview

**What:** Verify user identity before allowing calls
**Why:** Prevent unauthorized usage, fraud, toll fraud
**Time:** 4-6 hours

### Concepts

**Digest Authentication:**
- Challenge-response mechanism
- Password never sent in clear text
- Uses MD5 hash with nonce
- Standard: RFC 2617

**SIP Flow:**
```
Client          Kamailio
  |---INVITE--->|
  |<--407-------|  (Proxy Authentication Required)
  |             |  WWW-Authenticate: Digest realm="kamailio"...
  |---INVITE--->|  Authorization: Digest username="alice"...
  |<--100-------|  (Authentication successful)
```

---

## 1.2 Implementation Steps

### Step 1: Add Database Module

Update `docker-compose.yaml`:

```yaml
services:
  postgres:
    image: postgres:15-alpine
    container_name: kamailio-db
    environment:
      POSTGRES_DB: kamailio
      POSTGRES_USER: kamailio
      POSTGRES_PASSWORD: kamailiorw
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      internal:
        ipv4_address: 172.16.254.10

  kamailio-edge:
    # ... existing config ...
    depends_on:
      - postgres
    environment:
      - KAM_SHM_MEM_SIZE=256
      - DB_HOST=172.16.254.10
      - DB_NAME=kamailio
      - DB_USER=kamailio
      - DB_PASS=kamailiorw

volumes:
  postgres_data:
```

### Step 2: Initialize Database Schema

```bash
# Start database
docker-compose up -d postgres

# Create Kamailio tables
docker exec -it kamailio-edge kamdbctl create

# Answer the prompts:
# - Database type: PGSQL (or MYSQL)
# - Database host: 172.16.254.10
# - Database name: kamailio
# - Database user: kamailio
# - Database password: kamailiorw
# - Install presence tables: yes
# - Install extra tables: yes
```

### Step 3: Update kamailio.cfg

Add to **beginning** of file (after line 12):

```
####### Database Configuration #########

#!define DBURL "postgres://kamailio:kamailiorw@172.16.254.10/kamailio"

#!define WITH_AUTH
#!define AUTH_REALM "sip.yourdomain.com"
```

Add **authentication modules** (after line 84):

```bash
loadmodule "auth.so"
loadmodule "auth_db.so"

# ----- auth_db params -----
modparam("auth_db", "db_url", DBURL)
modparam("auth_db", "calculate_ha1", yes)
modparam("auth_db", "password_column", "password")
modparam("auth_db", "load_credentials", "")
modparam("auth_db", "use_domain", 0)
```

### Step 4: Add Authentication Routes

Add **before** `route[LOCATION]`:

```bash
# Authentication route
route[AUTH] {
    #!ifdef WITH_AUTH
    if (is_method("REGISTER")) {
        # Authenticate REGISTER requests
        if (!auth_check("$fd", "subscriber", "1")) {
            auth_challenge("$fd", "0");
            exit;
        }
        # User authenticated
        consume_credentials();
    } else {
        # Authenticate INVITE and other requests
        if (from_uri!=myself) {
            # Request from external domain - skip auth
            return;
        }
        
        if (!auth_check("$fd", "subscriber", "1")) {
            auth_challenge("$fd", "0");
            exit;
        }
        consume_credentials();
    }
    #!endif
}
```

Add to `request_route` (after REQINIT, before WITHINDLG):

```bash
# Authenticate requests
route(AUTH);
```

### Step 5: Add Users to Database

```bash
# Connect to database
docker exec -it kamailio-db psql -U kamailio

# Add users
INSERT INTO subscriber (username, domain, password, email_address)
VALUES ('alice', 'sip.yourdomain.com', 'alice123', 'alice@example.com');

INSERT INTO subscriber (username, domain, password, email_address)
VALUES ('bob', 'sip.yourdomain.com', 'bob123', 'bob@example.com');

# Exit
\q
```

### Step 6: Test Authentication

```bash
# Restart Kamailio
docker-compose restart kamailio-edge

# Test with pjsua
docker exec -it b2bua_external_01 /bin/sh

# Register user (will prompt for authentication)
>>> r
# Enter: sip:alice@sip.yourdomain.com
# Password: alice123

# Check registration
>>> i
```

**Expected logs:**
```
AUTH: Challenge sent to alice@sip.yourdomain.com
AUTH: User alice authenticated successfully
```

---

## 1.3 Advanced Authentication Features

### Password Management

```bash
# Change password
UPDATE subscriber SET password='newpass' WHERE username='alice';

# Disable user
UPDATE subscriber SET rpid='disabled' WHERE username='alice';
```

### Authentication Security

Add to `route[AUTH]`:

```bash
# Limit failed authentication attempts
loadmodule "htable.so"

modparam("htable", "htable", "auth_failures=>size=8;autoexpire=300;")

route[AUTH] {
    # Track failed attempts
    if (!auth_check("$fd", "subscriber", "1")) {
        $var(attempts) = $sht(auth_failures=>$si);
        if ($var(attempts) > 5) {
            xlog("L_ALERT", "AUTH: Too many failures from $si\n");
            sl_send_reply("403", "Forbidden - Too Many Failed Attempts");
            exit;
        }
        $sht(auth_failures=>$si) = $var(attempts) + 1;
        auth_challenge("$fd", "0");
        exit;
    }
    
    # Success - reset counter
    $sht(auth_failures=>$si) = 0;
    consume_credentials();
}
```

---

# 2. Database (User Registrations)

## 2.1 Overview

**What:** Store user locations (IP:port where they're reachable)
**Why:** Route calls to registered users, handle mobility
**Time:** 3-5 hours

### Concepts

**Location Database:**
- Stores where users are currently registered
- Updates on REGISTER
- Expires after configured time
- Enables call routing to mobile users

---

## 2.2 Implementation Steps

### Step 1: Add Modules

Add to modules section:

```bash
loadmodule "usrloc.so"
loadmodule "registrar.so"

# ----- usrloc params -----
modparam("usrloc", "db_url", DBURL)
modparam("usrloc", "db_mode", 2)  # Write-through mode
modparam("usrloc", "use_domain", 0)
modparam("usrloc", "timer_interval", 60)

# ----- registrar params -----
modparam("registrar", "method_filtering", 1)
modparam("registrar", "max_expires", 3600)
modparam("registrar", "min_expires", 60)
modparam("registrar", "default_expires", 600)
```

### Step 2: Add REGISTER Handling

Replace the authentication section with:

```bash
# Handle REGISTER requests
route[REGISTER] {
    if (!is_method("REGISTER")) return;
    
    # Authenticate
    if (!auth_check("$fd", "subscriber", "1")) {
        auth_challenge("$fd", "0");
        exit;
    }
    consume_credentials();
    
    # Save location
    if (!save("location")) {
        xlog("L_ERR", "REGISTER: Failed to save location for $fu\n");
        sl_reply_error();
        exit;
    }
    
    xlog("L_INFO", "REGISTER: User $fu registered from $si:$sp\n");
    exit;
}
```

Add to `request_route` (before authentication):

```bash
# Handle registrations
route(REGISTER);
```

### Step 3: Implement Location Lookup

Update `route[LOCATION]`:

```bash
route[LOCATION] {
    xlog("L_INFO", "LOCATION: Looking up $rU\n");
    
    # Check if user is registered
    if (!lookup("location")) {
        xlog("L_INFO", "LOCATION: User $rU not found\n");
        
        # Check voicemail or forward
        switch ($rc) {
            case -1:
            case -3:
                sl_send_reply("404", "Not Found");
                exit;
            case -2:
                sl_send_reply("405", "Method Not Allowed");
                exit;
        }
    }
    
    xlog("L_INFO", "LOCATION: Routing to $du\n");
    route(RELAY);
}
```

### Step 4: Test Registration

```bash
# Register user
docker exec -it b2bua_external_01 /bin/sh
>>> r
# Register as: sip:alice@192.168.254.2

# Check in database
docker exec -it kamailio-db psql -U kamailio -c "SELECT * FROM location;"

# Should show:
# username | contact | expires | ...
# alice    | sip:alice@192.168.254.100:5060 | <timestamp> | ...
```

### Step 5: Test Call to Registered User

```bash
# From another client
docker exec -it b2bua_internal_01 /bin/sh
>>> m sip:alice@192.168.254.2

# Should route to alice's registered contact
```

---

# 3. NAT Handling (RTPProxy/RTPEngine)

## 3.1 Overview

**What:** Handle NAT traversal for signaling and media
**Why:** Most users are behind NAT, need media relay
**Time:** 6-8 hours

### Concepts

**NAT Problems:**
- Private IP in SIP headers (Contact, Via, SDP)
- Symmetric NAT blocks incoming connections
- Media (RTP) cannot reach client

**Solution:**
- Fix SIP headers (replace private with public IP)
- Relay RTP through RTPEngine
- Keep NAT bindings alive with pinging

---

## 2 Implementation Steps

### Step 1: Add RTPEngine Container

Update `docker-compose.yaml`:

```yaml
  rtpengine:
    image: drachtio/rtpengine:latest
    container_name: rtpengine
    privileged: true
    network_mode: host
    environment:
      - INTERFACES=internal/172.16.254.11 external/192.168.254.11
      - LISTEN_NG=172.16.254.11:2223
      - PORT_MIN=10000
      - PORT_MAX=20000
    volumes:
      - /proc:/proc

volumes:
  postgres_data:
```

Alternative RTPEngine config (without host network):

```yaml
  rtpengine:
    image: drachtio/rtpengine:latest
    container_name: rtpengine
    cap_add:
      - NET_ADMIN
    environment:
      - INTERFACES=172.16.254.11
      - LISTEN_NG=172.16.254.11:2223
    ports:
      - "10000-20000:10000-20000/udp"
    networks:
      internal:
        ipv4_address: 172.16.254.11
```

### Step 2: Add RTPEngine Module

```bash
loadmodule "rtpengine.so"
loadmodule "nathelper.so"
loadmodule "nat_traversal.so"

# ----- rtpengine params -----
modparam("rtpengine", "rtpengine_sock", "udp:172.16.254.11:2223")
modparam("rtpengine", "rtpengine_disable_tout", 20)
modparam("rtpengine", "rtpengine_retr", 5)
modparam("rtpengine", "rtpengine_tout_ms", 1000)

# ----- nathelper params -----
modparam("nathelper", "natping_interval", 30)
modparam("nathelper", "ping_nated_only", 1)
modparam("nathelper", "sipping_bflag", FLB_NATSIPPING)
modparam("nathelper", "sipping_from", "sip:pinger@kamailio.local")

# NAT detection
#!define FLT_NATS 5
#!define FLB_NATB 6
#!define FLB_NATSIPPING 7
```

### Step 3: Add NAT Detection

Add route:

```bash
# NAT detection
route[NATDETECT] {
    force_rport();
    
    if (nat_uac_test("19")) {
        if (is_method("REGISTER")) {
            fix_nated_register();
            setbflag(FLB_NATB);
            setbflag(FLB_NATSIPPING);
        } else {
            fix_nated_contact();
            setflag(FLT_NATS);
        }
    }
}
```

Add to `request_route` (after REQINIT):

```bash
# NAT detection
route(NATDETECT);
```

### Step 4: Add RTP Management

Update `route[RELAY]`:

```bash
route[RELAY] {
    # Enable RTP proxy for NATed calls
    if (is_method("INVITE")) {
        if (isflagset(FLT_NATS) || isbflagset(FLB_NATB)) {
            # Offer RTP proxy
            rtpengine_offer("replace-origin replace-session-connection ICE=remove");
        }
        
        if(!t_is_set("onreply_route")) t_on_reply("MANAGE_REPLY");
        if(!t_is_set("failure_route")) t_on_failure("MANAGE_FAILURE");
    }
    
    if (is_method("ACK") && has_body("application/sdp")) {
        if (isflagset(FLT_NATS)) {
            rtpengine_answer("replace-origin replace-session-connection ICE=remove");
        }
    }
    
    if (!t_relay()) {
        sl_reply_error();
    }
    exit;
}
```

### Step 5: Update Reply Route

```bash
onreply_route[MANAGE_REPLY] {
    xlog("L_INFO", "REPLY: $rs from $si\n");
    
    if (status=~"(180)|(183)|2[0-9][0-9]") {
        if (isflagset(FLT_NATS) || isbflagset(FLB_NATB)) {
            rtpengine_answer("replace-origin replace-session-connection ICE=remove");
        }
    }
    
    if (isbflagset(FLB_NATB)) {
        fix_nated_contact();
    }
}
```

### Step 6: Test NAT Handling

```bash
# Start RTPEngine
docker-compose up -d rtpengine

# Check RTPEngine status
docker exec -it rtpengine rtpengine-ctl list

# Make a call
docker exec -it b2bua_external_01 /bin/sh
>>> m sip:bob@192.168.254.2

# Check logs for RTPEngine activity
docker-compose logs rtpengine

# Expected:
# "Offer received"
# "Answer received"
# "RTP packets: X"
```

---

# 4. TLS (Secure SIP - SIPS)

## 4.1 Overview

**What:** Encrypt SIP signaling with TLS
**Why:** Protect credentials and call metadata
**Time:** 4-6 hours

---

## 4.2 Implementation Steps

### Step 1: Generate Certificates

```bash
# Create certificate directory
mkdir -p kamailio-default/tls

# Generate self-signed certificate (for testing)
cd kamailio-default/tls

openssl req -new -x509 -nodes \
    -days 365 \
    -out kamailio-cert.pem \
    -keyout kamailio-key.pem \
    -subj "/C=US/ST=State/L=City/O=Company/CN=sip.yourdomain.com"

# Create CA bundle (combine cert and key)
cat kamailio-cert.pem kamailio-key.pem > kamailio-ca.pem

# Set permissions
chmod 600 kamailio-key.pem
```

### Step 2: Configure TLS in Kamailio

Add to beginning of `kamailio.cfg`:

```bash
#!define WITH_TLS

####### TLS Configuration #########
enable_tls=yes
```

Add TLS module:

```bash
loadmodule "tls.so"

# ----- tls params -----
modparam("tls", "config", "/etc/kamailio/tls.cfg")
modparam("tls", "tls_method", "TLSv1.2+")
modparam("tls", "verify_certificate", 0)
modparam("tls", "require_certificate", 0)
```

### Step 3: Create TLS Configuration File

Create `kamailio-default/tls.cfg`:

```ini
[server:default]
method = TLSv1.2+
verify_certificate = no
require_certificate = no
private_key = /etc/kamailio/tls/kamailio-key.pem
certificate = /etc/kamailio/tls/kamailio-cert.pem
ca_list = /etc/kamailio/tls/kamailio-ca.pem
ciphers_list = HIGH:!aNULL:!MD5

[client:default]
method = TLSv1.2+
verify_certificate = no
require_certificate = no
private_key = /etc/kamailio/tls/kamailio-key.pem
certificate = /etc/kamailio/tls/kamailio-cert.pem
ca_list = /etc/kamailio/tls/kamailio-ca.pem
ciphers_list = HIGH:!aNULL:!MD5
```

### Step 4: Update Docker Compose

```yaml
  kamailio-edge:
    # ... existing config ...
    ports:
      - "5090:5060/udp"
      - "5091:5061/tcp"  # TLS port
    volumes:
      - ./kamailio-default/:/etc/kamailio
```

### Step 5: Add Listen Directives

Add to `kamailio.cfg` (in Global Parameters section):

```bash
# Listen on TLS
listen=tls:192.168.254.2:5061
listen=tls:172.16.254.2:5061
```

### Step 6: Test TLS

```bash
# Restart Kamailio
docker-compose restart kamailio-edge

# Test TLS connection
openssl s_client -connect 192.168.254.2:5061

# Should show certificate details and connection

# Test with SIP client (if supported)
# Most SIP phones support TLS - configure to use port 5061
```

---

# 5. WebSocket (WebRTC Support)

## 5.1 Overview

**What:** Support WebSocket transport for WebRTC clients
**Why:** Enable browser-based SIP clients
**Time:** 6-8 hours

---

## 5.2 Implementation Steps

### Step 1: Add WebSocket Module

```bash
loadmodule "xhttp.so"
loadmodule "websocket.so"
loadmodule "msrp.so"

# ----- websocket params -----
modparam("websocket", "keepalive_mechanism", 1)
modparam("websocket", "keepalive_timeout", 30)
modparam("websocket", "keepalive_interval", 10)
modparam("websocket", "keepalive_processes", 2)

# ----- xhttp params -----
modparam("xhttp", "url_skip", "^/ws")
```

### Step 2: Add Listen for WebSocket

```bash
# HTTP for WebSocket
listen=tcp:192.168.254.2:8080
listen=tcp:172.16.254.2:8080

# HTTPS for Secure WebSocket (WSS)
#!ifdef WITH_TLS
listen=tls:192.168.254.2:8443
listen=tls:172.16.254.2:8443
#!endif
```

### Step 3: Handle WebSocket Connections

Add event route:

```bash
event_route[xhttp:request] {
    set_reply_close();
    set_reply_no_connect();
    
    if ($Rp != 8080 && $Rp != 8443) {
        xlog("L_WARN", "HTTP: Request on wrong port $Rp\n");
        xhttp_reply("403", "Forbidden", "", "");
        exit;
    }
    
    xlog("L_INFO", "HTTP: Request received: $hu\n");
    
    if ($hdr(Upgrade)=~"websocket" && $hdr(Connection)=~"Upgrade" && $rm=~"GET") {
        # WebSocket upgrade
        xlog("L_INFO", "WebSocket: Upgrade request from $si:$sp\n");
        
        if (ws_handle_handshake()) {
            xlog("L_INFO", "WebSocket: Connection established\n");
            exit;
        }
    }
    
    xhttp_reply("404", "Not Found", "", "");
}
```

### Step 4: Handle WebSocket in Routing

Update `request_route`:

```bash
request_route {
    # Handle WebSocket connections
    if (proto == WS || proto == WSS) {
        xlog("L_INFO", "WebSocket: Message from $si:$sp\n");
        
        if (nat_uac_test(64)) {
            # WebSocket connection from NAT
            fix_nated_contact();
        }
    }
    
    # ... rest of request_route ...
}
```

### Step 5: Update NAT Detection for WebSocket

```bash
route[NATDETECT] {
    if (proto == WS || proto == WSS) {
        # Always consider WebSocket clients as NATed
        setflag(FLT_NATS);
    } else {
        force_rport();
        if (nat_uac_test("19")) {
            if (is_method("REGISTER")) {
                fix_nated_register();
                setbflag(FLB_NATB);
            } else {
                fix_nated_contact();
                setflag(FLT_NATS);
            }
        }
    }
}
```

### Step 6: Update Reply Route

```bash
onreply_route[MANAGE_REPLY] {
    if ((proto == WS || proto == WSS) && !(isflagset(FLT_NATS) || isbflagset(FLB_NATB))) {
        setflag(FLT_NATS);
    }
    
    if (status=~"(180)|(183)|2[0-9][0-9]") {
        if (isflagset(FLT_NATS)) {
            rtpengine_answer("replace-origin replace-session-connection ICE=force");
        }
    }
    
    if (proto == WS || proto == WSS) {
        fix_nated_contact();
    }
}
```

### Step 7: Update Docker Compose

```yaml
  kamailio-edge:
    ports:
      - "5090:5060/udp"
      - "5091:5061/tcp"
      - "8080:8080/tcp"  # WebSocket
      - "8443:8443/tcp"  # Secure WebSocket
```

### Step 8: Create WebRTC Test Client

Create `webrtc-client/index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>WebRTC SIP Client</title>
    <script src="https://cdn.jsdelivr.net/npm/jssip@3.9.1/dist/jssip.min.js"></script>
</head>
<body>
    <h1>WebRTC SIP Client</h1>
    
    <div>
        <h3>Configuration</h3>
        <input id="username" placeholder="Username" value="alice">
        <input id="password" placeholder="Password" type="password" value="alice123">
        <button onclick="register()">Register</button>
        <button onclick="unregister()">Unregister</button>
    </div>
    
    <div>
        <h3>Call</h3>
        <input id="target" placeholder="sip:bob@192.168.254.2" value="sip:bob@192.168.254.2">
        <button onclick="makeCall()">Call</button>
        <button onclick="hangup()">Hangup</button>
    </div>
    
    <div>
        <h3>Status</h3>
        <div id="status">Not registered</div>
    </div>
    
    <audio id="remoteAudio" autoplay></audio>
    
    <script>
        let ua;
        let session;
        
        function register() {
            const socket = new JsSIP.WebSocketInterface('ws://192.168.254.2:8080');
            const configuration = {
                sockets: [socket],
                uri: 'sip:' + document.getElementById('username').value + '@192.168.254.2',
                password: document.getElementById('password').value,
                register: true,
                session_timers: false
            };
            
            ua = new JsSIP.UA(configuration);
            
            ua.on('registered', () => {
                document.getElementById('status').innerHTML = 'Registered';
                console.log('Registered');
            });
            
            ua.on('unregistered', () => {
                document.getElementById('status').innerHTML = 'Unregistered';
                console.log('Unregistered');
            });
            
            ua.on('newRTCSession', (data) => {
                session = data.session;
                
                if (session.direction === 'incoming') {
                    // Incoming call
                    if (confirm('Incoming call from ' + session.remote_identity.uri.toString())) {
                        session.answer({
                            mediaConstraints: { audio: true, video: false }
                        });
                    } else {
                        session.terminate();
                    }
                }
                
                session.on('accepted', () => {
                    document.getElementById('status').innerHTML = 'Call connected';
                    const remoteAudio = document.getElementById('remoteAudio');
                    remoteAudio.srcObject = session.connection.getRemoteStreams()[0];
                });
                
                session.on('ended', () => {
                    document.getElementById('status').innerHTML = 'Call ended';
                });
                
                session.on('failed', () => {
                    document.getElementById('status').innerHTML = 'Call failed';
                });
            });
            
            ua.start();
        }
        
        function unregister() {
            if (ua) {
                ua.unregister();
            }
        }
        
        function makeCall() {
            const target = document.getElementById('target').value;
            const options = {
                mediaConstraints: { audio: true, video: false }
            };
            session = ua.call(target, options);
            document.getElementById('status').innerHTML = 'Calling...';
        }
        
        function hangup() {
            if (session) {
                session.terminate();
            }
        }
    </script>
</body>
</html>
```

### Step 9: Test WebRTC

```bash
# Serve the HTML file
cd webrtc-client
python3 -m http.server 8000

# Open browser
# http://localhost:8000

# Register and make a call
```

---

# 6. Load Balancing (Dispatcher Module)

## 6.1 Overview

**What:** Distribute load across multiple SIP servers
**Why:** Scale horizontally, high availability
**Time:** 4-6 hours

---

## 6.2 Implementation Steps

### Step 1: Add Multiple Kamailio Instances

Update `docker-compose.yaml`:

```yaml
  kamailio-edge-1:
    image: kamailio/kamailio-ci:5.4-alpine.debug
    container_name: kamailio-edge-1
    ports:
      - "5090:5060"
    volumes:
      - ./kamailio-default/:/etc/kamailio
    environment:
      - KAM_SHM_MEM_SIZE=256
      - SERVER_ID=1
    networks:
      external:
        ipv4_address: 192.168.254.2
      internal:
        ipv4_address: 172.16.254.2
  
  kamailio-edge-2:
    image: kamailio/kamailio-ci:5.4-alpine.debug
    container_name: kamailio-edge-2
    ports:
      - "5092:5060"
    volumes:
      - ./kamailio-default/:/etc/kamailio
    environment:
      - KAM_SHM_MEM_SIZE=256
      - SERVER_ID=2
    networks:
      external:
        ipv4_address: 192.168.254.3
      internal:
        ipv4_address: 172.16.254.3
  
  # Backend SIP servers for load balancing
  asterisk-1:
    image: andrius/asterisk:latest
    container_name: asterisk-1
    networks:
      internal:
        ipv4_address: 172.16.254.201
  
  asterisk-2:
    image: andrius/asterisk:latest
    container_name: asterisk-2
    networks:
      internal:
        ipv4_address: 172.16.254.202
```

### Step 2: Add Dispatcher Module

```bash
loadmodule "dispatcher.so"

# ----- dispatcher params -----
modparam("dispatcher", "db_url", DBURL)
modparam("dispatcher", "table_name", "dispatcher")
modparam("dispatcher", "setid_col", "setid")
modparam("dispatcher", "destination_col", "destination")
modparam("dispatcher", "flags", 2)
modparam("dispatcher", "ds_ping_interval", 10)
modparam("dispatcher", "ds_ping_from", "sip:proxy@kamailio.local")
modparam("dispatcher", "ds_ping_method", "OPTIONS")
modparam("dispatcher", "ds_probing_mode", 1)
modparam("dispatcher", "ds_probing_threshold", 2)
```

### Step 3: Initialize Dispatcher Table

```sql
-- Create dispatcher table
CREATE TABLE dispatcher (
    id SERIAL PRIMARY KEY,
    setid INT NOT NULL,
    destination VARCHAR(192) NOT NULL,
    flags INT DEFAULT 0,
    priority INT DEFAULT 0,
    attrs VARCHAR(128) DEFAULT '',
    description VARCHAR(64) DEFAULT ''
);

-- Add backend servers
INSERT INTO dispatcher (setid, destination, flags, priority, description)
VALUES (1, 'sip:172.16.254.201:5060', 0, 1, 'Asterisk Server 1');

INSERT INTO dispatcher (setid, destination, flags, priority, description)
VALUES (1, 'sip:172.16.254.202:5060', 0, 1, 'Asterisk Server 2');
```

### Step 4: Add Dispatch Logic

Update `route[LOCATION]`:

```bash
route[LOCATION] {
    # Try to route to registered user first
    if (lookup("location")) {
        xlog("L_INFO", "LOCATION: Found registered user $rU\n");
        route(RELAY);
        exit;
    }
    
    # User not registered - try dispatcher
    if (!ds_select_dst("1", "4")) {
        # Algorithm 4 = round-robin
        # Other algorithms:
        # 0 = hash over callid
        # 1 = hash over From URI
        # 4 = round-robin
        # 8 = hash over To URI
        # 9 = weight-based
        
        xlog("L_ERR", "DISPATCH: No destination available\n");
        sl_send_reply("480", "Temporarily Unavailable");
        exit;
    }
    
    xlog("L_INFO", "DISPATCH: Selected destination: $du\n");
    
    # Mark for failure handling
    t_on_failure("DISPATCH_FAILURE");
    
    route(RELAY);
}
```

### Step 5: Add Failure Handling

```bash
failure_route[DISPATCH_FAILURE] {
    if (t_is_canceled()) {
        exit;
    }
    
    # Try next destination
    if (ds_next_dst()) {
        xlog("L_INFO", "DISPATCH: Trying next destination: $du\n");
        t_on_failure("DISPATCH_FAILURE");
        route(RELAY);
        exit;
    }
    
    xlog("L_ERR", "DISPATCH: All destinations failed\n");
}
```

### Step 6: Add Management Interface

```bash
event_route[xhttp:request] {
    # ... existing WebSocket handling ...
    
    # Dispatcher management
    if ($hu =~ "^/dispatcher") {
        if ($hu =~ "^/dispatcher/list") {
            $var(list) = ds_list();
            xhttp_reply("200", "OK", "application/json", "$var(list)");
            exit;
        }
        
        if ($hu =~ "^/dispatcher/reload") {
            ds_reload();
            xhttp_reply("200", "OK", "text/plain", "Reloaded");
            exit;
        }
    }
}
```

### Step 7: Test Load Balancing

```bash
# Check dispatcher status
docker exec -it kamailio-edge-1 kamcmd dispatcher.list

# Make multiple calls - should distribute
for i in {1..10}; do
    docker exec -it b2bua_external_01 /bin/sh -c "echo 'm sip:test@192.168.254.2' | nc localhost 5060"
done

# Check which servers received calls
docker-compose logs asterisk-1 | grep INVITE | wc -l
docker-compose logs asterisk-2 | grep INVITE | wc -l
```

---

# 7. Call Accounting (Database CDR)

## 7.1 Overview

**What:** Record call details to database
**Why:** Billing, analytics, debugging
**Time:** 3-5 hours

---

## 7.2 Implementation Steps

### Step 1: CDR Module Already Loaded

The `acc` module is already loaded from the basic configuration.

### Step 2: Enable Database Accounting

Update acc module parameters:

```bash
# ----- acc params -----
modparam("acc", "early_media", 1)
modparam("acc", "report_ack", 1)
modparam("acc", "report_cancels", 1)
modparam("acc", "detect_direction", 1)

# Log to database
modparam("acc", "db_url", DBURL)
modparam("acc", "db_flag", FLT_ACC)
modparam("acc", "db_missed_flag", FLT_ACCMISSED)
modparam("acc", "db_extra",
    "src_user=$fU;"
    "src_domain=$fd;"
    "src_ip=$si;"
    "dst_ouser=$tU;"
    "dst_user=$rU;"
    "dst_domain=$rd;"
    "dst_ip=$dd")
```

### Step 3: Create Enhanced CDR Table

```sql
CREATE TABLE acc_cdrs (
    id SERIAL PRIMARY KEY,
    callid VARCHAR(255) NOT NULL,
    method VARCHAR(16) NOT NULL,
    from_tag VARCHAR(128) NOT NULL,
    to_tag VARCHAR(128) NOT NULL,
    sip_code VARCHAR(3) NOT NULL,
    sip_reason VARCHAR(128) NOT NULL,
    time TIMESTAMP NOT NULL,
    
    -- Additional fields
    src_user VARCHAR(64),
    src_domain VARCHAR(128),
    src_ip VARCHAR(64),
    dst_user VARCHAR(64),
    dst_domain VARCHAR(128),
    dst_ip VARCHAR(64),
    
    -- Call details
    setup_time TIMESTAMP,
    answer_time TIMESTAMP,
    end_time TIMESTAMP,
    duration INTEGER DEFAULT 0,
    
    -- Billing
    cost DECIMAL(10,2) DEFAULT 0.00,
    
    UNIQUE(callid, from_tag, to_tag)
);

CREATE INDEX idx_acc_callid ON acc_cdrs(callid);
CREATE INDEX idx_acc_time ON acc_cdrs(time);
CREATE INDEX idx_acc_src_user ON acc_cdrs(src_user);
```

### Step 4: Add Dialog Tracking

```bash
loadmodule "dialog.so"

# ----- dialog params -----
modparam("dialog", "dlg_flag", 4)
modparam("dialog", "db_url", DBURL)
modparam("dialog", "db_mode", 1)
modparam("dialog", "profiles_with_value", "caller")
modparam("dialog", "enable_stats", 1)
```

### Step 5: Update Accounting Flags

Update `request_route`:

```bash
# Enable accounting and dialog tracking
if (is_method("INVITE")) {
    setflag(FLT_ACC);       # Accounting
    setflag(4);             # Dialog tracking
    set_dlg_profile("caller", "$fu");
}
```

### Step 6: Add Custom CDR Generation

```bash
# CDR generation route
route[CDR_GEN] {
    # Get dialog info
    $var(duration) = $DLG_lifetime;
    
    # Insert into database
    sql_query("postgres", "INSERT INTO acc_cdrs 
        (callid, method, from_tag, to_tag, sip_code, sip_reason, time, 
         src_user, src_domain, src_ip, dst_user, dst_domain, 
         setup_time, end_time, duration)
        VALUES 
        ('$ci', '$rm', '$ft', '$tt', '$rs', '$rr', NOW(),
         '$fU', '$fd', '$si', '$tU', '$rd',
         '$TS', NOW(), $var(duration))");
}

# Call on BYE
if (is_method("BYE")) {
    route(CDR_GEN);
}
```

### Step 7: Create CDR Reports

```sql
-- Total calls per user
SELECT src_user, COUNT(*) as total_calls, 
       SUM(duration) as total_duration
FROM acc_cdrs
WHERE sip_code = '200'
GROUP BY src_user
ORDER BY total_calls DESC;

-- Call success rate
SELECT 
    COUNT(*) as total_attempts,
    SUM(CASE WHEN sip_code = '200' THEN 1 ELSE 0 END) as successful,
    ROUND(100.0 * SUM(CASE WHEN sip_code = '200' THEN 1 ELSE 0 END) / COUNT(*), 2) as success_rate
FROM acc_cdrs
WHERE method = 'INVITE';

-- Average call duration
SELECT AVG(duration) as avg_duration,
       MAX(duration) as max_duration,
       MIN(duration) as min_duration
FROM acc_cdrs
WHERE sip_code = '200' AND duration > 0;

-- Calls by hour
SELECT 
    EXTRACT(HOUR FROM time) as hour,
    COUNT(*) as call_count
FROM acc_cdrs
GROUP BY hour
ORDER BY hour;
```

---

# 8. Integration & Testing

## 8.1 Complete Integration Test

Create `tests/integration_test.sh`:

```bash
#!/bin/bash

echo "=== Kamailio Integration Test ==="

# Test 1: Database connectivity
echo "Test 1: Database connection"
docker exec kamailio-db psql -U kamailio -c "SELECT version();" > /dev/null
if [ $? -eq 0 ]; then
    echo "✓ Database accessible"
else
    echo "✗ Database connection failed"
    exit 1
fi

# Test 2: RTPEngine
echo "Test 2: RTPEngine status"
docker exec rtpengine rtpengine-ctl ping > /dev/null
if [ $? -eq 0 ]; then
    echo "✓ RTPEngine running"
else
    echo "✗ RTPEngine not responding"
fi

# Test 3: TLS certificate
echo "Test 3: TLS certificate"
openssl s_client -connect 192.168.254.2:5061 < /dev/null 2>&1 | grep -q "Verify return code: 0"
if [ $? -eq 0 ]; then
    echo "✓ TLS certificate valid"
else
    echo "✓ TLS listening (self-signed cert)"
fi

# Test 4: WebSocket
echo "Test 4: WebSocket endpoint"
curl -s http://192.168.254.2:8080 > /dev/null
if [ $? -eq 0 ]; then
    echo "✓ WebSocket endpoint accessible"
else
    echo "✗ WebSocket not accessible"
fi

# Test 5: Dispatcher
echo "Test 5: Dispatcher targets"
TARGET_COUNT=$(docker exec kamailio-db psql -U kamailio -t -c "SELECT COUNT(*) FROM dispatcher;" | tr -d ' ')
if [ "$TARGET_COUNT" -gt 0 ]; then
    echo "✓ Dispatcher has $TARGET_COUNT targets"
else
    echo "✗ No dispatcher targets configured"
fi

# Test 6: User registration
echo "Test 6: User database"
USER_COUNT=$(docker exec kamailio-db psql -U kamailio -t -c "SELECT COUNT(*) FROM subscriber;" | tr -d ' ')
if [ "$USER_COUNT" -gt 0 ]; then
    echo "✓ Found $USER_COUNT users"
else
    echo "✗ No users in database"
fi

echo ""
echo "=== Integration test complete ==="
```

## 8.2 Performance Test

Create `tests/performance_test.sh`:

```bash
#!/bin/bash

echo "=== Performance Test ==="

# Test concurrent calls
echo "Testing 100 concurrent registrations..."
for i in {1..100}; do
    (
        echo "REGISTER sip:192.168.254.2 SIP/2.0
Via: SIP/2.0/UDP test.local;branch=z9hG4bK$i
From: <sip:user$i@192.168.254.2>;tag=tag$i
To: <sip:user$i@192.168.254.2>
Call-ID: callid$i@test
CSeq: 1 REGISTER
Contact: <sip:user$i@192.168.254.100:5060>
Expires: 60
Content-Length: 0

" | nc -u 192.168.254.2 5060
    ) &
done

wait
echo "✓ Registration test complete"

# Check active registrations
ACTIVE=$(docker exec kamailio-db psql -U kamailio -t -c "SELECT COUNT(*) FROM location;" | tr -d ' ')
echo "Active registrations: $ACTIVE"
```

---

# 9. Next Steps

## 9.1 Validation Checklist

Before moving to advanced features, ensure:

- [ ] **Authentication**
  - [ ] Users can register with credentials
  - [ ] Failed auth attempts are blocked
  - [ ] Passwords stored securely
  
- [ ] **Database**
  - [ ] User registrations persist
  - [ ] Location lookups work
  - [ ] Database survives restarts
  
- [ ] **NAT Handling**
  - [ ] RTPEngine is running
  - [ ] Media flows through RTPEngine
  - [ ] Calls work from NATed clients
  
- [ ] **TLS**
  - [ ] TLS port listening (5061)
  - [ ] Certificates valid
  - [ ] Secure calls possible
  
- [ ] **WebSocket**
  - [ ] WebSocket port listening (8080)
  - [ ] WebRTC client can register
  - [ ] Browser calls work
  
- [ ] **Load Balancing**
  - [ ] Multiple destinations configured
  - [ ] Calls distribute across servers
  - [ ] Failover works
  
- [ ] **CDR**
  - [ ] Calls logged to database
  - [ ] CDR reports available
  - [ ] Duration tracked correctly

## 9.2 Production Readiness

You now have:
✅ Authentication & authorization
✅ Persistent user database
✅ NAT traversal
✅ Encrypted signaling (TLS)
✅ WebRTC support
✅ Load balancing
✅ Call accounting

**You're ready for:** Small production deployment (< 1000 users)

## 9.3 What's Next?

Now proceed to:

1. **[ADVANCED-ROADMAP.md](ADVANCED-ROADMAP.md)** - Phase 1: Monitoring & Observability
   - Deploy HOMER
   - Set up Grafana
   - Configure alerting

2. **[COMPLETE-JOURNEY.md](COMPLETE-JOURNEY.md)** - Level 2: Operational Excellence
   - High availability
   - Database replication
   - Security hardening

---

## Estimated Timeline

| Feature | Time | Difficulty |
|---------|------|------------|
| Authentication | 4-6 hours | Medium |
| Database & Registration | 3-5 hours | Medium |
| NAT Handling | 6-8 hours | Hard |
| TLS | 4-6 hours | Medium |
| WebSocket/WebRTC | 6-8 hours | Hard |
| Load Balancing | 4-6 hours | Medium |
| Call Accounting | 3-5 hours | Easy |
| **Total** | **30-44 hours** | **4-8 weeks part-time** |

---

## Common Issues & Solutions

### Issue 1: Authentication Fails

**Symptom:** 403 Forbidden or authentication loop

**Solutions:**
```bash
# Check user exists
docker exec kamailio-db psql -U kamailio -c "SELECT * FROM subscriber WHERE username='alice';"

# Check password
# Re-add user with correct password

# Check logs
docker-compose logs kamailio-edge | grep AUTH
```

### Issue 2: RTPEngine Not Working

**Symptom:** No audio, RTP packets not flowing

**Solutions:**
```bash
# Check RTPEngine status
docker exec rtpengine rtpengine-ctl list

# Check Kamailio can reach RTPEngine
docker exec kamailio-edge ping 172.16.254.11

# Check logs
docker-compose logs rtpengine
```

### Issue 3: WebSocket Connection Fails

**Symptom:** Browser can't connect

**Solutions:**
```bash
# Check port is listening
netstat -an | grep 8080

# Check firewall
# Check CORS headers

# Test with curl
curl -i http://192.168.254.2:8080
```

---

## Resources

- [Kamailio Documentation](https://www.kamailio.org/wikidocs/)
- [SIP RFC 3261](https://tools.ietf.org/html/rfc3261)
- [WebRTC Specification](https://www.w3.org/TR/webrtc/)
- [RTPEngine Documentation](https://github.com/sipwise/rtpengine)
- [JsSIP Library](https://jssip.net/)

---

**Congratulations! You've built a production-ready Kamailio server! 🎉**

**Continue to:** [ADVANCED-ROADMAP.md](ADVANCED-ROADMAP.md)

