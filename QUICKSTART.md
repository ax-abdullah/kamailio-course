# Quick Start - 5 Minutes to Your First SIP Call

## Step 1: Start Everything (30 seconds)

```bash
cd /home/abdullah/kamailio-course
docker-compose up -d
```

Wait for containers to start:
```bash
docker-compose ps
```

All should show "Up" status.

## Step 2: Open Monitoring Windows (1 minute)

### Terminal 1: SIP Traffic Monitor
```bash
docker exec -it sngrep sngrep
```
Leave this open - you'll see all SIP calls here.

### Terminal 2: Kamailio Logs
```bash
docker-compose logs -f kamailio-edge
```
Watch Kamailio routing decisions in real-time.

### Terminal 3: Make Calls (keep this for testing)

## Step 3: Make Your First Call (1 minute)

In Terminal 3:
```bash
docker exec -it b2bua_external_01 /bin/sh
```

You'll see pjsua prompt:
```
>>>
```

Make a call:
```
>>> m sip:test@172.16.254.101
```

**What happens:**
1. ✅ Terminal 1 (sngrep): Shows call flow diagram
2. ✅ Terminal 2 (logs): Shows routing decisions
3. ✅ Call connects and establishes (200 OK)

Hang up:
```
>>> h
```

## Step 4: Explore sngrep (2 minutes)

In Terminal 1 (sngrep):
- Press **Enter** on the call to see flow diagram
- Use **↑/↓** to select messages
- Press **Enter** again to see raw SIP
- Press **ESC** to go back
- Press **q** to quit

## Step 5: Test Different Scenarios (2+ minutes)

### Scenario A: Call that Gets Rejected

```bash
# Still in b2bua_external_01 container
>>> m sip:test@172.16.254.100
```

Result: **404 Not Found** (endpoint rejects all calls)

Watch in logs:
```
FAILURE: Call failed - Status=404
```

### Scenario B: Internal to External Call

```bash
# Exit external client (Ctrl+D or type 'exit')
# Enter internal client
docker exec -it b2bua_internal_01 /bin/sh

# Make call to external network
>>> m sip:test@192.168.254.101
```

Watch routing decision in logs:
```
LOCATION: Request from INTERNAL network
LOCATION: Routing INTERNAL->EXTERNAL
```

## What You Just Learned

✅ How to start the lab environment
✅ How to monitor SIP traffic with sngrep
✅ How to view Kamailio routing decisions
✅ How to make SIP calls between networks
✅ How Kamailio acts as a proxy/gateway
✅ How to see successful and failed calls

## Next Steps

### Learn More
- 📖 Read [TESTING-GUIDE.md](TESTING-GUIDE.md) for comprehensive test scenarios
- 📖 Read [SNGREP-GUIDE.md](SNGREP-GUIDE.md) for advanced debugging
- 📖 Read [README.md](README.md) for architecture details

### Modify Configuration
```bash
# Edit Kamailio config
nano kamailio-default/kamailio.cfg

# Restart Kamailio
docker-compose restart kamailio-edge

# Test your changes
```

### Deep Dive
- Study the LOCATION route in kamailio.cfg
- Try different SIP methods (not just INVITE)
- Modify routing logic
- Add your own logging

## Useful Commands

```bash
# Restart everything
docker-compose restart

# Stop everything
docker-compose down

# View all logs
docker-compose logs

# Check Kamailio config syntax
docker exec -it kamailio-edge kamailio -c

# List all containers with IPs
docker-compose ps
docker inspect kamailio-edge | grep IPAddress
```

## Troubleshooting

### Problem: Containers not starting
```bash
# Check what's wrong
docker-compose logs

# Try clean restart
docker-compose down -v
docker-compose up -d
```

### Problem: Can't make calls
```bash
# Check if Kamailio is running
docker ps | grep kamailio

# Check config syntax
docker exec -it kamailio-edge kamailio -c

# Look for errors
docker-compose logs kamailio-edge | grep ERROR
```

### Problem: sngrep shows nothing
```bash
# Make sure it's running in host mode
docker inspect sngrep | grep NetworkMode
# Should show: "NetworkMode": "host"

# Try ngrep instead
docker exec -it sngrep ngrep -d any port 5060
```

## Network Map (Reference)

```
External Network: 192.168.254.0/24
├── Kamailio:      192.168.254.2
├── external_01:   192.168.254.100 (port 5093)
└── external_02:   192.168.254.101

Internal Network: 172.16.254.0/24
├── Kamailio:      172.16.254.2
├── internal_01:   172.16.254.100 (port 5091) - Rejects (404)
└── internal_02:   172.16.254.101 (port 5092) - Accepts (200)
```

## Pro Tips

💡 **Tip 1:** Keep sngrep open in one terminal permanently
💡 **Tip 2:** Use tmux/screen for multiple persistent sessions
💡 **Tip 3:** Watch logs when debugging - they're very detailed
💡 **Tip 4:** Clear sngrep (F5) to focus on new calls
💡 **Tip 5:** Use F7 in sngrep to save interesting captures

## Common pjsua Commands

| Command | Action |
|---------|--------|
| `m sip:user@host` | Make call |
| `h` | Hang up |
| `a` | Answer call |
| `H` | Hold call |
| `dq` | Dump call quality |
| `q` | Quit pjsua |

## Done!

You're now ready to explore SIP routing with Kamailio. Happy learning! 🎉

For detailed explanations, see:
- [README.md](README.md) - Full documentation
- [TESTING-GUIDE.md](TESTING-GUIDE.md) - All test scenarios
- [SNGREP-GUIDE.md](SNGREP-GUIDE.md) - Debugging guide

