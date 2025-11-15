# Kamailio Call Flow Testing Guide

## Table of Contents
1. [Setup & Starting the Environment](#setup--starting-the-environment)
2. [Basic Call Flow Tests](#basic-call-flow-tests)
3. [Network Topology Tests](#network-topology-tests)
4. [Advanced Testing Scenarios](#advanced-testing-scenarios)
5. [Troubleshooting](#troubleshooting)

---

## Setup & Starting the Environment

### 1. Start All Services

```bash
cd /home/abdullah/kamailio-course
docker-compose up -d
```

### 2. Verify All Containers Are Running

```bash
docker-compose ps
```

Expected output:
```
NAME                    STATUS      PORTS
b2bua_external_01       Up          0.0.0.0:5093->5060/udp
b2bua_external_02       Up
b2bua_internal_01       Up          0.0.0.0:5091->5060/udp
b2bua_internal_02       Up          0.0.0.0:5092->5060/udp
kamailio-edge           Up          0.0.0.0:5090->5060/udp
sngrep                  Up
```

### 3. Check Kamailio is Running

```bash
docker exec -it kamailio-edge kamailio -v
```

### 4. View Real-time Kamailio Logs

Open a separate terminal window:
```bash
docker-compose logs -f kamailio-edge
```

---

## Basic Call Flow Tests

### Test 1: External → Internal Call (Success Scenario)

**Objective:** Test external client calling internal endpoint that accepts calls

**Setup:**
- Source: `b2bua_external_01` (192.168.254.100)
- Destination: `b2bua_internal_02` (172.16.254.101) - auto-answers with 200 OK
- Via: Kamailio edge proxy

**Steps:**

1. Open sngrep in one terminal:
```bash
docker exec -it sngrep sngrep
```

2. Open Kamailio logs in another terminal:
```bash
docker-compose logs -f kamailio-edge
```

3. Attach to external client:
```bash
docker exec -it b2bua_external_01 /bin/sh
```

4. Inside the pjsua client, make a call:
```
>>> m sip:test@172.16.254.101
```

**Expected Behavior:**
- ✅ Call goes through Kamailio (192.168.254.2)
- ✅ Kamailio routes from EXTERNAL → INTERNAL network
- ✅ b2bua_internal_02 auto-answers with 200 OK
- ✅ Call establishes successfully
- ✅ You'll see "LOCATION: Routing EXTERNAL->INTERNAL" in logs

**Logs to Watch For:**
```
LOCATION: Request from EXTERNAL network (192.168.254.100)
LOCATION: Routing EXTERNAL->INTERNAL to 172.16.254.101:5060
BRANCH: New branch [0] to sip:test@172.16.254.101
REPLY: Incoming reply 200 OK from 172.16.254.101
```

5. Hang up the call:
```
>>> h
```

---

### Test 2: External → Internal Call (Rejection Scenario)

**Objective:** Test call rejection from internal endpoint

**Setup:**
- Source: `b2bua_external_01` (192.168.254.100)
- Destination: `b2bua_internal_01` (172.16.254.100) - auto-rejects with 404
- Via: Kamailio edge proxy

**Steps:**

1. From the external client (still attached):
```
>>> m sip:test@172.16.254.100
```

**Expected Behavior:**
- ✅ Call goes through Kamailio
- ✅ b2bua_internal_01 rejects with 404 Not Found
- ✅ Failure route triggers in Kamailio
- ✅ You'll see failure handling logs

**Logs to Watch For:**
```
LOCATION: Request from EXTERNAL network (192.168.254.100)
LOCATION: Routing EXTERNAL->INTERNAL to 172.16.254.100:5060
FAILURE: Call failed - Status=404 Reason=Not Found
FAILURE: Call was not cancelled
```

---

### Test 3: Internal → External Call

**Objective:** Test internal client calling external endpoint

**Setup:**
- Source: Manual call from `b2bua_internal_01` (172.16.254.100)
- Destination: `b2bua_external_02` (192.168.254.101) - auto-accepts
- Via: Kamailio edge proxy

**Steps:**

1. Detach from external client (Ctrl+P, Ctrl+Q) or open new terminal

2. Attach to internal client:
```bash
docker exec -it b2bua_internal_01 /bin/sh
```

3. Make a call to external network:
```
>>> m sip:test@192.168.254.101
```

**Expected Behavior:**
- ✅ Call routes through Kamailio
- ✅ Kamailio routes from INTERNAL → EXTERNAL network
- ✅ b2bua_external_02 auto-answers with 200 OK
- ✅ Call establishes successfully

**Logs to Watch For:**
```
LOCATION: Request from INTERNAL network (172.16.254.100)
LOCATION: Routing INTERNAL->EXTERNAL to 192.168.254.101:5060
REPLY: Incoming reply 200 OK from 192.168.254.101
```

---

### Test 4: Same-Network Call (Internal → Internal)

**Objective:** Test routing within the same network

**Setup:**
- Source: `b2bua_internal_01` (172.16.254.100)
- Destination: `b2bua_internal_02` (172.16.254.101)
- Via: Kamailio (even though same network)

**Steps:**

1. From internal client:
```
>>> m sip:test@172.16.254.101
```

**Expected Behavior:**
- ✅ Call routes through Kamailio
- ✅ Kamailio routes INTERNAL → INTERNAL
- ✅ Call succeeds with 200 OK

**Logs to Watch For:**
```
LOCATION: Request from INTERNAL network (172.16.254.100)
LOCATION: Routing INTERNAL->INTERNAL to 172.16.254.101:5060
```

---

## Network Topology Tests

### Test 5: Verify Network Isolation

**Objective:** Confirm external clients cannot directly reach internal network

**Steps:**

1. From external client, try to ping internal endpoint:
```bash
docker exec -it b2bua_external_01 ping -c 3 172.16.254.101
```

**Expected Result:**
- ❌ Ping should FAIL (network unreachable)
- This confirms network isolation is working

2. Try the reverse (internal cannot reach external without routing):
```bash
docker exec -it b2bua_internal_01 ping -c 3 192.168.254.101
```

**Expected Result:**
- ❌ Should also fail
- Networks are properly isolated

3. Verify Kamailio can reach both networks:
```bash
# Check external interface
docker exec -it kamailio-edge ping -c 2 192.168.254.100

# Check internal interface  
docker exec -it kamailio-edge ping -c 2 172.16.254.100
```

**Expected Result:**
- ✅ Both should succeed
- Kamailio bridges both networks

---

### Test 6: Port Mapping Verification

**Objective:** Test host port forwarding

**Steps:**

1. From your host machine (not in containers), test Kamailio:
```bash
# Send SIP OPTIONS to Kamailio from host
docker run --rm -it --network host andrius/pjsua pjsua --null-audio --no-tcp --use-cli --id sip:test@localhost:5090
```

2. Inside pjsua, send OPTIONS:
```
>>> O sip:192.168.254.2:5060
```

**Expected Result:**
- ✅ Should receive 200 OK response
- Confirms port mapping 5090→5060 is working

---

## Advanced Testing Scenarios

### Test 7: Call with Custom SIP Headers

**Objective:** Test header manipulation and logging

**Steps:**

1. Attach to external client:
```bash
docker exec -it b2bua_external_01 /bin/sh
```

2. Make call with custom header:
```
>>> m sip:test@172.16.254.101
```

3. In Kamailio logs, look for:
- From user ($fU)
- To user ($tU)
- Request domain ($rd)
- Source IP ($si)

**Analysis:**
Review how Kamailio logs the request flow through all routing stages.

---

### Test 8: Sequential Request Testing (BYE, ACK)

**Objective:** Test in-dialog request handling

**Steps:**

1. Make a call and let it establish:
```
>>> m sip:test@172.16.254.101
```

2. Wait for call to connect (200 OK)

3. Watch logs during call:
```
REPLY: Incoming reply 200 OK
```

4. Hang up the call:
```
>>> h
```

**Expected Behavior:**
- ✅ BYE request follows Record-Route path
- ✅ WITHINDLG route handles BYE
- ✅ Accounting triggered for BYE (FLT_ACC and FLT_ACCFAILED flags)

**Logs to Watch For:**
```
WITHINDLG: Processing sequential request
REPLY: Incoming reply 200 OK (for BYE)
ACC: Call terminated
```

---

### Test 9: CANCEL Request Testing

**Objective:** Test call cancellation before answer

**Steps:**

1. Make a call:
```
>>> m sip:test@172.16.254.100
```

2. Immediately cancel (before it rejects):
```
>>> h
```

**Expected Behavior:**
- ✅ CANCEL request sent
- ✅ Kamailio handles CANCEL in main route
- ✅ Transaction cancelled properly

**Logs to Watch For:**
```
CANCEL processing
FAILURE: Call was cancelled
```

---

### Test 10: Load Testing (Multiple Simultaneous Calls)

**Objective:** Test handling multiple concurrent calls

**Steps:**

1. Open multiple terminals with different internal clients

2. Make simultaneous calls from different sources:

Terminal 1:
```bash
docker exec -it b2bua_internal_01 /bin/sh
# Inside: m sip:a@172.16.254.101
```

Terminal 2:
```bash
docker exec -it b2bua_external_01 /bin/sh
# Inside: m sip:b@172.16.254.101
```

**Expected Behavior:**
- ✅ Kamailio handles multiple transactions
- ✅ Each call has unique Call-ID
- ✅ Transaction state maintained per call

---

## Monitoring and Debugging

### View All SIP Traffic

```bash
docker exec -it sngrep sngrep
```

**sngrep Keyboard Shortcuts:**
- `Enter` - View call flow
- `F1` - Help
- `F2` - Filter
- `F3` - Search
- `q` - Quit

### View Detailed SIP Messages

1. In sngrep, select a call with arrow keys
2. Press `Enter` to see call flow diagram
3. Press `Enter` again on any message to see full SIP message

### Export SIP Capture

```bash
docker exec -it sngrep sngrep -O /tmp/capture.pcap
```

---

## Troubleshooting

### Problem: Calls not routing

**Check:**
1. Is Kamailio running?
```bash
docker exec -it kamailio-edge kamailio -v
```

2. Check configuration syntax:
```bash
docker exec -it kamailio-edge kamailio -c
```

3. View errors:
```bash
docker-compose logs kamailio-edge | grep ERROR
```

### Problem: No response from endpoints

**Check:**
1. Is endpoint container running?
```bash
docker-compose ps
```

2. Check network connectivity:
```bash
docker exec -it kamailio-edge ping 172.16.254.101
```

3. Verify pjsua is ready:
```bash
docker logs b2bua_internal_02
```

### Problem: Port 9 errors (if config wasn't updated)

**Symptom:** Connection refused, invalid port

**Fix:** Ensure kamailio.cfg line 183 uses `:5060` not `:9`

**Verify:**
```bash
docker exec -it kamailio-edge grep "\$du =" /etc/kamailio/kamailio.cfg
```

Should show: `$du = "sip:" + $rd + ":5060";`

---

## Useful Docker Commands

### Restart Kamailio After Config Changes

```bash
docker-compose restart kamailio-edge
```

### View Container IPs

```bash
docker inspect kamailio-edge | grep IPAddress
```

### Enter Container Shell

```bash
docker exec -it kamailio-edge /bin/sh
```

### View All Container Logs

```bash
docker-compose logs --tail=100
```

### Clean Restart (Remove Everything)

```bash
docker-compose down -v
docker-compose up -d
```

---

## Success Criteria Checklist

- [ ] External → Internal call succeeds
- [ ] Internal → External call succeeds
- [ ] Call rejection handled properly (404)
- [ ] Network isolation verified
- [ ] Kamailio logs show correct routing decisions
- [ ] sngrep displays call flows
- [ ] BYE/ACK handled in-dialog
- [ ] CANCEL processed correctly
- [ ] Port mappings working from host
- [ ] Multiple simultaneous calls work

---

## Next Steps

1. **Add Authentication:** Implement digest authentication
2. **Add Database:** Store user registrations
3. **Add NAT Handling:** rtpproxy or rtpengine
4. **Add TLS:** Secure SIP (SIPS)
5. **Add WebSocket:** WebRTC support
6. **Add Load Balancing:** dispatcher module
7. **Add Call Accounting:** Database or external CDR

Happy Testing! 🚀

