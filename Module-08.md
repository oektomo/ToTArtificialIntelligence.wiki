#8.1 Theory Neural Network (some math)
There are two basic Artificial Neural Network (ANN) that is:

- Perceptron
- Sigmoid Neural Network

## Perceptrons <sup>[1]</sup>
Perceptron were developed in the 1950s and 1960s by the scientist Frank Rosenblatt, inspired by earlier work by Warren McCulloch and Walter Pitts. Nowadays it's more common to use other models of artififial neurons in much modern work on neural networks. This main neuron model used is one called *sigmoid neuron*. Instead of just step function in Perceptron, Sigmoid Neural Network have sigmoid activation function:

<img src="https://render.githubusercontent.com/render/math?math=f(\alpha) = \frac{1}{1 + e^{-\alpha}}">

Basicly This function do is to replace discontinue non-differentiable step function in perceptron into a continue, differentiable function. This way, we can find the gradient for our cost function.

But, wait! What is this cost function?

Ok, let's dive into some more practical examples for ANN, and what actually ANN doing?

For every statistic model we learn and develop we always have data input and data output but we don't know how to model the system, we make an **approximation** with general basic (or advance) statistic. Approximation is the key word here. If the system looks linear corelate we make the model with linear regression and guess the parameter of the model from data we have. If the system don't looks linear we use some advance model involving natural logarithmic or natural exponential ```e```. But what if the system are MIMO and have cross corelation among the input? even worse, we don't know how this system cross correlate inside? we try to extract the cross correlate parameter by A Network with weighted function which cross correlate. 

Now suppose we already have this Network, the next problem is how we can approximate the parameter to approach the system we want to mimic? in mathematic we know function called: **cost function** like this: 

<img src="https://render.githubusercontent.com/render/math?math=f(\alpha) = \frac{1}{1 + e^{-\alpha}}">


Now suppose we have two neuron with input ```x``` and output of ```z``` and w1 with w2 for weight of every neuron. This weight is an approximation parameter for our approximation model. For building a model, we already have a model of two neuron (suppose) some data. Now, what we don't have? Right, the right parameter (or approximation of it)!

### References:
[1]: http://neuralnetworksanddeeplearning.com/chap1.html

## Deep Learning Basics

## Optimation Topic
- adam
- nadam


