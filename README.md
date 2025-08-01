# Raft Java Implementation

A complete and production-ready Raft consensus algorithm implementation in Java, providing distributed consensus for building reliable distributed systems.

## Overview

This project implements the Raft consensus algorithm as described in the [Raft paper](https://raft.github.io/raft.pdf). It provides a robust, fault-tolerant distributed consensus solution that can be used to build distributed databases, configuration management systems, and other distributed applications.

## Features

- **Complete Raft Implementation**: Full implementation of the Raft consensus algorithm including leader election, log replication, and safety guarantees
- **Production Ready**: Designed for production use with proper error handling, logging, and monitoring
- **High Performance**: Optimized for performance with efficient log storage and network communication
- **Snapshot Support**: Automatic log compaction through snapshotting to manage storage efficiently
- **Configuration Management**: Dynamic cluster membership changes
- **Java Integration**: Built with Java 7+ compatibility and integrates with existing Java applications
- **RPC Framework**: Uses Baidu's BRPC for efficient network communication
- **Admin Interface**: Built-in administration tools for cluster management

## Architecture

The project consists of three main modules:

### 1. raft-java-core
The core Raft implementation containing:
- `RaftNode`: Main Raft node implementation with state machine management
- `Peer`: Peer communication and replication logic
- `SegmentedLog`: Efficient log storage with segmentation
- `Snapshot`: Snapshot management for log compaction
- `StateMachine`: Interface for application state machines
- RPC services for consensus and client communication

### 2. raft-java-example
A complete example demonstrating how to use the Raft implementation:
- Key-value store example with get/set operations
- Server and client implementations
- Deployment scripts for local testing

### 3. raft-java-admin
Administration tools for managing Raft clusters:
- Cluster monitoring and management
- Client service proxy for external access

## Quick Start

### Prerequisites

- Java 7 or higher
- Maven 3.x
- Git

### Building the Project

```bash
# Clone the repository
git clone <repository-url>
cd raft

# Build the entire project
mvn clean install
```

### Running the Example

The project includes a complete key-value store example. Here's how to run it:

#### 1. Build and Deploy

```bash
cd raft-java-example
./deploy.sh
```

This script will:
- Build the project
- Create three Raft nodes on localhost (ports 8051, 8052, 8053)
- Start all nodes in the background

#### 2. Test the Cluster

```bash
# Set a key-value pair
./bin/run_client.sh "127.0.0.1:8051:1,127.0.0.1:8052:2,127.0.0.1:8053:3" "mykey" "myvalue"

# Get a value
./bin/run_client.sh "127.0.0.1:8051:1,127.0.0.1:8052:2,127.0.0.1:8053:3" "mykey"
```

#### 3. Manual Deployment

You can also deploy nodes manually:

```bash
# Start server 1
./bin/run_server.sh ./data "127.0.0.1:8051:1,127.0.0.1:8052:2,127.0.0.1:8053:3" "127.0.0.1:8051:1"

# Start server 2
./bin/run_server.sh ./data "127.0.0.1:8051:1,127.0.0.1:8052:2,127.0.0.1:8053:3" "127.0.0.1:8052:2"

# Start server 3
./bin/run_server.sh ./data "127.0.0.1:8051:1,127.0.0.1:8052:2,127.0.0.1:8053:3" "127.0.0.1:8053:3"
```

## Usage in Your Application

### 1. Implement StateMachine

```java
public class MyStateMachine implements StateMachine {
    private final String dataDir;
    
    public MyStateMachine(String dataDir) {
        this.dataDir = dataDir;
    }
    
    @Override
    public void apply(byte[] data) {
        // Apply the command to your state machine
        // This is where your business logic goes
    }
    
    @Override
    public byte[] snapshot() {
        // Create a snapshot of your state machine
        return new byte[0];
    }
    
    @Override
    public void loadSnapshot(byte[] snapshot) {
        // Load state from snapshot
    }
}
```

### 2. Configure and Start RaftNode

```java
// Define cluster configuration
List<RaftProto.Server> servers = Arrays.asList(
    RaftProto.Server.newBuilder()
        .setServerId(1)
        .setEndpoint(RaftProto.Endpoint.newBuilder()
            .setHost("127.0.0.1").setPort(8051).build())
        .build(),
    // Add more servers...
);

RaftProto.Server localServer = RaftProto.Server.newBuilder()
    .setServerId(1)
    .setEndpoint(RaftProto.Endpoint.newBuilder()
        .setHost("127.0.0.1").setPort(8051).build())
    .build();

// Configure Raft options
RaftOptions options = new RaftOptions();
options.setDataDir("./data");
options.setSnapshotMinLogSize(10 * 1024);
options.setSnapshotPeriodSeconds(30);

// Create state machine
MyStateMachine stateMachine = new MyStateMachine(options.getDataDir());

// Create and initialize Raft node
RaftNode raftNode = new RaftNode(options, servers, localServer, stateMachine);
raftNode.init();

// Start RPC server
RpcServer server = new RpcServer(localServer.getEndpoint().getPort());
RaftConsensusService consensusService = new RaftConsensusServiceImpl(raftNode);
RaftClientService clientService = new RaftClientServiceImpl(raftNode);
server.registerService(consensusService);
server.registerService(clientService);
server.start();
```

### 3. Submit Commands

```java
// Submit a command to the cluster
byte[] command = "your-command-data".getBytes();
boolean success = raftNode.replicate(command, RaftProto.EntryType.ENTRY_TYPE_DATA);
```

## Configuration Options

The `RaftOptions` class provides various configuration options:

- `dataDir`: Directory for storing Raft data
- `snapshotMinLogSize`: Minimum log size before taking snapshot
- `snapshotPeriodSeconds`: How often to take snapshots
- `maxSegmentFileSize`: Maximum size of log segment files
- `electionTimeoutMinMs`: Minimum election timeout
- `electionTimeoutMaxMs`: Maximum election timeout
- `heartbeatIntervalMs`: Heartbeat interval for leaders

## Dependencies

- **BRPC Java**: High-performance RPC framework
- **Apache Commons IO**: File utilities
- **Apache Commons Lang3**: String and object utilities
- **Lombok**: Reduces boilerplate code
- **Google Guava**: Core Java libraries
- **JUnit**: Testing framework

## License

This project is licensed under the Apache License, Version 2.0. See the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## Support

For questions and support, please contact the maintainers or open an issue on the project repository.

## Version History

- **1.9.0**: Current stable release with full Raft implementation
- Includes snapshot support, configuration management, and production-ready features

## Acknowledgments

This implementation is based on the Raft consensus algorithm as described in the original Raft paper by Diego Ongaro and John Ousterhout. 