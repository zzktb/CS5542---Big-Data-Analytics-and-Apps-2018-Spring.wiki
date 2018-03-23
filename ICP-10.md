### Team 2-2, Fei Wu (ID 24), Zhaobin Zhang (ID 25)

### Inception Model

**Train the given dataset(given in source code) for 100 iterations using the inception model and report accuracy. Provide TensorBoard visualizations for Training, weights, loss etc. and validation.**

***

### Experiment 1: n_iter=200

* Training Result

![default_train](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-10/Documentation/default.png?raw=true)

* Test Result

![default_test](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-10/Documentation/prediction_default.png?raw=true)

### Experiment 2: n_iter=100

* Training Result

![train_100](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-10/Documentation/iter100.png?raw=true)

* Test Result

![test_100](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-10/Documentation/prediction_iter100.png?raw=true)

### Tensorboard Visualization

![tensorboard](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-10/Documentation/tb.png?raw=true)

### Conclusion & Analysis

There is only tiny difference when the number of iteration times decreases to 100 from 200. This demonstrates that Inception is a pretty good model. And with more iteration times, the accuracy will still keep improving. Therefore, in real applications, the number of iteration times should keep increase until the accuracy no longer improves.