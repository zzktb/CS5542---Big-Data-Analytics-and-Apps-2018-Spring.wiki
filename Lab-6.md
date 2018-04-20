## Team 2-2, Member 1: Zhaobin Zhang (ID 25), Member 2: Fei Wu (ID 24)

# Create the following Android Applications:
1. Image classification (fuzzy) and object detection through the Spark API(the same as Lab 3 assignment).
2. TensorFlow Server REST API & Web Client.
3. Image Classification using Tensorflow Lite.

## 1. Image classification (fuzzy) and object detection through Spark API

From the results of Lab-3 of which link is here [https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/wiki/Lab-3](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/wiki/Lab-3). We can see that the approximate prediction accuracy is 33.33% which is neither very high nor very low. 

This method is based on conventional algorithms, e.g., keypoint detection, feature extraction and calculating the distance between each correspondence. Next two section will talk about Deep-based methods which are very popular now.

## 2. Tensorflow & Web Client

* Set image dataset. In this case, we will use hat as the test images. Please see the figure below. 

   ![images](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-6/Documentation/images.png?raw=true)

* Wrap up the code. Specify the query image and call FLASK interface to generate web.

   `set FLASK_APP=label_image.py`

   `python -m flask run`

   ![code](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-6/Documentation/code_screenshot.png?raw=true)

* The web interface screenshot.

   Paste the url `http://127.0.0.1:5000/` to browser and hit Enter.

   ![web](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-6/Documentation/web.png?raw=true)

## 3. Tensorflow Lite

* Need to comment line 11-13 before making any modifications and running the code. Please see the figure below. 

   ![android_image](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-6/Documentation/android_code.png?raw=true)

* Screenshots of the Android phone and the Tensorflow Lite App.

   ![phone_1](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-6/Documentation/phone_1.png?raw=true) ![phone_2](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-6/Documentation/phone_2.png?raw=true)

# 4. Conclusions & Discussion

To the best of our knowledge, deep learning methods are much better than conventional methods. The first category, random forest, naive baysien and decision tree are very commonly used hand-crafted methods. They do classification by detecting the key points on the images, and perform feature extraction and correspondence matching. This is working reasonably before CNN come to people's lives. Since 2012 Alex first developed an CNN for Large Scale Image Challenge and won the champion. CNN has become the dominant topics the researchers are interested in. Afterwards, more and more excellent CNN achiectures were proposed and acieved astonishingly great improvement compared with conventional methods. To name a few, RNN, ResNet, Inception, GAN. They have been widely used in various computer vision tasks, e.g., image completion, translation, style transfer, classification, object detection, text generation, etc. Therefore, if properly tuned, the inception model is guaranteed to achieve better performance than the others. But the drawback of CNN and deep-based methods are more complicated model, more training samples, better hardware support and longer training time. Anyway, the CNN based methods have already been the dominant techniques to perform various computer vision tasks and still keep improving current state-of-the-art position. 
