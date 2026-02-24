NAME: ANSH PRATP SINGH

PRN: 25070123143

AIM: To study the NumPy library in Python and understand its basic functions and operations.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

THOERY: NumPy (Numerical Python) is a powerful open-source library used in Python for numerical and mathematical computations. It provides support for large, multi-dimensional arrays and matrices along with a collection of mathematical functions to operate on these data structures efficiently.

The core object of NumPy is the ndarray (N-dimensional array). Unlike Python lists, NumPy arrays store elements of the same data type and are more memory-efficient and faster for numerical operations. NumPy arrays allow vectorized operations, meaning mathematical computations can be performed on entire arrays without using explicit loops, which improves performance.

NumPy provides various functionalities such as:

1)-->(ndim) stands for number of dimensions (or axes) of an array.

It tells whether the array is:

1D (one-dimensional), 
2D (two-dimensional), 
3D (three-dimensional), etc.

2)-->(shape) returns a tuple representing the number of elements in each dimension.It shows the structure of the array.

3)-->(dtype) means data type of elements stored in the array.All elements in a NumPy array must be of the same data type.

4)-->(.size) returns the total number of elements present in the array.It does not depend on dimensions — it counts all elements.

5)-->(itemsize) returns the memory size (in bytes) of one element of the array.It depends on the data type (dtype).

--->#In-built functions using numpy

1)-->The [np.zeros()] function is used to create an array filled entirely with zeros. The argument (3,3) represents the shape of the array, meaning 3 rows and 3 columns.

2)-->The [np.ones()] function creates an array filled entirely with ones. The shape (3,3) indicates a 3×3 matrix.

3)-->The [np.eye()] function creates an identity matrix. An identity matrix is a square matrix in which:

All diagonal elements are 1.

All other elements are 0.

4)-->The [np.arange()] function creates an array with evenly spaced values within a specified range.

5)-->The [np.linspace()] function creates an array of evenly spaced numbers over a specified interval.

---> Statistical Functions in NumPy

1)--> {np.mean()} gives the average value of elements.

2)--> {np.median()} gives the middle value when data is arranged in ascending order.
If number of elements is odd → middle element.
If even → average of two middle values.

3)--> {np.std()} Standard deviation measures dispersion or spread of data.

4)--> {np.sum()} gives the total sum of all elements.

5)--> {np.min()} it returns the smallest element in the array.

6)--> {np.max()} it returns the largest element in the array.

7)--> {np.transpose()} it converts rows into columns

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

Conclusion of the Experiment

From this experiment, we successfully studied and implemented the basic concepts of the NumPy library in Python. We learned how to create one-dimensional and multi-dimensional arrays, perform arithmetic operations, apply mathematical functions, and manipulate array shapes using various built-in NumPy functions.

The experiment demonstrated that NumPy arrays are more efficient and faster than normal Python lists for numerical computations. We also understood the importance of vectorized operations, indexing, slicing, and reshaping techniques in handling large datasets effectively.

Overall, this experiment helped us understand the significance of NumPy in scientific computing, data analysis, and machine learning, and provided a strong foundation for performing advanced numerical operations in Python.
