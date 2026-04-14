# DefeNet — Product Requirements Document (PRD)

**Version:** 1.0  
**Author:** Lead Engineer  
**Date:** April 11, 2026  
**Status:** Active — MVP Development  
**Audience:** Junior Developers, Contributors, and Reviewers

---

> **A note to the team:**  
> This document is your single source of truth. Before writing a single line of code, read this end-to-end. If something is unclear, **ask** — don't assume. The goal is to build a working MVP that demonstrates the core concept, not a production-grade enterprise system. Scope discipline is what separates shipping from struggling.

---

## Table of Contents

1. [What We're Building](#1-what-were-building)
2. [Why It Matters](#2-why-it-matters)
3. [Architecture Overview](#3-architecture-overview)
4. [Module Breakdown](#4-module-breakdown)
5. [Data Models & Schemas](#5-data-models--schemas)
6. [API Contracts](#6-api-contracts)
7. [User Interface Specification](#7-user-interface-specification)
8. [User Flows](#8-user-flows)
9. [MVP Scope — What We Ship](#9-mvp-scope--what-we-ship)
10. [What We Do NOT Build (Yet)](#10-what-we-do-not-build-yet)
11. [Tech Stack](#11-tech-stack)
12. [Development Guidelines](#12-development-guidelines)
13. [Task Breakdown](#13-task-breakdown)
14. [Testing Strategy](#14-testing-strategy)
15. [Success Metrics](#15-success-metrics)
16. [Risks & How We Handle Them](#16-risks--how-we-handle-them)
17. [Future Scope](#17-future-scope)
18. [Glossary](#18-glossary)

---

## 1. What We're Building

**DefeNet** is an AI-powered cybersecurity demonstration platform. At its core, it runs two AI agents in a simulated environment:

| Agent | Role | Goal |
|---|---|---|
| **Agent Red** (Attacker) | Generates and executes attack strategies against a simulated login system | Find vulnerabilities, breach defenses |
| **Agent Blue** (Defender) | Monitors traffic, detects anomalies, and triggers countermeasures | Block attacks, minimize damage |

These agents operate in a **continuous adversarial loop**: Red attacks, Blue defends, both learn, and the system gets smarter over time.

The platform includes a **real-time dashboard** where users can observe attacks happening live, see defense decisions being made, and review logs/alerts.

### One-Line Pitch
> *"A cybersecurity system where an AI attacker and AI defender train against each other so defenses evolve faster than threats."*

---

## 2. Why It Matters

### The Problem with Current Cybersecurity

```
Traditional System:
  Known Attack → Match Rule → Block ✅
  Unknown Attack → No Rule → Pass Through ❌  ← This is the gap
```

Most cybersecurity solutions are **reactive**. They rely on signature databases (lists of known threats). If an attack is novel — a zero-day exploit, a new brute force pattern, an unseen DDoS vector — the system has no rule for it, and it gets through.

### How DefeNet Solves This

```
DefeNet:
  Agent Red invents new attacks → Agent Blue learns to detect them
  Agent Blue gets stronger → Agent Red evolves to bypass
  Result: Defender is always being stress-tested against bleeding-edge strategies
```

**Key insight:** Instead of waiting for humans to discover new threats and write rules, we let an AI attacker *invent* the threats, forcing the AI defender to adapt in real-time.

### Who Is This For (MVP)

| User | Use Case |
|---|---|
| **Hackathon judges** | Demonstrates the concept with a live, visual demo |
| **Cybersecurity students** | Understand adversarial AI in a sandbox |
| **Small startups** | Proof of concept for automated threat response |

---

## 3. Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     DEFENET SYSTEM                      │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │  Agent Red   │◄──►│  Agent Blue  │                   │
│  │  (Attacker)  │    │  (Defender)  │                   │
│  └──────┬───────┘    └──────┬───────┘                   │
│         │                   │                           │
│         ▼                   ▼                           │
│  ┌──────────────────────────────────┐                   │
│  │     Simulation Engine            │                   │
│  │  (Virtual Login System Target)   │                   │
│  └──────────────┬───────────────────┘                   │
│                 │                                       │
│                 ▼                                       │
│  ┌──────────────────────────────────┐                   │
│  │     Knowledge Base (Database)    │                   │
│  │  - Attack logs                   │                   │
│  │  - Defense decisions             │                   │
│  │  - Outcomes                      │                   │
│  └──────────────┬───────────────────┘                   │
│                 │                                       │
│                 ▼                                       │
│  ┌──────────────────────────────────┐                   │
│  │     Decision Engine              │                   │
│  │  (Evaluates + Responds)          │                   │
│  └──────────────┬───────────────────┘                   │
│                 │                                       │
│                 ▼                                       │
│  ┌──────────────────────────────────┐                   │
│  │     Response System              │                   │
│  │  - Block IP                      │                   │
│  │  - Rate Limit                    │                   │
│  │  - Alert Admin                   │                   │
│  └──────────────┬───────────────────┘                   │
│                 │                                       │
│                 ▼                                       │
│  ┌──────────────────────────────────┐                   │
│  │     Dashboard (Frontend)         │                   │
│  │  - Live visualization            │                   │
│  │  - Logs & alerts                 │                   │
│  │  - Threat level                  │                   │
│  └──────────────────────────────────┘                   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Data Flow (Step by Step)

1. **Agent Red** generates an attack action (e.g., 50 login attempts in 10 seconds)
2. The **Simulation Engine** executes the attack against a simulated login endpoint
3. **Agent Blue** observes the traffic patterns in real-time
4. The **Decision Engine** analyzes the pattern and determines threat level
5. The **Response System** takes action (block, rate-limit, or alert)
6. All events are logged in the **Knowledge Base**
7. The **Dashboard** updates live with attack/defense data
8. Both agents receive feedback (rewards/penalties) and adjust strategy

---

## 4. Module Breakdown

> **⚠️ Important:** Each module should be built as an independent unit with clear inputs and outputs. This lets us develop and test in parallel.

---

### Module 1: Simulation Engine

**Owner:** Backend Developer  
**Purpose:** Provides a virtual "target" system that agents attack and defend.

**What it does:**
- Simulates a login endpoint (username/password)
- Accepts login requests and returns success/failure
- Tracks login attempts per IP address
- Provides an interface for Agent Red to send attacks and Agent Blue to apply defenses

**Implementation Details:**
```
File: /backend/simulation/engine.py

Class: SimulationEngine
  - start_simulation()          → Initializes the simulated system
  - process_login(ip, user, pw) → Handles a login attempt, returns result
  - get_traffic_snapshot()      → Returns current traffic state for Blue
  - apply_defense(action)       → Applies defense rule (block IP, rate limit)
  - get_state()                 → Returns full system state for dashboard
  - reset()                     → Resets simulation to clean state
```

**Rules:**
- Default: 3 failed logins in 60 seconds from same IP = suspicious
- The engine does NOT decide actions — it only reports state. Blue decides.

---

### Module 2: Agent Red (Attacker)

**Owner:** ML/AI Developer  
**Purpose:** Generates attack strategies to test the defender.

**MVP Behavior (Rule-Based, NOT full RL):**
```
Strategies Agent Red will cycle through:
  1. Brute Force     → Rapid login attempts with common passwords
  2. Credential Stuff → Use leaked username/password combos
  3. Distributed      → Same attack but from multiple IPs
  4. Slow & Low       → One attempt every 30 seconds to avoid detection
  5. Burst + Pause    → 10 rapid attempts, wait 2 min, repeat
```

**Implementation Details:**
```
File: /backend/agents/red_agent.py

Class: RedAgent
  - __init__(strategy_pool)     → Load available attack strategies
  - select_strategy()           → Pick next attack strategy (random or adaptive)
  - execute_attack(engine)      → Run the chosen strategy against the simulation
  - receive_feedback(result)    → Learn from outcome (was attack detected? blocked?)
  - get_attack_log()            → Return history of attacks for dashboard
```

**Key Rule:**  
For the MVP, Agent Red uses a **strategy pool with weighted random selection**, NOT reinforcement learning. If an attack succeeds, its weight increases. If it fails, weight decreases. This gives the *appearance* of learning without the complexity of RL.

---

### Module 3: Agent Blue (Defender)

**Owner:** ML/AI Developer  
**Purpose:** Detects attacks and triggers appropriate responses.

**MVP Detection Logic (Rule-Based + Anomaly Scoring):**
```
Detection Rules:
  1. Rate Check     → >5 requests/min from same IP = suspicious
  2. Failure Rate   → >80% failure rate from an IP = attack
  3. Pattern Match  → Known brute force patterns (sequential passwords)
  4. Anomaly Score  → Deviation from baseline traffic = suspicious

Each rule produces a score (0-100). Combined score determines threat level:
  0-30:   SAFE (green)
  31-60:  SUSPICIOUS (yellow)  → Log + monitor
  61-85:  THREAT (orange)      → Rate limit
  86-100: CRITICAL (red)       → Block IP + alert admin
```

**Implementation Details:**
```
File: /backend/agents/blue_agent.py

Class: BlueAgent
  - __init__(rules)             → Load detection rules
  - analyze_traffic(snapshot)   → Score current traffic patterns
  - calculate_threat_level()    → Aggregate scores into threat level
  - decide_action(threat_level) → Map threat level to response action
  - receive_feedback(result)    → Track if decision was correct
  - get_defense_log()           → Return history of decisions for dashboard
```

---

### Module 4: Knowledge Base

**Owner:** Backend Developer  
**Purpose:** Stores all system data — attacks, defenses, outcomes, and configurations.

**Schema (SQLite for MVP):**

```sql
-- Attack Events
CREATE TABLE attack_events (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp   DATETIME DEFAULT CURRENT_TIMESTAMP,
    agent       TEXT DEFAULT 'red',
    strategy    TEXT NOT NULL,
    source_ip   TEXT NOT NULL,
    target_user TEXT,
    success     BOOLEAN,
    details     TEXT  -- JSON blob for extra data
);

-- Defense Actions
CREATE TABLE defense_actions (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp       DATETIME DEFAULT CURRENT_TIMESTAMP,
    agent           TEXT DEFAULT 'blue',
    threat_level    INTEGER,
    action_taken    TEXT NOT NULL,  -- 'block', 'rate_limit', 'alert', 'monitor'
    target_ip       TEXT,
    was_correct     BOOLEAN,       -- Was this the right call? (for learning)
    details         TEXT
);

-- System State Snapshots
CREATE TABLE system_snapshots (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp   DATETIME DEFAULT CURRENT_TIMESTAMP,
    active_ips  INTEGER,
    blocked_ips INTEGER,
    threat_level TEXT,  -- 'safe', 'suspicious', 'threat', 'critical'
    red_score   INTEGER,
    blue_score  INTEGER
);

-- Config
CREATE TABLE config (
    key   TEXT PRIMARY KEY,
    value TEXT
);
```

**Implementation:**
```
File: /backend/knowledge/database.py

Class: KnowledgeBase
  - __init__(db_path)               → Connect to SQLite
  - log_attack(event_data)          → Insert into attack_events
  - log_defense(action_data)        → Insert into defense_actions
  - save_snapshot(state)            → Insert into system_snapshots
  - get_recent_attacks(n=50)        → Fetch last N attacks
  - get_recent_defenses(n=50)       → Fetch last N defense actions
  - get_stats()                     → Aggregate stats for dashboard
  - get_attack_patterns()           → Analyze patterns for Blue agent
```

---

### Module 5: Decision Engine

**Owner:** Backend Developer  
**Purpose:** Orchestrates the interaction between Red, Blue, and the Simulation Engine.

**This is the "brain" that runs the adversarial loop:**

```
File: /backend/engine/decision_engine.py

Class: DecisionEngine
  - __init__(red, blue, sim, kb)  → Wire up all components
  - run_cycle()                    → Execute one attack-defend cycle
  - run_continuous(interval=2)     → Run cycles every N seconds
  - pause() / resume()            → Control loop execution
  - get_current_state()           → Return live state for dashboard
  - get_scoreboard()              → Red vs Blue score
```

**One Cycle (Pseudocode):**
```python
def run_cycle(self):
    # 1. Red chooses and executes an attack
    attack = self.red.select_strategy()
    attack_result = self.red.execute_attack(self.simulation)
    
    # 2. Blue observes and analyzes
    traffic = self.simulation.get_traffic_snapshot()
    threat = self.blue.analyze_traffic(traffic)
    action = self.blue.decide_action(threat)
    
    # 3. Apply defense
    self.simulation.apply_defense(action)
    
    # 4. Evaluate outcome
    if attack_result.detected:
        self.blue.score += 1
    else:
        self.red.score += 1
    
    # 5. Log everything
    self.kb.log_attack(attack_result)
    self.kb.log_defense(action)
    self.kb.save_snapshot(self.get_current_state())
    
    # 6. Both agents learn
    self.red.receive_feedback(attack_result)
    self.blue.receive_feedback(action)
    
    return self.get_current_state()
```

---

### Module 6: Response System

**Owner:** Backend Developer  
**Purpose:** Executes defense actions decided by Agent Blue.

```
File: /backend/response/response_system.py

Class: ResponseSystem
  - block_ip(ip)          → Add IP to blocklist
  - unblock_ip(ip)        → Remove IP from blocklist
  - rate_limit(ip, limit) → Set rate limit for IP
  - send_alert(message)   → Push alert to dashboard via WebSocket
  - is_blocked(ip)        → Check if IP is in blocklist
  - get_blocklist()       → Return all blocked IPs
```

---

### Module 7: REST API

**Owner:** Backend Developer  
**Purpose:** Exposes system data to the frontend dashboard.

```
File: /backend/api/routes.py

Endpoints:

GET  /api/status              → System status (running/paused/stopped)
GET  /api/state               → Current simulation state
GET  /api/attacks              → Recent attack events
GET  /api/defenses             → Recent defense actions  
GET  /api/stats                → Aggregate statistics
GET  /api/scoreboard           → Red vs Blue scores
POST /api/simulation/start     → Start the simulation loop
POST /api/simulation/pause     → Pause the simulation
POST /api/simulation/reset     → Reset everything
POST /api/simulation/speed     → Set simulation speed (cycles per second)

WebSocket:
  ws://localhost:8000/ws/live  → Real-time event stream
```

**WebSocket Message Format:**
```json
{
  "type": "attack" | "defense" | "state_update" | "alert",
  "timestamp": "2026-04-11T19:00:00Z",
  "data": { ... }
}
```

---

### Module 8: Dashboard (Frontend)

**Owner:** Frontend Developer  
**Purpose:** Real-time visualization of the adversarial simulation.

**Pages:**

| Page | Route | Purpose |
|---|---|---|
| Dashboard | `/` | Main view — live simulation, threat gauge, logs |
| Logs | `/logs` | Detailed attack/defense log table with filters |
| Settings | `/settings` | Simulation speed, reset, configuration |

**Dashboard Layout:**
```
┌──────────────────────────────────────────────────────────┐
│  🛡️ DefeNet          [Status: RUNNING]     [⏸ Pause]    │
├──────────┬───────────────────────────────┬───────────────┤
│          │                               │               │
│  THREAT  │    LIVE ATTACK FEED           │  SCOREBOARD   │
│  GAUGE   │                               │               │
│          │  19:00:01 Brute force from     │  🔴 Red: 12 │
│  ████    │           192.168.1.45        │  🔵 Blue: 28 │
│  ████    │  19:00:01 BLOCKED 192.168.1.45│               │
│  ████    │  19:00:03 Slow attack from    │  ───────────  │
│  ░░░░    │           10.0.0.12           │  Win Rate:    │
│  ░░░░    │  19:00:04 Rate limited        │  Blue: 70%    │
│          │           10.0.0.12           │               │
│  LEVEL:  │                               │               │
│  THREAT  │                               │               │
│          │                               │               │
├──────────┴───────────────────────────────┴───────────────┤
│                                                          │
│  RECENT ACTIONS                                          │
│  ┌────────┬──────────┬────────┬──────────┬────────────┐  │
│  │ Time   │ Agent    │ Action │ Target   │ Result     │  │
│  ├────────┼──────────┼────────┼──────────┼────────────┤  │
│  │ 19:00  │ 🔴 Red  │ Brute  │ admin    │ ❌ Blocked │  │
│  │ 19:00  │ 🔵 Blue │ Block  │ .1.45    │ ✅ Correct │  │
│  │ 18:59  │ 🔴 Red  │ Slow   │ root     │ ⚠️ Active  │  │
│  └────────┴──────────┴────────┴──────────┴────────────┘  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**Key UI Components:**

1. **Threat Gauge** — Vertical bar (green → yellow → orange → red) showing current threat level
2. **Live Attack Feed** — Scrolling real-time log of attacks and defenses (WebSocket-powered)
3. **Scoreboard** — Red vs Blue running totals with win rate
4. **Action Table** — Paginated table of all events
5. **Status Controls** — Start/Pause/Reset buttons
6. **Speed Slider** — Control simulation speed (1x, 2x, 5x, 10x)

---

## 5. Data Models & Schemas

### Attack Event Object
```json
{
  "id": 1,
  "timestamp": "2026-04-11T19:00:01Z",
  "agent": "red",
  "strategy": "brute_force",
  "source_ip": "192.168.1.45",
  "target_user": "admin",
  "success": false,
  "detected": true,
  "details": {
    "attempts": 50,
    "duration_seconds": 10,
    "passwords_tried": ["admin", "123456", "password", "..."]
  }
}
```

### Defense Action Object
```json
{
  "id": 1,
  "timestamp": "2026-04-11T19:00:01Z",
  "agent": "blue",
  "threat_level": 92,
  "threat_category": "critical",
  "action_taken": "block",
  "target_ip": "192.168.1.45",
  "was_correct": true,
  "reasoning": "Rate: 300 req/min, Failure: 98%, Pattern: sequential"
}
```

### System State Object
```json
{
  "status": "running",
  "cycle_count": 142,
  "current_threat_level": "threat",
  "threat_score": 73,
  "active_ips": 5,
  "blocked_ips": 2,
  "scoreboard": {
    "red": 12,
    "blue": 28,
    "blue_win_rate": 0.70
  },
  "simulation_speed": 2
}
```

---

## 6. API Contracts

### GET `/api/state`
**Response:**
```json
{
  "success": true,
  "data": {
    "status": "running",
    "cycle_count": 142,
    "current_threat_level": "threat",
    "threat_score": 73,
    "scoreboard": { "red": 12, "blue": 28 },
    "active_ips": 5,
    "blocked_ips": 2
  }
}
```

### GET `/api/attacks?limit=20&offset=0`
**Response:**
```json
{
  "success": true,
  "data": {
    "total": 142,
    "items": [
      {
        "id": 142,
        "timestamp": "...",
        "strategy": "brute_force",
        "source_ip": "192.168.1.45",
        "detected": true
      }
    ]
  }
}
```

### POST `/api/simulation/start`
**Request:** `{}` (no body needed)  
**Response:**
```json
{
  "success": true,
  "message": "Simulation started",
  "data": { "status": "running" }
}
```

### Error Format (All Endpoints)
```json
{
  "success": false,
  "error": {
    "code": "SIMULATION_ALREADY_RUNNING",
    "message": "Cannot start: simulation is already running"
  }
}
```

---

## 7. User Interface Specification

### Design System

| Token | Value |
|---|---|
| **Primary BG** | `#0a0a0f` (near-black) |
| **Secondary BG** | `#12121a` (dark panel) |
| **Card BG** | `#1a1a2e` with `backdrop-filter: blur(12px)` |
| **Border** | `rgba(255, 255, 255, 0.06)` |
| **Accent Red** | `#ef4444` (Agent Red) |
| **Accent Blue** | `#3b82f6` (Agent Blue) |
| **Accent Green** | `#22c55e` (Safe) |
| **Accent Yellow** | `#eab308` (Warning) |
| **Accent Orange** | `#f97316` (Threat) |
| **Text Primary** | `#e2e8f0` |
| **Text Secondary** | `#94a3b8` |
| **Font** | `'Inter', sans-serif` |
| **Border Radius** | `12px` (cards), `8px` (buttons), `50%` (avatars) |

### Animations

- **Live feed entries:** Slide in from right with fade (300ms ease-out)
- **Threat gauge:** Smooth transition on level change (500ms ease-in-out)
- **Score updates:** Number counter animation (200ms)
- **Attack pulse:** Red glow pulse on Agent Red activity
- **Defense pulse:** Blue glow pulse on Agent Blue activity
- **Card hover:** Subtle lift + border glow

### Responsive Behavior

| Breakpoint | Layout |
|---|---|
| `>1200px` | 3-column (gauge + feed + scoreboard) |
| `768-1200px` | 2-column (gauge+scoreboard stacked + feed) |
| `<768px` | Single column, stacked vertically |

---

## 8. User Flows

### Flow 1: First-Time User
```
1. User opens DefeNet dashboard
2. System shows "STOPPED" status with empty feed
3. User clicks "▶ Start Simulation"
4. Simulation begins — live feed populates
5. Threat gauge starts moving
6. User observes Red vs Blue in real time
7. User can adjust speed with slider
8. User clicks "⏸ Pause" to freeze
9. User clicks "🔄 Reset" to clear all data
```

### Flow 2: Observing an Attack Cycle
```
1. Agent Red selects "brute_force" strategy
2. Feed shows: "🔴 Brute force attack from 192.168.1.45 targeting admin"
3. Agent Blue detects high request rate
4. Threat gauge jumps to ORANGE
5. Feed shows: "🔵 Rate limiting 192.168.1.45 (threat score: 78)"
6. Attack continues → Blue escalates
7. Threat gauge hits RED
8. Feed shows: "🔵 BLOCKED 192.168.1.45 (threat score: 92)"  
9. Blue score increments
10. Alert appears: "🚨 Critical threat mitigated"
```

---

## 9. MVP Scope — What We Ship

> **⚠️ Read this carefully. If it's not in this list, we don't build it for MVP.**

### ✅ IN SCOPE

| # | Feature | Owner | Priority |
|---|---|---|---|
| 1 | Simulation Engine (login system target) | Backend | P0 |
| 2 | Agent Red with 5 attack strategies (rule-based) | Backend/ML | P0 |
| 3 | Agent Blue with scoring-based detection | Backend/ML | P0 |
| 4 | Knowledge Base (SQLite) | Backend | P0 |
| 5 | Decision Engine (adversarial loop) | Backend | P0 |
| 6 | Response System (block, rate-limit, alert) | Backend | P0 |
| 7 | REST API (all endpoints listed above) | Backend | P0 |
| 8 | WebSocket for live updates | Backend | P0 |
| 9 | Dashboard — threat gauge | Frontend | P0 |
| 10 | Dashboard — live attack feed | Frontend | P0 |
| 11 | Dashboard — scoreboard | Frontend | P0 |
| 12 | Dashboard — action table | Frontend | P1 |
| 13 | Dashboard — start/pause/reset controls | Frontend | P0 |
| 14 | Dashboard — speed slider | Frontend | P1 |

### Priority Key
- **P0** = Must ship. No demo without it.
- **P1** = Should ship. Demo works without it, but it's way better with it.

---

## 10. What We Do NOT Build (Yet)

> These are explicitly **out of scope**. Do not spend time on these.

| Feature | Why Not |
|---|---|
| Real reinforcement learning (PPO, DQN, etc.) | Too complex for MVP timeline. Rule-based + weighted randomness gives the same *visual* result. |
| World model simulation | Requires significant compute and research. |
| Multi-agent (more than 1 Red + 1 Blue) | Adds complexity without clear demo value. |
| Real network traffic analysis | We simulate traffic. We don't touch real networks. |
| User authentication / login for the dashboard | The dashboard itself is open. No auth needed for a demo. |
| Enterprise scaling / load balancing | We run on one machine. |
| Integration with external SIEM/SOC tools | Future scope. |
| Mobile app | Dashboard is responsive, that's enough. |

---

## 11. Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Backend** | Python 3.11+ | AI/ML ecosystem, rapid development |
| **Web Framework** | FastAPI | Async support, WebSocket built-in, auto-docs |
| **Database** | SQLite | Zero setup, file-based, perfect for MVP |
| **AI/ML** | NumPy + custom logic | We don't need PyTorch for rule-based agents |
| **WebSocket** | FastAPI WebSocket | Real-time dashboard updates |
| **Frontend** | HTML + CSS + JavaScript | Lightweight, no build step, fast to iterate |
| **Charts** | Chart.js or custom CSS | Threat gauge and basic visualizations |
| **Deployment** | Local (uvicorn) | `uvicorn main:app --reload` |

---

## 12. Development Guidelines

### For Everyone

1. **Write docstrings.** Every class and public method needs one.
2. **Type hints.** All function signatures must have type hints.
3. **No magic numbers.** Use named constants. `MAX_LOGIN_ATTEMPTS = 5`, not just `5`.
4. **Keep functions small.** If a function is >30 lines, split it.
5. **Log everything.** Use Python's `logging` module. We need to debug.

### File Structure
```
Defenet/
├── backend/
│   ├── main.py                  # FastAPI app entry point
│   ├── config.py                # All constants and configuration
│   ├── simulation/
│   │   ├── __init__.py
│   │   └── engine.py            # SimulationEngine class
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── red_agent.py         # RedAgent class
│   │   └── blue_agent.py        # BlueAgent class
│   ├── knowledge/
│   │   ├── __init__.py
│   │   └── database.py          # KnowledgeBase class
│   ├── engine/
│   │   ├── __init__.py
│   │   └── decision_engine.py   # DecisionEngine class
│   ├── response/
│   │   ├── __init__.py
│   │   └── response_system.py   # ResponseSystem class
│   └── api/
│       ├── __init__.py
│       └── routes.py            # All API endpoints
├── frontend/
│   ├── index.html               # Dashboard page
│   ├── logs.html                # Logs page
│   ├── css/
│   │   └── styles.css           # All styles (design system)
│   └── js/
│       ├── app.js               # Main app logic
│       ├── websocket.js         # WebSocket connection manager
│       ├── components/
│       │   ├── threat-gauge.js  # Threat gauge component
│       │   ├── live-feed.js     # Live attack feed component
│       │   ├── scoreboard.js    # Scoreboard component
│       │   └── action-table.js  # Action table component
│       └── utils.js             # Helper functions
├── data/
│   └── defenet.db               # SQLite database (auto-created)
├── tests/
│   ├── test_simulation.py
│   ├── test_agents.py
│   └── test_api.py
├── requirements.txt
├── README.md
└── PRD.md                       # This document
```

### Git Workflow

1. `main` branch = stable, demo-ready
2. Feature branches: `feature/agent-red`, `feature/dashboard`, etc.
3. Commit messages: `[module] description` — e.g., `[red-agent] add brute force strategy`
4. Pull request before merge. At least 1 review.

### Code Style

- **Python:** Follow PEP 8. Use `black` formatter.
- **JavaScript:** Use `const`/`let` (never `var`). Use template literals.
- **CSS:** BEM naming convention for classes (`.threat-gauge__bar--critical`)

---

## 13. Task Breakdown

### Sprint 1: Foundation (Days 1-2)

| Task | Owner | Expected Output |
|---|---|---|
| Set up project structure | Backend | Directory structure + requirements.txt |
| Implement SimulationEngine | Backend | Working login simulation |
| Implement KnowledgeBase | Backend | SQLite CRUD operations |
| Implement basic config.py | Backend | All constants centralized |
| Set up HTML + CSS boilerplate | Frontend | Dark theme, layout grid, design tokens |

### Sprint 2: Core Logic (Days 3-4)

| Task | Owner | Expected Output |
|---|---|---|
| Implement Agent Red (5 strategies) | ML/Backend | Red can generate diverse attacks |
| Implement Agent Blue (scoring) | ML/Backend | Blue can detect + decide actions |
| Implement ResponseSystem | Backend | Block/rate-limit/alert working |
| Implement DecisionEngine | Backend | Full adversarial loop running |
| Build threat gauge component | Frontend | Animated threat bar |
| Build live feed component | Frontend | Scrolling event log |

### Sprint 3: Integration (Days 5-6)

| Task | Owner | Expected Output |
|---|---|---|
| Build REST API endpoints | Backend | All 8 endpoints working |
| Implement WebSocket server | Backend | Real-time push to frontend |
| Connect frontend to API | Frontend | Dashboard shows live data |
| Build scoreboard | Frontend | Red vs Blue score display |
| Build action table | Frontend | Paginated event table |
| Build controls (start/pause/reset) | Frontend | User can control simulation |

### Sprint 4: Polish (Day 7)

| Task | Owner | Expected Output |
|---|---|---|
| Add animations + micro-interactions | Frontend | Smooth, polished UI |
| Add speed slider | Frontend | Adjustable simulation speed |
| Error handling + edge cases | Backend | Graceful failures |
| End-to-end testing | All | Full flow works |
| Write README | All | Clear setup instructions |

---

## 14. Testing Strategy

### Unit Tests
```python
# test_simulation.py
def test_login_success():
    """Valid credentials should return success."""

def test_login_failure():
    """Invalid credentials should return failure."""

def test_rate_tracking():
    """Engine should track attempts per IP."""

# test_agents.py
def test_red_generates_attack():
    """Red agent should return a valid attack action."""

def test_blue_detects_brute_force():
    """Blue agent should flag >5 req/min as suspicious."""

def test_blue_blocks_critical():
    """Blue should choose 'block' when threat >= 86."""

# test_api.py
def test_get_status():
    """GET /api/status should return valid status."""

def test_start_simulation():
    """POST /api/simulation/start should start the loop."""
```

### Integration Test
```
1. Start simulation via API
2. Wait for 10 cycles
3. Verify attacks are being logged
4. Verify defenses are being triggered
5. Verify dashboard receives WebSocket events
6. Pause simulation
7. Verify state is frozen
8. Reset simulation
9. Verify all data cleared
```

### Manual Testing Checklist
- [ ] Dashboard loads with no errors
- [ ] Start button initiates simulation
- [ ] Live feed shows events in real-time
- [ ] Threat gauge moves appropriately
- [ ] Scoreboard updates correctly
- [ ] Pause freezes all activity
- [ ] Reset clears everything
- [ ] Speed slider changes pace
- [ ] No console errors in browser
- [ ] Responsive layout works on mobile

---

## 15. Success Metrics

| Metric | Target | How We Measure |
|---|---|---|
| **Attack Detection Rate** | >70% of Red attacks detected by Blue | `blue_detections / total_attacks * 100` |
| **Response Time** | <500ms from attack to defense action | Timestamp diff in logs |
| **False Positive Rate** | <15% | `incorrect_blocks / total_blocks * 100` |
| **Demo Stability** | Runs for 10+ minutes without crash | Manual timing |
| **Dashboard Latency** | <200ms WebSocket delay | Network tab inspection |

---

## 16. Risks & How We Handle Them

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| RL too complex for timeline | Can't ship core feature | High | Use rule-based hybrid (already planned) |
| WebSocket reliability | Dashboard shows stale data | Medium | Add reconnection logic + polling fallback |
| Agent balance (Red always wins or Blue always wins) | Demo looks broken | Medium | Tune strategy weights + add randomness |
| SQLite locking under high writes | Data loss or crashes | Low | Use WAL mode + batch writes |
| Browser performance with fast feed | UI freezes | Medium | Limit visible feed items to 100, virtualize if needed |

---

## 17. Future Scope

> These are exciting possibilities, but **not for now**. Document them here so we don't lose the ideas.

1. **Real Reinforcement Learning** — Replace rule-based agents with PPO/DQN agents trained via reward signals
2. **World Model** — Train a predictive model of network behavior for more realistic simulation
3. **Multi-Agent System** — Multiple Reds and Blues with different specializations
4. **Real Traffic Integration** — Plug into actual server logs for real-time defense
5. **Predictive Threat Intelligence** — Forecast attacks before they happen based on patterns
6. **SaaS Product** — Multi-tenant platform with per-customer dashboards
7. **API Marketplace** — Let third-party tools integrate with DefeNet's threat data
8. **Explainable AI** — Natural language explanations of why Blue made each decision
9. **Attack Replay** — Replay historical attack sequences for training and analysis

---

## 18. Glossary

| Term | Definition |
|---|---|
| **Agent Red** | The AI attacker that generates cyber attack strategies |
| **Agent Blue** | The AI defender that detects and blocks attacks |
| **Adversarial Loop** | The continuous cycle of attack → detect → defend → learn |
| **Brute Force** | Attack that rapidly tries many password combinations |
| **Credential Stuffing** | Attack using known leaked username/password pairs |
| **DDoS** | Distributed Denial of Service — overwhelming a system with traffic |
| **MVP** | Minimum Viable Product — the smallest version that demonstrates the concept |
| **RL** | Reinforcement Learning — AI training through reward/punishment signals |
| **Threat Level** | A score (0-100) indicating the current danger level |
| **WAL Mode** | Write-Ahead Logging — an SQLite optimization for concurrent writes |
| **WebSocket** | A protocol for real-time bidirectional communication between server and browser |
| **Zero-Day** | A previously unknown vulnerability with no existing defense |

---

> **Final note:** Build it simple. Build it working. Build it *impressive*. The magic is in the live demo — watching Red and Blue fight in real-time. That's what wins.

— Lead Engineer
