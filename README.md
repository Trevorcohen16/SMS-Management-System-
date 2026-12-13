<!--
  SMS Management System
  README accent palette: deep navy #0B1F3A, primary blue #2563EB,
  electric blue #38BDF8, and light blue #DBEAFE.
-->

<div align="center">

  <h1>SMS Management System</h1>
  <p><strong>A Flask-based SMS workflow dashboard with a simulated message-processing engine.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.8%2B-2563EB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Flask-Web%20Application-1D4ED8?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
    <img src="https://img.shields.io/badge/Status-Development-0EA5E9?style=for-the-badge" alt="Development status">
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#features">Features</a> ·
    <a href="#getting-started">Getting started</a> ·
    <a href="#project-structure">Project structure</a> ·
    <a href="#current-limitations">Limitations</a>
  </p>

</div>

---

## Overview

SMS Management System is a Python application built with Flask. It provides a browser-based dashboard for starting and stopping a background SMS-processing loop, viewing activity logs, and retrieving sent/received event totals.

**Important:** The current processor is a simulation. It generates sample incoming messages and mock replies; it does not currently communicate with a physical GSM modem or send real SMS messages. The response generator is also a local mock, not a live Gemini API integration.

## Features

- **Flask dashboard** — a web entry point for controlling the processor.
- **Start and stop controls** — starts and stops the background processing thread.
- **Activity logs** — keeps the latest 100 log entries in memory.
- **Event totals** — exposes sent and received event counts for dashboard visualisation.
- **Simulated message workflow** — creates sample incoming messages, generates mock replies, and records events.
- **Configurable modem fields** — the start endpoint accepts a port and baud rate, although these values are not yet used to connect to a modem.

## Technology

| Component | Technology |
| --- | --- |
| Backend | Python, Flask |
| Background processing | Python threading |
| Event/log storage | In-memory collections |
| Response generation | Local mock function in `gemini_api.py` |
| Frontend | Flask template (dashboard implementation is currently incomplete) |

## Getting started

### Requirements

- Python 3.8 or later
- pip
- Git

A GSM modem and SIM card are **not required** to run the current simulation.

### 1. Clone the repository

```bash
git clone https://github.com/Trevorcohen16/SMS-Management-System-.git
cd SMS-Management-System-
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the dependency

The repository currently does not include a `requirements.txt` file. Install Flask directly:

```bash
python -m pip install Flask
```

### 4. Run the application

```bash
python app.py
```

The application is configured to listen on port **8050**. Open:

```text
http://127.0.0.1:8050
```

## How it works

1. The Flask application serves the dashboard from the `/` route.
2. A client can send a POST request to `/start` to start the processor.
3. The processor runs in a background thread and creates a sample incoming SMS.
4. The response function returns a mock reply, and the processor records sent/received events.
5. The processor repeats the simulation approximately every 10 seconds.
6. A POST request to `/stop` stops the background thread.

### Available endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Render the dashboard |
| POST | `/start` | Start processing; accepts optional `port` and `baud` form fields |
| POST | `/stop` | Stop processing |
| GET | `/update_logs` | Return the current in-memory log entries |
| GET | `/update_events` | Return sent and received event totals |

## Project structure

```text
SMS-Management-System-/
├── app.py             # Flask application and HTTP routes
├── sms_processor.py   # Background message-processing simulation
├── gemini_api.py      # Mock response-generation function
├── templates/
│   └── index.html     # Dashboard template (currently empty)
└── static/
    └── style.css      # Stylesheet (currently empty)
```

## Configuration

The `/start` endpoint accepts these optional form fields:

| Field | Default | Description |
| --- | --- | --- |
| `port` | `COM3` | Placeholder for a future modem connection |
| `baud` | `9600` | Placeholder baud-rate value |

These settings are currently stored on the processor object but are not used by the simulation to establish a hardware connection.

## Current limitations and next steps

The repository is an early prototype. Before presenting it as a production SMS gateway, the following work is recommended:

- [ ] Build the dashboard template and styles; the current template and stylesheet are empty.
- [ ] Add a real GSM-modem integration and validate supported modem models and AT commands.
- [ ] Replace the mock response function with a properly configured AI/API integration, if AI-generated replies are intended.
- [ ] Add persistent storage for messages, delivery states, contacts, and event history.
- [ ] Add input validation, authentication, authorisation, and CSRF protection for dashboard actions.
- [ ] Add safe lifecycle handling and concurrency protection for the background worker and shared logs/events.
- [ ] Disable Flask debug mode and avoid exposing the development server directly to the public internet.
- [ ] Add automated tests, dependency pinning, and a `requirements.txt` file.
- [ ] Add setup instructions for supported operating systems and modem drivers once hardware integration exists.

## Troubleshooting

**The application cannot import Flask**

Activate your virtual environment and run:

```bash
python -m pip install Flask
```

**Port 8050 is already in use**

Stop the other process using the port, or change the port in the `app.run(...)` configuration in `app.py`.

**No real SMS messages are being sent**

That is expected in the current version. The processor uses sample messages and mock responses; hardware-based sending and receiving have not yet been implemented.

## Contributing

Contributions are welcome. A useful contribution workflow is:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-change`.
3. Make and test your changes.
4. Commit your work: `git commit -m "Describe your change"`.
5. Push the branch and open a pull request.

## License

No license file is currently present in the repository. Add a `LICENSE` file and update this section before describing the project as open source or specifying reuse permissions.

---

<div align="center">
  <sub>Built with Python and Flask · Blue documentation theme</sub>
</div>
