### Introduction to Stellar Consensus Protocol (SCP) and illustrative examples:

Stellar Consensus Protocol (SCP) - from official Stellar documentation
https://developers.stellar.org/docs/fundamentals-and-concepts/stellar-consensus-protocol

Understanding the Stellar Consensus Protocol
https://medium.com/interstellar/understanding-the-stellar-consensus-protocol-423409aad32e

Stellar Consensus Protocol: Proof and Code - blog post with general
overview of SCP.
https://www.stellar.org/blog/stellar-consensus-protocol-proof-code

Intuitive Stellar Consensus Protocol - blog post with introduction to SCP.
https://www.stellar.org/developers-blog/intuitive-stellar-consensus-protocol

A round of lunch, one round of SCP protocol - a detailed step-by-step
explanation of one round of SCP protocol
https://github.com/bobg/scp/blob/master/Lunch.md

Official technical documentation on SCP:

The Stellar Consensus Protocol: A Federated Model for Internet-level
Consensus (white paper)
https://www.stellar.org/papers/stellar-consensus-protocol

The Stellar Consensus Protocol (SCP) technical implementation - detailed
technical description of SCP, we will use this for implementation rather
than the white paper!
https://datatracker.ietf.org/doc/draft-mazieres-dinrg-scp/

Implementations of SCP:

Stellar Core - official reference implementation of SCP
https://github.com/stellar/stellar-core

Modified FBA Implementation and Simulation - uses asynchronous messaging
instead of modeling with Gillespie algorithm, but otherwise provides a
good reference Python implementation of SCP.
https://github.com/blockchainvn/modified-federated-byzantine-agreement

Implementation of the Stellar Consensus Protocol in C++ - along with the
paper.
https://github.com/OortConsensus/SCP
https://www.semanticscholar.org/paper/Oort%3A-Stellar-Consensus-Protocol-Implementation-Rubin-Holliman/8f61d3be3a3a9098c5ab1bcd4d55b719237daf10
http://www.mit.edu/~jlrubin/public/pdfs/oort.pdf

Consensus modeling code from our group which we can use as a guideline:

Nicolo's and Benjamin's Ethereum PoS code - this is the structure which
we would like to follow for Stellar Consensus Protocol (SCP) modeling as
well:
https://github.com/benckj/ethereum-consensus-abm

