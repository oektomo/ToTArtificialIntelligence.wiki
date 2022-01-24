# Deploying using Flask
When we want to deploy our model into production (hopefully we can get to this stage) mostly and easily we deploy it in web application. To make web application the traditional way is a complex and long process. Luckily, there is Flask! Flask is a micro framework to help us test and deploy python script. Yes Flask can be used in python. So let's get started!

## 7.1 Hello World Application using Flask
### Practice area
To get started create `helloworld.py`{:.language-bash .highlight} file is the python script:
```python
#!/usr/bin/env python3
from distutils.log import debug
from flask import Flask
app = Flask(__name__)

# @app.route(rule ,option )
@app.route('/')
def hello_world():
    return "Hello World!"


if __name__ == "__main__":
    # app.run(host,port,debug,options)
    app.run()

```
Then you can run this script in linux terminal with:
```bash
./helloworld.py
```
or if you are in windows terminal (don't forget to change directory):
```
python3 helloworld.py
```
You should greet with this result (if nothing goes wrong)

- [ ] Create screenshot of result from terminal

We can see the result in our browser, type in localhost:5555 in our browser and we should be greet with this result:

- [ ] Create screenshot of result from web browser

### Explanation
Now here's some explanation for the code block:

- [ ] import 
- [ ] def hello_world
- [ ] if __name__


## 7.2 Routes in Flask
on section before we only have one route that is `/` which resulting our root homepage. In this section we will add more routes like 

```python
    ...
    return "Hello World!"

@app.route('/greet')
def greeting():
    return "<h1>Good Morning!</h1>"

    ...
```
This code should resulting to add more route `homepage/greet` aside from `homepage`.
re-run this code and check the route with typing: `localhost:5555/greet` in your browser
## 7.3 Templates Flask
Now, we can make couple page with route. But what will the content of this page? In Flask we can use html templates and return the template as we do previously in applying route.

First we need to create a new directory called `templates` this directory will contain our html file. Inside `template` directory place a file called `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flask Demo</title>
</head>
<body>
    <h1 style="color: red;">Hello There ! {{display}}</h1>
</body>
</html>
```

edit the python script become below:
```
...
@app.route('/')
def hello_world():
    return render_template('index.html')

@app.route('/greet/<name>')
def greet_name(name):
    return render_template('index.html',display = name)

...
```
## 7.4 API Flask
Model are usually in backend, so if we are working in backend we should work with `api` route. 
In this section we will learn how we can returning data using `api` route and returing in a `json` format. Below we create three route in our python script:

```python
# @app.route(rule ,option )
@app.route('/api/health')
def health_status():
    return "Health!"

@app.route('/api/data')
def getData():
    df = pd.read_csv(r'C:\Users\conne\Documents\Orbit\Module 7\API FLASK\advertising.csv')
    return df.to_json()

@app.route('/api/predict',methods=["GET","POST"])
def predict():
    # age = request.form['email_id']
    # gender = request.form['password']
    # pred = model.predict([age,gender])
    pred = "3.4534"
    return str(pred)
```

There is three route `/api/health`, `/api/data`, and `/api/predict` on above script.
`/api/health` basicaly are a status, a frontend or any script want to get result from Machine Learning Model.

## 7.5 Form Flask
In this section we will learn about how to read data inputted from Form.

