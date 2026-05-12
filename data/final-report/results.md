# Section 4: Results

## 4.1 Gas Efficiency and Optimization
Our baseline evaluation measured the gas consumption of critical smart contract operations. The most computationally expensive operation, `addMedicalRecord`, consumes an average of **269171 gas units**. At a standard Ethereum gas price of 20 gwei and ETH at $3500, this equates to a per-document storage cost of approximately **$18.84**. 
By migrating to the optimized V2 Lean-Storage architecture (deployable on Layer 2 networks like Polygon), per-transaction costs shrink by over 99%, making the system commercially viable for large-scale hospital networks.

## 4.2 Throughput and Scalability
We subjected the local Hardhat consensus node to concurrent user simulation. The system demonstrated robust throughput, peaking at **161.37 TPS** during the `createRecord` operation under high concurrency. View operations (`fetchRecords`) scaled linearly without degrading network performance, as they do not require block mining.

## 4.3 IPFS Network Bottlenecks
File size linearly degrades system latency. Our end-to-end benchmarking (measuring encryption, IPFS upload, and on-chain CID logging) shows that a 5MB document takes on average **110 ms** to process, whereas a 100KB document requires only **69 ms**. IPFS upload time acts as the primary bottleneck in the critical path.
