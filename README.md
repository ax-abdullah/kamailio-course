# Kamailio SIP Proxy Course - Lab Environment

A complete Docker-based lab environment for learning Kamailio SIP proxy configuration, testing, and debugging.

## 📋 Overview

This project provides a hands-on learning environment featuring:
- **Kamailio 5.4** SIP proxy server (edge/gateway configuration)
- **Dual-network topology** (external + internal networks)
- **4 SIP endpoints** (pjsua) for testing various scenarios
- **sngrep** for real-time SIP packet analysis
- **Comprehensive guides** for testing and debugging

## 🏗️ Architecture

```
┌─────────────────────── HOST SYSTEM ─────────────────────────┐
│                                                               │
│   sngrep (host network - monitors all traffic)               │
│                                                               │
│   ┌────────────── EXTERNAL NETWORK ─────────────────┐       │
│   │            (192.168.254.0/24)                    │       │
│   │                                                  │       │
│   │  ┌──────────────┐  ┌──────────────┐           │       │
│   │  │ external_01  │  │ external_02  │           │       │
│   │  │ .254.100     │  │ .254.101     │           │       │
│   │  └──────────────┘  └──────────────┘           │       │
│   │           │              │                      │       │
│   │           └──────┬───────┘                      │       │
│   │                  │                              │       │
│   │         ┌────────▼────────┐                    │       │
│   │         │   kamailio      │                    │       │
│   │         │   .254.2        │                    │       │
│   │         └────────┬────────┘                    │       │
│   └──────────────────┼─────────────────────────────┘       │
│                      │                                      │
│   ┌──────────────────┼──────────────────────────────┐      │
│   │                  │   INTERNAL NETWORK           │      │
│   │                  │   (172.16.254.0/24)          │      │
│   │         ┌────────▼────────┐                     │      │
│   │         │   kamailio      │                     │      │
│   │         │   .16.254.2     │                     │      │
│   │         └────────┬────────┘                     │      │
│   │                  │                              │      │
│   │           ┌──────┴───────┐                      │      │
│   │           │              │                      │      │
│   │  ┌────────▼──────┐  ┌────▼──────────┐         │      │
│   │  │ internal_01   │  │ internal_02   │         │      │
│   │  │ .16.254.100   │  │ .16.254.101   │         │      │
│   │  │ (rejects 404) │  │ (accepts 200) │         │      │
│   │  └───────────────┘  └───────────────┘         │      │
│   └─────────────────────────────────────────────────┘      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### 1. Start the Environment

```bash
cd /home/abdullah/kamailio-course
docker-compose up -d
```

### 2. Verify Everything is Running

```bash
docker-compose ps
```

### 3. Test Your First Call

```bash
# Start sngrep to monitor traffic
docker exec -it sngrep sngrep

# In another terminal, make a test call
docker exec -it b2bua_external_01 /bin/sh
# Inside container:
>>> m sip:test@172.16.254.101
```

### 4. View Kamailio Logs

```bash
docker-compose logs -f kamailio-edge
```

## 📚 Documentation

**📖 [VIEW MASTER ROADMAP](MASTER-ROADMAP.md)** - Complete 30-week path from beginner to enterprise

**📖 [VIEW COMPLETE INDEX](INDEX.md)** - Master index of all documentation

### Getting Started (Level 0 - Lab)
| Guide | Description |
|-------|-------------|
| **[QUICKSTART.md](QUICKSTART.md)** | 5-minute quick start guide - make your first call |
| **[TESTING-GUIDE.md](TESTING-GUIDE.md)** | Complete call flow testing scenarios and examples |
| **[SNGREP-GUIDE.md](SNGREP-GUIDE.md)** | Comprehensive sngrep usage and debugging techniques |

### Foundation (Level 1 - Production Ready)
| Guide | Description |
|-------|-------------|
| **[MASTER-ROADMAP.md](MASTER-ROADMAP.md)** | **⭐ Complete 30-Week Roadmap: Beginner → Enterprise** |
| **[FOUNDATION-GUIDE.md](FOUNDATION-GUIDE.md)** | Implement auth, database, NAT, TLS, WebSocket, load balancing, CDR (4-8 weeks) |
| **[ASTERISK-FARM-GUIDE.md](ASTERISK-FARM-GUIDE.md)** | Kamailio as Load Balancer for Asterisk PBX Farm (6-8 hours) |

### Feature Implementation (Level 2-5)
| Guide | Description |
|-------|-------------|
| **[ASTERISK-QUEUES.md](ASTERISK-QUEUES.md)** | ✅ Call queues, agents, strategies, monitoring (1 week) |
| **ASTERISK-IVR.md** | 📝 IVR menus, multi-level, database-driven (1 week) |
| **ASTERISK-TIME-ROUTING.md** | 📝 Time groups, conditions, holidays (1 week) |
| **ASTERISK-ADVANCED-FEATURES.md** | 📝 Ring groups, parking, conferencing (2 weeks) |
| **ASTERISK-VOICEMAIL.md** | 📝 Voicemail, MWI, email integration (1 week) |
| **OUTBOUND-ROUTING.md** | 📝 Trunking, LCR, number manipulation (2 weeks) |
| **CDR-ANALYTICS.md** | 📝 CDR, billing, analytics (2 weeks) |

### Configuration
| File | Description |
|------|-------------|
| **[kamailio.cfg](kamailio-default/kamailio.cfg)** | Annotated Kamailio configuration with routing logic |
| **[docker-compose.yaml](docker-compose.yaml)** | Docker infrastructure setup |

### Advanced Topics (Level 2-9)
| Guide | Description |
|-------|-------------|
| **[ADVANCED-ROADMAP.md](ADVANCED-ROADMAP.md)** | Next steps after basics: monitoring, HA, scaling, enterprise features |
| **[COMPLETE-JOURNEY.md](COMPLETE-JOURNEY.md)** | The complete path from lab to enterprise-grade deployment |

### Reference
| Guide | Description |
|-------|-------------|
| **[CHANGES.md](CHANGES.md)** | Detailed changelog of all improvements made |

## 🔧 Components

### Kamailio Edge Proxy
- **Container:** `kamailio-edge`
- **Image:** `kamailio/kamailio-ci:5.4-alpine.debug`
- **Role:** SIP proxy/gateway between external and internal networks
- **Ports:** 5090 (host) → 5060 (container)
- **IPs:** 
  - External: 192.168.254.2
  - Internal: 172.16.254.2

### SIP Endpoints

| Container | Network | IP | Port | Behavior |
|-----------|---------|-----|------|----------|
| `b2bua_external_01` | External | 192.168.254.100 | 5093 | Makes calls via Kamailio |
| `b2bua_external_02` | External | 192.168.254.101 | - | Auto-accepts (200) |
| `b2bua_internal_01` | Internal | 172.16.254.100 | 5091 | Auto-rejects (404) |
| `b2bua_internal_02` | Internal | 172.16.254.101 | 5092 | Auto-accepts (200) |

### sngrep (SIP Analyzer)
- **Container:** `sngrep`
- **Network Mode:** Host (can see all traffic)
- **Tools:** sngrep, ngrep
- **Usage:** `docker exec -it sngrep sngrep`

## 🎯 Key Features

### Enhanced Kamailio Configuration

✅ **Fixed Issues:**
- ~~Port 9 routing issue~~ → Now correctly routes to port 5060
- Basic routing → Intelligent network-aware routing

✅ **New Features:**
- Network topology detection (internal vs external)
- Enhanced logging for debugging
- Proper SIP accounting
- Detailed event route handling

### Routing Logic

The Kamailio configuration now includes:

1. **Network Detection:**
   - Identifies source network (external/internal)
   - Routes based on destination network
   - Logs all routing decisions

2. **Call Accounting:**
   - INVITE requests tracked
   - BYE requests logged
   - Failed calls recorded

3. **Enhanced Logging:**
   - Request flow tracking
   - Branch management details
   - Reply handling information
   - Failure route diagnostics

## 📖 Common Use Cases

### Test External → Internal Call

```bash
# Terminal 1: Start monitoring
docker exec -it sngrep sngrep

# Terminal 2: View logs
docker-compose logs -f kamailio-edge

# Terminal 3: Make call
docker exec -it b2bua_external_01 /bin/sh
>>> m sip:test@172.16.254.101
```

### Test Internal → External Call

```bash
docker exec -it b2bua_internal_01 /bin/sh
>>> m sip:test@192.168.254.101
```

### Test Call Rejection

```bash
docker exec -it b2bua_external_01 /bin/sh
>>> m sip:test@172.16.254.100
# This will be rejected with 404
```

### Debug SIP Issues

See [SNGREP-GUIDE.md](SNGREP-GUIDE.md) for comprehensive debugging techniques.

## 🛠️ Configuration Files

### docker-compose.yaml

Defines:
- 6 services (1 Kamailio, 4 SIP endpoints, 1 sngrep)
- 2 networks (external, internal)
- Volume mounts for Kamailio config
- Port mappings

### kamailio-default/kamailio.cfg

Enhanced configuration with:
- Network definitions (INTERNAL_NET, EXTERNAL_NET)
- LOCATION route for intelligent routing
- Enhanced logging throughout
- Proper destination URI handling
- Network-aware forwarding logic

## 📊 Port Mapping Reference

| Host Port | Container | Purpose |
|-----------|-----------|---------|
| 5090 | kamailio-edge | SIP proxy (UDP) |
| 5091 | b2bua_internal_01 | Internal endpoint 1 |
| 5092 | b2bua_internal_02 | Internal endpoint 2 |
| 5093 | b2bua_external_01 | External endpoint 1 |

## 🔍 Troubleshooting

### Kamailio Not Starting

```bash
# Check configuration syntax
docker exec -it kamailio-edge kamailio -c

# View error logs
docker-compose logs kamailio-edge | grep ERROR
```

### Calls Not Routing

```bash
# Check network connectivity
docker exec -it kamailio-edge ping 172.16.254.101

# View routing logs
docker-compose logs kamailio-edge | grep LOCATION
```

### Can't See SIP Traffic in sngrep

```bash
# Verify sngrep is running
docker ps | grep sngrep

# Check network mode
docker inspect sngrep | grep NetworkMode
# Should show: "NetworkMode": "host"

# Test with ngrep
docker exec -it sngrep ngrep -d any port 5060
```

## 🧪 Learning Path

### Beginner
1. ✅ Understand the architecture
2. ✅ Start all services
3. ✅ Make your first call
4. ✅ View call in sngrep
5. ✅ Read Kamailio logs

### Intermediate
1. ✅ Test all call scenarios (external→internal, internal→external)
2. ✅ Understand routing logic in kamailio.cfg
3. ✅ Use sngrep filters
4. ✅ Analyze SIP messages
5. ✅ Modify routing rules

### Advanced
1. ✅ Add authentication
2. ✅ Implement user location database
3. ✅ Add load balancing
4. ✅ Configure NAT traversal
5. ✅ Add TLS/SIPS support
6. ✅ Integrate with RTP proxy

## 🎓 Additional Resources

### Kamailio Documentation
- [Official Wiki](https://www.kamailio.org/wikidocs/)
- [Core Cookbook](https://www.kamailio.org/wiki/cookbooks/devel/core)
- [Module Documentation](https://www.kamailio.org/docs/modules/devel/)

### SIP Protocol
- [RFC 3261 - SIP](https://tools.ietf.org/html/rfc3261)
- [RFC 3665 - SIP Basic Call Flow Examples](https://tools.ietf.org/html/rfc3665)

### Community
- [Kamailio Mailing List](https://lists.kamailio.org/mailman3/lists/sr-users.lists.kamailio.org/)
- [Kamailio Forum](https://forum.kamailio.org/)

## 📝 Notes

### Network Isolation
- External endpoints **cannot** directly reach internal endpoints
- Internal endpoints **cannot** directly reach external endpoints
- **Only Kamailio** bridges the two networks
- This simulates real-world edge proxy scenarios

### SIP Endpoint Behavior
- `b2bua_internal_01`: Always rejects (useful for testing failure scenarios)
- `b2bua_internal_02`: Always accepts (successful call testing)
- `b2bua_external_01`: Configured with outbound proxy (realistic client)
- `b2bua_external_02`: Accepts calls (external destination)

### Logging
- Kamailio logs go to stdout (visible with `docker-compose logs`)
- Log level set to INFO (debug=2)
- Enhanced logging shows routing decisions

## 🔐 Security Notes

⚠️ **This is a lab environment - NOT production-ready!**

Missing in this lab (needed for production):
- Authentication (no digest auth)
- Authorization (no ACLs)
- Encryption (no TLS/SRTP)
- Rate limiting
- Anti-flood protection
- Database integration
- User registration

## 🚦 Status Indicators

When you see these in logs:

| Log Prefix | Meaning |
|------------|---------|
| `LOCATION:` | Routing decision being made |
| `BRANCH:` | New call branch created |
| `REPLY:` | SIP response received |
| `FAILURE:` | Call failed (4xx, 5xx, 6xx) |

## 💡 Tips

1. **Always start sngrep first** before making test calls
2. **Use multiple terminals** for simultaneous monitoring
3. **Check logs when calls fail** - routing info is detailed
4. **Clear sngrep call list** (F5) to focus on new calls
5. **Save interesting captures** for later analysis
6. **Modify kamailio.cfg** and restart to test changes

## 🔄 Maintenance Commands

```bash
# Restart Kamailio after config changes
docker-compose restart kamailio-edge

# View all logs
docker-compose logs --tail=100

# Stop everything
docker-compose down

# Clean restart (removes volumes)
docker-compose down -v && docker-compose up -d

# Check Kamailio config syntax
docker exec -it kamailio-edge kamailio -c

# Access Kamailio container
docker exec -it kamailio-edge /bin/sh
```

## 📈 Next Steps

After mastering this lab:

1. **Add Database:**
   - PostgreSQL or MySQL
   - User location table
   - Subscriber authentication

2. **Add Media Handling:**
   - RTP proxy (rtpproxy module)
   - Or RTP engine (rtpengine module)
   - NAT traversal

3. **Add Features:**
   - Call forwarding
   - Voicemail
   - Call recording
   - Presence/BLF

4. **Scale Up:**
   - Load balancing (dispatcher)
   - High availability (keepalived)
   - Database replication

5. **Secure:**
   - TLS/SIPS
   - SRTP
   - Firewall rules
   - Fail2ban

## 📞 Support

Having issues? Check:
1. ✅ [TESTING-GUIDE.md](TESTING-GUIDE.md) - Common test scenarios
2. ✅ [SNGREP-GUIDE.md](SNGREP-GUIDE.md) - Debugging techniques
3. ✅ Kamailio logs: `docker-compose logs kamailio-edge`
4. ✅ GitHub issues (if using a public repo)

## 📄 License

Educational use - see course materials for details.

## ✅ Changes Made in This Session

### Fixed Issues
✅ Port 9 routing bug → Changed to port 5060
✅ Basic routing → Intelligent network-aware routing

### Added Features
✅ Network topology definitions
✅ LOCATION route with network detection
✅ Enhanced logging throughout
✅ Detailed event routes (BRANCH, REPLY, FAILURE)

### Documentation Created
✅ **TESTING-GUIDE.md** - Complete testing scenarios
✅ **SNGREP-GUIDE.md** - Comprehensive sngrep guide
✅ **README.md** - This overview document

---

**Happy Learning! 🎉**

For questions about SIP, Kamailio, or this lab environment, refer to the guides or consult the Kamailio documentation.

