# Section 5: Discussion

## 5.1 Storage Tradeoffs: IPFS vs On-Chain
The results unequivocally validate the hybrid storage architecture. Storing raw medical data (e.g., 5MB MRIs) directly on Ethereum would exceed block gas limits and cost thousands of dollars per document. By leveraging IPFS, the blockchain acts strictly as an immutable metadata registry. The empirical data highlights a tradeoff: while cost is minimized, IPFS propagation introduces a variable latency overhead (up to ~100ms for 5MB files) that system designers must account for in UI/UX flows.

## 5.2 Layer 1 vs Layer 2 Viability
While the system's smart contracts function flawlessly on L1 Ethereum, the cost barrier is prohibitive for routine clinical use ($18.84 per record). The deployment of MedVault V2 to a Layer 2 network (e.g., Polygon PoS) resolves this issue. L2 integration transforms the economics from variable/high-cost to deterministic/low-cost, satisfying healthcare margin constraints while inheriting L1 security guarantees via periodic checkpoints.

## 5.3 Scalability Saturation Behavior
During scalability testing, transaction throughput plateaus at ~161.37 TPS. This saturation is a symptom of the single-threaded nature of the EVM and the RPC node's transaction mempool limits, rather than a flaw in the smart contract logic. In a production environment, implementing off-chain relayer networks or distributed task queues could smooth out burst traffic and prevent RPC node saturation.
