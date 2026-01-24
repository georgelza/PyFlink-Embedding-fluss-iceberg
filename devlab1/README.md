
# Boot strapping our environment.

From within `<Project root>/devlab1/`
  
## Running a stack

Both devlab0 and devlab1 will follow the same pattern.

We start with building the containers, for this we have one set, will try and add enough comments into the Apache Flink and Apache Fluss (Incubating) Dockerfiles to make it as clear as possible what JAR's are included for what purpose/scenario.

The build is executed by executing make build inside the `<Project root>/infrastructure` directory.

After building the containers we will come to either `devlab1`  and execute the below commands. 

- make run

- make deploy, 

- make ahs or make txns 

- Execute the load generator via the `shadowtraffic/run_pg#.sh` script

- make tier.

