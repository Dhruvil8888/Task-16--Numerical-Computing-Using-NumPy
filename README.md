# Task 16: Numerical Computing Using NumPy

## 📌 Overview
This task introduces **numerical computing using NumPy**, the core library for scientific computing in Python.  
It demonstrates how to work with multi-dimensional arrays, perform mathematical and statistical operations, use broadcasting, generate random data, and compare NumPy arrays with Python lists for performance and efficiency.

---

## 🛠 Tools Used
- Python  
- NumPy  
- VS Code  

---

## 📂 Project File
- `numpy_operations.py` – NumPy operations and demonstrations  

---

## 🔑 Key Concepts Covered
- Creating 1D, 2D, and 3D NumPy arrays  
- Mathematical operations on arrays  
- Broadcasting  
- Statistical functions (`mean`, `sum`, `min`, `max`, `std`)  
- NumPy arrays vs Python lists  
- Random data generation  
- Optimized numerical calculations  
- Understanding array shape and structure  

---

## ▶ Setup

Install NumPy (if not already installed):
```bash
pip install numpy
Run the script:

python numpy_operations.py
🧾 Source Code (numpy_operations.py)
# TASK 16: Numerical Computing Using NumPy
# This script demonstrates numerical operations using NumPy

import numpy as np

# -----------------------------
# 1. Create arrays of different dimensions
# -----------------------------
array_1d = np.array([1, 2, 3, 4, 5])
array_2d = np.array([[1, 2, 3], [4, 5, 6]])
array_3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])

print("1D Array:", array_1d)
print("2D Array:\n", array_2d)
print("3D Array:\n", array_3d)

print("\n-----------------------------")

# -----------------------------
# 2. Mathematical operations
# -----------------------------
print("Addition:", array_1d + 10)
print("Multiplication:", array_1d * 2)
print("Square:", array_1d ** 2)

print("\n-----------------------------")

# -----------------------------
# 3. Broadcasting
# -----------------------------
broadcast_result = array_2d + np.array([10, 20, 30])
print("Broadcasting Result:\n", broadcast_result)

print("\n-----------------------------")

# -----------------------------
# 4. Statistical functions
# -----------------------------
print("Mean:", np.mean(array_1d))
print("Sum:", np.sum(array_1d))
print("Min:", np.min(array_1d))
print("Max:", np.max(array_1d))
print("Standard Deviation:", np.std(array_1d))

print("\n-----------------------------")

# -----------------------------
# 5. NumPy array vs Python list
# -----------------------------
python_list = [1, 2, 3, 4, 5]
numpy_array = np.array(python_list)

print("Python List * 2:", [x * 2 for x in python_list])
print("NumPy Array * 2:", numpy_array * 2)

print("\n-----------------------------")

# -----------------------------
# 6. Generate random data
# -----------------------------
random_array = np.random.rand(3, 3)
print("Random 3x3 Array:\n", random_array)

print("\n-----------------------------")

# -----------------------------
# 7. Optimized calculations
# -----------------------------
large_array = np.random.rand(1000000)
print("Sum of large array:", np.sum(large_array))

print("\n-----------------------------")

# -----------------------------
# 8. Visualize array structure
# -----------------------------
print("Array Shape:", array_2d.shape)
print("Array Dimensions:", array_2d.ndim)
print("Array Data Type:", array_2d.dtype)
