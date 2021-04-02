# Figure 5 & 6 - Sync / Async Training Comparions for Accuracy and Running Time
Back to [Artifact (Home)](./Artifact)

## Goal
The goal of this experiment is to compare the convergence speed of three versions of Dorylus, a synchronous version with full intra-layer pipelining (pipe), and two asynchronous versions using s = 0 and s = 1 as the staleness values over Reddit-small, Amazon, and Reddit-large graphs.

## Reddit-small

Step 1: we first run Dorylus-pipe to convergence (which is 100 epochs for reddit-small):

```bash
./benchmarks/run-reddit-gcn --st 0 --e 100
```

Collect the accuracy data per epoch reported by the weight server from `weightserver-out.txt` to plot fig 5, and **use the final accuracy as the `<target acc>`** in following Reddit-small experiments.

Collect the average running time per epoch reported by the graph server from `graphserver-out.txt` to plot figure 6.

Step 2: run async (s=0) version with target accuracy:

```bash
./benchmarks/run-reddit-gcn --st 0 --s 0 --t <target acc>
```

Again, collect the accuracy data per epoch from `weightserver-out.txt` and average running time per epoch from `graphserver-out.txt`. Note that to plot figure 6 we only need the `Average async epoch time` fields.

Step 3: run async (s=1) version with target accuracy:

```bash
./benchmarks/run-reddit-gcn --st 0 --s 1 --t <target acc>
```

The data collection procedure is similar to that in Step 2.

When you have finished these steps you will have all the data needed to
reproduce the first graph of Figure 5 for accuracy on Reddit.

## Amazon

The methodology is the same as the experiments on Reddit-small, but note that it only takes 70 epochs for Dorylus-pipe to converge on Amazon.

Step 1: run Dorylus-pipe to convergence (70 epochs):

```bash
./benchmarks/run-amazon-gcn --st 0 --e 70
```

As we have done in the Reddit-small experiments, we collect the accuracy data and average epoch time data from `weightserver-out.txt` and `graphserver-out.txt`. Record the final accuracy as the `<target acc>` in following Amazon experiments.

Step 2: run async (s=0) version with target accuracy:

```bash
./benchmarks/run-amazon-gcn --st 0 --s 0 --t <target acc>
```

Collect the accuracy data and average epoch time data similarly.

Step 3: run async (s=1) version with target accuracy:

```bash
./benchmarks/run-amazon-gcn --st 0 --s 1 --t <target acc>
```

Collect the accuracy data and average epoch time data similarly.

When you have finished these steps you will have all the data needed to
reproduce the first graph of Figure 5 for accuracy on Amazon.

## Reddit-large

The experiments still follow the same methodology. It takes Dorylus-pipe 95 epochs to converge on Reddit-large.

Step 1: run Dorylus-pipe to convergence (95 epochs):

```bash
./benchmarks/run-reddit-large-gcn --st 0 --e 95
```

As we have done in the Reddit-small experiments, we collect the accuracy data and average epoch time data from `weightserver-out.txt` and `graphserver-out.txt`. Record the final accuracy as the `<target acc>` in following Amazon experiments.

Step 2: run async (s=0) version with target accuracy:

```bash
./benchmarks/run-reddit-large-gcn --st 0 --s 0 --t <target acc>
```

Collect the accuracy data and average epoch time data similarly.

Step 3: run async (s=1) version with target accuracy:

```bash
./benchmarks/run-reddit-large-gcn --st 0 --s 1 --t <target acc>
```

Collect the accuracy data and average epoch time data similarly.

When you have finished these steps you will have all the data needed to
reproduce the first graph of Figure 5 for accuracy on Reddit-large.
