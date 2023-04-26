The main specifications for model training are the number of folds that you would like to do, the number of epochs and the number of batches.

# Folds
Folds relates to K-Fold cross validation testing. This is when you train a model on a different subset of the data each time. This is opposed to the standard way of just training the model on the same subset every time. The benefit of choosing a different training and test split is that it reduces the risk of the model overfitting to the training data. It also reduces the risk of an easy evaluation data set. Using Folds significantly increases the training time but it is recommended for better model accuracy. 

![K-folds cross validation visualised](https://static.oschina.net/uploads/img/201609/26155106_OfXx.png)

The default for k folds for this system is 5. That means after the model has been fully trained by going through the batches and epochs it will repeat the process 4 more times by choosing a different train test split.

# Epochs
Epochs is a time step where the model has seen every single data instance. You want the model to see every single data instance more than once. That is why the default number of epochs is not one but rather 40. The best number is not set in stone and is a good place for experimentation.

# Batches
Batches are what split up an epoch. Batches are groups of data instances that are loaded on to the GPU for the forward and backwards passes. We need batches because it is impossible to load all the training data on the GPU at once.