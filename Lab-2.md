## Zhaobin Zhang (ID 25) Fei Wu (ID 24) Team 2-2

***

# PART I: Image Annotation

Code can be found [here](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/tree/master/Lab-2/VideoAnnotation).

## Test sequence

1. SampleVideo_360x240_1mb.mkv (294 frames)
2. SampleVideo_640x360_1mb.mkv (198 frames)
3. SampleVideo_720x480_1mb.mkv (175 frames)

## Key Frame Detection

1. Use DoGSIFTEngine to extract keyframes which are frames of `matcher.getMatches().size()` smaller than a threshold.
2. Save all the frames and key frames.

* Size of matches will be printed out while program is running.

![matches_size](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/matches_size.png?raw=true)

### Results

* Extracted frames (294 for test sequence 1)

![frames](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/frames.png?raw=true)

* Key frames

![key_frames](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/key_frames.png?raw=true)

* Key Frame 1 from sequence 1

![key_frame1](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/0_0.9835255354200988.jpg?raw=true)

* Key Frame 2 from sequence 1

![key_frame2](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/209_0.004942339373970346.jpg?raw=true)

## Image Annotation

1. Before building Clarifai object, need to change appID and secret.
2. Use Clarifai to annotate frames with different categories for different regions, also with corresponding probabilities.

### Results
* Annotated keyframes

![annotated_1](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/annotated_1.png?raw=true)

* Details of annotation can be found in file [`Documentation/projectdata-annotationOutput-seq1.txt`](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/projectdata-annotationOutput-seq1.txt)

### For sequence 2 and Sequence 3, the same process will be repeated. Annotated key frames are directly given as below.

* Sequence 2

details of annotation can be found in file [`Documentation/projectdata-annotationOutput-seq2.txt`](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/projectdata-annotationOutput-seq2.txt)

![annotated_2](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/annotated_2.png?raw=true)

* Sequence 3

details of annotation can be found in file [`Documentation/projectdata-annotationOutput-seq3.txt`](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/projectdata-annotationOutput-seq3.txt)

![annotated_3](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/VideoAnnotation/Documentation/annotated_3.png?raw=true)


***

# PART II: Image Classification

### Random Forest Tree

![random_forest_tree_result](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/Classification/Documentation/random_forest_tree.png?raw=true)

### Decision Forest Tree

![decision_tree](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/Classification/Documentation/decision_tree.png?raw=true)

### Naive Bayes 

![naive_bayes](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-2/Classification/Documentation/naive_bayes.png?raw=true)