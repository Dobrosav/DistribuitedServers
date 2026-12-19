# Distributed Servers

A **distributed systems project** implementing a multi-tier client-server architecture with a central coordination server. Built as academic coursework for **Distributed Systems (KDP)** at the University of Belgrade, Faculty of Electrical Engineering (ETF).

## Overview

This project demonstrates a **three-layer distributed architecture**:

1. **Central Server** - Coordinates multiple regional servers, manages global state
2. **Regional Servers** - Handle client connections, chat rooms, and local operations
3. **Clients** - GUI-based clients connecting to regional servers with chat functionality

## Features

- **Multi-Server Architecture**: Central + Regional server topology
- **Real-time Chat**: Client-to-client messaging via regional servers
- **User Authentication**: Login/registration with central coordination
- **Server GUI**: Monitoring interfaces for both central and regional servers
- **Thread-per-Client Model**: Concurrent connection handling
- **Custom Protocol**: Text-based messaging over TCP sockets
- **Logging**: Centralized logging across all components

## Tech Stack

- **Language**: Java (JDK 8+)
- **Networking**: Java Sockets (TCP)
- **Concurrency**: Thread-per-client model
- **GUI**: Java Swing
- **Build**: Standard Java compilation (no Maven/Gradle)
- **Documentation**: Academic report (`kdp.docx`)

## Project Structure

```
DistribuitedServers/
├── src/
│   └── rs/bg/ac/etf/kdp/vd180005/
│       ├── common/                     # Shared classes
│       │   ├── AbstractServer.java
│       │   ├── AbstractServerThread.java
│       │   ├── MyLogger.java
│       │   ├── ServerInfo.java
│       │   └── StreamOperations.java
│       ├── centralserver/              # Central coordination server
│       │   ├── CentralServer.java
│       │   ├── CentralServerThread.java
│       │   └── CentralServerGUI.java
│       ├── server/                     # Regional server
│       │   ├── Server.java
│       │   ├── ServerThread.java
│       │   ├── ClientHandler.java
│       │   ├── ChatServer.java
│       │   └── ServerGUI.java
│       ├── client/                     # Client application
│       │   ├── Client.java
│       │   ├── App.java
│       │   ├── ClientChat.java
│       │   ├── ClientGUI.java
│       │   └── ClientLogin.java
│       └── purgers/                    # Maintenance utilities
│           ├── Purger.java
│           └── PurgeRequestHandler.java
├── users.csv                           # User database (simple)
├── vlcj-4.7.1/                         # VLCJ library (media)
├── kdp.docx                            # Academic documentation (Serbian)
└── README.md
```

## Architecture

```
┌─────────────┐
│  Central    │◄────┐
│  Server     │     │ Coordination
└──────┬──────┘     │
       │            │
       ▼            │
┌─────────────┐    │
│  Regional   │◄───┘
│  Server 1   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Clients   │ (Multiple)
└─────────────┘
```

### Communication Flow

1. **Client** connects to **Regional Server**
2. **Regional Server** registers with **Central Server** on startup
3. **Central Server** maintains registry of active regional servers
4. **Clients** authenticate via Regional Server → Central Server
5. **Chat messages** routed: Client → Regional → Target Client(s)

## Components

### Common (`common/`)
- `AbstractServer` / `AbstractServerThread` - Base classes for server implementations
- `StreamOperations` - Serialization utilities for network messages
- `ServerInfo` - Server metadata (host, port, status)
- `MyLogger` - Unified logging across components

### Central Server (`centralserver/`)
- `CentralServer` - Main coordinator, manages regional server registry
- `CentralServerThread` - Handles regional server connections
- `CentralServerGUI` - Swing dashboard showing connected servers

### Regional Server (`server/`)
- `Server` - Main regional server, manages client connections
- `ServerThread` / `ClientHandler` - Per-client thread handling
- `ChatServer` - Message routing and chat room logic
- `ServerGUI` - Monitoring interface

### Client (`client/`)
- `Client` - Network communication layer
- `ClientGUI` - Chat interface (Swing)
- `ClientLogin` - Authentication dialog
- `ClientChat` - Chat session management

## Prerequisites

- **Java JDK 8+**
- **VLCJ 4.7.1** (included in `vlcj-4.7.1/`) - for media features

## Building & Running

### Compile All

```bash
cd src
javac -d ../out rs/bg/ac/etf/kdp/vd180005/**/*.java
```

### Run Central Server

```bash
java -cp ../out rs.bg.ac.etf.kdp.vd180005.centralserver.CentralServer
```

### Run Regional Server

```bash
java -cp ../out rs.bg.ac.etf.kdp.vd180005.server.Server
```

### Run Client

```bash
java -cp ../out rs.bg.ac.etf.kdp.vd180005.client.App
```

*Or use any Java IDE: import `src/` as source root and run main classes directly.*

## Academic Context

- **Course**: Distributed Systems (KDP - *Korisnički Distribuirani Programi*)
- **Institution**: University of Belgrade, Faculty of Electrical Engineering (ETF)
- **Student**: vd180005
- **Documentation**: `kdp.docx` (Serbian) - detailed architecture & analysis

## Key Concepts Demonstrated

- Socket-based distributed communication
- Multi-threaded server design
- Centralized vs. decentralized coordination
- GUI integration with network layer
- Protocol design for chat systems
- Fault tolerance considerations (purgers)

## License

Academic / Educational project.

---

*Distributed chat system with central coordination - ETF KDP coursework.*