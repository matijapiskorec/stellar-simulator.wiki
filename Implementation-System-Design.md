Overview
The Stellar SCP Simulator project aims to simulate the Stellar Consensus Protocol (SCP) to analyze its behavior under various network conditions. The system is designed to create a simulation environment that mimics the operations of the Stellar network, including the interactions of nodes, the processing of transactions, and the consensus mechanism.

Architecture
The architecture of the Stellar SCP Simulator is modular, with each component responsible for a specific part of the simulation process. The main components include:

![Overview of the architecture](https://github.com/matijapiskorec/stellar-simulator/blob/main/Screenshot%202024-05-16%20at%2021.52.52.png)

Simulator: The core of the system that manages the simulation process.
Node: Represents a single node in the Stellar network.
Event: Defines events that occur within the simulation.
FBAConsensus: Implements the Federated Byzantine Agreement consensus logic.
Gillespie: Implements the Gillespie algorithm for event simulation.
Globals: Stores global variables used across the simulation.
Ledger: Manages the ledger for transactions.
Log: Configures the logging system.
Mempool: Manages the mempool for incoming transactions.
Message: Base class for messages exchanged between nodes.
Network: Sets up the network topology of nodes.
QuorumSet: Manages quorum sets for nodes.
SCPNominate: Implements the SCPNominate message class.
State: Defines the state enumeration for SCP.
Storage: Manages message storage for nodes.
Transaction: Represents a transaction in the network.
Value: Represents a value in the SCP.
Component Interactions
The components interact with each other to simulate the operations of the Stellar network. The main interactions are as follows:

Simulator: Initializes the network, attaches mempools to nodes, and runs the simulation by repeatedly querying the Gillespie algorithm for the next event and handling it.
Node: Represents individual nodes that process transactions, participate in consensus, and communicate with other nodes through messages.
Event: Defines specific actions that nodes can perform, such as mining transactions or retrieving messages from peers.
FBAConsensus: Provides the logic for achieving consensus among nodes using the Federated Byzantine Agreement.
Gillespie: Simulates the occurrence of events over time based on their probabilities.
Globals: Holds global simulation parameters like simulation time and slot number.
Ledger: Stores transactions that have been processed by a node.
Log: Records significant events and state changes for debugging and analysis.
Mempool: Temporarily holds incoming transactions before they are added to the ledger.
Message: Serves as the base class for different types of messages exchanged between nodes.
Network: Creates and configures the network topology, determining how nodes are connected.
QuorumSet: Manages the quorum set for a node, defining the nodes it trusts.
SCPNominate: Handles the nomination phase of the SCP by broadcasting values for consensus.
State: Represents the various states a node can be in during the consensus process.
Storage: Keeps track of messages received by a node.
Transaction: Represents the data structure for transactions processed by the network.
Value: Encapsulates a set of transactions and their associated state in the SCP.
Data Flow
Initialization:

The Simulator initializes the Network by creating Node instances and setting up their QuorumSet.
The Mempool is created and attached to each Node.
Simulation:

The Simulator runs the simulation loop, using the Gillespie algorithm to determine the next Event.
For each Event, the Simulator calls the appropriate method on a Node to handle the event.
Consensus Process:

Nodes participate in the consensus process by broadcasting and receiving SCPNominate messages.
The FBAConsensus logic is used to achieve agreement among nodes.
Nodes update their State and Storage based on the messages they receive.
Transaction Processing:

Transactions are mined and added to the Mempool.
Nodes retrieve transactions from the Mempool and add them to their Ledger.
Logging and Data Collection
The Log component records significant events and state changes.
The Simulator collects data on key performance indicators, such as time to reach consensus, rate of transaction collisions, and network congestion levels.
Scalability and Flexibility
The modular design allows for easy extension and modification of the simulation model.
The network size, topology, and transaction rate can be adjusted to simulate different scenarios.
The Simulator is designed to facilitate the analysis of various metrics related to consensus efficiency and network performance.