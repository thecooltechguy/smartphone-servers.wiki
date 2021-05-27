Note: This will be expanded as we complete benchmarking tasks

## _A. Microbenchmarking_
<img src="https://github.com/thecooltechguy/smartphone-servers/blob/main/reports/images/micros.png" width="400" align="left">
We microbenchmarked our Nexus 4 phones against several consumer laptops using the Linux Sysbench utility. The results indicate that the Nexus 4 phones are approximately 30 times slower than our laptops. 

## _B. End-to-end Benchmarks_
We also evaluate our system by running a variety of common cloud workloads on the data center. We evaluate the ability of the data center to handle each of these workloads by measuring: (1) The average latency of the jobs; (2) The success rate of the jobs; and (3) The rate of battery depletion while running each type of workload. The latency is defined as the total time elapsed between the submission of the job and the return of the completed result to the user. A successful job is defined as a job that completed and returned a result within the specified time limit. 