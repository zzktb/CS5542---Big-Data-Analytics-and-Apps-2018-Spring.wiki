## Team 2-2, Zhaobin Zhang (ID: 25), Fei Wu (ID: 24)

![Question](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/q.png?raw=true)

### The baseline params
* Filter Numbers: 32, 64, 1024
* Optimizer: Adam

### The baseline results

![baseline](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/baseline.png?raw=true)

### In order to verify how the number of filters and the optimizer affect the performance, we have 3 settings.

* Setting 1: Only change optimizer to Adagrad

![only_optimizer](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/baseline_AdagradOptimizer.png?raw=true)

* Setting 2: Only change filter numbers to 16, 36, 128

![only_filter_size](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/Adam.png?raw=true)

* Setting 3: Change both Optimizer and number of filters, e.g., Adagrad + [16, 36, 128]

![both_changed](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/AdagradOptimizer_changed_filtersize.png?raw=true)

### Tensorboard snapshots

* Cross-entropy loss curve

![scalar](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/tb-scalar.png?raw=true)

* Graph

![graph](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/tb-graph.png?raw=true)

* Histogram

![hist](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/tb-histogram.png?raw=true)

* Distribution

![dist](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP_9/Documentation/tf-distribution.png?raw=true)

### Conclusion
1. Adam is much better than Adagrad. It leads to faster convergence.
2. There is only tiny difference when only changing the number of filters. This can be inferred that the number of filters does not really matter in this case. 