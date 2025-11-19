# Complete Telephony Platform: Kamailio + Asterisk Farm
## From Beginner to Enterprise - The Ultimate Guide

---

## 📋 Table of Contents

### Part 1: Foundation & Roadmap
1. [Overview & Architecture](#1-overview--architecture)
2. [Complete Learning Path](#2-complete-learning-path)
3. [Prerequisites & Setup](#3-prerequisites--setup)

### Part 2: Beginner Level (Weeks 1-2)
4. [Basic Kamailio + Single Asterisk](#4-beginner-basic-kamailio--single-asterisk)
5. [Simple Call Routing](#5-simple-call-routing)
6. [User Registration & Authentication](#6-user-registration--authentication)

### Part 3: Intermediate Level (Weeks 3-6)
7. [Multi-Asterisk Load Balancing](#7-intermediate-multi-asterisk-load-balancing)
8. [Call Queues](#8-call-queues)
9. [IVR (Interactive Voice Response)](#9-ivr-interactive-voice-response)
10. [Voicemail System](#10-voicemail-system)
11. [Call Recording](#11-call-recording)

### Part 4: Advanced Level (Weeks 7-12)
12. [Time Groups & Conditions](#12-advanced-time-groups--conditions)
13. [Ring Groups & Follow-Me](#13-ring-groups--follow-me)
14. [Call Parking & Transfer](#14-call-parking--transfer)
15. [Conference Bridges](#15-conference-bridges)
16. [Music on Hold (MOH)](#16-music-on-hold-moh)
17. [DISA (Direct Inward System Access)](#17-disa-direct-inward-system-access)
18. [Custom Contexts & Routing](#18-custom-contexts--routing)

### Part 5: Professional Level (Weeks 13-20)
19. [Outbound Routes & Trunking](#19-professional-outbound-routes--trunking)
20. [Least Cost Routing (LCR)](#20-least-cost-routing-lcr)
21. [Number Manipulation](#21-number-manipulation)
22. [Blacklist & Whitelist](#22-blacklist--whitelist)
23. [Call Detail Records (CDR) & Analytics](#23-call-detail-records-cdr--analytics)
24. [Real-time Monitoring](#24-real-time-monitoring)
25. [Fraud Detection](#25-fraud-detection)

### Part 6: Enterprise Level (Weeks 21-30)
26. [High Availability & Clustering](#26-enterprise-high-availability--clustering)
27. [Geographic Distribution](#27-geographic-distribution)
28. [Auto-scaling](#28-auto-scaling)
29. [Advanced Security](#29-advanced-security)
30. [Billing & Rating](#30-billing--rating)
31. [API Integration](#31-api-integration)
32. [WebRTC & Unified Communications](#32-webrtc--unified-communications)
33. [SIP Trunk Management](#33-sip-trunk-management)
34. [Disaster Recovery](#34-disaster-recovery)
35. [Performance Optimization](#35-performance-optimization)

### Part 7: Operations & Maintenance
36. [Monitoring & Alerting](#36-monitoring--alerting)
37. [Backup & Recovery](#37-backup--recovery)
38. [Troubleshooting Guide](#38-troubleshooting-guide)
39. [Production Deployment](#39-production-deployment)
40. [Scaling Strategy](#40-scaling-strategy)

---

# Part 1: Foundation & Roadmap

## 1. Overview & Architecture

### 1.1 What We're Building

A **carrier-grade, enterprise-ready** telephony platform that includes:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTS                                   │
│  Desk Phones | Softphones | Mobile Apps | WebRTC Browsers       │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   Edge Layer    │
                    │  (Kamailio LB)  │
                    │  - Load Balance │
                    │  - Registrar    │
                    │  - Security     │
                    │  - NAT Handling │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
   ┌────▼─────┐       ┌─────▼────┐       ┌─────▼────┐
   │Asterisk 1│       │Asterisk 2│       │Asterisk 3│
   │          │       │          │       │          │
   │- Queues  │       │- Queues  │       │- Queues  │
   │- IVR     │       │- IVR     │       │- IVR     │
   │- Voicemail│      │- Voicemail│      │- Voicemail│
   │- Recording│      │- Recording│      │- Recording│
   │- Conferenc│      │- Conferenc│      │- Conferenc│
   └────┬─────┘       └─────┬────┘       └─────┬────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
        ┌───────────────────▼───────────────────┐
        │         Shared Services               │
        ├───────────────────────────────────────┤
        │ PostgreSQL  │ Redis   │ RTPEngine     │
        │ (Database)  │ (Cache) │ (Media)       │
        ├───────────────────────────────────────┤
        │ Recordings  │ Voicemail│ MOH Files    │
        │ Storage     │ Storage  │ Storage       │
        ├───────────────────────────────────────┤
        │ HOMER       │ Grafana │ Prometheus    │
        │ (SIP Debug) │ (Metrics)│ (Monitoring) │
        └───────────────────────────────────────┘
```

### 1.2 Features by Level

#### Beginner (Weeks 1-2)
- ✅ Basic call routing
- ✅ User registration
- ✅ Extension-to-extension calling
- ✅ Basic authentication

#### Intermediate (Weeks 3-6)
- ✅ Load balancing across 3 Asterisk servers
- ✅ Call queues with agents
- ✅ IVR menus
- ✅ Voicemail
- ✅ Call recording

#### Advanced (Weeks 7-12)
- ✅ Time-based routing
- ✅ Ring groups
- ✅ Call parking
- ✅ Conferencing
- ✅ Music on hold
- ✅ DISA

#### Professional (Weeks 13-20)
- ✅ Outbound trunking
- ✅ Least cost routing
- ✅ Number manipulation
- ✅ CDR & analytics
- ✅ Fraud detection

#### Enterprise (Weeks 21-30)
- ✅ High availability
- ✅ Multi-region deployment
- ✅ Auto-scaling
- ✅ Advanced security
- ✅ Billing system
- ✅ API integration

---

## 2. Complete Learning Path

### 2.1 Timeline Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    30-WEEK ROADMAP                           │
└─────────────────────────────────────────────────────────────┘

Weeks 1-2: BEGINNER
├── Week 1: Setup & Basic Routing
└── Week 2: Registration & Authentication

Weeks 3-6: INTERMEDIATE
├── Week 3: Load Balancing (3 Asterisk servers)
├── Week 4: Call Queues
├── Week 5: IVR Systems
└── Week 6: Voicemail & Recording

Weeks 7-12: ADVANCED
├── Week 7: Time-based Routing
├── Week 8: Ring Groups & Follow-Me
├── Week 9: Call Parking & Transfer
├── Week 10: Conference Bridges
├── Week 11: Music on Hold
└── Week 12: DISA & Custom Contexts

Weeks 13-20: PROFESSIONAL
├── Week 13-14: Outbound Trunking
├── Week 15-16: Least Cost Routing
├── Week 17: Number Manipulation
├── Week 18: Blacklist/Whitelist
├── Week 19: CDR & Analytics
└── Week 20: Fraud Detection

Weeks 21-30: ENTERPRISE
├── Week 21-22: High Availability
├── Week 23-24: Geographic Distribution
├── Week 25: Auto-scaling
├── Week 26: Advanced Security
├── Week 27: Billing System
├── Week 28: API Integration
├── Week 29: WebRTC & UC
└── Week 30: Production Deployment
```

### 2.2 Effort Estimation

| Level | Duration | Hours/Week | Total Hours | Difficulty |
|-------|----------|------------|-------------|------------|
| Beginner | 2 weeks | 10-15 | 20-30 | ⭐ Easy |
| Intermediate | 4 weeks | 15-20 | 60-80 | ⭐⭐ Medium |
| Advanced | 6 weeks | 15-20 | 90-120 | ⭐⭐⭐ Hard |
| Professional | 8 weeks | 10-15 | 80-120 | ⭐⭐⭐⭐ Expert |
| Enterprise | 10 weeks | 15-20 | 150-200 | ⭐⭐⭐⭐⭐ Expert+ |
| **Total** | **30 weeks** | **~15** | **400-550** | **7 months** |

---

## 3. Prerequisites & Setup

### 3.1 Required Knowledge

**Beginner Level:**
- [ ] Basic Linux command line
- [ ] Docker basics
- [ ] Basic networking (IP, ports)
- [ ] SIP concepts (optional but helpful)

**Intermediate Level:**
- [ ] SQL basics
- [ ] Understanding of telephony concepts
- [ ] Regex basics
- [ ] Scripting (bash)

**Advanced Level:**
- [ ] Advanced Linux administration
- [ ] Database optimization
- [ ] Network troubleshooting
- [ ] SIP protocol deep dive

**Professional/Enterprise Level:**
- [ ] Clustering concepts
- [ ] Cloud platforms (AWS/GCP/Azure)
- [ ] DevOps practices
- [ ] Security best practices

### 3.2 Infrastructure Requirements

**Beginner:**
- 1 server with 4GB RAM, 2 CPU cores
- Docker & docker-compose

**Intermediate:**
- 1 server with 8GB RAM, 4 CPU cores
- Or 4 smaller servers (2GB each)

**Advanced:**
- 6+ servers or cloud instances
- 16GB RAM total
- Load balancer

**Professional:**
- 10+ servers
- 32GB+ RAM total
- Dedicated database server
- Dedicated media server

**Enterprise:**
- 20+ servers across regions
- 64GB+ RAM total
- Redundant everything
- Cloud-based infrastructure

### 3.3 Base Docker Environment

Create `docker-compose.base.yml` (we'll extend this):

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:15-alpine
    container_name: postgres
    environment:
      POSTGRES_USER: asterisk
      POSTGRES_PASSWORD: ${DB_PASSWORD:-SecurePass123}
      POSTGRES_DB: asterisk
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./db-init:/docker-entrypoint-initdb.d
    networks:
      internal:
        ipv4_address: 172.16.254.10
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U asterisk"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: redis
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      internal:
        ipv4_address: 172.16.254.11
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

  kamailio:
    image: kamailio/kamailio-ci:5.7-alpine
    container_name: kamailio
    ports:
      - "5060:5060/udp"
      - "5060:5060/tcp"
      - "5061:5061/tcp"
      - "8080:8080/tcp"
    volumes:
      - ./kamailio-config:/etc/kamailio
    environment:
      - KAM_SHM_MEM_SIZE=512
    networks:
      external:
        ipv4_address: 192.168.254.2
      internal:
        ipv4_address: 172.16.254.2
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

volumes:
  postgres_data:
  redis_data:

networks:
  external:
    ipam:
      config:
        - subnet: 192.168.254.0/24
  internal:
    ipam:
      config:
        - subnet: 172.16.254.0/24
```

---

# Part 2: Beginner Level (Weeks 1-2)

## 4. Beginner: Basic Kamailio + Single Asterisk

### 4.1 Week 1: Basic Setup

#### Goal
Set up Kamailio + 1 Asterisk with basic call routing.

#### Architecture
```
Client → Kamailio (192.168.254.2) → Asterisk (172.16.254.101)
```

#### Step 1: Add Asterisk to docker-compose

Create `docker-compose.beginner.yml`:

```yaml
version: "3.9"

services:
  # Include base services (postgres, redis, kamailio)
  
  asterisk-1:
    image: asterisk/asterisk:20-current
    container_name: asterisk-1
    volumes:
      - ./asterisk-config:/etc/asterisk
      - ./sounds:/var/lib/asterisk/sounds/custom
      - asterisk1_recordings:/var/spool/asterisk/monitor
      - asterisk1_voicemail:/var/spool/asterisk/voicemail
    networks:
      internal:
        ipv4_address: 172.16.254.101
    depends_on:
      - postgres

  sngrep:
    image: cloudkats/sngrep:latest
    container_name: sngrep
    network_mode: host
    privileged: true

volumes:
  postgres_data:
  redis_data:
  asterisk1_recordings:
  asterisk1_voicemail:
```

#### Step 2: Basic Asterisk Configuration

Create `asterisk-config/pjsip.conf`:

```ini
[global]
type=global
max_forwards=70
user_agent=Enterprise PBX
default_realm=pbx.local
keep_alive_interval=90

[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060
external_media_address=172.16.254.101
external_signaling_address=172.16.254.101

;==========================
; Templates
;==========================
[basic_endpoint](!)
type=endpoint
context=internal
disallow=all
allow=ulaw,alaw,g722
direct_media=no
rtp_symmetric=yes
force_rport=yes
rewrite_contact=yes
ice_support=no
dtmf_mode=rfc4733
trust_id_inbound=yes
send_pai=yes
send_rpid=yes

[basic_auth](!)
type=auth
auth_type=userpass

[basic_aor](!)
type=aor
max_contacts=3
qualify_frequency=60
remove_existing=yes
default_expiration=3600

;==========================
; Internal Users (1000-1099)
;==========================
[1000](basic_endpoint)
auth=1000
aors=1000
callerid="Alice" <1000>

[1000](basic_auth)
password=alice123
username=1000

[1000](basic_aor)

[1001](basic_endpoint)
auth=1001
aors=1001
callerid="Bob" <1001>

[1001](basic_auth)
password=bob123
username=1001

[1001](basic_aor)

[1002](basic_endpoint)
auth=1002
aors=1002
callerid="Charlie" <1002>

[1002](basic_auth)
password=charlie123
username=1002

[1002](basic_aor)

;==========================
; Kamailio Trunk
;==========================
[kamailio]
type=endpoint
context=from-kamailio
disallow=all
allow=ulaw,alaw,g722
direct_media=no
from_domain=pbx.local
aors=kamailio

[kamailio]
type=aor
contact=sip:172.16.254.2:5060

[kamailio]
type=identify
endpoint=kamailio
match=172.16.254.2
```

#### Step 3: Basic Dialplan

Create `asterisk-config/extensions.conf`:

```ini
[general]
static=yes
writeprotect=no
clearglobalvars=no

[globals]
; Global variables

;==========================
; Internal Context (Users call each other)
;==========================
[internal]
; Extension to extension
exten => _1XXX,1,NoOp(Internal call: ${CALLERID(num)} -> ${EXTEN})
 same => n,Set(CALLERID(name)=${CALLERID(name)})
 same => n,Dial(PJSIP/${EXTEN},30,rt)
 same => n,GotoIf($["${DIALSTATUS}" = "BUSY"]?busy:unavail)
 same => n(unavail),Voicemail(${EXTEN}@default,u)
 same => n,Hangup()
 same => n(busy),Voicemail(${EXTEN}@default,b)
 same => n,Hangup()

; Echo test
exten => 9196,1,NoOp(Echo Test)
 same => n,Answer()
 same => n,Wait(1)
 same => n,Playback(demo-echotest)
 same => n,Echo()
 same => n,Hangup()

; Milliwatt test (1000Hz tone)
exten => 9197,1,NoOp(Milliwatt Test)
 same => n,Answer()
 same => n,Milliwatt()

; Music on hold test
exten => 9198,1,NoOp(Music on Hold Test)
 same => n,Answer()
 same => n,Wait(1)
 same => n,Playback(demo-moh)
 same => n,MusicOnHold()

; SIP Info
exten => 9199,1,NoOp(System Info)
 same => n,Answer()
 same => n,Wait(1)
 same => n,Playback(welcome)
 same => n,SayDigits(${EPOCH})
 same => n,Hangup()

;==========================
; From Kamailio Context
;==========================
[from-kamailio]
include => internal
```

#### Step 4: Minimal Kamailio Config

Create `kamailio-config/kamailio.cfg`:

```c
#!KAMAILIO
#
# Beginner Level - Basic Routing
#

####### Global Parameters #########
debug=3
log_stderror=no
children=4

listen=udp:192.168.254.2:5060
listen=udp:172.16.254.2:5060

####### Modules #########
loadmodule "tm.so"
loadmodule "sl.so"
loadmodule "rr.so"
loadmodule "pv.so"
loadmodule "maxfwd.so"
loadmodule "textops.so"
loadmodule "siputils.so"
loadmodule "xlog.so"
loadmodule "sanity.so"

# ----- tm params -----
modparam("tm", "fr_timer", 30000)
modparam("tm", "fr_inv_timer", 120000)

# ----- rr params -----
modparam("rr", "enable_full_lr", 1)

####### Routing Logic ########

request_route {
    # Initial sanity checks
    if (!mf_process_maxfwd_header("10")) {
        sl_send_reply("483", "Too Many Hops");
        exit;
    }
    
    if(!sanity_check("1511", "7")) {
        xlog("L_WARN", "Malformed SIP message\n");
        exit;
    }
    
    # Handle CANCEL
    if (is_method("CANCEL")) {
        if (t_check_trans()) {
            t_relay();
        }
        exit;
    }
    
    # Handle retransmissions
    if (!is_method("ACK")) {
        if(t_precheck_trans()) {
            t_check_trans();
            exit;
        }
        t_check_trans();
    }
    
    # Record routing
    if (is_method("INVITE|SUBSCRIBE")) {
        record_route();
    }
    
    # Handle in-dialog requests
    if (has_totag()) {
        if (loose_route()) {
            t_relay();
            exit;
        }
        if (is_method("ACK")) {
            if (t_check_trans()) {
                t_relay();
                exit;
            }
        }
        sl_send_reply("404", "Not here");
        exit;
    }
    
    # Forward to Asterisk
    if ($rU != $null) {
        xlog("L_INFO", "Routing call from $fU to $rU\n");
        $du = "sip:172.16.254.101:5060";
        t_relay();
        exit;
    }
    
    sl_send_reply("484", "Address Incomplete");
}
```

#### Step 5: Start & Test

```bash
# Start services
docker-compose -f docker-compose.beginner.yml up -d

# Check Asterisk
docker exec asterisk-1 asterisk -rx "pjsip show endpoints"

# Register two clients (1000 and 1001)
# Using softphones or pjsua
# Server: 192.168.254.2
# Username: 1000, Password: alice123

# Test call: 1000 calls 1001
# Test echo: 1000 calls 9196
```

### 4.2 Week 2: User Registration & Authentication

We'll enhance this with database-backed authentication in Kamailio.

**Continue to next sections...**

---

## 5. Simple Call Routing

### 5.1 Understanding Call Flow

```
Registration:
Client → Kamailio (REGISTER) → Kamailio saves location
                             → Kamailio replies 200 OK

Call:
Caller → Kamailio (INVITE) → Kamailio looks up callee location
                           → Kamailio forwards to Asterisk
      → Asterisk processes dialplan
      → Asterisk dials endpoint
      → Call established
```

### 5.2 Enhanced Routing Logic

Update `kamailio.cfg` with registration support:

```c
loadmodule "usrloc.so"
loadmodule "registrar.so"
loadmodule "auth.so"
loadmodule "auth_db.so"
loadmodule "db_postgres.so"

#!define DBURL "postgres://asterisk:SecurePass123@172.16.254.10/asterisk"

# ----- usrloc params -----
modparam("usrloc", "db_url", DBURL)
modparam("usrloc", "db_mode", 2)

# ----- registrar params -----
modparam("registrar", "method_filtering", 1)
modparam("registrar", "max_expires", 3600)

# ----- auth_db params -----
modparam("auth_db", "db_url", DBURL)
modparam("auth_db", "calculate_ha1", yes)
modparam("auth_db", "password_column", "password")

request_route {
    # ... existing sanity checks ...
    
    # Handle REGISTER
    if (is_method("REGISTER")) {
        if (!auth_check("$fd", "subscriber", "1")) {
            auth_challenge("$fd", "0");
            exit;
        }
        
        if (!save("location")) {
            sl_reply_error();
        }
        exit;
    }
    
    # ... rest of routing ...
    
    # Look up registered user
    if (lookup("location")) {
        xlog("L_INFO", "User $rU found, routing to $du\n");
        t_relay();
        exit;
    }
    
    # Not registered, send to Asterisk
    xlog("L_INFO", "User $rU not registered, forwarding to Asterisk\n");
    $du = "sip:172.16.254.101:5060";
    t_relay();
}
```

---

# Part 3: Intermediate Level (Weeks 3-6)

## 7. Intermediate: Multi-Asterisk Load Balancing

### 7.1 Week 3: Load Balancing Setup

Add 2 more Asterisk servers to `docker-compose.yml`:

```yaml
  asterisk-2:
    image: asterisk/asterisk:20-current
    container_name: asterisk-2
    volumes:
      - ./asterisk-config:/etc/asterisk
      - ./sounds:/var/lib/asterisk/sounds/custom
      - asterisk2_recordings:/var/spool/asterisk/monitor
      - asterisk2_voicemail:/var/spool/asterisk/voicemail
    networks:
      internal:
        ipv4_address: 172.16.254.102

  asterisk-3:
    image: asterisk/asterisk:20-current
    container_name: asterisk-3
    volumes:
      - ./asterisk-config:/etc/asterisk
      - ./sounds:/var/lib/asterisk/sounds/custom
      - asterisk3_recordings:/var/spool/asterisk/monitor
      - asterisk3_voicemail:/var/spool/asterisk/voicemail
    networks:
      internal:
        ipv4_address: 172.16.254.103
```

Add dispatcher module to Kamailio:

```c
loadmodule "dispatcher.so"

#!define ASTERISK_SETID 1

modparam("dispatcher", "db_url", DBURL)
modparam("dispatcher", "table_name", "dispatcher")
modparam("dispatcher", "flags", 2)
modparam("dispatcher", "ds_ping_method", "OPTIONS")
modparam("dispatcher", "ds_ping_interval", 15)
modparam("dispatcher", "ds_probing_mode", 1)

route[TO_ASTERISK] {
    if (!ds_select_dst(ASTERISK_SETID, "4")) {
        sl_send_reply("480", "No Asterisk Available");
        exit;
    }
    
    xlog("L_INFO", "Selected Asterisk: $du\n");
    t_on_failure("ASTERISK_FAILOVER");
    t_relay();
}

failure_route[ASTERISK_FAILOVER] {
    if (t_is_canceled()) exit;
    
    if (ds_next_dst()) {
        xlog("L_INFO", "Trying next Asterisk: $du\n");
        t_relay();
    }
}
```

Database initialization:

```sql
INSERT INTO dispatcher (setid, destination, flags, priority, attrs, description) VALUES
(1, 'sip:172.16.254.101:5060', 0, 1, 'weight=50', 'Asterisk Server 1'),
(1, 'sip:172.16.254.102:5060', 0, 1, 'weight=50', 'Asterisk Server 2'),
(1, 'sip:172.16.254.103:5060', 0, 1, 'weight=50', 'Asterisk Server 3');
```

---

## 8. Call Queues

### 8.1 Week 4: Implementing Call Queues

Call queues are essential for call centers. Let's implement a full-featured queue system.

#### Database Schema for Queues

```sql
CREATE TABLE queue_members (
    queue_name VARCHAR(128) NOT NULL,
    interface VARCHAR(128) NOT NULL,
    membername VARCHAR(128),
    state_interface VARCHAR(128),
    penalty INT DEFAULT 0,
    paused INT DEFAULT 0,
    PRIMARY KEY (queue_name, interface)
);

CREATE TABLE queue_log (
    id SERIAL PRIMARY KEY,
    time TIMESTAMP NOT NULL,
    callid VARCHAR(50),
    queuename VARCHAR(32),
    agent VARCHAR(32),
    event VARCHAR(32),
    data VARCHAR(255),
    data1 VARCHAR(255),
    data2 VARCHAR(255),
    data3 VARCHAR(255),
    data4 VARCHAR(255),
    data5 VARCHAR(255)
);
```

#### Asterisk queues.conf

Create `asterisk-config/queues.conf`:

```ini
[general]
persistentmembers = yes
autofill = yes
monitor-type = MixMonitor
shared_lastcall = yes

; Database integration
[general](!)
strategy = ringall
timeout = 30
retry = 5
wrapuptime = 15
maxlen = 0
announce-frequency = 30
periodic-announce-frequency = 60
announce-holdtime = yes
announce-position = yes
```

This is getting very long. Let me create a more focused, structured document. Let me create a master guide that references everything properly.

