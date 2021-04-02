# Getting Started Instructions

This artifact includes the prototype implementation of Dorylus.
For artifact evaluators of OSDI 2021, we provide access to our cloud
to facilitate the process of artifact evaluation.
We also provide several scripts that will allow you to automate
running the experiments.
*However*, for anyone interested or for any future artifact users, we
also provide detailed descriptions of how to set up Dorylus with your
own AWS account, as well as detailed descriptions of all the different
functionality that we currently automate. (Available at
[Running Dorylus from Scratch](./Details))

Our goal is to reconstruct the key results from our paper, so we focus
on Figure 5 and Figure 6, comparing different levels of asynchrony, as
well as Table 3 and Figure 7, comparing runtimes and costs of different
Dorylus backends.

## For Artifact Evaluators
Please contact us for access to an EC2 instance from which you can run
the experiments.
Please provide us with your public key and then access the instance
by connecting through:
```
ssh ubuntu@ec2-3-142-178-83.us-east-2.compute.amazonaws.com
```
This instance should facilitate artifact evaluation as it has Dorylus
configured and is ready to run with AWS.
However, we have provided the instructions on setting up a machine
(which does not have to be an EC2 instance) for getting the dependencies
and running Dorylus.

To start run the following commands:
```
cd dorylus/
source venv/bin/activate
```

### Running Dorylus
**For Artifact Evaluators** we provide a series of scripts to automatically
run our experiments.
These scripts will deal with:
- Allocating instances to the cluster
- Configuring the cluster
- Mounting an NFS server to access the datasets
- Compiling Dorylus
- Running the Benchmark

**Important Note:** As we provide access to our instance to run the experiments,
running the system while another reviewer is using it will lead to their
results and cluster information being overwritten.
We ask that if possible, reviewers find some way not to run their
experiments simultaneously.

While we automate these steps to facilitate the job of reviewers, we will provide
descriptions of each step for anyone that is interested and also for those
without access to the EC2 resources we provide directly.

For the first experiment, running a GCN on reddit, find the script in
`dorylus/benchmarks` called `run-reddit-gcn`.
This script configure the cluster and run the experiment with the same
configuration as given in the paper.
After it is completed, the output of each context will be collected in the
following files:
- `graphserver-out.txt`
- `weightserver-out.txt`
If these already exist, they probably belong to a different reviewer.

**Kicking the Tires:**
To test that everything is configured correctly, please run the command:
```
$./benchmarks/run-reddit-gcn --e 10
```
This script will run the Graph Convolutional Network model on the Reddit
dataset for 10 epochs.

### Common Issues and Their Fixes
Our scripts run each experiment as an end-to-end set of tasks, meaning we allocate
a new set of instances for the experiments and also terminate them at the end.
This helps us to ensure ease of use for you as well as keep our AWS costs low.

We have noticed that on occasion the program will get stuck while shutting down,
which will stop this process.
If this is the case, all of the results will already have been produced, so you
do not need to rerun the experiment.
However, the instances will still be alive so we ask that you please run the
command
```
./gnnman/terminate-servers
```
which will terminate all the `graph` and `weight` servers and reset the cluster.


### Moving Forward
If this is working properly, please either move on to the **Detailed Instructions**
section to produce the results for the remaining figures.
Optionally, look at the [Running Dorylus from Scratch](./Details)
sections to get a clearer picture of what is happening within the scripts.
We provide sections describing the following:
- Managing a Dorylus cluster with our `ec2man` python module
- Preparing a dataset to run with Dorylus
- Preparing a machine to run Dorylus including building dependencies


# Detailed Instructions

The next few sections will give in depth instructions of how to use the
benchmarking scripts to run the experiments in the paper as well as
to collect the data needed to reproduce the figures.

As you move on to the full experiments please keep in mind the **Common Issues**
mentioned above in case the problem arises again.

See each of these sections for instructions on how to reproduce results:
## [Figure 5/Figure 6 - Sync/Async Training Comparisons](./Figure-5-&-6---Sync---Async-Training-Comparions-for-Accuracy-and-Running-Time)
## [Table 3/Figure 7 - Comparing Performance and Cost of Dorylus Variants](./Table-3-&-Figure-7-Comparing-Performance-and-Cost-of-Dorylus-Variants)
