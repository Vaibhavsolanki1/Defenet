<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<h1 align="center">🛡️ DefeNet</h1>
<h3 align="center">AI-Powered Adversarial Cyber Defense System</h3>

<p align="center">
  <em>Where an AI attacker and AI defender fight each other — so your defenses evolve faster than the threats.</em>
</p>

---

## 🧠 What is DefeNet?

**DefeNet** is a cybersecurity platform that uses **adversarial AI** to continuously improve threat detection and response. Instead of relying on static rules that break against novel attacks, DefeNet runs two competing AI agents:

| Agent | Role | Objective |
|:---:|---|---|
| 🔴 **Agent Red** | Attacker | Generate and execute diverse cyber attack strategies |
| 🔵 **Agent Blue** | Defender | Detect threats, analyze patterns, and trigger countermeasures |

These agents operate in a **continuous adversarial loop** — Red attacks, Blue defends, both learn, and the system gets smarter over time. A real-time dashboard lets you watch the battle unfold live.

---

## ✨ Key Features

- **🎯 Dual AI Agents** — Adversarial attacker vs. defender in constant competition
- **⚡ Real-Time Dashboard** — Watch attacks and defenses happen live with WebSocket updates
- **📊 Threat Level Gauge** — Visual indicator from SAFE to CRITICAL
- **🧾 Attack & Defense Logs** — Full history of every event with timestamps
- **🏆 Scoreboard** — Track Red vs Blue win rates
- **🔒 Automated Response** — IP blocking, rate limiting, and admin alerts
- **🎛️ Simulation Controls** — Start, pause, reset, and adjust speed
- **🗄️ Knowledge Base** — SQLite-powered storage of attack patterns and defense strategies

---

## 🏗️ Architecture

```
                    ┌─────────────────┐
                    │   Dashboard     │
                    │   (Frontend)    │
                    └────────┬────────┘
                             │ WebSocket + REST
                    ┌────────▼────────┐
                    │   FastAPI       │
                    │   Backend       │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼───┐  ┌──────▼──────┐  ┌───▼────────┐
     │ Agent Red  │  │  Decision   │  │ Agent Blue │
     │ (Attacker) │  │  Engine     │  │ (Defender) │
     └────────┬───┘  └──────┬──────┘  └───┬────────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼───┐  ┌──────▼──────┐  ┌───▼────────┐
     │ Simulation │  │ Knowledge   │  │ Response   │
     │ Engine     │  │ Base        │  │ System     │
     └────────────┘  └─────────────┘  └────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.11 or higher
- pip (Python package manager)
- A modern web browser (Chrome, Firefox, Edge)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/defenet.git
cd defenet
```

### 2. Set Up Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
# Start the backend server
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

### 5. Open the Dashboard

Navigate to: **http://localhost:8000**

Click **"▶ Start Simulation"** and watch the AI battle begin! 🎉

---

## 📁 Project Structure

```
Defenet/
├── backend/
│   ├── main.py                  # FastAPI app entry point
│   ├── config.py                # Constants and configuration
│   ├── simulation/
│   │   └── engine.py            # Virtual target system
│   ├── agents/
│   │   ├── red_agent.py         # AI Attacker
│   │   └── blue_agent.py        # AI Defender
│   ├── knowledge/
│   │   └── database.py          # SQLite knowledge base
│   ├── engine/
│   │   └── decision_engine.py   # Adversarial loop orchestrator
│   ├── response/
│   │   └── response_system.py   # Automated threat response
│   └── api/
│       └── routes.py            # REST API + WebSocket endpoints
├── frontend/
│   ├── index.html               # Dashboard page
│   ├── logs.html                # Detailed logs page
│   ├── css/
│   │   └── styles.css           # Design system + all styles
│   └── js/
│       ├── app.js               # Main application logic
│       ├── websocket.js         # Real-time connection manager
│       └── components/
│           ├── threat-gauge.js  # Threat level visualization
│           ├── live-feed.js     # Live event feed
│           ├── scoreboard.js    # Red vs Blue scores
│           └── action-table.js  # Event history table
├── data/
│   └── defenet.db               # SQLite database (auto-created)
├── tests/
│   ├── test_simulation.py
│   ├── test_agents.py
│   └── test_api.py
├── requirements.txt
├── README.md
└── PRD.md
```

---

## 🔌 API Reference

### REST Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/status` | Get system status (running/paused/stopped) |
| `GET` | `/api/state` | Get current simulation state |
| `GET` | `/api/attacks` | Get recent attack events |
| `GET` | `/api/defenses` | Get recent defense actions |
| `GET` | `/api/stats` | Get aggregate statistics |
| `GET` | `/api/scoreboard` | Get Red vs Blue scores |
| `POST` | `/api/simulation/start` | Start the simulation |
| `POST` | `/api/simulation/pause` | Pause the simulation |
| `POST` | `/api/simulation/reset` | Reset all data |
| `POST` | `/api/simulation/speed` | Set simulation speed |

### WebSocket

```
ws://localhost:8000/ws/live
```

Receives real-time events:
```json
{
  "type": "attack | defense | state_update | alert",
  "timestamp": "2026-04-11T19:00:00Z",
  "data": { ... }
}
```

---

## 🎨 Screenshots

> *Screenshots will be added once the dashboard is complete.*

| Dashboard | Attack in Progress | Threat Critical |
|---|---|---|
| 🖼️ Coming soon | 🖼️ Coming soon | 🖼️ Coming soon |

---

## 🧪 Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run specific test file
python -m pytest tests/test_agents.py -v

# Run with coverage
python -m pytest tests/ --cov=backend --cov-report=html
```

---

## 🤖 How the AI Agents Work

### Agent Red (Attacker)

Agent Red cycles through **5 attack strategies**, selecting them based on a weighted probability system:

| Strategy | Description | Initial Weight |
|---|---|---|
| **Brute Force** | Rapid-fire login attempts with common passwords | 0.25 |
| **Credential Stuffing** | Uses known leaked username/password combos | 0.20 |
| **Distributed** | Same attack spread across multiple IPs | 0.20 |
| **Slow & Low** | One attempt every 30s to avoid detection | 0.20 |
| **Burst + Pause** | 10 rapid attempts, wait 2 min, repeat | 0.15 |

If an attack **succeeds** (undetected), its weight **increases**. If it **fails** (detected), its weight **decreases**. This creates adaptive behavior without the complexity of full reinforcement learning.

### Agent Blue (Defender)

Agent Blue uses a **multi-factor scoring system** to evaluate threats:

| Factor | What It Checks | Max Score |
|---|---|---|
| **Rate Check** | Requests per minute from same IP | 30 |
| **Failure Rate** | % of failed logins from same IP | 30 |
| **Pattern Match** | Known attack signatures | 20 |
| **Anomaly Score** | Deviation from baseline traffic | 20 |

**Combined threat score determines the response:**

| Score | Level | Response |
|:---:|---|---|
| 0-30 | 🟢 SAFE | Continue monitoring |
| 31-60 | 🟡 SUSPICIOUS | Log + increase monitoring |
| 61-85 | 🟠 THREAT | Rate limit the IP |
| 86-100 | 🔴 CRITICAL | Block IP + alert admin |

---

## ⚙️ Configuration

Key settings can be modified in `backend/config.py`:

```python
# Simulation
SIMULATION_CYCLE_INTERVAL = 2        # Seconds between cycles
MAX_LOGIN_ATTEMPTS = 5               # Before flagging
LOCKOUT_DURATION = 300               # Seconds

# Agent Red
RED_INITIAL_STRATEGIES = 5           # Number of attack strategies
RED_WEIGHT_INCREASE = 0.05           # On successful attack
RED_WEIGHT_DECREASE = 0.03           # On detected attack

# Agent Blue
BLUE_RATE_THRESHOLD = 5              # Requests/min to flag
BLUE_FAILURE_THRESHOLD = 0.8         # 80% failure rate
BLUE_THREAT_LEVELS = {
    "safe": (0, 30),
    "suspicious": (31, 60),
    "threat": (61, 85),
    "critical": (86, 100)
}

# Database
DB_PATH = "data/defenet.db"
```

---

## 🤝 Contributing

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature`
3. **Commit** with clear messages: `git commit -m "[module] description"`
4. **Push** to your branch: `git push origin feature/your-feature`
5. **Open** a Pull Request

### Commit Message Convention

```
[module] description

Examples:
  [red-agent] add credential stuffing strategy
  [dashboard] implement threat gauge animation
  [api] add WebSocket reconnection logic
  [database] switch to WAL mode for better concurrency
```

### Code Standards

- **Python**: PEP 8, type hints required, format with `black`
- **JavaScript**: `const`/`let` only, template literals, no `var`
- **CSS**: BEM naming (`.component__element--modifier`)

---

## 📋 Requirements

```
fastapi>=0.104.0
uvicorn[standard]>=0.24.0
websockets>=12.0
aiosqlite>=0.19.0
numpy>=1.26.0
pydantic>=2.5.0
python-multipart>=0.0.6
pytest>=7.4.0
pytest-asyncio>=0.23.0
httpx>=0.25.0
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Inspired by adversarial machine learning research and red team/blue team cybersecurity exercises
- Built with [FastAPI](https://fastapi.tiangolo.com/), [SQLite](https://sqlite.org/), and vanilla JavaScript

---

<p align="center">
  <strong>Built with ⚔️ by the DefeNet Team</strong>
  <br>
  <em>"The best defense is an offense that never stops learning."</em>
</p>
