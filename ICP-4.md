Code can be found [here](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/tree/master/ICP-4/Source).

1. package ```pandas_ml``` will be used

   ```from pandas_ml import ConfusionMatrix```

2. Define retrieval symbols. Man is 1 and woman is 0.
   ```
   y_true = [1, 1, 0, 1, 0, 0, 0, 1, 1, 0]
   y_pred = [0, 1, 0, 1, 1, 0, 0, 1, 0, 0]
   ```

3. Create ConfusionMatrix object and define accuracy.
   ```
   conf = ConfusionMatrix(y_true, y_pred)
   acc = conf.ACC
   ```

4. Calculate Accuracy, Misclassification Rate, True Positive Rate, False Positive Rate, Specificity, Precision and Prevalence.
   ```
   misRate = (conf.FP + conf.FN) / 10
   truePos = (conf.TP / (conf.TP + conf.FN))
   falsePos = (conf.FP / (conf.FP + conf.FN))
   spec = (conf.TN / (conf.FP + conf.TN))
   prec = (conf.TP / (conf.TP + conf.FP))
   prev = ((conf.TP + conf.TN) / 10)
   ```

5. Print results.
   ```
   print('Confusion matrix: \n%s' % conf + '\n')
   print('acc: %.4f' % acc)
   print('misRate: %.4f' % misRate)
   print('truePos: %.4f' % truePos)
   print('spec: %.4f' % spec)
   print('prec: %.4f' % prec)
   print('prev: %.4f' % prev)
   ```

6. Results

   ![Results](https://github.com/zzktb/CS5542---Big-Data-Analytics-and-Apps-2018-Spring/blob/master/ICP-4/Documentation/Capture.PNG?raw=true)
