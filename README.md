# Urban Monitoring Services for One Health

A distributed university project that simulates an urban environmental monitoring system based on the One Health concept. The system connects simulated sensors to a gateway, preprocesses and validates measurements through gRPC, publishes messages with RabbitMQ, stores them in SQLite, and provides a graphical Python interface.

## Overview

The project demonstrates communication and coordination between multiple distributed components:

- **Sensors** collect or simulate environmental measurements.
- **Gateway** receives sensor traffic, validates registered sensors and measurement types, and forwards measurements to the central server.
- **gRPC services** validate timestamps, convert units, normalize values, and calculate environmental analyses.
- **Server** stores measurements and analysis results in SQLite.
- **Python GUI** acts as a graphical sensor client and displays stored analyses.

## Problem Statement

Urban environmental conditions affect human, animal, and environmental health. This project implements a small distributed monitoring infrastructure that can receive, validate, store, and analyze environmental observations from different urban zones.

The original Phase 1 specification requires sensor identification, type registration, environmental data transmission, forwarding, video-stream requests, heartbeats, and disconnection handling.

## Main Features

### Implemented from the original specification

- Sensor registration through `HELLO`
- Measurement type registration through `TYPES`
- TCP environmental measurement transmission through `DATA`
- Video-stream request handling through `VIDEO_REQUEST`
- Periodic heartbeat handling through `HEARTBEAT`
- Graceful disconnection through `DISCONNECT`
- Sensor state and zone management
- Automatic inactive-sensor detection
- Measurement forwarding from Gateway to Server

### Additional implemented functionality

- RabbitMQ topic exchange and zone-based routing
- gRPC timestamp validation
- Temperature, humidity, noise, and luminosity unit conversion
- Numeric range normalization
- SQLite persistence of measurements and analyses
- Zone statistics for minimum, maximum, and average values
- Pollution and health-risk analysis records
- Tkinter graphical sensor interface
- Console sensor client

## System Architecture

```mermaid
flowchart LR
    S1[Sensor Console] -->|TCP| G[Gateway]
    S2[Python Sensor GUI] -->|TCP| G
    S1 -->|RabbitMQ Topic| G
    S2 -->|RabbitMQ Topic| G
    G -->|TCP STORE| SV[Server]
    G -->|gRPC| RPC[RPC_C gRPC Server]
    SV -->|gRPC| RPC
    SV --> DB[(SQLite Database)]
    GUI[Python GUI] -->|SQLite read| DB
```

### Ports and endpoints

- Gateway sensor listener: TCP `5002`
- Central server listener: TCP `6000`
- gRPC preprocessing and analysis server: HTTP `5166`
- RabbitMQ: default host `localhost`, port `5672`

## Technologies Used

- C# / .NET
- .NET 9 console applications
- ASP.NET Core gRPC / .NET 10 gRPC service
- gRPC and Protocol Buffers
- TCP sockets
- RabbitMQ
- RabbitMQ.Client for C#
- Pika for Python
- SQLite and Microsoft.Data.Sqlite
- Python 3 and Tkinter

## Project Structure

```text
.
├── Gateway/
│   ├── gateway.cs
│   ├── Gateway.csproj
│   ├── SensorInfo.cs
│   ├── SensorMessage.cs
│   ├── sensors_.csv
│   └── Protos/
├── Sensor/
│   ├── sensor.cs
│   └── Sensor.csproj
├── Servidor/
│   ├── server.cs
│   ├── Servidor.csproj
│   └── Protos/
├── RPC_C/
│   ├── Program.cs
│   ├── RPC_C.csproj
│   ├── Services/
│   └── Protos/
├── Interface/
│   ├── sensor_gui.py
│   └── requirements.txt
├── Urban Monitoring Services for One Health.pdf
├── trabalho.sln
└── .gitignore
```

## Prerequisites

- .NET SDK 9 for Gateway, Sensor, and Server
- .NET SDK 10 for `RPC_C`
- RabbitMQ server
- Python 3
- Tkinter, normally included with standard Python installations on Windows

## Installation

### 1. Clone the repository

```powershell
git clone https://github.com/JoaoLopes87/Sistemas-distribuidos.git
cd Sistemas-distribuidos
```

### 2. Install the Python dependency

```powershell
python -m pip install -r Interface/requirements.txt
```

### 3. Configure RabbitMQ

The project reads RabbitMQ settings from environment variables. Defaults are `localhost`, `guest`, and `guest`.

```powershell
$env:RABBITMQ_HOST = "localhost"
$env:RABBITMQ_USER = "guest"
$env:RABBITMQ_PASSWORD = "guest"
```

Use credentials configured on the local RabbitMQ broker. Do not commit real credentials.

## How to Run

Open separate terminals for the required components.

### 1. Start RabbitMQ

Ensure RabbitMQ is running locally and has an exchange named `sensor_data` available for topic routing.

### 2. Start the gRPC server

```powershell
dotnet run --project RPC_C/RPC_C.csproj
```

The service listens on `http://localhost:5166` from the existing launch settings.

### 3. Start the central server

```powershell
dotnet run --project Servidor/Servidor.csproj
```

The server listens on TCP port `6000` and creates `Servidor/sensors.db` automatically when it starts.

### 4. Start the gateway

```powershell
dotnet run --project Gateway/Gateway.csproj
```

The gateway listens on TCP port `5002` and connects to the central server and gRPC service.

### 5. Start a sensor client

#### Console sensor

```powershell
dotnet run --project Sensor/Sensor.csproj
```

Enter a sensor ID registered in `Gateway/sensors_.csv`, such as `S101` or `S102`.

#### Python graphical interface

```powershell
python Interface/sensor_gui.py
```

## Protocol and Data

### Sensor-to-gateway TCP commands

| Command | Purpose |
|---|---|
| `HELLO` | Identify a registered sensor |
| `TYPES` | Register supported measurement types |
| `DATA` | Send a measurement |
| `VIDEO_REQUEST` | Request a video-stream acknowledgement |
| `HEARTBEAT` | Report that the sensor remains active |
| `DISCONNECT` | End the sensor session |

### Gateway-to-server TCP command

```text
STORE | <sensor_id> | <zone> | <type> | <value> | <timestamp>
```

### RabbitMQ routing format

```text
sensor.<zone>.<measurement_type>
```

For example:

```text
sensor.ZONA_NORTE.PM2.5
```

## Implementation Status

The Phase 1 specification is largely implemented. Sensor IDs and supported types are loaded from `Gateway/sensors_.csv`, and the TCP protocol includes all main commands described in the PDF.

### Missing or incomplete items

- A real video stream is not created; `VIDEO_REQUEST` is handled only as an acknowledgement.
- The original PDF does not specify a storage schema or database, but SQLite was added beyond Phase 1.
- RabbitMQ availability is optional in some paths; measurement delivery depends on the broker and correct credentials.
- The solution must be opened with a .NET 10 SDK available for the complete build.
- The project has no automated test suite.
- Configuration endpoints are currently partly hard-coded for local development.
- Heartbeat and inactivity behavior is implemented, but inactive sensors are rejected until a heartbeat restores the active state.
- The GUI reads analysis records directly from SQLite rather than through a server API.

## Original Project Specification

The original assignment PDF is included as:

```text
Urban Monitoring Services for One Health.pdf
```

## Future Improvements

The following items are suggestions and are not claimed as existing functionality:

- Add Docker Compose support for RabbitMQ, gRPC, and the application services.
- Replace `.NET 10` and mixed SDK targets with a consistent supported version.
- Add unit and integration tests.
- Replace direct SQLite access in the GUI with a read API.
- Implement authentication and authorization for network services.
- Add TLS for TCP, gRPC, and RabbitMQ connections.
- Externalize all endpoints and broker settings in configuration files or environment variables.
- Implement an actual video-stream service instead of an acknowledgement-only request.
- Add API and database migration support for a production deployment.
- Improve sensor input validation and protocol error handling.

## Team and Contribution

The PDF identifies the following authors:

- João Lopes — Al81202
- Pedro Costa — Al81940
- Zhera — Al2025174403

Individual source-code contribution ownership cannot be verified automatically from the available local files. Git history and repository collaborators should be used to document final contributions.

## Repository Metadata

### Suggested repository name

`Urban-OneHealth-Monitoring`

### Suggested GitHub description

Distributed urban environmental monitoring system using TCP, RabbitMQ, gRPC, SQLite, C#, and Python.

### Suggested topics

- distributed-systems
- one-health
- urban-monitoring
- csharp
- dotnet
- grpc
- protobuf
- rabbitmq
- sqlite
- tcp-sockets
- python
- tkinter
- university-project
