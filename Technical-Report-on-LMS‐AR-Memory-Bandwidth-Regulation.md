## Introduction
The problem of providing temporal isolation in embedded systems with shared DRAM as one of the contention points has been studied from both hardware [1] and software [2] design perspectives. Shared DRAM contention undermines timing predictability in multi-core platforms. When multiple cores simultaneously access shared memory, they compete for DRAM banks, row buffers, and memory controller bandwidth, creating complex interference patterns where a memory request from one core can delay requests from other cores by orders of magnitude depending on bank conflicts, row buffer misses, and refresh cycles.
## Motivation 
The out-of-core approach used in Mempol [3] requires a separate processing element (on board micro-controller) with its own SRAM to operate. This element controls the bandwidth consumed by the other CPU cores called the regulated cores via on board debug interfaces. In off-the-shelf platforms, we do not have this option, and the regulator module has to execute as part of the master core (Core-0).This also causes the master core to generate its own memory
transactions, which is a potential source of interference. In this work, we proceed with the premise that if the cores on the system are operated close to the sustainable bandwidth [4] while processing the workloads in such a way that the workload requirements are satisfied, then the workload would
experience only a very minimal interference.

In order to validate the premise, we consider two bench￾marks from SPEC2017 as the workload (one foreground (FG) task and one background (BG) task), which are executed on the cores in an isolated manner. The benchmarks were profiled a priori measuring their memory bandwidth consumption to understand if they are memory heavy in execution. We use the metric instructions-per-cycle(IPC) via the perf tool to compare the performance. The BG benchmark is memory heavy in comparison to the FG benchmark, and hence it depicts lower IPC. When the workloads are co-scheduled on different cores (without any regulation), we observe that the workloads suffer a drop in the IPC (instruction-per-cycle) values, as shown in Fig. 1. Subsequently, we ensure the cores are allocated certain predefined budget of memory bandwidth for a certain interval and replenished every cycle. This is done by making use of the
performance monitoring counters (PMC).The core is throttled if it exhausts the budget within the period T. By statically allocating certain fixed bandwidth budget among the cores and throttling the cores on exhaustion we find that the workloads performed better, which is indicated by the higher IPC values (solid lines in Fig. 1) compared to the earlier scenario where workloads where allowed to run without any regulation or throttling (dotted lines in Fig. 1). The primary reason for this behavior is that the workloads experiences a contention at the DRAM. A simple static allocation and throttling of cores reduces the possibilities of experiencing such contention at the DRAM controller. We make the following contributions in this
work:
We propose a novel kernel space memory bandwidth  regulation mechanism LMS-AR: LMS Prediction-based Adaptive Regulator, which can periodically estimate the memory bandwidth requirement of the workloads running, by using an adaptive filtering technique.
1. We implement a scheme to regulate the memory band￾width allocation, outside of the cores as a loadable Linux
kernel module and deploy it on COTS hardware. 
2. We implement a scheme to regulate the memory band￾width allocation, outside of the cores as a loadable Linux
kernel module and deploy it on COTS hardware.
3. We execute various types of workloads using SPEC2017 to evaluate the performance of the regulation scheme.

<img width="644" height="405" alt="image" src="https://github.com/user-attachments/assets/d52586d6-76cb-44d9-b466-929eeeb3be24" />




## III. SYSTEM OVERVIEW
The primary components of the system architecture are illustrated in Fig. 2. The hardware setup consists of a multi core platform, which interfaces with a shared DRAM. The platform used supports a performance monitoring unit (PMU) for each CPU core, that helps to track the Last Level Cache (LLC) misses and write-backs due to load or store instructions. The core that runs the regulator is termed as the master core and the ones which are throttled are called the regulated cores. The proposed LMS-AR memory bandwidth regulator resides as a module within the kernel space (shown as dotted rectangle in Fig. 2). It contains a bandwidth estimator and a bandwidth regulator that is exclusively executed on the master Core (Core 0). The regulator does not maintain a timer, however it periodically wakes up to perform estimation and replenishment of the bandwidth for each core. This interval between successive resource replenishments is treated as the regulation period T. The bandwidth estimator analyzes the memory bandwidth consumed by each CPU core during the
past regulation periods and estimates the requirement for the upcoming regulation interval. The bandwidth regulator is responsible to 1) replenish the bandwidth to each CPU core using a resource allocation scheme, and 2) un-throttle the CPU  core at start of the regulation interval if the core is in throttled state. The regulator ensures that bandwidth consumed does not exceed a predefined bandwidth allocation for the system as a whole. Additionally, each core is associated with 1) a high priority task which acts as throttler that suspends the core and thereby blocks execution of tasks in that core, in turn blocking the memory transaction originating from the core, and 2) an interrupt handler which is triggered when the
bandwidth budget is exhausted. The CPU generates a lot of read and write memory transactions typically known as the load and store instructions.Upon a load or store instruction resulting in a cache miss, a read transaction is issued to retrieve the corresponding cache block from main memory. Should the evicted line carry dirty data, it is flushed to memory through a write transaction known as a cache write-back. The total number of memory accesses incurred by a core can be approximated by summing LLC misses and write-back transactions. Hence, the estimator keeps track of the number of LLC cache misses and write-backs generated by each CPU core that is available from Performance Monitoring Unit (PMU) in order to compute the
future requirements for bandwidth.


<img width="597" height="560" alt="image" src="https://github.com/user-attachments/assets/50431588-d09f-4a31-84bd-11c7b89bfe4b" />


## IV. LMS-AR: LMS PREDICTION-BASED ADAPTIVE
Our proposed LMS-AR regulation mechanism consists of a LMS Prediction-based bandwidth estimator, an adaptive regulator and the necessary logic to throttle the core. These proposed blocks are explained in detail in the following subsections.

### A. LMS based Estimator
The memory bandwidth demands of workloads running on individual cores are inherently dynamic and lack discernible patterns that could be reliably exploited for workload-level estimation. As a result, the predictor must meet three key requirements: (1) it must accurately forecast bandwidth de-
mand for the upcoming regulation interval; (2) it must respond quickly to fluctuations in bandwidth consumption; and (3) it must be simple enough to implement within a Linux kernel module with acceptable runtime overhead. These requirements make the Linear Least Mean Square (LMS) algorithm a natural fit for the prediction model. The LMS algorithm [5] is a well-established adaptive filtering technique that iteratively refines filter coefficients to minimize the mean square error between a desired signal and the filter output. Its low computational complexity and ease of implementation make it attractive for a wide range of prediction and time-series forecasting tasks. The prediction model maintains a per-core history of ob-
served memory bandwidth and estimates the bandwidth requirement for the next regulation interval as a weighted linear combination of past observations. The predictor weights are learned online through recursive updates performed at the end of each regulation period. Specifically, we employ the LMS
predictor to forecast the memory bandwidth demand of each CPU core based on its consumption over preceding regulation intervals.


Let bc[t] denote the measured bandwidth of core c at interval t. The predicted bandwidth at interval (t + 1) is expressed as:
<img width="591" height="82" alt="image" src="https://github.com/user-attachments/assets/f5704ca1-dd42-4d5d-b15c-ecefa586e879" />
where N is the number of historical samples retained, and  wi[t] for i = 0, . . . , N −1 are the predictor weight coefficients,which are unknown at the start of each prediction cycle. The weight vector and input vector are defined as:
<img width="588" height="132" alt="image" src="https://github.com/user-attachments/assets/8e6e9665-07bf-44cb-88f7-ed17fa2e6b76" />

The weights are adapted to minimize the prediction error e[t], defined as the difference between the true and predicted bandwidth values:
<img width="595" height="64" alt="image" src="https://github.com/user-attachments/assets/4f0a3113-1f54-40b2-9776-c869c784046b" />
Substituting Equation~(1) into Equation~(4) yields:

<img width="557" height="67" alt="image" src="https://github.com/user-attachments/assets/cae4d21b-695a-413b-a3b4-46347d198b6c" />

The weight vector is initialized to a small value and updated at the end of each regulation interval according to the standard LMS update rule:
<img width="574" height="54" alt="image" src="https://github.com/user-attachments/assets/77e7195b-e21a-4178-af9b-07b99c0576d1" />

where η is the learning rate. To reduce sensitivity to the choice of η, a normalized variant of Equation (6) is adopted,in which the step size is scaled by the energy of the input vector.

### B. Implementation


### C. Regulator

    **TODO**: mention that the significance of per core  BW limit B_c^{max} and how it is derived is explained in tech report.
### D. Stalling the core

## V. EXPERIMENTAL EVALUATIONS

### Section C. Sustainable Bandwidth Assessment
Sustainable bandwidth is the bandwidth the memory controller of a DRAM withstands without resulting in over saturation Determining the sustainable bandwidth of the system is a significant step setting the limits of how much memory bandwidth a core or a set of cores can utilize in the system without leading to interference. In this context, we reuse publicly available _Bench_ tool to perform,  sustainable bandwidth measurements for our platform. Based on the measurement we fix the sustainable bandwidth at $B_{sustain}^r = 6000 MB/s$ for reads and $B_{sustain}^w = 4000 MB/s$ for writes on our setup. This Techinical report provides further details on the assessment.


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

<!--img width="492" height="640" alt="Table1-Workload Classification" src="https://github.com/user-attachments/assets/469a1aa3-ec97-4de3-bb30-e6c28c13b42e" /-->

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/sudar/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/sudar/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.51in;
	mso-footer-margin:.51in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:1;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{background:yellow;
	mso-pattern:yellow none;}
.xl64
	{font-weight:700;}
.xl65
	{font-weight:700;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl66
	{background:#F1A983;
	mso-pattern:#FF99CC none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Workload   Name | perf_read_bw(MiB/s) | perf_write_bw(MiB/s) | Sum BW(MiB/s) | Classification
-- | -- | -- | -- | --
619.lbm_s | 4707.96659 | 3545.85888 | 8253.82547 | H
503.bwaves_r | 4410.625 | 1056.159 | 5466.784 | H
603.bwaves_s | 3521.6737 | 843.7483 | 4365.422 | H
519.lbm_r | 2646.60588 | 1506.66 | 4153.26588 | H
654.roms_s | 2589.45333 | 1095.228666 | 3684.681996 | H
554.roms_r | 2362.41 | 1023.21428 | 3385.62428 | H
621.wrf_s | 1817.757 | 1056.12342 | 2873.88042 | H
521.wrf_r | 1807.8822 | 1052.73085 | 2860.61305 | H
607.cactuBSSN_s | 1370.77571 | 871.2328 | 2242.00851 | H
507.cactuBSSN_r | 1369.40785 | 871.0621 | 2240.46995 | H
631.deepsjeng_s | 200.879729 | 1957.96675 | 2158.846479 | H
549.fotonik3d_r | 1130.3657 | 791.94 | 1922.3057 | M
627.cam4_s | 888.5145 | 915.23636 | 1803.75086 | M
649.fotonik3d_s | 1023.923 | 716.45 | 1740.373 | M
505.mcf_r | 1374.3972 | 244.36625 | 1618.76345 | M
628.pop2_s | 1306.81625 | 296.7281 | 1603.54435 | M
605.mcf_s | 1353.90675 | 244.7515 | 1598.65825 | M
620.omnetpp_s | 755.5292 | 443.2646 | 1198.7938 | M
657.xz_s | 168.81368 | 966.368421 | 1135.182101 | M
557.xz_r | 160.6747 | 961.7139 | 1122.3886 | M
520.omnetpp_r | 700.0585 | 410.8635 | 1110.922 | M
527.cam4_r | 524.8903 | 416.48322 | 941.37352 | M
531.deepsjeng_r | 125.25879 | 488.9152 | 614.17399 | L
625.x264_s | 253.05012 | 91.96233 | 345.01245 | L
525.x264_r | 251.41831 | 91.7197 | 343.13801 | L
508.namd_r | 195.2099 | 74.38375 | 269.59365 | L
526.blender_r | 98.51 | 131.7666 | 230.2766 | L
510.parest_r | 35.3722 | 119.4259 | 154.7981 | L
502.gcc_r | 25.476 | 17.226 | 42.702 | L
523.xalancbmk_r | 21.72 | 20.06 | 41.78 | L
623.xalancbmk_s | 19.92 | 19.963333 | 39.883333 | L
602.gcc_s | 20.47666 | 16.463333 | 36.939993 | L
641.leela_s | 7.492 | 16.0685 | 23.5605 | L
538.imagick_r | 12.30666 | 10.31 | 22.61666 | L
638.imagick_s | 12.056666 | 10.10333 | 22.159996 | L
500.perlbench_r | 7.68 | 14.286 | 21.966 | L
541.leela_r | 5.466 | 14.507 | 19.973 | L
600.perlbench_s | 6.09705 | 13.13348 | 19.23053 | L
511.povray_r | 8.07499 | 6.3875 | 14.46249 | L
544.nab_r | 0.44 | 0.01 | 0.45 | VL
548.exchange2_r | 0.388666 | 0.04566 | 0.434326 | VL
644.nab_s | 0.334999 | 0.023 | 0.357999 | VL
648.exchange2_s | 0.415 | 0.0386666 | 0.4536666 | VL



</body>

</html>

#### The Workload characteristics visualization  for (log scale ) Low and Very Low and (linear scale) for High and Medium memory bandwidth.


<img width="1000" height="2500" alt="spec_cpu2017_bw_dual_scale" src="https://github.com/user-attachments/assets/8a05ca78-37b2-4ca4-bdf7-d42cef03e62a" />


### Section E. Evaluations on 2-core Setup

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/sudar/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/sudar/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">

Foreground task | LLC-load-misses | LLC-store-misses | uncore_imc/data_reads/ in MIB | uncore_imc/data_writes/ in MiB | IPC
-- | -- | -- | -- | -- | --
619.lbm_s (Run Alone) | 475501764 | 959591246 | 101478.39 | 74475.04 | 0.5
619.lbm_s (coschduled) | 217591827 | 435743459 | 79543.03 | 55447.04 | 0.57

</body>

</html>



