# sngrep - SIP Packet Analyzer & Debugger Guide

## Table of Contents
1. [What is sngrep?](#what-is-sngrep)
2. [Getting Started](#getting-started)
3. [User Interface Overview](#user-interface-overview)
4. [Basic Usage](#basic-usage)
5. [Advanced Features](#advanced-features)
6. [Real-World Debugging Scenarios](#real-world-debugging-scenarios)
7. [Filters and Search](#filters-and-search)
8. [Exporting and Saving](#exporting-and-saving)
9. [Tips and Tricks](#tips-and-tricks)

---

## What is sngrep?

**sngrep** is a terminal-based SIP packet analyzer and call flow viewer. Think of it as "Wireshark for SIP" but with:
- Beautiful call flow diagrams
- Real-time packet capture
- Easy filtering and searching
- Export capabilities
- No GUI required (works over SSH)

### Why Use sngrep?

- ✅ **Visualize SIP call flows** - See the complete SIP dialog
- ✅ **Debug routing issues** - Track where packets go
- ✅ **Analyze timing** - See delays and timeouts
- ✅ **Troubleshoot failures** - Find error responses quickly
- ✅ **Learn SIP protocol** - See real SIP messages

---

## Getting Started

### Starting sngrep

```bash
# Basic usage - captures all SIP traffic
docker exec -it sngrep sngrep

# Capture on specific port
docker exec -it sngrep sngrep port 5060

# Capture with filter
docker exec -it sngrep sngrep host 172.16.254.100

# Read from existing pcap file
docker exec -it sngrep sngrep -I /path/to/capture.pcap
```

### Initial View

When you start sngrep, you'll see:
```
┌─────────────────────────────────────────────────────────────────┐
│ sngrep - SIP Messages flow viewer                               │
├─────────────────────────────────────────────────────────────────┤
│ Index │ Call-ID              │ X-Call-Id │ State │ From    │ To  │
├───────┼──────────────────────┼───────────┼───────┼─────────┼─────┤
│   1   │ abc123...            │           │ CALL  │ alice   │ bob │
│   2   │ def456...            │           │ COMP  │ bob     │ eve │
└───────┴──────────────────────┴───────────┴───────┴─────────┴─────┘
```

---

## User Interface Overview

### Main Screen - Call List

| Column | Description |
|--------|-------------|
| **Index** | Sequential number of the call |
| **Call-ID** | SIP Call-ID header (truncated) |
| **X-Call-Id** | Custom header if present |
| **State** | Call state (CALL, COMP, CANC, REG, etc.) |
| **From** | Caller username |
| **To** | Callee username |

### Call States

| State | Meaning |
|-------|---------|
| **CALL** | Active call (not completed) |
| **COMP** | Completed call (200 OK received) |
| **CANC** | Cancelled call |
| **REG** | Registration (REGISTER) |
| **BUSY** | 486 Busy Here |
| **REJ** | Rejected (4xx, 5xx, 6xx) |

---

## Basic Usage

### Keyboard Shortcuts (Call List Screen)

| Key | Action |
|-----|--------|
| **↑/↓** | Navigate through calls |
| **Enter** | View call flow diagram |
| **Space** | Select/deselect multiple calls |
| **F1** | Help screen |
| **F2** | Settings |
| **F3** | Search calls |
| **F4** | Extended filter |
| **F5** | Clear call list |
| **F6** | Display filter |
| **F7** | Save to PCAP |
| **F8** | Column selection |
| **ESC** | Cancel/Back |
| **q** | Quit sngrep |

### Viewing a Call Flow

1. Use **↑/↓** to select a call
2. Press **Enter** to open call flow diagram

You'll see a flow like:
```
   192.168.254.100          192.168.254.2            172.16.254.101
        (Alice)             (Kamailio)                  (Bob)
          |                      |                        |
          |   INVITE            |                        |
          |-------------------->|                        |
          |                     |   INVITE              |
          |                     |---------------------->|
          |                     |                        |
          |                     |   100 Trying          |
          |                     |<----------------------|
          |   100 Trying        |                        |
          |<--------------------|                        |
          |                     |                        |
          |                     |   180 Ringing         |
          |                     |<----------------------|
          |   180 Ringing       |                        |
          |<--------------------|                        |
          |                     |                        |
          |                     |   200 OK              |
          |                     |<----------------------|
          |   200 OK            |                        |
          |<--------------------|                        |
          |                     |                        |
          |   ACK               |                        |
          |-------------------->|                        |
          |                     |   ACK                 |
          |                     |---------------------->|
          |                     |                        |
          |         === RTP Media Session ===           |
          |                     |                        |
          |   BYE               |                        |
          |-------------------->|                        |
          |                     |   BYE                 |
          |                     |---------------------->|
          |                     |                        |
          |                     |   200 OK              |
          |                     |<----------------------|
          |   200 OK            |                        |
          |<--------------------|                        |
```

### Keyboard Shortcuts (Call Flow Screen)

| Key | Action |
|-----|--------|
| **↑/↓** | Navigate through messages |
| **←/→** | Scroll horizontally |
| **Enter** | View raw SIP message |
| **Tab** | Toggle between flow and raw view |
| **x** | Show only messages to/from selected endpoint |
| **d** | Show only default view |
| **ESC** | Back to call list |
| **q** | Quit sngrep |

### Viewing Raw SIP Messages

1. In call flow, select a message with **↑/↓**
2. Press **Enter**

You'll see the complete SIP message:
```
INVITE sip:bob@172.16.254.101 SIP/2.0
Via: SIP/2.0/UDP 192.168.254.100:5060;branch=z9hG4bK-123
Max-Forwards: 70
From: "Alice" <sip:alice@192.168.254.100>;tag=abc123
To: "Bob" <sip:bob@172.16.254.101>
Call-ID: 1234567890@192.168.254.100
CSeq: 1 INVITE
Contact: <sip:alice@192.168.254.100:5060>
Content-Type: application/sdp
Content-Length: 245

v=0
o=- 123456 123456 IN IP4 192.168.254.100
s=Call
c=IN IP4 192.168.254.100
t=0 0
m=audio 4000 RTP/AVP 0 8 101
a=rtpmap:0 PCMU/8000
a=rtpmap:8 PCMA/8000
a=rtpmap:101 telephone-event/8000
```

---

## Advanced Features

### Filter by Source/Destination

Press **F4** for extended filtering:

```
┌─ Extended Filter ─────────────────────┐
│ Source:      [192.168.254.100______]  │
│ Destination: [____________________]   │
│ Method:      [____________________]   │
│ Payload:     [____________________]   │
└───────────────────────────────────────┘
```

**Examples:**
- Source: `192.168.254.100` - Only from external_01
- Destination: `172.16.254.101` - Only to internal_02
- Method: `INVITE` - Only INVITE requests
- Payload: `404` - Find 404 responses

### Display Filters (F6)

Toggle what to display:
- **Request only** - Hide responses
- **Response only** - Hide requests
- **Hide retransmissions** - Cleaner view
- **Show SDP** - Display SDP bodies

### Search Calls (F3)

Search through:
- Call-ID
- From/To user
- Source/Destination IP
- Any SIP header

**Example:** Search for failed calls: `404`

### Compare Calls (Multi-select)

1. Press **Space** to select multiple calls
2. Press **Enter** to view them side-by-side

Useful for comparing:
- Successful vs failed calls
- Different routing paths
- Timing differences

---

## Real-World Debugging Scenarios

### Scenario 1: Call Not Reaching Destination

**Problem:** External client calls internal endpoint, no response

**Steps:**

1. Start sngrep:
```bash
docker exec -it sngrep sngrep
```

2. Make the problematic call

3. Look for the call in list, press **Enter**

**What to Check:**
- ✅ Is INVITE arriving at Kamailio? (192.168.254.2)
- ✅ Is Kamailio forwarding to destination? (172.16.254.101)
- ✅ Is destination responding?

**Possible Issues:**
- ❌ INVITE never arrives → Network/firewall issue
- ❌ INVITE arrives but not forwarded → Kamailio routing issue
- ❌ INVITE forwarded but no response → Destination down/unreachable

### Scenario 2: Call Rejected with 404

**Problem:** Need to find why calls are being rejected

**Steps:**

1. Start sngrep

2. Press **F3** (Search)

3. Search for: `404`

4. Press **Enter** on a 404 call

5. Look at the flow:

```
Client → Kamailio: INVITE
Kamailio → Server: INVITE
Server → Kamailio: 404 Not Found
Kamailio → Client: 404 Not Found
```

6. Press **Enter** on the 404 message to see details

**Analysis:**
- Look at **Reason** header for more details
- Check **To** header - is it the right destination?
- Check **From** header - is caller authorized?

### Scenario 3: One-Way Audio

**Problem:** Audio works in only one direction

**Steps:**

1. Capture the call in sngrep

2. View call flow

3. Look at the **200 OK** responses

4. Press **Enter** on each 200 OK

5. Examine the **SDP** (Session Description Protocol):

```
m=audio 4000 RTP/AVP 0 8 101
c=IN IP4 192.168.254.100
```

**What to Check:**
- ✅ Do both endpoints have correct IPs in SDP?
- ✅ Are RTP ports reachable?
- ✅ Is `c=` line showing correct IP (not 127.0.0.1)?

**Common Issue:**
- NAT problems - Internal IP in SDP instead of public IP
- Firewall blocking RTP ports

### Scenario 4: Call Timeout

**Problem:** Calls timeout before answering

**Steps:**

1. Capture call in sngrep

2. View flow, look for timing:

```
13:45:23.123  INVITE →
13:45:23.145  100 Trying ←
13:45:23.167  INVITE → (retransmission)
13:45:24.189  INVITE → (retransmission)
13:45:26.234  INVITE → (retransmission)
13:45:53.123  408 Request Timeout ←
```

**Analysis:**
- Multiple INVITE retransmissions = No response from server
- 408 after ~30 seconds = Transaction timeout

**Possible Causes:**
- Destination unreachable
- Firewall dropping packets
- Wrong IP/port

### Scenario 5: Call Cancelled Unexpectedly

**Problem:** Calls get cancelled before user hangs up

**Steps:**

1. Find call in sngrep

2. View flow:

```
INVITE →
100 Trying ←
CANCEL →  ⚠️ Unexpected!
200 OK (CANCEL) ←
487 Request Terminated ←
```

3. Check what triggered CANCEL:
- User action?
- Timeout?
- Proxy decision?

4. Look at logs for correlation

---

## Filters and Search

### Pre-defined Filters

Start sngrep with filters:

```bash
# Only INVITE requests
docker exec -it sngrep sngrep 'sip.Method == INVITE'

# Only 4xx responses
docker exec -it sngrep sngrep 'sip.Status >= 400 and sip.Status < 500'

# Specific Call-ID
docker exec -it sngrep sngrep 'sip.Call-ID == "abc123@example.com"'

# From specific IP
docker exec -it sngrep sngrep 'host 192.168.254.100'
```

### BPF (Berkeley Packet Filter) Syntax

```bash
# Capture only UDP port 5060
docker exec -it sngrep sngrep 'udp port 5060'

# Multiple ports
docker exec -it sngrep sngrep 'port 5060 or port 5061'

# Specific host
docker exec -it sngrep sngrep 'host 192.168.254.100'

# Network range
docker exec -it sngrep sngrep 'net 172.16.254.0/24'

# Combined filters
docker exec -it sngrep sngrep 'host 192.168.254.100 and port 5060'
```

### Runtime Filtering (F4)

While sngrep is running:
1. Press **F4**
2. Enter filter values
3. Press **Enter** to apply

**Example Filters:**

| Field | Value | Result |
|-------|-------|--------|
| Source | `192.168.254.100` | Calls from external_01 |
| Method | `INVITE` | Only INVITE requests |
| Payload | `SDP` | Messages with SDP |
| Destination | `172.16.254.` | Calls to internal network |

---

## Exporting and Saving

### Save to PCAP File

**Method 1: During Capture**

1. Press **F7** (Save)
2. Enter filename: `/tmp/capture.pcap`
3. Press **Enter**

**Method 2: From Command Line**

```bash
# Save everything
docker exec -it sngrep sngrep -O /tmp/capture.pcap

# Save with filter
docker exec -it sngrep sngrep -O /tmp/invite_only.pcap 'sip.Method == INVITE'

# Save for specific duration (60 seconds)
timeout 60 docker exec -it sngrep sngrep -O /tmp/1min_capture.pcap
```

### Copy PCAP from Container

```bash
# Copy to host
docker cp sngrep:/tmp/capture.pcap ./capture.pcap

# Open in Wireshark
wireshark capture.pcap
```

### Export Call Flow to Text

1. View call flow (press **Enter** on call)
2. Unfortunately, no built-in text export
3. Use screen capture or take screenshots

**Alternative:** Use Wireshark's flow graph feature:
```
Statistics → Flow Graph
```

---

## Tips and Tricks

### Tip 1: Clear Old Calls

Press **F5** to clear call list while sngrep is running. Useful during long debugging sessions.

### Tip 2: Focus on One Endpoint

In call flow view, press **x** when hovering over an endpoint to show only messages to/from that endpoint.

### Tip 3: Watch Live Traffic

Keep sngrep open in a tmux/screen session:
```bash
# Start tmux
tmux

# Run sngrep
docker exec -it sngrep sngrep

# Detach: Ctrl+B, then D
# Reattach: tmux attach
```

### Tip 4: Compare Before/After

Capture baseline:
```bash
docker exec -it sngrep sngrep -O /tmp/before.pcap
```

Make configuration changes, then capture again:
```bash
docker exec -it sngrep sngrep -O /tmp/after.pcap
```

Compare in Wireshark.

### Tip 5: Use with Kamailio Logs

Open two terminals side-by-side:
```bash
# Terminal 1: sngrep
docker exec -it sngrep sngrep

# Terminal 2: Kamailio logs
docker-compose logs -f kamailio-edge
```

Correlate by Call-ID between both views.

### Tip 6: Filter by Time

Start capture at specific time:
```bash
# Capture for 5 minutes
timeout 300 docker exec -it sngrep sngrep -O /tmp/5min.pcap
```

### Tip 7: Find Retransmissions

Look for duplicate messages in call flow. If you see:
```
INVITE →
INVITE → (same CSeq)
INVITE → (same CSeq)
```

This indicates no response from destination.

### Tip 8: Check Via Headers

In raw SIP view, check Via headers to trace routing path:
```
Via: SIP/2.0/UDP 192.168.254.2;branch=z9hG4bK-xyz     ← Kamailio
Via: SIP/2.0/UDP 192.168.254.100;branch=z9hG4bK-abc  ← Original sender
```

Via headers show the path the request took (in reverse order).

### Tip 9: Monitor Specific Call-ID

If you know the Call-ID:
```bash
docker exec -it sngrep sngrep 'sip.Call-ID contains "abc123"'
```

### Tip 10: Use with ngrep for Quick Checks

For quick text-based viewing:
```bash
# ngrep also available in container
docker exec -it sngrep ngrep -d any -q -W byline port 5060
```

Shows raw SIP in real-time (less fancy than sngrep).

---

## Common Issues and Solutions

### Issue: "No packets are being captured"

**Possible Causes:**
1. Wrong interface
2. No traffic on that port
3. Permission issues

**Solutions:**
```bash
# Check if sngrep container has NET_ADMIN capability
docker inspect sngrep | grep -A 10 CapAdd

# Verify host network mode
docker inspect sngrep | grep NetworkMode

# Test with ngrep
docker exec -it sngrep ngrep -d any port 5060
```

### Issue: "Can't see traffic from containers"

**Solution:** Ensure sngrep uses `network_mode: host` (already configured in your docker-compose.yaml)

### Issue: "Too many calls, can't find the one I need"

**Solutions:**
1. Use **F3** (Search) by From/To user
2. Use **F4** (Filter) by IP
3. Use **F5** (Clear) to remove old calls
4. Start fresh capture: Quit and restart sngrep

### Issue: "Call flow is cut off (too wide)"

**Solutions:**
- Use **←/→** to scroll horizontally
- Press **Enter** on specific messages to view raw SIP
- Maximize terminal window

---

## Integration with Other Tools

### sngrep + Wireshark

Best of both worlds:
```bash
# Capture with sngrep for quick analysis
docker exec -it sngrep sngrep -O /tmp/quick.pcap

# Copy to host and analyze in Wireshark
docker cp sngrep:/tmp/quick.pcap ./
wireshark quick.pcap
```

Wireshark provides:
- More detailed packet analysis
- Protocol hierarchy
- Expert info
- Statistics

### sngrep + homer/sipcapture

For production environments, combine with HOMER for long-term storage and analysis.

### sngrep + Kamailio's sipdump module

Kamailio can write pcap files directly:
```
loadmodule "sipdump.so"
modparam("sipdump", "folder", "/var/sip-dumps")
```

Then analyze with sngrep.

---

## Quick Reference Card

### Essential Keys

| Context | Key | Action |
|---------|-----|--------|
| **List** | ↑/↓ | Navigate |
| **List** | Enter | View flow |
| **List** | F3 | Search |
| **List** | F4 | Filter |
| **List** | F7 | Save |
| **Flow** | ↑/↓ | Select message |
| **Flow** | Enter | View raw SIP |
| **Flow** | ESC | Back to list |
| **Any** | q | Quit |
| **Any** | F1 | Help |

### Common Filters

```bash
# By IP
host 192.168.254.100

# By port
port 5060

# By method
sip.Method == INVITE

# By response code
sip.Status == 404

# By network
net 172.16.254.0/24
```

---

## Best Practices

1. **Start sngrep before testing** - Don't miss the beginning of calls
2. **Use filters** - Focus on relevant traffic
3. **Save important captures** - For later analysis or sharing
4. **Clear old calls** - Keep the list manageable
5. **Correlate with logs** - Use Call-ID to match logs
6. **Look for patterns** - Repeated failures, timeouts
7. **Check timing** - Delays, retransmissions
8. **Verify SDP** - For audio/media issues
9. **Trace routing** - Follow Via headers
10. **Document findings** - Screenshot or save PCAP

---

## Further Learning

### Online Resources

- [sngrep GitHub](https://github.com/irontec/sngrep)
- [sngrep Wiki](https://github.com/irontec/sngrep/wiki)
- [SIP RFC 3261](https://tools.ietf.org/html/rfc3261)

### Practice Exercises

1. Capture a successful call and identify all SIP messages
2. Find a failed call and determine why it failed
3. Compare routing of internal vs external calls
4. Identify retransmissions and calculate round-trip time
5. Extract SDP and verify media endpoints

---

## Conclusion

sngrep is an essential tool for SIP troubleshooting. Master it, and you'll be able to:
- Debug SIP issues quickly
- Understand call flows visually
- Identify routing problems
- Analyze timing and performance
- Learn SIP protocol deeply

Happy Debugging! 🔍📞

