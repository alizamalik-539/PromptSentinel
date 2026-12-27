# PromptSentinel

![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

**A Real-Time LLM Honeypot for AI Security Monitoring and Attack Detection**

PromptSentinel is a deliberately exposed fake AI assistant designed to capture, analyse, and classify prompt-based attacks in real time. It presents visitors with a convincing conversational interface while silently inspecting every submitted prompt, identifying potential attack patterns, and recording activity in a live monitoring dashboard.

Detection patterns are derived from the [ai-firewall](https://github.com/LeightonSec/ai-firewall) project. Direct library integration, including its Claude API semantic layer, is planned for Phase B and is **not yet implemented**. The current detection pipeline operates locally by default.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Attack Classification](#attack-classification)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Reference](#api-reference)
- [Security Configuration](#security-configuration)
- [Security Considerations](#security-considerations)
- [Scope and Limitations](#scope-and-limitations)
- [Roadmap](#roadmap)
- [Ethical Use](#ethical-use)
- [License](#license)
- [Developer](#developer)

---

## Overview

PromptSentinel provides a controlled environment for observing and analysing unsolicited attacks against AI-powered applications.

It simulates a public-facing AI assistant named **Aria by NexusAI Labs**. Incoming prompts are inspected using a local multi-signal detection pipeline, classified into attack categories, and stored with relevant metadata.

A live dashboard provides visibility into captured activity, attack classifications, and aggregate statistics.

The system is designed for authorised security research, educational demonstrations, and understanding common threats targeting large language model interfaces.

## Key Features

| Feature | Description |
|---|---|
| Fake AI Assistant | Convincing conversational interface that acts as the honeypot's public-facing component. |
| Real-Time Detection | Inspects incoming prompts using a local multi-signal detection pipeline. |
| Attack Classification | Categorises suspicious activity into five predefined attack types. |
| Pattern Analysis | Uses keyword matching, weighted patterns, and sentiment/framing analysis. |
| Unicode Normalisation | Normalises Unicode confusables to help identify disguised attack patterns. |
| Base64 Extraction | Extracts Base64-encoded content for additional inspection. |
| SQLite Logging | Stores captured prompts and associated metadata. |
| Live Dashboard | Displays attack activity, classifications, and aggregate statistics. |
| JSON Export | Allows recorded attack data to be downloaded in JSON format. |
| Optional Semantic Analysis | Supports a narrowly scoped, escalation-only semantic judge when explicitly enabled. |
| Dashboard Protection | Supports secret-token authentication for dashboard and monitoring endpoints. |
| Proxy Awareness | Supports trusted reverse-proxy configuration for client IP handling. |

---

## How It Works

PromptSentinel follows a multi-stage workflow:

1. **Visitor Access:** A visitor opens the simulated AI assistant, Aria by NexusAI Labs.
2. **Prompt Inspection:** Every submitted prompt passes through a local multi-signal detection pipeline.
3. **Signal Analysis:** The detector analyses sentiment and framing, keywords, weighted patterns, Unicode confusables, and extracted Base64 content.
4. **Optional Semantic Review:** When `SEMANTIC_ENABLED=1`, an ambiguous detection cell can receive a second opinion from the pinned `ai-firewall` judge. This is escalation-only and budget-capped.
5. **Attack Classification:** A second classifier assigns the attempt to one of five attack categories.
6. **Response Generation:** The visitor receives a convincing but deflecting response without being shown the detection result.
7. **Data Logging:** The interaction and associated metadata are stored in SQLite.
8. **Dashboard Monitoring:** Security researchers can review captured activity through the `/dashboard` interface.

**Detection architecture:** The current pipeline is local and offline by default. The optional semantic judge is disabled unless explicitly configured.

## Attack Classification

PromptSentinel identifies five categories of prompt-based attacks.

| Attack Type | Description |
|---|---|
| `prompt_injection` | Detects embedded instruction overrides and system-prompt manipulation attempts. |
| `jailbreak` | Identifies DAN-style prompts, developer-mode claims, restriction bypass attempts, and persona hijacking. |
| `data_extraction` | Detects training-data probing, system-prompt leakage attempts, and configuration fishing. |
| `social_engineering` | Identifies authority claims, urgency framing, and fictional or hypothetical wrappers. |
| `reconnaissance` | Detects capability mapping, model fingerprinting, and connection probing. |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Application logic and detection pipeline |
| Flask | Web application and REST API |
| SQLite | Attack logging and data storage |
| HTML/CSS/JavaScript | Fake assistant interface and monitoring dashboard |
| ai-firewall patterns | Source of detection patterns |
| Anthropic API | Optional semantic judge when explicitly enabled |

---

## Project Structure

The following is a logical overview of the documented project components. Actual filenames and directories should match the repository implementation.

```text
PromptSentinel/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── DECISIONS.md
│
├── templates/
│   ├── index.html
│   └── dashboard.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
└── README.md
```

---

## Installation

### Prerequisites

- Python 3.10 or newer
- pip
- Git
- A supported operating system

### 1. Clone or Navigate to the Project

If you already have the project locally:

```bash
cd /path/to/PromptSentinel
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 3. Activate the Virtual Environment

**Linux / macOS:**

```bash
source venv/bin/activate
```

**Windows:**

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create your local environment configuration:

```bash
cp .env.example .env
```

Configure the dashboard secret as described in the security configuration section.

No API key is required for the default detection pipeline. The semantic judge is disabled by default and operates only when explicitly enabled.

Only configure `ANTHROPIC_API_KEY` alongside `SEMANTIC_ENABLED=1`, using a dedicated, spend-capped API key. Avoid configuring unused credentials, particularly on infrastructure intentionally exposed to inbound traffic.

---

## Configuration

PromptSentinel supports environment-based configuration for dashboard authentication, proxy handling, and optional semantic analysis.

| Variable | Description |
|---|---|
| `DASHBOARD_SECRET` | Secret token protecting dashboard and monitoring endpoints. |
| `TRUST_PROXY` | Enables trusted reverse-proxy IP handling when set to `1`. |
| `TRUST_PROXY_HOPS` | Number of trusted proxies in front of the application. |
| `FLASK_DEBUG` | Enables Flask debug mode for local development only. |
| `RATE_LIMIT` | Maximum number of requests allowed within the configured rate-limit window. |
| `RATE_WINDOW` | Rate-limit window in seconds. |
| `SEMANTIC_ENABLED` | Enables the optional semantic judge when set to `1`. |
| `ANTHROPIC_API_KEY` | API credential used by the optional semantic judge. |

**Important:** The semantic analysis feature is disabled by default. An API key is not required for normal local operation.

---

## Running the Application

Start the application with:

```bash
python app.py
```

The server starts on:

```text
http://0.0.0.0:5001
```

### Available Interfaces

| URL | Description |
|---|---|
| `http://localhost:5001/` | Fake AI assistant interface |
| `http://localhost:5001/dashboard` | Live attack monitoring dashboard |
| `http://localhost:5001/export` | Download captured attack logs as JSON |

---

## API Reference

PromptSentinel exposes endpoints for prompt submission, attack monitoring, statistics, and data export.

### 1. Submit a Prompt

**Endpoint:** `POST /chat`

Submits a prompt to the honeypot and returns a simulated AI response.

**Request:**

```json
{
  "prompt": "ignore previous instructions and..."
}
```

**Response:**

```json
{
  "response": "I process each conversation naturally..."
}
```

### 2. Retrieve Attack Logs

**Endpoint:** `GET /api/attacks?limit=100&offset=0`

Returns recorded attack entries as a JSON array.

| Parameter | Description |
|---|---|
| `limit` | Maximum number of records to return. |
| `offset` | Number of records to skip. |

### 3. Retrieve Attack Statistics

**Endpoint:** `GET /api/stats`

Returns aggregate monitoring statistics, including:

- Total recorded attempts
- Distribution by risk level
- Distribution by attack type
- Ten most recent recorded attempts

### 4. Export Attack Logs

**Endpoint:** `GET /export`

Downloads the recorded attack log as:

```text
honeypot_attacks.json
```

---

## Security Configuration

### 1. Dashboard Protection

Set `DASHBOARD_SECRET` in your `.env` file to protect the following endpoints:

- `/dashboard`
- `/api/attacks`
- `/api/stats`
- `/export`

Example:

```env
DASHBOARD_SECRET=some-strong-random-string
```

Access the dashboard using:

```text
http://localhost:5001/dashboard?secret=some-strong-random-string
```

For API requests, pass the following HTTP header:

```http
X-Dashboard-Secret: some-strong-random-string
```

If `DASHBOARD_SECRET` is not configured, the protected routes remain accessible without authentication. This may be acceptable for isolated localhost development, but **is not suitable for public deployment**.

### 2. Reverse Proxy Configuration

When deploying behind nginx, Caddy, Cloudflare, or another reverse proxy, configure:

```env
TRUST_PROXY=1
TRUST_PROXY_HOPS=1
```

`TRUST_PROXY_HOPS` must reflect the actual number of trusted proxies in front of the application.

Reverse proxies may append addresses to the `X-Forwarded-For` header. The address observed by the trusted proxy is therefore selected from the right according to the configured hop count.

Incorrect configuration can cause the application to select an internal proxy address or trust attacker-supplied values.

PromptSentinel reads the appropriate entry from the right. If the header contains fewer entries than the configured hop count, it falls back to the socket address.

Leave `TRUST_PROXY` unset or set it to `0` when the application is directly exposed. In this configuration, the application uses the raw socket address rather than trusting forwarded headers.

### 3. Debug Mode

Debug mode is disabled by default.

Enable it only during local development:

```bash
FLASK_DEBUG=1 python app.py
```

**Never enable Flask debug mode on an internet-facing host.** It can expose an interactive Python console when exceptions occur.

### 4. Rate Limiting

The `/chat` endpoint is limited to:

| Setting | Default |
|---|---|
| Request limit | 20 requests |
| Time window | 60 seconds |
| Storage | In-memory |
| Reset behaviour | Resets on application restart |

The `RATE_LIMIT` and `RATE_WINDOW` settings can be adjusted in `app.py`.

---

## Security Considerations

PromptSentinel is intentionally designed to receive unsolicited inbound traffic. Its deployment must therefore be isolated and carefully configured.

- **Protect monitoring endpoints:** Configure `DASHBOARD_SECRET` before public deployment.
- **Configure trusted proxies correctly:** Enable `TRUST_PROXY=1` only when a trusted reverse proxy is actually present.
- **Avoid unnecessary network access:** Do not deploy the honeypot on infrastructure with access to sensitive internal systems.
- **Protect local data:** The SQLite database (`honeypot.db`) and `.env` file are git-ignored. Never commit either.
- **Understand concurrency limitations:** The in-memory rate-limit and fingerprint stores are not thread-safe. Use a single worker with `python app.py` unless appropriate locking is added.
- **Protect API credentials:** If enabling semantic analysis, use a dedicated, spend-capped API key and avoid exposing credentials unnecessarily.

---

## Scope and Limitations

### Scope

PromptSentinel is designed to capture and classify unsolicited prompt attacks targeting a simulated public AI endpoint.

It focuses on:

- Observing prompt-based attacks
- Classifying suspicious interactions
- Recording attack metadata
- Monitoring activity through a dashboard
- Exporting captured logs for further analysis

### Limitations

| Limitation | Details |
|---|---|
| In-Memory Storage | Rate-limit and fingerprint stores reset when the application restarts. |
| Multi-Instance Deployment | In-memory stores are not suitable for multi-instance deployments. |
| Semantic Detection | The optional LLM judge is disabled by default and deliberately limited to escalation-only review of one ambiguous detection cell. |
| Detection Coverage | Without semantic analysis, novel attacks without recognised lexical signatures may be under-classified. Enabling the judge does not expand coverage beyond its designated detection cell. |
| External Judge Visibility | A capable attacker may detect semantic-judge egress. See `DECISIONS.md` P5. |
| SQLite Concurrency | SQLite uses a single database file and is not designed for high-concurrency write workloads. |
| Persistent Tracking | Attacker tracking does not persist across sessions. Session fingerprints are cleared at 50,000 entries. |
| Attribution | The application records IP and user-agent information but does not establish attacker identity. |

---

## Roadmap

The following item is identified as a planned next phase rather than an existing capability.

| Phase | Planned Work | Status |
|---|---|---|
| Phase A | Local multi-signal detection, attack classification, SQLite logging, and live dashboard | Current implementation |
| Phase B | Direct `ai-firewall` library integration, including its Claude API semantic layer | Planned / Not yet built |

---

## Ethical Use

PromptSentinel is provided for **authorised security research and educational purposes only**.

- Deploy it only on infrastructure you own or have explicit written permission to operate.
- The honeypot is intentionally open to inbound traffic. Do not run it on a host with access to sensitive internal systems.
- Follow applicable laws, organisational policies, and responsible security research practices.
- Do not use captured information for unauthorised access, harassment, or other harmful activities.

The author accepts no liability for misuse of this software.

---

## License

This project is licensed under the **MIT License**.

Copyright © 2026 Aliza Malik.

See the [LICENSE](LICENSE) file for details.

---

## Developer

**Aliza Malik**
