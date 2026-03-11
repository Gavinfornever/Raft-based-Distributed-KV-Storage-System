# KVstorageBaseRaft-cpp

A distributed K-V storage project based on the **Raft consensus algorithm**, aimed at learning how to turn a consensus protocol into a working distributed storage system.

## Project Background

In large-scale distributed systems, single-node databases are prone to single points of failure and performance bottlenecks.  
This project uses Raft to replicate data consistently across multiple nodes and build a fault-tolerant distributed K-V database.

## Project Goals

- Implement the core Raft workflow manually (leader election, log replication, commit)
- Build a distributed K-V storage system on top of Raft
- Understand engineering trade-offs among consistency, availability, and partition tolerance

## Problems Addressed

- **Consistency**: Ensures consistent state across replicas with Raft  
- **Availability**: Keeps serving requests when a minority of nodes fail  
- **Partition Tolerance**: Converges back to a consistent state after network partitions recover

## Tech Stack

- **Raft consensus algorithm**
- **RPC communication**
- **State machine (K-V storage)**
- **Persistence module** (durable metadata and log storage)

## Project Architecture

The project consists of the following core modules:

- **Raft node**: Consensus core, responsible for election and log replication  
- **raftServer**: Coordinates Raft with the upper-layer state machine/storage  
- **State machine (K-V database)**: Executes committed commands  
- **Persistence layer**: Stores critical data such as term, vote, and logs  
- **RPC communication layer**: Node-to-node messaging (heartbeat, voting, log sync)

## Main Implementation Content (Suggested Reading Order)

1. Core Raft concepts and key state variables  
2. Key interfaces and flows: `AppendEntries`, `RequestVote`, `sendAppendEntries`, `sendRequestVote`  
3. Collaboration among RPC, raftServer, K-V state machine, and persistence

## Project Challenges

- Handling Raft edge cases and boundary conditions  
- Designing RPC links with timeout/retry mechanisms  
- Aligning state machine execution with log commit consistency


