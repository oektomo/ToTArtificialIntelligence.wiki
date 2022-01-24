# Deploying using Flask
When we want to deploy our model into production (hopefully we can get to this stage) mostly and easily we deploy it in web application. To make web application the traditional way is a complex and long process. Luckily, there is Flask! Flask is a micro framework to help us test and deploy python script. Yes Flask can be used in python. So let's get started!

## 7.1 Hello World Application using Flask
### Practice area
To get started create `helloworld.py`{:.language-bash} file is the python script:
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
this code should resulting to add more route `homepage/greet` aside from `homepage`.
re-run this code and check the route with typing: `localhost:5555/greet` in your browser
```
## 7.3 Templates Flask

## 7.4 API Flask

## 7.5 Form Flask
In this section we will learn about how to read data inputted from Form.