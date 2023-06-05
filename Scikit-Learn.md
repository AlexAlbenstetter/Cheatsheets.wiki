# Very good resources
[Scikit Learn ML Cheatsheet](https://www.kdnuggets.com/2021/01/ultimate-scikit-learn-machine-learning-cheatsheet.html) 

[Algorithm Selection](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html)
# General

Genrally one can apply this step-by-step approach for machine learning in scikit-learn:
1. Import the model you want to use
e.g. `from sklearn.tree import DecisionTreeClassifier` 
2. Make an instance of the Model
`clf = DecisionTreeClassifier(max_depth = 2, random_state = 0)`
3. Train the model on the data
`clf.fit(X_train, Y_train)`
4. Predict labels of unseen (test) data
`clf.predict(X_test)`


# Classification

## Decision Tree Classifier
Import
```python
from sklearn import tree
from sklearn.tree import DecisionTreeClassifier
```

## Random Forest Classifier
Import
```python
from sklearn.ensemble import RandomForestClassifier
```
## Support Vector Classifier
Import
```python
from sklearn.svm import SVC
```


# Preprocessing
Import
```python
from sklearn.preprocessing import StandardSclaer, LabelEncoder
from sklearn.model_selection import train_test_split
```