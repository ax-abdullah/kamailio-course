# Asterisk Call Queues - Complete Implementation Guide

## Overview

Call queues are essential for call centers, support lines, and any business that needs to distribute incoming calls to multiple agents efficiently.

**What you'll learn:**
- Queue configuration & strategies
- Agent management (login/logout)
- Queue monitoring & reporting
- Advanced features (callbacks, announcements)
- Web-based agent panel
- Real-time dashboards

**Time to complete:** 1 week (15-20 hours)

**Prerequisites:**
- Kamailio + Asterisk farm running (see ASTERISK-FARM-GUIDE.md)
- Basic Asterisk dialplan knowledge

---

## Table of Contents

1. [Queue Concepts](#1-queue-concepts)
2. [Database Setup](#2-database-setup)
3. [Basic Queue Configuration](#3-basic-queue-configuration)
4. [Agent Management](#4-agent-management)
5. [Queue Strategies](#5-queue-strategies)
6. [Advanced Features](#6-advanced-features)
7. [Monitoring & Reporting](#7-monitoring--reporting)
8. [Web Interface](#8-web-interface)
9. [Production Best Practices](#9-production-best-practices)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Queue Concepts

### 1.1 What is a Call Queue?

A call queue holds incoming calls and distributes them to available agents based on rules (strategies).

```
Incoming Call → Queue → [Caller waits] → Agent Answers
                 ↓
            [Announcements, Music, Position]
```

### 1.2 Key Components

- **Queue**: Container for waiting calls
- **Agents**: People who answer calls (can be static or dynamic)
- **Strategy**: How calls are distributed (ringall, rrmemory, etc.)
- **Announcements**: Messages played to callers
- **Wrap-up Time**: Time after call before next call

### 1.3 Queue Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **ringall** | Ring all agents simultaneously | Small teams, urgent calls |
| **leastrecent** | Agent who least recently took a call | Equal distribution |
| **fewestcalls** | Agent with fewest completed calls | Load balancing |
| **random** | Random agent | Simple distribution |
| **rrmemory** | Round-robin with memory | Fair distribution |
| **linear** | Try agents in order | Priority-based |
| **wrandom** | Weighted random | Skill-based routing |

---

## 2. Database Setup

### 2.1 Queue Tables Schema

Create `db-init/02-queues.sql`:

```sql
-- Queue configuration
CREATE TABLE queue_config (
    id SERIAL PRIMARY KEY,
    name VARCHAR(128) UNIQUE NOT NULL,
    strategy VARCHAR(32) DEFAULT 'ringall',
    timeout INT DEFAULT 30,
    retry INT DEFAULT 5,
    maxlen INT DEFAULT 0,
    wrapuptime INT DEFAULT 15,
    announce VARCHAR(255),
    periodic_announce VARCHAR(255),
    periodic_announce_frequency INT DEFAULT 60,
    announce_frequency INT DEFAULT 30,
    announce_holdtime VARCHAR(10) DEFAULT 'yes',
    announce_position VARCHAR(10) DEFAULT 'yes',
    queue_youarenext VARCHAR(255),
    queue_thereare VARCHAR(255),
    queue_callswaiting VARCHAR(255),
    queue_holdtime VARCHAR(255),
    queue_minutes VARCHAR(255),
    queue_seconds VARCHAR(255),
    queue_thankyou VARCHAR(255),
    queue_reporthold VARCHAR(255),
    monitor_format VARCHAR(8),
    monitor_type VARCHAR(32),
    servicelevel INT DEFAULT 60,
    weight INT DEFAULT 0,
    enabled BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Static queue members
CREATE TABLE queue_members (
    id SERIAL PRIMARY KEY,
    queue_name VARCHAR(128) NOT NULL,
    interface VARCHAR(128) NOT NULL,
    membername VARCHAR(128),
    penalty INT DEFAULT 0,
    paused BOOLEAN DEFAULT FALSE,
    wrapuptime INT DEFAULT 15,
    UNIQUE(queue_name, interface),
    FOREIGN KEY (queue_name) REFERENCES queue_config(name) ON DELETE CASCADE
);

-- Dynamic queue member state (updated by Asterisk)
CREATE TABLE queue_member_state (
    queue_name VARCHAR(128) NOT NULL,
    interface VARCHAR(128) NOT NULL,
    membername VARCHAR(128),
    state_interface VARCHAR(128),
    membership VARCHAR(10) DEFAULT 'dynamic',
    penalty INT DEFAULT 0,
    calls_taken INT DEFAULT 0,
    last_call TIMESTAMP,
    in_call BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'available',
    paused BOOLEAN DEFAULT FALSE,
    paused_reason VARCHAR(255),
    wrapuptime INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (queue_name, interface)
);

-- Queue statistics
CREATE TABLE queue_stats (
    id SERIAL PRIMARY KEY,
    queue_name VARCHAR(128) NOT NULL,
    callid VARCHAR(80),
    time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    event VARCHAR(32) NOT NULL,
    agent VARCHAR(128),
    data1 VARCHAR(255),
    data2 VARCHAR(255),
    data3 VARCHAR(255),
    wait_time INT,
    talk_time INT,
    FOREIGN KEY (queue_name) REFERENCES queue_config(name)
);

CREATE INDEX idx_queue_stats_queue ON queue_stats(queue_name);
CREATE INDEX idx_queue_stats_time ON queue_stats(time);
CREATE INDEX idx_queue_stats_event ON queue_stats(event);

-- Queue log (compatible with Asterisk queue_log)
CREATE TABLE queue_log (
    id SERIAL PRIMARY KEY,
    time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    callid VARCHAR(80),
    queuename VARCHAR(32),
    agent VARCHAR(32),
    event VARCHAR(32),
    data1 VARCHAR(255),
    data2 VARCHAR(255),
    data3 VARCHAR(255),
    data4 VARCHAR(255),
    data5 VARCHAR(255)
);

CREATE INDEX idx_queue_log_time ON queue_log(time);
CREATE INDEX idx_queue_log_callid ON queue_log(callid);
CREATE INDEX idx_queue_log_queuename ON queue_log(queuename);

-- Insert sample queues
INSERT INTO queue_config (name, strategy, timeout, maxlen, wrapuptime, announce_holdtime, announce_position, servicelevel)
VALUES
('sales', 'rrmemory', 30, 20, 15, 'yes', 'yes', 60),
('support', 'leastrecent', 30, 50, 20, 'yes', 'yes', 90),
('billing', 'fewestcalls', 25, 30, 10, 'yes', 'yes', 45);

-- Insert sample agents
INSERT INTO queue_members (queue_name, interface, membername, penalty)
VALUES
('sales', 'PJSIP/1001', 'Alice', 0),
('sales', 'PJSIP/1002', 'Bob', 0),
('support', 'PJSIP/1003', 'Charlie', 0),
('support', 'PJSIP/1004', 'Diana', 0),
('support', 'PJSIP/1005', 'Eve', 1),
('billing', 'PJSIP/1006', 'Frank', 0);
```

### 2.2 Asterisk Realtime Configuration

Update `asterisk-config/extconfig.conf`:

```ini
[settings]
queue_members => pgsql,asterisk,queue_members
queue_log => pgsql,asterisk,queue_log
```

---

## 3. Basic Queue Configuration

### 3.1 queues.conf

Create `asterisk-config/queues.conf`:

```ini
[general]
; Use database for configuration
persistentmembers = yes
autofill = yes
monitor-type = MixMonitor
updatecdr = yes
shared_lastcall = yes
log_membername_as_agent = yes

; Enable realtime
realtime_family = queue_config

; Queue logging
queue_log = yes
queue_log_realtime_use_gmt = no

[sales]
; This will be loaded from database
; But we define it here as fallback

[support]
; Same for other queues

[billing]
```

### 3.2 Basic Dialplan for Queues

Create `asterisk-config/extensions_queues.conf`:

```ini
[queues]
; Join Sales Queue
exten => 2000,1,NoOp(Sales Queue)
 same => n,Answer()
 same => n,Set(CHANNEL(language)=en)
 same => n,Playback(welcome)
 same => n,Queue(sales,tT,,,60)
 same => n,Playback(goodbye)
 same => n,Hangup()

; Join Support Queue
exten => 2001,1,NoOp(Support Queue)
 same => n,Answer()
 same => n,Set(CHANNEL(language)=en)
 same => n,Playback(welcome-support)
 same => n,Queue(support,tT,,,120)
 same => n,Playback(goodbye)
 same => n,Hangup()

; Join Billing Queue
exten => 2002,1,NoOp(Billing Queue)
 same => n,Answer()
 same => n,Playback(welcome-billing)
 same => n,Queue(billing,tT,,,90)
 same => n,Playback(goodbye)
 same => n,Hangup()
```

Include in main dialplan:

```ini
[internal]
include => queues
```

---

## 4. Agent Management

### 4.1 Static vs Dynamic Agents

**Static Agents** (defined in database):
- Always in queue
- Configured in queue_members table
- Good for dedicated agents

**Dynamic Agents** (login/logout):
- Join/leave queues on demand
- More flexible
- Good for multi-skilled agents

### 4.2 Agent Login/Logout Dialplan

Add to `extensions_queues.conf`:

```ini
[agent-functions]
; Agent Login to Queue
; Dial *71<queue_number>
; Example: *712000 logs into sales queue
exten => _*71XXXX,1,NoOp(Agent Login to Queue ${EXTEN:3})
 same => n,Set(QUEUE_NUMBER=${EXTEN:3})
 same => n,Set(AGENT=PJSIP/${CALLERID(num)})
 same => n,Set(AGENT_NAME=${CALLERID(name)})
 same => n,GotoIf($["${QUEUE_NUMBER}" = "2000"]?sales)
 same => n,GotoIf($["${QUEUE_NUMBER}" = "2001"]?support)
 same => n,GotoIf($["${QUEUE_NUMBER}" = "2002"]?billing)
 same => n,Playback(invalid)
 same => n,Hangup()
 same => n(sales),Set(QUEUE_NAME=sales)
 same => n,Goto(dologin)
 same => n(support),Set(QUEUE_NAME=support)
 same => n,Goto(dologin)
 same => n(billing),Set(QUEUE_NAME=billing)
 same => n,Goto(dologin)
 same => n(dologin),NoOp(Logging ${AGENT} into ${QUEUE_NAME})
 same => n,AddQueueMember(${QUEUE_NAME},${AGENT},0,${AGENT_NAME})
 same => n,GotoIf($["${AQMSTATUS}" = "ADDED"]?success)
 same => n,GotoIf($["${AQMSTATUS}" = "MEMBERALREADY"]?already)
 same => n,Playback(an-error-has-occurred)
 same => n,Hangup()
 same => n(success),Playback(agent-loginok)
 same => n,Hangup()
 same => n(already),Playback(agent-already)
 same => n,Hangup()

; Agent Logout from Queue
; Dial *72<queue_number>
exten => _*72XXXX,1,NoOp(Agent Logout from Queue ${EXTEN:3})
 same => n,Set(QUEUE_NUMBER=${EXTEN:3})
 same => n,Set(AGENT=PJSIP/${CALLERID(num)})
 same => n,GotoIf($["${QUEUE_NUMBER}" = "2000"]?sales)
 same => n,GotoIf($["${QUEUE_NUMBER}" = "2001"]?support)
 same => n,GotoIf($["${QUEUE_NUMBER}" = "2002"]?billing)
 same => n,Playback(invalid)
 same => n,Hangup()
 same => n(sales),Set(QUEUE_NAME=sales)
 same => n,Goto(dologout)
 same => n(support),Set(QUEUE_NAME=support)
 same => n,Goto(dologout)
 same => n(billing),Set(QUEUE_NAME=billing)
 same => n,Goto(dologout)
 same => n(dologout),NoOp(Logging ${AGENT} out of ${QUEUE_NAME})
 same => n,RemoveQueueMember(${QUEUE_NAME},${AGENT})
 same => n,GotoIf($["${RQMSTATUS}" = "REMOVED"]?success)
 same => n,GotoIf($["${RQMSTATUS}" = "NOTINQUEUE"]?notmember)
 same => n,Playback(an-error-has-occurred)
 same => n,Hangup()
 same => n(success),Playback(agent-loggedoff)
 same => n,Hangup()
 same => n(notmember),Playback(agent-notmember)
 same => n,Hangup()

; Agent Pause
; Dial *73
exten => *73,1,NoOp(Agent Pause)
 same => n,Set(AGENT=PJSIP/${CALLERID(num)})
 same => n,PauseQueueMember(,${AGENT})
 same => n,Playback(agent-paused)
 same => n,Hangup()

; Agent Unpause
; Dial *74
exten => *74,1,NoOp(Agent Unpause)
 same => n,Set(AGENT=PJSIP/${CALLERID(num)})
 same => n,UnpauseQueueMember(,${AGENT})
 same => n,Playback(agent-unpaused)
 same => n,Hangup()

[internal]
include => agent-functions
```

### 4.3 Agent Status Check

```ini
; Check agent status in all queues
; Dial *75
exten => *75,1,NoOp(Agent Status Check)
 same => n,Answer()
 same => n,Set(AGENT=PJSIP/${CALLERID(num)})
 same => n,AGI(agent_status.php,${AGENT})
 same => n,Hangup()
```

---

## 5. Queue Strategies

### 5.1 Detailed Strategy Examples

#### Round Robin Memory (rrmemory)
```ini
[sales]
strategy = rrmemory
timeout = 30
retry = 5
wrapuptime = 15
```

Best for: Equal distribution, remembers last agent called

#### Least Recent (leastrecent)
```ini
[support]
strategy = leastrecent
timeout = 30
```

Best for: Even distribution based on time since last call

#### Fewest Calls (fewestcalls)
```ini
[billing]
strategy = fewestcalls
timeout = 25
```

Best for: Load balancing based on call count

#### Priority-Based (linear with penalties)
```ini
[vip-support]
strategy = linear
```

With agents:
```sql
-- Penalty 0 = highest priority (called first)
-- Penalty 1 = second priority
-- Penalty 2 = lowest priority (called last)

INSERT INTO queue_members (queue_name, interface, penalty) VALUES
('vip-support', 'PJSIP/1001', 0),  -- Senior agent
('vip-support', 'PJSIP/1002', 1),  -- Regular agent
('vip-support', 'PJSIP/1003', 2);  -- Junior agent
```

### 5.2 Advanced Strategy with Skills

Create skill-based routing:

```sql
CREATE TABLE agent_skills (
    agent VARCHAR(128) PRIMARY KEY,
    languages VARCHAR(255),
    technical_level INT DEFAULT 1,
    sales_ability INT DEFAULT 1,
    available BOOLEAN DEFAULT TRUE
);

INSERT INTO agent_skills (agent, languages, technical_level, sales_ability) VALUES
('PJSIP/1001', 'en,es', 3, 2),
('PJSIP/1002', 'en', 2, 3),
('PJSIP/1003', 'en,fr,de', 1, 1);
```

AGI script to select agent based on skills (pseudo-code):
```python
def select_agent(queue, required_language, required_skill_level):
    query = """
        SELECT qm.interface 
        FROM queue_members qm
        JOIN agent_skills ag ON qm.interface = ag.agent
        WHERE qm.queue_name = %s 
        AND ag.available = TRUE
        AND ag.languages LIKE %s
        AND ag.technical_level >= %s
        ORDER BY qm.calls_taken ASC
        LIMIT 1
    """
    return db.query(query, (queue, f'%{required_language}%', required_skill_level))
```

---

## 6. Advanced Features

### 6.1 Queue Announcements

#### Position Announcements
```ini
[sales]
announce-position = yes
announce-frequency = 30
periodic-announce-frequency = 60
```

#### Custom Announcements
```ini
[sales]
announce = queue-sales-welcome
periodic-announce = queue-still-waiting,queue-expected-wait
announce-frequency = 30
periodic-announce-frequency = 60
```

Record custom announcements:
```bash
# Record in Asterisk
asterisk -rx "record /var/lib/asterisk/sounds/custom/queue-sales-welcome.wav"

# Or use text-to-speech
docker exec asterisk-1 bash -c "echo 'Thank you for calling sales' | \
    festival --tts > /var/lib/asterisk/sounds/custom/queue-sales-welcome.wav"
```

### 6.2 Callback Feature

When queue is full or wait time is long, offer callback:

```ini
[queues]
exten => 2000,1,NoOp(Sales Queue with Callback)
 same => n,Answer()
 same => n,Set(QUEUE_NAME=sales)
 same => n,Queue(${QUEUE_NAME},tT,,,60)
 same => n,GotoIf($["${QUEUESTATUS}" = "TIMEOUT"]?callback)
 same => n,GotoIf($["${QUEUESTATUS}" = "FULL"]?callback)
 same => n,Hangup()
 same => n(callback),NoOp(Offering Callback)
 same => n,Playback(queue-callback-offer)
 same => n,Read(CALLBACK_CHOICE,queue-callback-confirm,1)
 same => n,GotoIf($["${CALLBACK_CHOICE}" = "1"]?docallback)
 same => n,Playback(goodbye)
 same => n,Hangup()
 same => n(docallback),NoOp(Scheduling Callback)
 same => n,Set(DB(callback/${EPOCH})=${CALLERID(num)}:${QUEUE_NAME})
 same => n,Playback(queue-callback-scheduled)
 same => n,Hangup()
```

Callback processor (run via cron):
```bash
#!/bin/bash
# /usr/local/bin/process_callbacks.sh

asterisk -rx "database show callback" | while read line; do
    KEY=$(echo $line | awk '{print $1}')
    VALUE=$(echo $line | awk '{print $3}')
    NUMBER=$(echo $VALUE | cut -d: -f1)
    QUEUE=$(echo $VALUE | cut -d: -f2)
    
    # Originate call
    asterisk -rx "channel originate PJSIP/${NUMBER} application Queue ${QUEUE}"
    
    # Remove from database
    asterisk -rx "database del callback ${KEY}"
done
```

### 6.3 Queue Survey/Feedback

After call completion, ask for feedback:

```ini
[macro-queue-exit]
exten => s,1,NoOp(Queue Exit Macro)
 same => n,GotoIf($["${QUEUE_RESULT}" != ""]?feedback)
 same => n,Return()
 same => n(feedback),Playback(queue-feedback-intro)
 same => n,Read(FEEDBACK,queue-feedback-prompt,1)
 same => n,System(echo "${UNIQUEID},${QUEUE_NAME},${QUEUE_AGENT},${FEEDBACK},${EPOCH}" >> /var/log/asterisk/queue_feedback.csv)
 same => n,Playback(thankyou)
 same => n,Return()
```

Update queue call:
```ini
exten => 2000,1,NoOp(Sales with Feedback)
 same => n,Answer()
 same => n,Queue(sales,tT,,macro-queue-exit,60)
 same => n,Hangup()
```

### 6.4 Service Level Agreement (SLA) Monitoring

```sql
CREATE OR REPLACE VIEW queue_sla AS
SELECT 
    queue_name,
    DATE(time) as date,
    COUNT(*) as total_calls,
    COUNT(CASE WHEN wait_time <= servicelevel THEN 1 END) as calls_within_sla,
    ROUND(100.0 * COUNT(CASE WHEN wait_time <= servicelevel THEN 1 END) / COUNT(*), 2) as sla_percentage,
    AVG(wait_time) as avg_wait_time,
    MAX(wait_time) as max_wait_time
FROM queue_stats qs
JOIN queue_config qc ON qs.queue_name = qc.name
WHERE event = 'CONNECT'
GROUP BY queue_name, DATE(time), servicelevel;
```

---

## 7. Monitoring & Reporting

### 7.1 Real-time Queue Stats

AGI script `queue_stats.php`:

```php
#!/usr/bin/php -q
<?php
require 'vendor/autoload.php';

$agi = new AGI();
$queue = $agi->get_variable('QUEUE_NAME');

// Get real-time stats
$ami = new AMI\Client\Client();
$ami->connect('localhost', 5038);
$ami->login('admin', 'secret');

$response = $ami->command("queue show {$queue}");

// Parse and speak stats
// "There are 3 calls waiting, average wait time is 45 seconds"

$agi->say_number($calls_waiting);
$agi->stream_file('calls-waiting');
$agi->say_number($avg_wait);
$agi->stream_file('seconds');

$ami->disconnect();
?>
```

### 7.2 Agent Dashboard Query

```sql
-- Real-time agent status
SELECT 
    qms.queue_name,
    qms.interface,
    qms.membername,
    qms.status,
    qms.paused,
    qms.paused_reason,
    qms.calls_taken,
    qms.in_call,
    EXTRACT(EPOCH FROM (NOW() - qms.last_call)) as seconds_since_last_call
FROM queue_member_state qms
WHERE qms.membership = 'dynamic'
ORDER BY qms.queue_name, qms.calls_taken DESC;
```

### 7.3 Historical Reports

**Abandoned Calls Report:**
```sql
SELECT 
    queuename,
    COUNT(*) as abandoned_count,
    AVG(CAST(data3 AS INT)) as avg_wait_before_abandon,
    MAX(CAST(data3 AS INT)) as max_wait_before_abandon
FROM queue_log
WHERE event = 'ABANDON'
AND time >= NOW() - INTERVAL '1 day'
GROUP BY queuename;
```

**Agent Performance Report:**
```sql
SELECT 
    agent,
    COUNT(*) as calls_handled,
    AVG(CAST(data2 AS INT)) as avg_talk_time,
    AVG(CAST(data1 AS INT)) as avg_wait_time,
    SUM(CAST(data2 AS INT)) as total_talk_time
FROM queue_log
WHERE event = 'COMPLETEAGENT'
AND time >= NOW() - INTERVAL '1 day'
GROUP BY agent
ORDER BY calls_handled DESC;
```

**Hourly Call Volume:**
```sql
SELECT 
    queuename,
    EXTRACT(HOUR FROM time) as hour,
    COUNT(*) as call_count,
    AVG(CAST(data1 AS INT)) as avg_wait_time
FROM queue_log
WHERE event IN ('CONNECT', 'ABANDON')
AND time >= NOW() - INTERVAL '1 day'
GROUP BY queuename, EXTRACT(HOUR FROM time)
ORDER BY queuename, hour;
```

---

## 8. Web Interface

### 8.1 Agent Panel (Simple HTML/JS)

Create `web/agent-panel.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Agent Panel</title>
    <style>
        body { font-family: Arial; margin: 20px; }
        .queue { border: 1px solid #ccc; padding: 15px; margin: 10px 0; }
        .status { padding: 5px 10px; border-radius: 3px; }
        .available { background: #4CAF50; color: white; }
        .busy { background: #f44336; color: white; }
        .paused { background: #FF9800; color: white; }
        button { padding: 10px 20px; margin: 5px; }
    </style>
</head>
<body>
    <h1>Agent Panel</h1>
    
    <div id="agent-info">
        <h2>Agent: <span id="agent-name"></span> (<span id="agent-ext"></span>)</h2>
        <div>Status: <span id="agent-status" class="status"></span></div>
        <div>Calls Taken Today: <span id="calls-today">0</span></div>
    </div>
    
    <div id="queue-controls">
        <h2>Queue Actions</h2>
        <select id="queue-select">
            <option value="sales">Sales (2000)</option>
            <option value="support">Support (2001)</option>
            <option value="billing">Billing (2002)</option>
        </select>
        <button onclick="loginQueue()">Login to Queue</button>
        <button onclick="logoutQueue()">Logout from Queue</button>
        <button onclick="pauseAgent()">Pause</button>
        <button onclick="unpauseAgent()">Unpause</button>
    </div>
    
    <div id="queue-stats">
        <h2>Queue Statistics</h2>
        <div id="stats-container"></div>
    </div>
    
    <script>
        const AGENT_EXT = '1001';  // Get from login
        const API_URL = 'http://192.168.254.2:8080/api';
        
        function loginQueue() {
            const queue = document.getElementById('queue-select').value;
            fetch(`${API_URL}/queue/login`, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({agent: AGENT_EXT, queue: queue})
            })
            .then(r => r.json())
            .then(data => {
                alert(data.message);
                refreshStats();
            });
        }
        
        function logoutQueue() {
            const queue = document.getElementById('queue-select').value;
            fetch(`${API_URL}/queue/logout`, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({agent: AGENT_EXT, queue: queue})
            })
            .then(r => r.json())
            .then(data => {
                alert(data.message);
                refreshStats();
            });
        }
        
        function pauseAgent() {
            fetch(`${API_URL}/agent/pause`, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({agent: AGENT_EXT})
            })
            .then(r => r.json())
            .then(data => alert(data.message));
        }
        
        function unpauseAgent() {
            fetch(`${API_URL}/agent/unpause`, {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({agent: AGENT_EXT})
            })
            .then(r => r.json())
            .then(data => alert(data.message));
        }
        
        function refreshStats() {
            fetch(`${API_URL}/queue/stats`)
                .then(r => r.json())
                .then(data => {
                    let html = '';
                    data.queues.forEach(q => {
                        html += `<div class="queue">
                            <h3>${q.name}</h3>
                            <p>Calls Waiting: ${q.calls_waiting}</p>
                            <p>Agents Logged In: ${q.agents_logged_in}</p>
                            <p>Avg Wait Time: ${q.avg_wait_time}s</p>
                        </div>`;
                    });
                    document.getElementById('stats-container').innerHTML = html;
                });
        }
        
        // Refresh every 5 seconds
        setInterval(refreshStats, 5000);
        refreshStats();
    </script>
</body>
</html>
```

### 8.2 Backend API (Python Flask)

Create `api/queue_api.py`:

```python
from flask import Flask, request, jsonify
from asterisk.ami import AMIClient
import psycopg2

app = Flask(__name__)

# Database connection
def get_db():
    return psycopg2.connect(
        host='172.16.254.10',
        database='asterisk',
        user='asterisk',
        password='SecurePass123'
    )

# AMI connection
def get_ami():
    client = AMIClient(address='172.16.254.101', port=5038)
    client.login(username='admin', secret='secret')
    return client

@app.route('/api/queue/login', methods=['POST'])
def queue_login():
    data = request.json
    agent = f"PJSIP/{data['agent']}"
    queue = data['queue']
    
    ami = get_ami()
    response = ami.send_action({
        'Action': 'QueueAdd',
        'Queue': queue,
        'Interface': agent,
        'Paused': 'false'
    })
    
    return jsonify({'success': True, 'message': f'Logged into {queue}'})

@app.route('/api/queue/logout', methods=['POST'])
def queue_logout():
    data = request.json
    agent = f"PJSIP/{data['agent']}"
    queue = data['queue']
    
    ami = get_ami()
    response = ami.send_action({
        'Action': 'QueueRemove',
        'Queue': queue,
        'Interface': agent
    })
    
    return jsonify({'success': True, 'message': f'Logged out of {queue}'})

@app.route('/api/queue/stats', methods=['GET'])
def queue_stats():
    ami = get_ami()
    
    queues = []
    for queue_name in ['sales', 'support', 'billing']:
        response = ami.send_action({'Action': 'QueueStatus', 'Queue': queue_name})
        
        # Parse response
        stats = {
            'name': queue_name,
            'calls_waiting': 0,
            'agents_logged_in': 0,
            'avg_wait_time': 0
        }
        
        # Add parsing logic here
        queues.append(stats)
    
    return jsonify({'queues': queues})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

---

## 9. Production Best Practices

### 9.1 Queue Capacity Planning

```
Agents Needed = (Call Rate × Avg Handle Time) / (3600 × Occupancy Rate)

Where:
- Call Rate = calls per hour
- Avg Handle Time = seconds per call
- Occupancy Rate = 0.7-0.85 (70-85%)

Example:
- 100 calls/hour
- 180 seconds avg handle time
- 80% occupancy

Agents = (100 × 180) / (3600 × 0.8) = 6.25 ≈ 7 agents
```

### 9.2 Monitoring Alerts

Set up alerts for:
- Queue abandonment rate > 10%
- Average wait time > 2 minutes
- All agents busy for > 5 minutes
- No agents logged in
- SLA < 80%

### 9.3 Performance Tuning

**Asterisk tuning:**
```ini
[options]
; Increase max channels
maxfiles = 10000
maxchannels = 2000

; Optimize for queues
internal_timing = yes
```

**Database tuning:**
```sql
-- Index optimization
CREATE INDEX CONCURRENTLY idx_queue_log_event_time 
ON queue_log(event, time DESC);

-- Partition by month for large tables
CREATE TABLE queue_log_2024_01 PARTITION OF queue_log
FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

### 9.4 Backup & Recovery

```bash
#!/bin/bash
# Backup queue configuration and state

# Backup database
pg_dump -h 172.16.254.10 -U asterisk \
    -t queue_config \
    -t queue_members \
    -t queue_member_state \
    > /backup/queue_backup_$(date +%Y%m%d).sql

# Backup recordings
rsync -av /var/spool/asterisk/monitor/ /backup/recordings/
```

---

## 10. Troubleshooting

### 10.1 Common Issues

**Issue: Calls not entering queue**
```bash
# Check queue exists
asterisk -rx "queue show sales"

# Check dialplan
asterisk -rx "dialplan show queues"

# Test queue entry
docker exec asterisk-1 asterisk -rx "originate PJSIP/1001 application Queue sales"
```

**Issue: Agents not receiving calls**
```bash
# Check agent status
asterisk -rx "queue show sales"

# Check if agent is registered
asterisk -rx "pjsip show endpoints 1001"

# Check agent penalty
SELECT * FROM queue_members WHERE interface='PJSIP/1001';
```

**Issue: High abandonment rate**
- Reduce timeout
- Add more agents
- Improve announcements
- Offer callback

### 10.2 Debug Mode

```bash
# Enable queue logging
asterisk -rx "logger add channel /var/log/asterisk/queue_debug type queue"

# Enable verbose
asterisk -rvvvv

# Watch queue events
tail -f /var/log/asterisk/queue_debug
```

### 10.3 Performance Issues

```bash
# Check active channels
asterisk -rx "core show channels"

# Check system resources
docker stats asterisk-1

# Check database performance
SELECT * FROM pg_stat_activity WHERE datname='asterisk';
```

---

## Summary

You now have a complete, production-ready call queue system with:

✅ Database-backed configuration
✅ Static and dynamic agent management
✅ Multiple queue strategies
✅ Advanced features (callbacks, announcements, surveys)
✅ Real-time monitoring
✅ Historical reporting
✅ Web-based agent panel
✅ Production best practices

**Next Steps:**
1. Test with your team
2. Tune based on call patterns
3. Set up monitoring & alerts
4. Train agents on the system
5. Move to [ASTERISK-IVR.md](ASTERISK-IVR.md) for IVR integration

**Continue your journey:**
- [ASTERISK-IVR.md](ASTERISK-IVR.md) - IVR menus
- [ASTERISK-TIME-ROUTING.md](ASTERISK-TIME-ROUTING.md) - Time-based routing
- [CDR-ANALYTICS.md](CDR-ANALYTICS.md) - Analytics & reporting

---

**You've mastered call queues! 🎉📞**

