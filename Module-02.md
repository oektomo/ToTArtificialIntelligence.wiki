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
x.shape
```
result:
```bash
(4,)
```