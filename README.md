# Port Forwarding Server/Client

A configurable TCP port forwarder written in Python. It listens on one or more source host/port pairs and relays traffic to matching destination host/port pairs, so connections to a local port are transparently forwarded to another address. Built as a BCIT networking assignment.

## Features

- **Multiple forwarding rules** — reads a list of source → destination mappings from a config file.
- **Concurrent connections** — handles each forwarded connection on its own thread.
- **Simple GUI** — a Tkinter window to start the forwarder and view activity.
- **Companion client/edge server** — included scripts for testing the forwarder end to end.

## Project structure

| File | Purpose |
|---|---|
| `portforwarder.py` | Main forwarder with a Tkinter interface |
| `Client.py` | Test client |
| `Edgeserver.py` | Test destination server |
| `config.txt` | Forwarding rules, one `srcIP:srcPort, destIP:destPort` per line |
| `DesignWork.docx`, `Testing.docx`, `READ ME & HOW TO.docx` | Original assignment design and test documentation |

## Configuration

`config.txt` holds one rule per line:

```
127.0.0.1:8006, 127.0.0.1:8005
```

Traffic arriving on the source address is forwarded to the destination address.

## Usage

> **Note:** This project targets **Python 2** (it uses `Tkinter`, `thread`, and Python 2 syntax). Run it with a Python 2 interpreter.

```bash
python portforwarder.py
```

## Status

Archived BCIT coursework, kept for reference.
