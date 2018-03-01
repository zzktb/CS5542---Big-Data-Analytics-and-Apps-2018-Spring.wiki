## Spark Programming for Image Classification/Detection and Android Application Development

### Team 2-2 Zhaobin Zhang (ID: 25), Fei Wu (ID: 24)

***

## 1. Spark Programming for Image Classification

**Description**: Write a spark program for the following Machine Learning Task. Use the  project   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.In the Wiki Page, include a brief description of your dataset and your approach and results for image classification.

**Dataset**: The training frames are extracted from a video contains animals (coati, horse, lion). Here are a glimpse of the training frames.

* Coati

![coati](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/coati.JPG?raw=true)

* Horse

![horse](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/horse.JPG?raw=true)

* Lion

![lion](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/lion.JPG?raw=true)

The test frames are:

* coati_test

![coati_test](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/coati-test.JPG?raw=true)

* horse_test

![horst_test](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/horse_test.JPG?raw=true)

* lion_test

![lion_test](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/lion_test.JPG?raw=true)

## Feature Extraction

![feature_extraction](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/key_frame_extraction.JPG?raw=true)

## Object Detection

![obj_detection](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/obj_detection.JPG?raw=true)

### An example of detected object

![coati_detection](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/coati_detection.png?raw=true)

## Image Classification

### Decision Tree

The accuracy of Decision Tree is 1/3 as you can see from the picture below. This also indicates lots of potential of current algorithm.

![decision_tree](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-6/Documentation/dt.png?raw=true)

### Random Forest Tree

The accuracy of random forest tree is still 1/3. Not very high, but still reasonable. 

![RF](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-6/Documentation/rf.JPG?raw=true)

## 2. Android Application using Spark/Clarifai API

We finished all the configuration for the given example code, but didn't figure out how to modify the code. We don't have Android development experience.

* Login Interface

![login](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/android_1.JPG?raw=true)

* Translate interface

![translate](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-3/Documentation/android_2.JPG?raw=true)