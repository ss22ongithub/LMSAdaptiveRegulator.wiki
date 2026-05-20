### Section C. Sustainable Bandwidth Assessment
Sustainable bandwidth is the bandwidth the memory controller of a DRAM withstands without resulting in over saturation Determining the sustainable bandwidth of the system is a significant step setting the limits of how much memory bandwidth a core or a set of cores can utilize in the system without leading to interference. In this context, we reuse publicly available _Bench_ tool to perform,  sustainable bandwidth measurements for our platform. Based on the measurement we fix the sustainable bandwidth at $B_{sustain}^r = 6000 MB/s$ for reads and $B_{sustain}^w = 4000 MB/s$ for writes on our setup. This Techinical report embellishes further details on the assessment.


Memory access patterns start with relatively high bandwidth at small step sizes and show a significant drop as the step size increases beyond a certain threshold. This drop is a direct consequence of the CPU cache hierarchy — small step sizes fit within cache and enjoy high bandwidth, while larger step sizes start causing cache misses and force accesses to main memory.

The peak read bandwidth observed is close to 28000 MB/s  because the hardware pre-fetcher can predict and stream sequential read patterns very efficiently into cache. The peak write bandwidth (23000 MB/s) is noticeably lower than read at small steps, which is expected since writes require a Read-for-Ownership (RFO) transaction before modifying a cache line. Modify  bandwidth (which requires a read and a write operation to the same location) follows a very similar trend as the write bandwidth.

The bandwidth drop between 16384 and 65536 bytes corresponds to the transition from L2/L3 cache to main memory. Once the stride between accesses exceeds what the cache can hold, each access becomes a DRAM fetch, and bandwidth drops roughly 4 times. 
The pre-fetch lines (L1, L1W, L2, L3) track closely with each other and largely follow the same trend as the read bandwidth. At small step sizes they achieve very high bandwidth — often matching or slightly exceeding plain read — because explicit pre-fetch instructions keep the memory pipeline busy and reduce latency stalls. However, they experience the same sharp drop when the working set exceeds the cache capacity, collapsing to low DRAM-level bandwidth at large step sizes. For sizes higher than 1.3 MB , we see an increased performance possibly due to successful hit in LLC. \\

Based on this we fix  a sustainable bandwidth for read as $B_{sustain}^r = 6000 MB/s$ and sustainable bandwidth for write operation as $B_{sustain}^w = 4000 MB/s$ for our setup.

<img width="1128" height="602" alt="image" src="https://github.com/user-attachments/assets/4456d8ad-da88-4d60-9c37-a6844a2c50e8" />


### Section D. Workload Profiling

We compute the average bandwidth consumed for each
workload to gain insights about the characteristic of the
workload - whether they are read heavy or write heavy- using
the perf tool. We additionally classify the workloads as High,
Medium or Low to indicate its memory bandwidth usage
intensity as shown in Table 1

<img width="492" height="640" alt="Table1-Workload Classification" src="https://github.com/user-attachments/assets/469a1aa3-ec97-4de3-bb30-e6c28c13b42e" />


