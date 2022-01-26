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
Here we shall use `insurance.csv` as data and save the model as `*.pkl`. We will use simple linear regression. Let's create `training.py` inside `Model training` directory. Here is how we train the model:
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

# Train the model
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

We need preprocessing function to encode Gender and Smoker. Let's create new file `encoding.py` inside `preprocessing` directory. Here is the code:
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
To load the trained model, let's create `predict.py` inside `deployment` directory. Here's the code:
```python
#!/usr/bin/env python3
from preprocessing import encoding 
import os
from os import path
import pandas as pd
import numpy as np
import joblib
# Defining the root path of the directory
root = path.dirname(path.abspath(__file__))
# Label Encoder path
label_path = path.join(path.join(root,'artifacts'),'label.pkl')
# Model path
model_path = path.join(path.join(root,'model'),'lr_65_r2.pkl')
# Load my Label Encoder
lb = joblib.load(label_path)
# Load model
lr = joblib.load(model_path)

def predict_insurance(data):
    age = data['age']
    gender = encoding.encode_gender(data['gender'])
    bmi = data['bmi']
    children = data['children']
    smoker = encoding.encode_smoker(data['smoker'])
    region = lb.transform([data['region']]) 
    res = lr.predict([[age,gender,bmi,children,smoker,region]])
    return {"result":res,"model":"lr_65_r2","ver":"v1"}
```

To serve the web server create `main.py` here's the code:
```python
#!/usr/bin/env python3 
from flask import Flask, render_template, request
from predict import predict_insurance
from preprocessing import encoding
app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/predict',methods=["GET","POST"])
def login():
    if request.method == 'POST':
        age = request.form['age']
        bmi = request.form['bmi']
        gender = request.form['gender']
        children = request.form['children']
        smoker = request.form['smoker']
        region = request.form['region']
        data = {
            "age":age,
            "gender":gender,
            "bmi":bmi,
            "children":children,
            "smoker":smoker,
            "region":region
        }
        res = predict_insurance(data)
        print(res)
        return render_template('index.html',insurance_price = round(res['result'][0],2))
    else:
        return render_template('index.html')


if __name__ == "__main__":
    #app.run(debug=True)
    app.run(host="0.0.0.0")
```

## 7b.3 Create the WebPage Form

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Insurance Prediction</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.10.2/dist/umd/popper.min.js" integrity="sha384-7+zCNj/IqJ95wo16oMtfsKbZ9ccEh31eOz1HGyDuCQ6wgnyJNSYdrPa03rtR1zdB" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.min.js" integrity="sha384-QJHtvGhmr9XOIpI6YVutG+2QOK9T+ZnN4kzFN1RtK3zEFEIsxhlmWl5/YESvpZ13" crossorigin="anonymous"></script>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark bg-light">
        <div class="container-fluid">
          <a class="navbar-brand" href="#">Insurance Prediction</a>
          <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
          </button>
          <div class="collapse navbar-collapse" id="navbarSupportedContent">
            <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            
              
            </ul>
            <form class="d-flex">
              <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search">
              <button class="btn btn-outline-success" type="submit">Search</button>
            </form>
          </div>
        </div>
      </nav>

      <div class="container bg-color">
          <div class="row">
              <div class="col-lg-6">
                    <img src="https://m.economictimes.com/thumb/msid-69278711,width-1200,height-900,resizemode-4,imgsize-132321/home-insurance-getty.jpg" alt="image">
                <hr>
                {% if insurance_price %}
                <div class="alert alert-primary" role="alert">
                    Based on your input, your insurance price will be {{insurance_price}}
                </div>
                {% endif %}
                </div>
              <div class="col-lg-6 align-self-center">
                <form action="/predict" method="POST">
                    <div class="mb-3">
                      <label for="exampleInputEmail1" class="form-label">Age</label>
                      <input type="number" class="form-control" name="age" id="exampleInputEmail1" aria-describedby="emailHelp">
                    </div>
                    <div class="mb-3">
                        <select class="form-select" name="gender" aria-label="Default select example">
                            <option selected>Select gender</option>
                            <option value="Male">Male</option>
                            <option value="Female">Female</option>
                        </select>
                    </div>
                    <div class="mb-3">
                        <label for="exampleInputEmail1" class="form-label">BMI</label>
                        <input type="number" class="form-control" name="bmi" id="exampleInputEmail1" aria-describedby="emailHelp">
                    </div>
                    <div class="mb-3">
                        <label for="exampleInputEmail1" class="form-label">Children</label>
                        <input type="number" class="form-control" name="children" id="exampleInputEmail1" aria-describedby="emailHelp">
                    </div>
                    <div class="mb-3">
                        <select class="form-select" name="smoker" aria-label="Default select example">
                            <option selected>Select Smoker</option>
                            <option value="Yes">Yes</option>
                            <option value="No">No</option>
                        </select>
                    </div>
                    <div class="mb-3">
                        <select class="form-select" name="region" aria-label="Default select example">
                            <option selected>Select Region</option>
                            <option value="southwest">southwest</option>
                            <option value="southeast">southeast</option>
                            <option value="northwest">northwest</option>
                            <option value="northeast">northeast</option>
                        </select>
                    </div>
                    <button type="submit" class="btn btn-primary">Submit</button>
                  </form>
              </div>
          </div>
      </div>
</body>
<style>
body{
    background-color: azure;
    text-align: center;
    font-size: medium;
}
.bg-color form{
    background-color: darkgray;
    padding: 20px;
    margin: 10px;   
    box-shadow: 7px 8px 5px 0px rgba(0,0,0,0.75);
    border: 2px solid black;
}
.bg-color img{
    margin: 10px;
    width: 80%;
}
</style>
</html>
```
## 7b.4 Connection Between Model and WebPage Form.