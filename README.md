# 🔢 NumPy Basics — Day 10

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-22c55e?style=for-the-badge)

> A hands-on NumPy assignment covering array creation, dimensions, reshaping, indexing, slicing, copy vs view, stacking, and array manipulation — with 55 step-by-step solutions.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Topics Covered](#-topics-covered)
- [Installation](#-installation)
- [Assignment Walkthrough](#-assignment-walkthrough)
- [Key Concepts](#-key-concepts)
- [NumPy vs List — Speed Comparison](#-numpy-vs-list--speed-comparison)
- [File Structure](#-file-structure)

---

## 🔍 Overview

This assignment is part of a structured Python data science curriculum. It covers the **fundamentals of NumPy** — from creating arrays of different dimensions to understanding the critical difference between copy and view. Each section builds on the previous, making it ideal for beginners building a solid NumPy foundation.

---

## 📚 Topics Covered

| # | Topic | Key Operations |
|---|-------|---------------|
| 1 | **Array Creation** | `np.array()`, `np.arange()`, `np.eye()` |
| 2 | **Dimensions & Shape** | `ndim`, `shape`, `dtype`, `type()`, `len()` |
| 3 | **NumPy vs List Speed** | `%timeit`, list comprehension vs `*` operator |
| 4 | **Reshape** | `reshape()`, unknown dim `-1`, flatten |
| 5 | **Indexing** | 1D, 2D, 3D array indexing |
| 6 | **Slicing** | `start:stop:step`, 2D slicing |
| 7 | **Copy vs View** | `=`, `.view()`, `.copy()`, `np.shares_memory()` |
| 8 | **Stacking** | `hstack()`, `vstack()`, `concatenate()` |
| 9 | **Append / Insert / Delete** | `np.append()`, `np.insert()`, `np.delete()` |

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/numpy-assignment-day10.git
cd numpy-assignment-day10

# 2. Install dependencies
pip install numpy jupyter

# 3. Launch Jupyter Notebook
jupyter notebook Numpy_Assignment_Day10_Answered.ipynb
```

---

## 📖 Assignment Walkthrough

### 🔷 Part 1 — Creating Arrays & Checking Dimensions

```python
import numpy as np

# 0-D, 1-D, 2-D, 3-D arrays
a = np.array(10)
b = np.array([1, 2, 3])
c = np.array([[1, 2, 3], [4, 5, 6]])
d = np.array([[[1,2,3],[4,5,6]], [[1,2,3],[4,5,6]]])

# Dimensions
print(a.ndim)   # 0
print(b.ndim)   # 1
print(c.ndim)   # 2
print(d.ndim)   # 3

# Shapes
print(a.shape)  # ()
print(b.shape)  # (3,)
print(c.shape)  # (2, 3)
print(d.shape)  # (2, 2, 3)

# Data types
print(c.dtype)  # int64
print(d.dtype)  # int64

# Variable type
print(type(a))  # <class 'numpy.ndarray'>

# Length
len(b)          # 3
```

---

### 🔷 Part 2 — NumPy vs List Speed

```python
l1 = [10, 20, 30]
l2 = [40, 50, 60]
l3 = np.array(l1)
l4 = np.array(l2)

# List multiplication (slower)
%timeit [l1[i] * l2[i] for i in range(len(l1))]

# NumPy multiplication (faster)
%timeit l3 * l4
```
> ⚡ NumPy arrays are significantly faster than Python lists for element-wise operations.

---

### 🔷 Part 3 — Array Creation Functions

```python
# arange — evenly spaced values
np.arange(1, 11)       # [ 1  2  3  4  5  6  7  8  9 10]
np.arange(1, 11, 2)    # [ 1  3  5  7  9]  (step = 2)

# eye — identity matrix
np.eye(3)
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]
```

---

### 🔷 Part 4 — Reshape

```python
x = np.arange(1, 17)        # 1D array of 16 elements

x.reshape(2, 8)              # 1D → 2D  (2 rows × 8 cols)
x.reshape(2, 4, 2)           # 1D → 3D  (2 × 4 × 2)
x.reshape(4, -1)             # unknown dim → auto 4×4
y = x.reshape(2, 4, -1)      # unknown dim → 3D (2 × 4 × 2)
y.reshape(-1)                # flatten back to 1D
```

---

### 🔷 Part 5 — Indexing

```python
# 1-D indexing
a = np.arange(2, 18, 2)     # [ 2  4  6  8 10 12 14 16]
a[2]                         # → 6  (3rd element)
a[[2, 4, 6]]                 # → [ 6 10 14]  (3rd, 5th, 7th)

# 2-D indexing
a = np.array([[1,2,3],[4,5,6],[7,8,9]])
a[2, 2]                      # → 9  (3rd row, 3rd col)

# 3-D indexing
b = np.array([[[1,2,3],[4,5,6]], [[7,8,9],[10,11,12]]])
b[1, 0, 2]                   # → 9
```

---

### 🔷 Part 6 — Slicing

```python
arr = np.array([1, 2, 3, 4, 5, 6, 7])

arr[1:5]    # → [2 3 4 5]        (index 1 to 4)
arr[5:]     # → [6 7]            (index 5 to end)
arr[:5]     # → [1 2 3 4 5]     (beginning to index 4)
arr[1:7:2]  # → [2 4 6]         (step = 2)
arr[::2]    # → [1 3 5 7]       (every other element)

# 2-D slicing
a = np.array([[1,2,3],[4,5,6],[7,8,9]])
a[2, 1:3]   # → [8 9]           (3rd row, col 1 to 2)
a[:, 2]     # → [3 6 9]         (col index 2, all rows)
a[:, 1:]    # → [[2,3],[5,6],[8,9]]  (col 1 onwards, all rows)
```

---

### 🔷 Part 7 — Copy vs View

```python
x1 = np.array([1, 2, 3, 4, 5])

# --- VIEW (shares memory) ---
x2 = x1                        # simple assignment = view
x2[0] = 10
print(x1)   # [10  2  3  4  5] ← x1 also changed!
np.shares_memory(x1, x2)       # True

x3 = x1.view()                 # explicit view
x3[0] = 100
print(x1)   # [100  2  3  4  5] ← x1 changed again!
np.shares_memory(x1, x3)       # True

# --- COPY (independent) ---
x4 = x1.copy()
x4[-1] = 900
print(x1)   # [100  2  3  4  5]  ← x1 unchanged ✓
print(x4)   # [100  2  3  4 900]
np.shares_memory(x1, x4)       # False ✓
```

---

### 🔷 Part 8 — Stacking & Concatenation

```python
# vstack → stack vertically (along columns / new rows)
np.vstack((x1, x4))
# [[100   2   3   4   5]
#  [100   2   3   4 900]]

# hstack → stack horizontally (along rows / side by side)
np.hstack((x1, x4))
# [100  2  3  4  5  100  2  3  4  900]

# concatenate
arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])
np.concatenate((arr1, arr2))           # along rows
np.concatenate((arr1, arr2), axis=0)   # same result
```

---

### 🔷 Part 9 — Append, Insert, Delete

```python
# append — add arr2 to end of arr1
np.append(arr1, arr2)
# [1 2 3 4 5 6]

# insert — insert x4 elements into x1 before index 4
np.insert(x1, 4, x4)
# [100   2   3   4  100   2   3   4  900   5]

# delete — remove element at index 1 from x2
np.delete(x2, 1)
# removes the element at position 1
```

---

## 💡 Key Concepts

| Concept | Description |
|---------|-------------|
| `ndim` | Number of dimensions of the array |
| `shape` | Tuple showing size along each dimension |
| `dtype` | Data type of array elements (e.g. int64, float64) |
| `arange(start, stop, step)` | Creates evenly spaced array in a range |
| `eye(n)` | Creates n×n identity matrix |
| `reshape(rows, cols)` | Changes shape without changing data; use `-1` for unknown dim |
| `reshape(-1)` | Flattens any array back to 1D |
| `.view()` | Shares memory — changes affect the original |
| `.copy()` | Independent copy — changes do NOT affect original |
| `np.shares_memory()` | Checks if two arrays share the same memory |
| `hstack()` | Joins arrays side by side (horizontally) |
| `vstack()` | Stacks arrays on top of each other (vertically) |
| `np.append()` | Appends values to end of an array |
| `np.insert()` | Inserts values before a given index |
| `np.delete()` | Removes elements at specified index |

---

## ⚡ NumPy vs List — Speed Comparison

| Operation | Python List | NumPy Array |
|-----------|------------|-------------|
| Element-wise multiply | List comprehension | `l3 * l4` |
| Speed | ~microseconds | ~nanoseconds |
| Syntax | Verbose | Concise |
| Memory | More | Less |

> NumPy arrays are faster because they are stored in **contiguous memory blocks** and operations are executed in **compiled C code** under the hood.

---

## 📁 File Structure

```
numpy-assignment-day10/
│
├── Numpy_Assignment_Day10_Answered.ipynb   # Completed notebook with all answers
├── README.md                               # This file
└── requirements.txt                        # Python dependencies
```

---

## 🧑‍💻 Author

Made with 🔢 and ☕ as part of a Python Data Science course.

---

> **Tip:** Pay special attention to **Copy vs View** — it's one of the most commonly asked NumPy questions in data science interviews!
