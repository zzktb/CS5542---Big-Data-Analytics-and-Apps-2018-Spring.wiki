### Team 2-2: Fei Wu ID-24, Zhaobin Zhang ID-25

***

# ICP-3
Code can be found [here](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/tree/master/ICP-3).
### Linear Regression:
Implement Linear Regression Model on provided 3D Road Network (North Jutland, Denmark) Data Set.
1. Build the model using 50 iterations
2. Split data into 70% training and 30% testing
3. Report Training Mean Square Error
4. Report Test Mean Square Error

* Condition 1: Change iterations while keep step = 0.000001

  iterations |   50   |  100   |  200   |  500   | 1000
  -----------|--------|--------|--------|--------|------
  train MSE  |  8.23  |  7.79  |  7.96  |  **7.39**  |  7.61
  test MSE   |  **5.86**  |  6.84  |  6.41  |  7.60  |  6.95

* Condition 2: Change step while keep iterations = 100

  step       |0.000001| 0.00001| 0.0001 |  0.001 | 0.01  | 0.1  |  1.0  |  10   |  20
  -----------|--------|--------|--------|--------|-------|------|-------|-------|------
  train MSE  |  7.79  |  7.75  |  7.23  |  7.85  |  6.97 | 5.92 | **6.12**  |  8.41 |  Inf
  test MSE   |  6.84  |  6.99  |  8.00  |  6.59  |  6.57 | 7.98 | 7.68  |  **4.17** |  Inf

#### Observations
1. The fitting performance is getting better with increase of iterations in a certain range.
2. Keep small step and gradually increasing iterations is a safer way to get better prediction.
3. Large step could lead to crash of the linear model.

### K-Means Clustering
Implement K-Mean Clustering on provided 3D Road Network (North Jutland, Denmark) [Data Set](https://umkc.box.com/s/82tetnw6ob9of7iuuchxj1p9u1srk95l).
1. Cluster the data into 3 and 4 classes.
2. Evaluate clustering by computing Within Set Sum of Squared Errors.
3. Compare their results.

* WSSSE at different test conditions.

  n_clusters | iterations 30  | iterations 50  |  iterations 100  |  iterations 200 
  -----------|----------------|----------------|------------------|----------------
  3     |  209665238     |    209665238   |    209665238     |  209665238 
  4     |  **49825658** |    209665234   |    49825658      |  49825658

#### Observations
1. Performance does not change much when adjusting number of iterations. 
2. Test results vary at different test conditions.


***

# ICP-2

### Spark Programming

Code can be found [here](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/tree/master/ICP-2/source).

Write a spark program to group the words in a given text file based on their starting letters.

![](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-2/documents/Capture.PNG?raw=true)

***

# ICP-1

### Complete the following installations.

* GitHub desktop and Git shell.

* ZenHub Plugin

* IDE (IntelliJ, PyCharm, Android Studio)

* sbt

* Apache Spark

* Python3

* Tensorflow

1. Screenshot of the GitHub desktop

![Github Desktop](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/1.PNG?raw=true)

2. Screenshot of Zenhub plugin in your browser

![Zenhub](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/2.PNG?raw=true)

3. Screenshots of installed IDEs IntelliJ, PyCharm and Android Studio.

![IntelliJ, PyCharm, Android Studio](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/3.PNG?raw=true)

4. Screenshot of installed sbt

![sbt](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/4.PNG?raw=true)

5. Screenshot of Spark

![Spark](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/5.PNG?raw=true)

6. Screenshot of Python version

![Python Version](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/6.PNG?raw=true)

7. Screenshot of Tensorflow run results

![Tensorflow](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-1/img/7.PNG?raw=true)