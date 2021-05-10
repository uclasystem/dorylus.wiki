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

**Update 05/09/2021: Refer to "Understand the ouput" section for details about reproducing figures and tables.**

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

## Understand the output

Note: the scripts linked here have already been put onto the artifact server we provided inside `${HOME}/dorylus/miscs/scripts`.
So if you are using that artifact server, you can find the script directly without downloading it through links here.

After each experiment, we will get two output files: `graphserver-out.txt` and `weightserver-out.txt`.

### Re-plot Figure 5
To reproduce Figure 5, we only need the `weightserver-out.txt` file to get accuracy data points per epoch. Here is an example:

```
...
[ WS   0 ] Epoch 1, acc: 0.0149, loss: 3.8260
...
[ WS   0 ] Epoch 2, acc: 0.4108, loss: 2.5723
...
[ WS   0 ] Epoch 100, acc: 0.9427, loss: 0.2611
```

The `acc` field printed out here is what we need. We provide a script [`parse-weightserver.py`](https://github.com/uclasystem/dorylus/blob/artifact/miscs/scripts/parse-weightserver.py) to parse the `weightserver-out.txt` file.
The script takes three arugments:

```bash
python parse-weightserver.py <path to weightserver-out file> <dataset> <mode>
```

, where

* `<path to weightserver-out file>` points the script to the `weightserver-out.txt` log file;
* `<dataset>` should be `reddit-small`, `amazon`, or `reddit-large`;
* `<mode>` should be `sync`, `s=0`, or `s=1`.

The output is written to `<dataset>-acc-<mode>.txt` in the same directory where the `parse-weightserver.py` script is.

After collecting the accuracy data of all three modes of the same dataset (i.e., having all three `<dataset>-acc-<mode>.txt` files), we can re-plot Figure 5 with [`plot-fig5.py`](https://github.com/uclasystem/dorylus/blob/artifact/miscs/scripts/plot-fig5.py):

```bash
python plot-fig5.py <dataset>
```

Again, `<dataset>` here is `reddit-small`, `amazon`, or `reddit-large`.

### Verify Figure 6

We only need the `graphserver-out.txt` file to get per-epoch running time. An example of `graphserver-out.txt` when running with `s=0` could be:

```
...
<till the end of the file>
...
[ Node   0 ]  FINISHED epoch 100. Total finished 2
[ Node   0 ]  <EM>: Run start time: Sun May  9 20:02:02 2021
[ Node   0 ]  <EM>: Run end time: Sun May  9 20:14:33 2021
[ Node   0 ]  <EM>: Backend LAMBDA:gcn
[ Node   0 ]  <EM>: Dataset: /filepool/reddit/parts_2/ (602, 128, 41)
[ Node   0 ]  <EM>: staleness: 0
[ Node   0 ]  <EM>: 1 sync epochs and 99 async epochs
[ Node   0 ]  <EM>: Using 80 lambdas
[ Node   0 ]  <EM>: Initialization takes 4982.981 ms
[ Node   0 ]  Relaunched Lambda Cnt: 1
[ Node   0 ]  <EM>: Average  sync epoch time 8923.699 ms
[ Node   1 ]  <EM>: Average  sync epoch time 8923.588 ms
[ Node   1 ]  <EM>: Average async epoch time 7492.999 ms
[ Node   0 ]  <EM>: Average async epoch time 7495.777 ms
```

The `staleness` field indicates the running mode. `staleness = 4294967295` represents the sync mode. (Sorry if this looks confusing).

We suggest to rename the `graphserver-out.txt` to something like `<dataset>-graphserver-<mode>.txt` because we will also use it to calculate the cost when reproducing Table 3 and Figure 7.

The per-epoch time of `Dorylus-pipe` in Figure 6 is the `Average sync epoch time` in the log.
The per-epoch time of `Dorylus-Async (s=0)` and `Dorylus-Async (s=1)` in corresponds to the `Average async epoch time` field.

Note that Dorylus will also run one sync epoch as a warm up even in async modes. But we only need the **Average async epoch time** in async mode.

Normalize the async epoch times to the sync epoch time for each dataset, we can reproduce Figure 6.

The actual running time may vary run by run, but the key conclusion of Figure 6 is "async s=0" is faster than "sync", and the "async s=1" mode is the fastest.
