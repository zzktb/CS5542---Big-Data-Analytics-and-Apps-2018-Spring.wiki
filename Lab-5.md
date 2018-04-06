### Member: Fei Wu (ID: 24), Zhaobin Zhang (ID: 24)

![question](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/question.png?raw=true)


***

* Our dataset has 9 classes: adidas, coats, dresses, hat, pants, shirts, shoes, suit, watches.  Please see the picture below.

![dataset](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/dataset.png?raw=true)

* Some screenshots of the images in each category is shown below.

  **1. Adidas**

  ![adidas](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/adidas.png?raw=true)

  **2. Hat**

  ![hat](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/hat.png?raw=true)

  **3. Shoes**

  ![shoes](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/shoes.png?raw=true)

## 1. Use CNN for my project dataset

* Resave the data into MNIST data type. [[Training data in MNIST format]](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/tree/master/Lab-5/Documentation)

* Then do CNN training and classification.

The accuracy of CNN model is ~70%. Please see the picture below for details.

![accuracy_cnn](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/mnist_accuracy.png?raw=true)

* The loss curve from tensorboard.

![tensorboard](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/tensorboard.png?raw=true)

## 2. Use Inception model on my dataset

* Replace the dataset with our own dataset.

![replace_dataset](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/replace_dataset.png?raw=true)

* While retraining the Inception model, the print information.

![print_info](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/print_info.png?raw=true)

* The accuracy is pretty good, 93.7%.

![accuracy](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/accuracy.png?raw=true)

## 3. Prediction results.

In this section, one hat image will be used as one of the prediction examples. The prediction result is pretty good, as high as 98.6%.

![prediction_results](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/predict_results.png?raw=true)

## 4. Web application.

* Update the code with pre-trained model and labels. We use images from the hat as our example. 

![image_prediction](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/image_prediction.png?raw=true)

* The web interface is shown as below.

![web](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-5/Documentation/web.png?raw=true)
