# Section 6: Limitations

1. **Localhost Congestion:** Benchmarks were performed against a local Hardhat node, which auto-mines transactions. This isolates contract execution performance but does not simulate public-chain mempool congestion, variable block times, or network latency.
2. **Synthetic Workloads:** Simulated concurrent users were generated using an asynchronous Node.js worker pool. While effective for stress-testing, real-world user behavior involves more complex state transitions and non-uniform distributions.
3. **IPFS Locality:** IPFS upload and retrieval times were measured against a locally running Kubo node. In a decentralized, multi-node IPFS swarm, file propagation times (DHT lookups and peer connections) would introduce higher and more variable latency.
