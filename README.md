Custom C2 Beacon (Mini-Project 1)

«Disclaimer: This project is developed strictly for educational and defensive cybersecurity research in an isolated local environment. All communication is restricted to localhost ("127.0.0.1"). It does not target external systems or execute arbitrary shell commands.»

Overview

Custom C2 Beacon is a Python-based Command and Control (C2) simulation that demonstrates how a central server can communicate with registered agents, send predefined tasks, receive periodic check-ins, and manage task execution.

The project explores the architecture and communication patterns commonly associated with C2 infrastructure while keeping the implementation safe, transparent, and restricted to a local lab.

Objectives

- Understand the architecture of Command and Control systems.
- Build a central server using Python and Flask.
- Implement agent registration and heartbeat communication.
- Develop a task queue for controlled task distribution.
- Implement an agent with an explicitly restricted action allowlist.
- Explore authenticated and encrypted communication.
- Understand network traffic monitoring and defensive detection techniques.

Architecture

The project follows a client-server architecture.

                 LOCAL LAB ENVIRONMENT
                    127.0.0.1

              +----------------------+
              |     C2 SERVER        |
              |                      |
              |  Flask REST API      |
              |  Agent Management    |
              |  Task Queue          |
              |  Session Tracking    |
              +----------+-----------+
                         |
                  Local HTTP API
                         |
              +----------v-----------+
              |    BEACON AGENT      |
              |                      |
              |  Agent Registration  |
              |  Heartbeat           |
              |  Task Polling        |
              |  Allowlisted Actions |
              +----------------------+

Components

- "server.py": Flask-based central server responsible for agent registration, heartbeat handling, task creation, and task distribution.
- "agent.py": Planned Python agent responsible for registering with the server, sending periodic heartbeats, receiving tasks, and handling permitted actions.
- "config.py": Planned configuration module for shared project settings.
- "logs/": Directory reserved for session and communication logs.

Repository Structure

custom-c2-beacon/
├── server.py
├── agent.py
├── config.py
├── requirements.txt
├── README.md
└── logs/

Prerequisites

- Python 3.10 or later
- Basic Python knowledge
- Understanding of HTTP and client-server communication
- A local development environment

Installation

Clone the repository:

git clone https://github.com/swaroop-kottamasu-nitr/custom-c2-beacon.git
cd custom-c2-beacon

Create and activate a virtual environment:

python3 -m venv venv

Linux/macOS:

source venv/bin/activate

Windows:

venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Running the Project

1. Start the C2 Server

python server.py

The Flask server runs locally at:

http://127.0.0.1:8000

2. Verify Server Availability

Open another terminal and run:

curl http://127.0.0.1:8000/

Expected response:

{
  "service": "Custom C2 Beacon - Local Lab",
  "status": "running"
}

3. Register a Test Agent

curl -X POST http://127.0.0.1:8000/register \
-H "Content-Type: application/json" \
-d '{"agent_id":"agent-001"}'

4. View Registered Agents

curl http://127.0.0.1:8000/agents

Additional agent functionality will be documented as implementation progresses.

Communication and Task Management

The initial server implementation provides the following API endpoints:

Endpoint| Method| Purpose
"/"| GET| Check server availability
"/register"| POST| Register an agent
"/heartbeat"| POST| Update agent status
"/agents"| GET| List registered agents
"/task"| POST| Create an allowlisted task
"/tasks/<agent_id>"| GET| Retrieve pending tasks

Allowed Actions

The server currently accepts only these predefined task identifiers:

- "get_time"
- "get_hostname"

Arbitrary shell commands are not accepted.

Security Considerations

Security is an important part of this project.

- The server binds exclusively to "127.0.0.1".
- Task identifiers are restricted through an explicit allowlist.
- Arbitrary command execution is not part of the implementation.
- Thread synchronization is used when accessing shared server state.
- Encryption and authenticated communication are planned enhancements, not yet implemented in the initial server.
- This prototype is not intended for production deployment.

Defensive Detection and Monitoring

The project will explore how defenders can identify C2-like communication patterns.

Areas of investigation include:

- Repeated periodic HTTP requests.
- Unusual communication patterns between processes.
- Unexpected network connections.
- Process activity associated with network-connected applications.
- Network traffic inspection using Wireshark or tcpdump.

The goal is to understand how C2 communication can be detected and monitored from a defensive security perspective.

Development Roadmap

- [x] Initial Server: Flask server and REST API setup.
- [x] Agent Management: Agent registration and heartbeat endpoints.
- [x] Task Management: Task creation, queueing, and retrieval.
- [ ] Beacon Agent: Implement the Python client.
- [ ] Communication Security: Add authenticated encrypted communication.
- [ ] Task Handling: Implement allowlisted task execution and result reporting.
- [ ] Logging: Add structured session and task logs.
- [ ] Traffic Analysis: Inspect and document network communication.
- [ ] Final Testing: Verify functionality and review security controls.

Learning Outcomes

By completing this project, the expected learning outcomes include:

- Understanding C2 client-server architecture.
- Working with Python networking and REST APIs.
- Understanding agent registration and heartbeat mechanisms.
- Implementing controlled task distribution.
- Learning the fundamentals of secure communication.
- Recognizing network patterns associated with C2 infrastructure.
- Understanding defensive monitoring and detection techniques.

Author

Swaroop Kottamasu

NIT Rourkela | Computer Science and Engineering

---
