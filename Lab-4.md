### Team 2-2, Member: Zhaobin Zhang (ID 25) Fei Wu (ID 24)

![Question](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/q.png?raw=true)

## Linear Regression

We've tried two kinds of linear regression based methods: linear regression and SVM regression. As our data is directly downloaded from the Internet, the names are messed up. The first step is to rename all the names in the dataset to avoid space in the image path.

### 1. Rename image names [[Code]](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/source/rename_images.py)

After executing the python script, the names of each class will be renamed. Below shows an example from Class "adidas".

![adidas](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/train_2.png?raw=true)

### 2. Extract color histogram as features from images and prepare labels for training. [[Code]](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/source/linear_classifier.py)

![pp](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/prepare_data.png?raw=true)

### 3. The accuracy of Linear Regression is 0.17

![li_accy](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/lr_accuracy.png?raw=true)

### 4. SVM Classifier. The data preprocessing is the same as Linear Regression. The only difference is the model. The accuracy of SVM classifier is 0.12.

![svm_accy](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/svm_accuracy.png?raw=true)

## Softmax classsification

### 1. The training and test dataset is preprocessed to MNIST format. [[Code]](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/source/convert_image_to_mnist_format.py)

![2](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/2.png?raw=true)

### 2. Train the model with batch size of 32 and plot training cost. [[Code]](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/source/mnist_run.py)

![3](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/3.png?raw=true)

### 3. Plot training cost and accuracy

![acc](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/accuracy_loss.png?raw=true)

### 4. Tensorboard Visualization

![ce](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/Lab-4/Documentation/ce.png?raw=true)



