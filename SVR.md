# SVR Algorithm

Support Vector Machine can also be used as a regression method, maintaining all the main features that characterize the algorithm (maximal margin). First of all, because output is a real number it becomes very difficult to predict the information at hand, which has infinite possibilities. In the case of regression, a margin of tolerance (epsilon) is set in approximation to the SVM which would have already requested from the problem. But besides this fact, there is also a more complicated reason, the algorithm is more complicated therefore to be taken in consideration. However, the main idea is always the same: to minimize error, individualizing the hyperplane which maximizes the margin, keeping in mind that part of the error is tolerated. 

## Hyperparameter Tuning

1. **Grid Search** : In Grid Search, we try every combination of a preset list of values of the hyper-parameters and choose the best combination based on the cross validation score.

2. **Randomized Search** : Random search tries random combinations of a range of values (we have to define the number iterations). It is good in testing a wide range of values and normally it reaches a very good combination very fast, but the problem that it doesn’t guarantee to give the best parameters combination.