## Performance analysis
We used Hyperledger Caliper to measure the performance of our system based on our own written benchmark and multiple configurations. 

We evaluate our system against two different databases, Couchdb and Goleveldb and two orderer services, Raft and Kafka. 

We used the Google Cloud Platform to run a \ac{VM} instance and test our application and collect performance analysis data. The machine model is n2-highcpu-8 which includes eight virtual CPUs and 8 GB of memory. All the tests are run on the same virtual machine, as Caliper emulates workload distribution between several clients. The performance reports are located in caliper/reports directory. 