Welcome to the stockER wiki!
# The model I used
![](https://miro.medium.com/max/1050/1*5HA3lTFOGyc5TCi4uDCHlw.png)
*Added one more convolution layer and fully connected layer, each.

# Various Sets
1. Training Set: Used to train the model
2. Test Set: Used for test 
3. Validation Set: Used before test(validation check)

# Training Strategies
1. k-fold Cross-Validation 

2. LOOCV(Leave-One-Out Cross Validation): 
* Advantage: Less bias
* Disadvantage: Too many calculations (NFL) 

3. Bootstrapping: sampling randomly from set D to D', m times. (n(D) = n(D') = m) 
* So-called, out of bag prediction(~36.8% may not be sampled --> used for the testing phase, not training)
* Used if data set is hard to classify into groups & fewer data sets

4. Recall and Precision
* Precision: True Positive / (True Positive + False Positive): 양성이라 판정했을 때의 진짜 양성일 능력
* Recall: True Positive / (True Positive + False Negative): 양성을 양성이라 할 능력

