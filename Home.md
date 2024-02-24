Welcome to the DataScience101 wiki!
## General information to get started your journey as a data scientist:
_**NumPy (Numerical Python)**_ is an open source Python library that’s used in almost every field of science and engineering. It’s the universal standard for working with numerical data in Python, and it’s at the core of the scientific Python and PyData ecosystems. 
How can we use it : 
* The `np.arange(6) `function generates an array of numbers from 0 to 5.
* ` np.newaxis `is used to insert a new axis into the array a. This new axis is added at the position indicated by `[np.newaxis, :]`. The colon **: **represents a full slice along the second dimension (columns) of the array a.

_Note:_ all of the elements in a NumPy array should be homogeneous. The mathematical operations that are meant to be performed on arrays would be extremely inefficient if the arrays weren’t homogeneous. 

* An array can be indexed by a tuple of nonnegative integers, by booleans, by another array, or by integers. The rank of the array is the number of dimensions._ "we can initialize NumPy arrays is from Python lists, using nested lists for two- or higher-dimensional data."_:
`a = np.array([1, 2, 3, 4, 5, 6])` or `a = np.array([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])`

_Note:_ The NumPy ndarray class is used to represent both matrices and vectors. A vector is an array with a single dimension (there’s no difference between row and column vectors), while a matrix refers to an array with two dimensions. For 3-D or higher dimensional arrays, the term tensor is also commonly used.In NumPy, dimensions are called **axes. **
* We can create an array filled with 0’s: `np.zeros(2)`.Or an array filled with 1’s:`np.ones(2)`
* We can an array that contains a range of evenly spaced intervals. To do this, you will specify the first number, last number, and the step size.
 `np.arange(2, 9, 2)`
* We can Generate an array with 5 values linearly spaced between 0 and 10 (inclusive). `np.linspace(0, 10, num=5)`






