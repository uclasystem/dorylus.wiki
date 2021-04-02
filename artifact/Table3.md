# Table 3/Figure 7 - Comparing Performance and Cost of Dorylus Variants
Back to [Artifact (Home)](./Artifact.md)

## Goal
The goal of these experiments is to compare the performance and cost of the different
variants of Dorylus, specifically the serverless, CPU, and GPU backends.
Table 3 contains all of these raw results of these two metrics.
Figure 7 combines them to show the relation between them and how they translate into
value which measures the performance per dollar of a certain backend and compares
the performance per dollar of each variants normalized to that of the GPU-only
version.
Therefore, note that Figure 7 values can be calculated using Table 3.

Note from the paper that we chose to use the Dorylus async (s=0) variant for
the majority of tests as it provided the best performance while still
maintaining accuracy (except on reddit-large).
We therefore only run the Dorylus version here that we reported in the paper.

Because cost is a major focus for this section we provide the cost of the
different instances we used in our clusters ([link to source](https://aws.amazon.com/ec2/pricing/on-demand/)). Use this info for determining the Cost column of Table 3.

- c5.2xlarge:	$0.34
- c5n.2xlarge:	$0.432
- c5n.4xlarge:	$0.864
- p3.2xlarge:	$3.06

**NOTE:** These experiments can be quite time consuming as each of them involves
running a neural network to convergence.
In addition, we have noticed that the script to calculate Lambda costs
can take a very long time to run when running for many epochs as this creates
a huge amount of logs to parse through to get the runtimes.
We welcome you to run the full benchmark if time allows, however, we also
suggest extrapolating about how much time it takes to run to convergence as
a time saver seeing as the epoch times are highly consistent.

## GCN

### Reddit-small
To run this experiment, the command is similar to that which we ran before for
Figure 5:
```
./benchmarks/run-reddit-gcn --st 0 --s 0 --e 100
```
The `graphserver-out.txt` file will have the average epoch time.
We only report the average runtime for each run, so to approximate the total
time we can take the average epoch time and multiply it by the number of
epochs

To get the total cost of the lambdas, we provide a utility script called
`calculate-price.py`.
To get the output you can pass the `graphserver-out.txt` file for the run
as input.
The output will be the cost that was incurred by Lambda threads.
```
python3 calculate-price.py graphserver-out.txt
```

To run the GPU version and CPU version we can repeat the same process but we
pass the "mode" flag to let Dorylu know to run with a different backend.
Note that flags "st" and "s" are not required here as they are related to
asynchrony parameters for lambdas.
At each step, record the run times and the costs to reproduce the entries in
the table.
```
./benchmarks/run-reddit-gcn --e 100 --mode cpu
./benchmarks/run-reddit-gcn --e 100 --mode gpu
```


### Amazon
The process for all the following graphs is similar.
Run the corresponding benchmark script, for the different backends (commands
below) and then record the runtime from each in `graphserver-out.txt`.
Also run `calculate-price.py` to get the cost of training.

To avoid redundancy, I will report only the benchmark commands that need to
be run from this point on, however the process is the same as mentioned here.
Don't hesitate to reach out if there are questions.

```
./benchmarks/run-amazon-gcn --e 100 --st 0 --s 0
./benchmarks/run-amazon-gcn --e 100 --mode cpu
./benchmarks/run-amazon-gcn --e 100 --mode gpu
```

### Reddit-large
```
./benchmarks/run-reddit-large-gcn --e 100 --st 0 --s 0
./benchmarks/run-reddit-large-gcn --e 100 --mode cpu
./benchmarks/run-reddit-large-gcn --e 100 --mode gpu
```


### Friendster
```
./benchmarks/run-friendster-gcn --e 100 --st 0 --s 0
./benchmarks/run-friendster-gcn --e 100 --mode cpu
./benchmarks/run-friendster-gcn --e 100 --mode gpu
```

## GAT
For GAT there is no real difference in the process except that the benchmarks
run are now running the GAT model.
Therefore, the process is the same as above:
1. Run the benchmark script
2. Note down its runtime for the "Time" column of the table
3. Run `calculate-price.py` to get the "Cost" column

### Reddit-small
```
./benchmarks/run-reddit-gat --e 100 --st 0 --s 0
./benchmarks/run-reddit-gat --e 100 --mode cpu
./benchmarks/run-reddit-gat --e 100 --mode gpu
```


### Amazon
```
./benchmarks/run-amazon-gat --e 100 --st 0 --s 0
./benchmarks/run-amazon-gat --e 100 --mode cpu
./benchmarks/run-amazon-gat --e 100 --mode gpu
```

# Figure 7
To reproduce Figure 7 we can use the metrics from Table 3 to compute the
value for each variant of Dorylus on each dataset.
Value is computed as
```
V = 1 / (T x C)
```
where 'T' is the Time in seconds and 'C' is the cost.

In the figure, all of the values are reported relative to the baseline
of the GPU, so the first step in creating the figure is to compute the
value of the GPU variant for a given dataset.

Then compute the value of the CPU and serverless backends and compute
the final normalized score, for example `Value(λ) / Value(GPU)` to
get the values on the graph in Figure 7.
