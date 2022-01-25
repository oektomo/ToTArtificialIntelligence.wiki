In This special Chapter, we will deploying a Machine Learning Model.

We shall use best practice approach which separate between training and prediction as we don't want a file script growing to big and hard to read and manage in the future. Here's the directory structure we will use:

- artifacts
- deployment
- Model training
    - Data
    - preprocessing
- models

Another thing is we want to write a nice looking form using some bootstrap template
## 7b.1 Training the Model
Here we shall use `insurance.csv` as data and save the model as `*.pkl` we will use simple linear regression. Let's create `training.py` inside `Model training` directory. Here is how we train the model:
```python
# importing Required Libraries / Modules
import pandas as pd
import numpy as np
import os
from os import path
import joblib
from sklearn.preprocessing import LabelEncoder
from preprocessing import encoding

label_encoder_filename = 'label.pkl'
# Create Label Encoder object
lb = LabelEncoder()

# Defining the root path of the directory
# Basicaly this is like pwd
root = os.getcwd()
# you can use either above and below, it's outputing the same result.
root = path.dirname(path.abspath(__file__))
# path for dataset and read the dataset
dataset_path = path.join(path.join(root, 'Data'), 'insurance.csv')
df = pd.read_csv(dataset_path)

# Encoding Gender, Smoker, and region
df['sex'] = df['sex'].apply(encode_gender)
df['smoker'] = df['smoker'].apply(encode_smoker)

df['region'] = lb.fit_transform(df['region'])

# Saving the labelencoder
joblib.dump(lb, filename=label_encoder_filename)

# Split the data into X and y variable
from sklearn.model_selection import train_test_split
X = df.drop('charges', axis=1)
y = df['charges']
X_train, X_test, y_train, y_test = train_test_split(X, y, \
                                                    test_size=0.3, \
                                                   random_state=41)

from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score

lr = LinearRegression()
lr.fit(X_train, y_train)

y_pred = lr.predict(X_test)
r2 = r2_score(y_pred, y_test)

print("R2 score after training : ", r2)
model_filename = 'lr_65_r2.pkl'
joblib.dump(lr, filename = model_filename)
```

We need preprocessing function to encode Gender and Smoker. Let's create new file `encoding` inside `preprocessing` directory. Here is the code:
```python
def encode_gender(gender):
    """
    This function will accept the gender and encode it in binary
    Input: gender : str
    Output: res : int
    """
    if gender.lower() == 'male':
        return 0
    if gender.lower() == 'female':
        return 1

def encode_smoker(smoker):
    """
    This function will accept the smoker and encode it in binary
    Input: smoker : str
    Output: res : int
    """
    if smoker.lower() == 'no':
        return 0
    if smoker.lower() == 'yes':
        return 1
```

## 7b.2 Create and Load the Trained Model

## 7b.3 Create the WebPage Form

## 7b.4 Connection Between Model and WebPage Form.