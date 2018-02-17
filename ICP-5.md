## Fei Wu (ID: 24), Zhaobin Zhang (ID: 25) Team 2-2

***

## Training Dataset

Caltech-101: download link [Caltech-101](http://www.vision.caltech.edu/Image_Datasets/Caltech101/)

10 categories of the dataset are used in this experiments. 20 training samples for each class, 5 testing samples in each test data.

`accordion, airplanes, anchor, ant, BACKGROUND_Google, barrel, bass, beaver, binocular, bonsai`

![caltech-101](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/caltech-101.PNG?raw=true)

## Best Training params and Best Error

![best_pred_params](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/best_prediction_model.PNG?raw=true)

## Testing Confusion Matrix

![test_confusion](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/test_confusion_matrix.PNG?raw=true)

## Histogram Example

Histogram size : (400, 1)

Histogram : [ 0.0025188916, 0.0, 0.005037783, 0.0, 0.0, 0.0025188916, 0.007556675, 0.0, 0.0, 0.005037783, 0.005037783, 0.005037783, 0.012594458, 0.0025188916, 0.0025188916, 0.0, 0.007556675, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.005037783, 0.005037783, 0.0, 0.0, 0.0, 0.0025188916, 0.0025188916, 0.0025188916, 0.0, 0.005037783, 0.0, 0.0, 0.012594458, 0.0025188916, 0.005037783, 0.0025188916, 0.005037783, 0.0, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.010075566, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0, 0.010075566, 0.0025188916, 0.007556675, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0, 0.0025188916, 0.007556675, 0.0, 0.01511335, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.01763224, 0.0, 0.0025188916, 0.0, 0.01511335, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.005037783, 0.0, 0.0025188916, 0.0, 0.005037783, 0.007556675, 0.0025188916, 0.0, 0.0, 0.0025188916, 0.005037783, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.005037783, 0.005037783, 0.0, 0.007556675, 0.0025188916, 0.005037783, 0.0, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.005037783, 0.0, 0.0, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.005037783, 0.0025188916, 0.0, 0.0, 0.0025188916, 0.0, 0.005037783, 0.0, 0.005037783, 0.0025188916, 0.0025188916, 0.0, 0.0025188916, 0.007556675, 0.0, 0.005037783, 0.0, 0.0, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0025188916, 0.0025188916, 0.010075566, 0.0025188916, 0.0, 0.012594458, 0.0, 0.0025188916, 0.007556675, 0.0, 0.0, 0.0025188916, 0.0, 0.0025188916, 0.005037783, 0.005037783, 0.010075566, 0.0, 0.0, 0.0025188916, 0.0, 0.0, 0.005037783, 0.005037783, 0.0, 0.0, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0025188916, 0.005037783, 0.0, 0.0, 0.0, 0.005037783, 0.005037783, 0.005037783, 0.0, 0.0025188916, 0.012594458, 0.012594458, 0.0025188916, 0.007556675, 0.0025188916, 0.0, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.005037783, 0.0, 0.007556675, 0.0, 0.007556675, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.0, 0.005037783, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.010075566, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.005037783, 0.020151133, 0.0025188916, 0.0025188916, 0.0025188916, 0.005037783, 0.0, 0.005037783, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.0, 0.005037783, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.0, 0.0025188916, 0.0025188916, 0.0025188916, 0.0025188916, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0025188916, 0.010075566, 0.0, 0.0, 0.007556675, 0.010075566, 0.0, 0.005037783, 0.0, 0.007556675, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.010075566, 0.0, 0.0, 0.007556675, 0.0, 0.0, 0.0, 0.0, 0.0, 0.010075566, 0.0, 0.0, 0.0, 0.0025188916, 0.01763224, 0.007556675, 0.0, 0.0, 0.0, 0.0, 0.012594458, 0.0, 0.0, 0.0, 0.0025188916, 0.005037783, 0.0025188916, 0.0025188916, 0.0025188916, 0.005037783, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.007556675, 0.0, 0.0025188916, 0.005037783, 0.0, 0.0, 0.0, 0.0025188916, 0.0025188916, 0.0025188916, 0.0, 0.007556675, 0.0, 0.0025188916, 0.0025188916, 0.0, 0.0, 0.0, 0.010075566, 0.0025188916, 0.0025188916, 0.0025188916, 0.0025188916, 0.005037783, 0.0025188916, 0.007556675, 0.005037783, 0.0025188916, 0.007556675, 0.0025188916, 0.007556675, 0.0, 0.005037783, 0.005037783, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.005037783, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0025188916, 0.0, 0.005037783, 0.01511335, 0.005037783, 0.0, 0.0, 0.0, 0.005037783, 0.005037783, 0.007556675, 0.0, 0.0025188916, 0.0, 0.0, 0.0, 0.005037783, 0.0025188916, 0.0, 0.025188915, 0.0, 0.0, 0.005037783, 0.005037783 ]

--Histogram size : 400

## Prediction Labels

(8.0,9)
(8.0,9)
(9.0,9)
(8.0,9)
(8.0,9)
(8.0,8)
(0.0,8)
(2.0,8)
(8.0,8)
(5.0,8)
(6.0,7)
(7.0,7)
(4.0,7)
(8.0,7)
(3.0,7)
(8.0,6)
(1.0,6)
(5.0,6)
(5.0,6)
(7.0,6)
(2.0,5)
(5.0,5)
(0.0,5)
(1.0,5)
(2.0,5)
(8.0,5)
(4.0,3)
(3.0,3)
(1.0,3)
(3.0,3)
(3.0,3)
(2.0,2)
(9.0,2)
(4.0,2)
(3.0,2)
(8.0,2)
(2.0,1)
(8.0,1)
(5.0,1)
(3.0,1)
(8.0,1)
(7.0,0)
(0.0,0)
(5.0,0)
(0.0,0)
(0.0,0)
(2.0,4)
(4.0,4)
(9.0,4)
(9.0,4)
(4.0,4)


***


## Show results in bronwser

### Training

1. Make another `test3` and `train3` folder and put your own dataset into corresponding folders. Here about 20 images for training in each class, 5 images are used for testing in each class.

![train3_test3](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/train3_test3.PNG?raw=true)

2. Change dataset path in IPSettings.scala.

![settings](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/settings.PNG?raw=true)

3. Build random forest model and run IPApp.scala to train Random Forest Model.

![random_forest_model](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/random_forest_model.PNG?raw=true)

4. Replace test data under UI folder with your own data.

![UI](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/UI.PNG?raw=true)

5. Format index file, replace those images path with the images in those of Step 4.

![div](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/div.PNG?raw=true)

6. The final results and prediction.

![pred_1](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-5/Documentation/pred_1.PNG?raw=true)

As you can see, the prediction result is not correct. That is caused by the insufficient training samples. More training samples would be beneficial to improve the accuracy.