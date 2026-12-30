# Custom C2 Beacon (Mini-Project 1)

> **Scope:** This is a local-only educational simulation intended to run on `127.0.0.1`.
> It uses a small set of predefined harmless task identifiers. It does not implement
> stealth, persistence, arbitrary shell-command execution, or detection evasion.

## Overview

Custom C2 Beacon is a Python client-server project for learning how command-and-control
communication can be structured and how defenders can monitor it.

The current milestone implements the Flask server component. The server can register
agents, receive heartbeat messages, queue a limited set of approved tasks, and provide
pending tasks to a registered agent.

The agent component, encrypted communication, task-result reporting, and traffic-analysis
features are not yet implemented. This README separates current functionality from
planned work.

## Project Goals

- Understand a basic client-server check-in workflow.
- Track registered agents and their last check-in time.
- Queue only explicitly allowlisted, harmless tasks.
- Learn how task requests and responses can be represented using JSON.
- Build toward visible logging and defensive traffic analysis.
- Keep all testing inside a local lab environment.

## Current Architecture

At this stage, the project contains a Flask server that exposes a small HTTP API.

```text
                 Local machine
        ┌──────────────────────────┐
        │                          │
        │  Test client / future    │
        │  local agent             │
        │          │               │
        │          │ HTTP + JSON   │
        │          ▼               │
        │  ┌───────────────────┐   │
        │  │    server.py      │   │
        │  │   Flask server    │   │
        │  └─────────┬─────────┘   │
        │            │             │
        │     In-memory state      │
        │     - agents             │
        │     - tasks              │
        │                          │
        └──────────────────────────┘
                 127.0.0.1:8000
```

### Current server endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Returns service name and status. |
| `POST` | `/register` | Registers an agent using an `agent_id`. |
| `POST` | `/heartbeat` | Updates the last-seen time for a registered agent. |
| `GET` | `/tasks/<agent_id>` | Returns pending tasks assigned to that agent and marks them as sent. |
| `POST` | `/task` | Queues an approved task for a registered agent. |
| `GET` | `/agents` | Lists registered agents and their current status. |

## Current Task Allowlist

The server currently accepts only these task names:

- `get_time`
- `get_hostname`

These are task identifiers, not arbitrary shell commands. The current server queues tasks;
an agent that performs them has not yet been added.

Any task name outside the allowlist is rejected.

## Repository Structure

The confirmed current files are:

```text
custom-c2-beacon/
├── server.py
└── README.txt
```

Update this section as additional files are actually created. The agent, configuration,
logging, and cryptography modules are planned components and are not represented as
implemented here.

## Requirements

- Python 3
- Flask

Install Flask in your active virtual environment:

```bash
pip install flask
```

## Running the Server

From the project directory, run:

```bash
python server.py
```

The server listens on:

```text
http://127.0.0.1:8000
```

It is bound to the loopback interface and is intended for local testing only.

## Testing the Current API

Keep the server running in one terminal. Run the following commands in another terminal.

### 1. Check the server status

```bash
curl http://127.0.0.1:8000/
```

### 2. Register a test agent

```bash
curl -X POST http://127.0.0.1:8000/register \
  -H "Content-Type: application/json" \
  -d '{"agent_id":"agent-001"}'
```

### 3. List registered agents

```bash
curl http://127.0.0.1:8000/agents
```

### 4. Queue an approved task

```bash
curl -X POST http://127.0.0.1:8000/task \
  -H "Content-Type: application/json" \
  -d '{"agent_id":"agent-001","action":"get_time"}'
```

You can also use `get_hostname` as the action.

### 5. Retrieve queued tasks

```bash
curl http://127.0.0.1:8000/tasks/agent-001
```

### 6. Send a heartbeat

```bash
curl -X POST http://127.0.0.1:8000/heartbeat \
  -H "Content-Type: application/json" \
  -d '{"agent_id":"agent-001"}'
```

The server stores agent and task information in memory. Restarting the server clears this
state.

## Communication Workflow

The server-side workflow currently supported is:

1. A client registers an agent ID through `/register`.
2. The server records the agent and its last-seen timestamp.
3. A client can send a heartbeat through `/heartbeat`.
4. A task can be queued for a registered agent through `/task`.
5. The agent-specific `/tasks/<agent_id>` endpoint returns pending tasks and marks them
   as sent.

A working beacon agent and task-result callback are future implementation steps.

## Encryption

Encrypted communication is a planned project milestone, not part of the current server
implementation.

When this feature is added, document the actual cryptographic design and key-handling
approach. Do not describe encryption as implemented until it has been added and tested.

## Logging and Monitoring

The current server keeps agent and task state in memory. Persistent application logs and
network-traffic analysis have not yet been implemented.

Planned defensive observations include:

- Agent registration and heartbeat frequency.
- Repeated requests to task-polling endpoints.
- Unusual request timing or volume.
- Task identifiers and task status transitions.
- Connections made by the local test process.

## Defensive Detection and Mitigation

Command-and-control-style communication can be investigated defensively by monitoring:

- Repeated periodic check-ins from a process.
- Unexpected outbound connections.
- Unusual request timing, size, or frequency.
- Processes that make unexpected network connections.
- Endpoint process-creation and network-connection telemetry.

Useful defensive practices include network segmentation, restrictive egress rules,
least-privilege execution, application allowlisting, and reviewing endpoint/network logs.

## Safety and Limitations

- Run the lab only on systems you own or are authorized to test.
- Keep the server bound to `127.0.0.1` for this local exercise.
- Use only the predefined harmless task identifiers.
- Do not add arbitrary command execution, persistence, credential collection, or stealth
  behavior.
- The current server has no authentication or encryption and is not suitable for exposure
  to a network.
- Agent state and queued tasks are stored in memory and are lost when the server stops.

## Project Status

### Implemented in the current server code

- [x] Flask server bound to `127.0.0.1:8000`.
- [x] Basic service-status endpoint.
- [x] Agent registration.
- [x] Agent heartbeat handling.
- [x] In-memory agent and task tracking.
- [x] Task allowlist containing `get_time` and `get_hostname`.
- [x] Task queueing and retrieval endpoints.

### Planned

- [ ] Implement a local agent that performs only the approved harmless tasks.
- [ ] Add a task-result submission endpoint.
- [ ] Add structured application logging.
- [ ] Add authenticated communication.
- [ ] Add and test an appropriate encryption design.
- [ ] Create an architecture diagram based on the final implementation.
- [ ] Capture and inspect local lab traffic for defensive analysis.
- [ ] Complete a final security and functionality review.

## Disclaimer

This repository is for educational use in a controlled local environment. It is not
intended for deployment against third-party systems or for unauthorized access.
