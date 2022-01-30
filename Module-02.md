## Scalar, vector, Matrices, and Tensor
- Scaler is a single number or a matrix with single entry
- A Vector is a 1-D array of numbers. Another way to think of vector is indetifying points in space with each element giving coordinate along a different axis
- A Matrix is a 2-D array where each element is identified by two indices (ROW and COLUMN)
- A Tensor is a n-D array with n > 2

### Example 1
Create a vector with Python and Numpy, here's the code:
```python
import numpy as np
x = np.array([1,2,3,4])
print(x)
```

result:
```bash
[1 2 3 4]
```

### Example 2
Create a Matrix (3x2) with nested brackets
```python
A = np.array([[1,2],[3,4],[5,6]])
A
```

result:
```bash
A = np.array([[1,2],[3,4],[5,6]])
A
A = np.array([[1,2],[3,4],[5,6]])
A
array([[1, 2],
       [3, 4],
       [5, 6]])
```

let's check our matrices shape with `shape`:
```python
A.shape
```
result:
```bash
(3, 2)
```

```python

While we are here, let's check our vector `x` shape too:
x.shape
```
result:
```bash
(4,)
```

# Matrix Transposition
First we generate matrix and print it:
```python
A = np.array([[1,2],[3,4],[5,6]])
A
```
Then we transpose the matrix and store it in new variable:
```python
At = A.T
```

Then let's see the dimension of the original matrix comparing to the transpose one:
```python
A.shape
```

```python
At.shape
```

# Matrix Addition
First we create two matrix with the same dimension and print them:
Matrix A:
```python
A = np.array([[1,2],[3,4],[5,6]])
A
```
then, Matrix B:
```python
B = np.array([[2,5],[3,4],[5,6]])
B
```
adding to Matrix C:
```python
C = A + B
C
```

Adding matrix A with scalar
```python
C = A + 6
C
```