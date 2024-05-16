

## Overview

The Stellar SCP Simulator is designed to simulate the Stellar Consensus Protocol (SCP) to analyze its behavior under various network conditions. The simulator is developed in Python and is intended to help understand the SCP by constructing a simulation model, calibrating it with empirical blockchain data, and evaluating its characteristics under different scenarios.

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Project Structure](#project-structure)
4. [Class Descriptions](#class-descriptions)
   - [Event](#event)
   - [FBAConsensus](#fbaconsensus)
   - [Gillespie](#gillespie)
   - [Globals](#globals)
   - [Ledger](#ledger)
   - [Log](#log)
   - [Mempool](#mempool)
   - [Message](#message)
   - [Network](#network)
   - [Node](#node)
   - [QuorumSet](#quorumset)
   - [SCPNominate](#scpnominate)
   - [Simulator](#simulator)
   - [State](#state)
   - [Storage](#storage)
   - [Transaction](#transaction)
   - [Value](#value)
5. [Task Descriptions](#task-descriptions)
6. [API Documentation](#api-documentation)
7. [References](#references)

## Introduction

The Stellar Consensus Protocol (SCP) is a federated consensus model used by the Stellar network. This simulator aims to provide a comprehensive understanding of SCP by simulating its consensus mechanism and analyzing various factors that influence its efficiency.

## Getting Started

### Prerequisites

- Python 3.8+
- Linux command line

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/stellar-scp-simulator.git
   cd stellar-scp-simulator
   ```

2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Running the Simulator

To run the simulator with default settings:

```bash
python Simulator.py
```

You can adjust verbosity and number of nodes using command line arguments:

```bash
python Simulator.py --verbosity 3 --nodes 5
```

## Project Structure

- `Simulator.py`: Main script to run the SCP simulator.
- `Event.py`: Defines the Event class.
- `FBAConsensus.py`: Implements the Federated Byzantine Agreement consensus logic.
- `Gillespie.py`: Contains the Gillespie algorithm for event simulation.
- `Globals.py`: Stores global variables.
- `Ledger.py`: Manages the ledger for transactions.
- `Log.py`: Configures the logging system.
- `Mempool.py`: Handles the mempool for incoming transactions.
- `Message.py`: Defines the base Message class.
- `Network.py`: Sets up the Stellar validator network.
- `Node.py`: Implements the Node class.
- `QuorumSet.py`: Manages quorum sets for nodes.
- `SCPNominate.py`: Implements the SCPNominate message class.
- `State.py`: Defines the state enumeration for SCP.
- `Storage.py`: Manages message storage for nodes.
- `Transaction.py`: Implements the Transaction class.
- `Value.py`: Implements the Value class.

## Class Descriptions

### Event

The `Event` class represents an event in the simulation.

### FBAConsensus

The `FBAConsensus` class implements the Federated Byzantine Agreement consensus logic.

### Gillespie

The `Gillespie` class contains the Gillespie algorithm for event simulation.

### Globals

The `Globals` class stores global variables used across the simulation.

### Ledger

The `Ledger` class manages the ledger for transactions.

### Log

The `Log` class configures the logging system.

### Mempool

The `Mempool` class handles the mempool for incoming transactions.

### Message

The `Message` class is the base class for all messages in the simulation.

### Network

The `Network` class sets up the Stellar validator network.

### Node

The `Node` class implements a node in the Stellar network.

### QuorumSet

The `QuorumSet` class manages quorum sets for nodes.

### SCPNominate

The `SCPNominate` class implements the SCPNominate message.

### Simulator

The `Simulator` class provides a command line interface for the SCP simulator.

### State

The `State` class defines the state enumeration for SCP.

### Storage

The `Storage` class manages message storage for nodes.

### Transaction

The `Transaction` class implements a transaction.

### Value

The `Value` class represents a value in the SCP.

## Task Descriptions

### Task 1: Stellar Consensus Protocol Simulator

1.1. **Simulator Design**
1.2. **Programming the Simulator**
1.3. **Testing the Simulator**
1.4. **Documentation and Reporting**
1.5. **Expected Outcomes**

### Task 2: Stellar Blockchain Data Collection

2.1. **Stellar Archiver Node Setup**
2.2. **Stellar Blockchain Data Processing Pipeline**
2.3. **Stellar Blockchain Data Collection from Public API's**
2.4. **Documentation and Reporting**
2.5. **Expected Outcomes**

### Task 3: Measuring the Consensus Efficiency

3.1. **Metric Development**
3.2. **Simulation Experiments**
3.3. **Data Analysis**
3.4. **Documentation and Reporting**
3.5. **Expected Outcomes**

## API Documentation

### Event

```python
class Event:
    def __init__(self, name, **kvargs):
        """
        Initializes an Event instance.
        :param name: The name of the event.
        :param kvargs: Additional keyword arguments for simulation and event parameters.
        """
    def __repr__(self):
        """Returns a string representation of the Event instance."""
    def __eq__(self, name):
        """Checks if the Event instance is equal to another event based on the name."""
```

### FBAConsensus

```python
class FBAConsensus:
    @classmethod
    def get_events(cls):
        """
        Returns a list of default events for FBAConsensus.
        """
    @classmethod
    def __mine(cls):
        """Logs a 'MINE!' message."""
    @classmethod
    def __gossip(cls):
        """Logs a 'GOSSIP!' message."""
    def mine(self, data):
        """Placeholder for mining functionality."""
    def gossip(self, data):
        """Placeholder for gossip functionality."""
```

### Gillespie

```python
class Gillespie:
    def __init__(self, events, max_time):
        """
        Initializes the Gillespie algorithm.
        :param events: A list of events to simulate.
        :param max_time: The maximum simulation time.
        """
    def next_event(self):
        """
        Determines the next event to occur in the simulation.
        :return: A tuple containing the next event and the updated simulation time.
        """
    def check_max_time(self):
        """
        Checks if the maximum simulation time has been reached.
        :return: True if the current time is less than max_time, False otherwise.
        """
```

### Globals

```python
class Globals:
    simulation_time = 0
    slot = 1
```

### Ledger

```python
class Ledger:
    def __init__(self, node):
        """
        Initializes the ledger for a node.
        :param node: The node to which the ledger belongs.
        """
    def __repr__(self):
        """Returns a string representation of the Ledger instance."""
    def add(self, transaction):
        """
        Adds a transaction to the ledger.
        :param transaction: The transaction to add.
        """
    def get_transaction(self):
        """
        Retrieves a random transaction from the ledger.
        :return: A random transaction or None if the ledger is empty.
        """
    @property
    def transactions(self):
        """Returns the list of transactions in the ledger."""
```

### Log

```python
class Log:
    def __init__(self):
        """Initializes the logging system with various loggers."""
    def set_level(self, level):
        """
        Sets the logging level for all loggers.
        :param level: The logging level to set.
        """
log = Log()
```

### Mempool

```python
class Mempool:
    def __init__(self):
        """Initializes the mempool."""
    def __repr__(self):
        """Returns a string representation of the Mempool instance."""
    def mine(self):
        """Mines a new transaction and adds it to the mempool."""
    def get_transaction(self):
        """
        Retrieves a random transaction from the mempool.
        :return: A random transaction or None if the mempool is empty.
        """
```

### Message

```python
class Message:
    def __new__(cls, **kwargs):
        """
        Creates a new Message instance.
        :param kwargs: Additional keyword arguments for message properties.
        """
    def __repr__(self):
        """Returns a string representation of the Message instance."""
    def __eq__(self, other):
        """Checks if two messages are equal based on their IDs."""
    @property
    def message_id(self):
        """Returns the message ID."""
    @property
    def broadcasted(self):
        """Returns the broadcasted status of the message."""
```

### Network

```python
class Network:
    topologies

 = ['FULL', 'ER']

    @classmethod
    def generate_nodes(cls, n_nodes=2, topology='FULL'):
        """
        Generates a list of nodes based on the specified topology.
        :param n_nodes: The number of nodes to generate.
        :param topology: The network topology to use.
        :return: A list of generated nodes.
        """
```

### Node

```python
class Node:
    def __init__(self, name, quorum_set=None, ledger=None, storage=None):
        """
        Initializes a Node instance.
        :param name: The name of the node.
        :param quorum_set: The quorum set for the node.
        :param ledger: The ledger for the node.
        :param storage: The storage for the node.
        """
    def __repr__(self):
        """Returns a string representation of the Node instance."""
    def __eq__(self, name):
        """Checks if the Node instance is equal to another node based on the name."""
    def __hash__(self):
        """Returns the hash of the node's name."""
    @classmethod
    def get_events(cls):
        """
        Returns a list of default events for the node.
        """
    def retrieve_transaction_from_mempool(self):
        """
        Retrieves a transaction from the mempool and adds it to the ledger.
        """
    def add_to_quorum(self, nodes):
        """
        Adds nodes to the quorum set.
        :param nodes: The nodes to add.
        """
    def set_quorum(self, nodes):
        """
        Sets the quorum set for the node.
        :param nodes: The nodes to set.
        """
    def attach_mempool(self, mempool):
        """
        Attaches a mempool to the node.
        :param mempool: The mempool to attach.
        """
    def nominate(self):
        """
        Broadcasts an SCPNominate message.
        """
    def retrieve_broadcast_message(self, requesting_node):
        """
        Retrieves a broadcast message for the requesting node.
        :param requesting_node: The node requesting the message.
        :return: The retrieved message.
        """
    def receive_message(self):
        """
        Receives a message from a peer.
        """
    def process_received_message(self, message):
        """
        Processes a received message.
        :param message: The message to process.
        """
    def retrieve_message_from_peer(self):
        """
        Retrieves a message from a peer.
        """
    def prepare_nomination_msg(self):
        """
        Prepares a nomination message.
        """
    def get_messages(self):
        """
        Retrieves messages from storage.
        :return: The retrieved messages.
        """
    def update_statement_count(self, other_node, message):
        """
        Updates the statement count for a message.
        :param other_node: The node that sent the message.
        :param message: The message to update.
        """
    def get_neighbors(self):
        """
        Retrieves the neighbors of the node.
        :return: The list of neighbors.
        """
    def priority(self, v):
        """
        Calculates the priority of a neighbor.
        :param v: The neighbor node.
        :return: The priority value.
        """
    def get_highest_priority_neighbor(self):
        """
        Retrieves the highest priority neighbor.
        :return: The highest priority neighbor.
        """
    def is_duplicate_value(self, other_val, current_vals):
        """
        Checks if a value is a duplicate.
        :param other_val: The value to check.
        :param current_vals: The list of current values.
        :return: True if the value is a duplicate, False otherwise.
        """
```

### QuorumSet

```python
class QuorumSet:
    def __init__(self, node, **kvargs):
        """
        Initializes a QuorumSet instance.
        :param node: The node to which the quorum set belongs.
        :param kvargs: Additional keyword arguments for quorum set properties.
        """
    def __repr__(self):
        """Returns a string representation of the QuorumSet instance."""
    def is_inside(self, node):
        """
        Checks if a node is inside the quorum set.
        :param node: The node to check.
        :return: True if the node is inside, False otherwise.
        """
    def remove(self, node):
        """
        Removes a node from the quorum set.
        :param node: The node to remove.
        """
    def set(self, nodes):
        """
        Sets the quorum set for the node.
        :param nodes: The nodes to set.
        """
    def get_node(self):
        """
        Retrieves a random node from the quorum set.
        :return: A random node or None if the quorum set is empty.
        """
    def get_nodes(self):
        """
        Retrieves the nodes in the quorum set.
        :return: The list of nodes.
        """
    @property
    def minimum_quorum(self):
        """
        Calculates the minimum quorum size.
        :return: The minimum quorum size.
        """
    def get_quorum(self):
        """
        Retrieves the quorum for the node.
        :return: The set of nodes in the quorum.
        """
```

### SCPNominate

```python
class SCPNominate(Message):
    def __init__(self, **kwargs):
        """
        Initializes an SCPNominate message.
        :param kwargs: Additional keyword arguments for message properties.
        """
    @property
    def voted(self):
        """Returns the voted values."""
    @property
    def accepted(self):
        """Returns the accepted values."""
    def parse_message_state(self, message):
        """
        Parses the state of a message.
        :param message: The message to parse.
        :return: The parsed message state.
        """
```

### Simulator

```python
class Simulator:
    def __init__(self, verbosity=VERBOSITY_DEFAULT, n_nodes=N_NODES_DEFAULT, **kvargs):
        """
        Initializes the Simulator.
        :param verbosity: The verbosity level.
        :param n_nodes: The number of nodes.
        :param kvargs: Additional keyword arguments for simulator properties.
        """
    def run(self):
        """Runs the simulation."""
    def _handle_event(self, event):
        """
        Handles an event in the simulation.
        :param event: The event to handle.
        """
```

### State

```python
class State(enum.Enum):
    none = enum.auto()
    init = enum.auto()
    vote = enum.auto()
    accept = enum.auto()
    confirm = enum.auto()

    @classmethod
    def from_value(cls, value):
        """
        Retrieves the state from a value.
        :param value: The value to retrieve the state from.
        :return: The corresponding state or None.
        """
    @classmethod
    def from_name(cls, name):
        """
        Retrieves the state from a name.
        :param name: The name to retrieve the state from.
        :return: The corresponding state.
        """
    def get_next(self):
        """
        Retrieves the next state.
        :return: The next state or None.
        """
    def is_next(self, state):
        """
        Checks if a state is the next state.
        :param state: The state to check.
        :return: True if the state is the next state, False otherwise.
        """
    def __gt__(self, state):
        """Checks if a state is greater than another state."""
    def __lt__(self, state):
        """Checks if a state is less than another state."""
    def __ge__(self, state):
        """Checks if a state is greater than or equal to another state."""
    def __le__(self, state):
        """Checks if a state is less than or equal to another state."""
    def __eq__(self, state):
        """Checks if two states are equal."""
```

### Storage

```python
class Storage:
    def __init__(self, node):
        """
        Initializes the storage for a node.
        :param node: The node to which the storage belongs.
        """
    def __repr__(self):
        """Returns a string representation of the Storage instance."""
    def add_messages(self, messages):
        """
        Adds messages to the storage.
        :param messages: The messages to add.
        """
    def get_message(self):
        """
        Retrieves a random message from the storage.
        :return: A random message or None if the storage is empty.
        """
    @property
    def messages(self):
        """Returns the list of messages in the storage."""
    def get_combined_messages(self):
        """
        Combines and retrieves all messages in the storage.
        :return: The combined messages.
        """
```

### Transaction

```python
class Transaction:
    def __init__(self, time=None):
        """
        Initializes a Transaction.
        :param time: The time of the transaction.
        """
    def __repr__(self):
        """Returns a string representation of the Transaction instance."""
    @property
    def hash(self):
        """Returns the transaction hash."""
    def __hash__(self):
        """Returns the hash of the transaction."""
```

### Value

```python
class Value:
    def __init__(self, **kwargs):
        """
        Initializes a Value.
        :param kwargs: Additional keyword arguments for value properties.
        """
    def __repr__(self):
        """Returns a string representation of the Value instance."""
    def __eq__(self, other):
        """Checks if two values are equal based on their hash, state, and transactions."""
    def __hash__(self):
        """Returns the hash of the value."""
    @property
    def transactions(self):
        """Returns the list of transactions in the value."""
    @property
    def state(self):
        """Returns the state of the value."""
   

 @property
    def hash(self):
        """Returns the hash of the value."""
    @classmethod
    def combine(cls, values):
        """
        Combines a list of values into a single value.
        :param values: The list of values to combine.
        :return: The combined value.
        """
```

## References

1. [The Stellar Consensus Protocol: A Federated Model for Internet-level Consensus (white paper)](https://www.stellar.org/papers/stellar-consensus-protocol)
2. [The Stellar Consensus Protocol (SCP) technical implementation](https://datatracker.ietf.org/doc/draft-mazieres-dinrg-scp/)
3. [Stellar Core official implementation](https://github.com/stellar/stellar-core)
4. [Modified FBA Implementation and Simulation (in Python)](https://github.com/blockchainvn/modified-federated-byzantine-agreement)
5. [Ethereum PoS code (in Python)](https://github.com/benckj/ethereum-consensus-abm)
6. [Stellar simulator - draft of the Python implementation](https://github.com/matijapiskorec/stellar-simulator)
7. [Run Stellar code node](https://developers.stellar.org/docs/run-core-node/)
8. [Stellarbeat.io API](https://api.stellarbeat.io/docs/)

---

This wiki documentation should provide a clear and comprehensive guide to understanding and using your Stellar SCP Simulator project. It covers the project's objectives, class descriptions, API documentation, and references to relevant resources.