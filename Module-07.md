# Deploying using Flask
When we want to deploy our model into production (hopefully we can get to this stage) mostly and easily we deploy it in web application. To make web application the traditional way is a complex and long process. Luckily, there is Flask, it is a micro framework to help us test and deploy python program. Yes Flask can be used in python. So let's get started!

## 7.1 Hello World Application using Flask
To get started create `helloworld.py`{.bash} file is the python script:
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
Then you can run this script in linux with:
```bash
./helloworld.py
```
or if you are in windows:
```
python3 helloworld.py
```

## 7.2 Routes in Flask

## 7.3 Templates Flask

## 7.4 API Flask

## 7.5 Form Flask
In this section we will learn about how to read data inputted from Form.