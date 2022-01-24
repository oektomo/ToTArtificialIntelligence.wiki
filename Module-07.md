# Deploying using Flask
When we want to deploy our model into production (hopefully we can get to this stage) mostly and easily we deploy it in web application. To make web application the traditional way is a complex and long process. Luckily, there is Flask, it is a micro framework to help us test and deploy python program. Yes Flask can be used in python. So let's get started!

## 7.1 Hello World Application using Flask
To get started here start python script:
```python
  1 from distutils.log import debug
  2 from flask import Flask
  3 app = Flask(__name__)
  4 
  5 # @app.route(rule ,option )
  6 @app.route('/')
  7 def hello_world():
  8     return "Hello World!"
  9 
 10 
 11 if __name__ == "__main__":
 12     # app.run(host,port,debug,options)
 13     app.run()

```

## 7.2 Routes in Flask

## 7.3 Templates Flask

## 7.4 API Flask

## 7.5 Form Flask
In this section we will learn about how to read data inputted from Form.