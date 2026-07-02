# Module 4: Advanced Functions Assignments

This repository contains a collection of Python assignments from **Lesson 4.1: Defining Functions**, covering advanced function concepts such as recursion, memoization, closures, decorators, generators, currying, and functional programming patterns.

## 📋 Table of Contents

| # | Assignment | Concept |
|---|------------|---------|
| 1 | [Fibonacci Sequence with Memoization](#1-fibonacci-sequence-with-memoization) | Recursion + Memoization |
| 2 | [Function with Nested Default Arguments](#2-function-with-nested-default-arguments) | Mutable Default Arguments |
| 3 | [Function with Variable Keyword Arguments](#3-function-with-variable-keyword-arguments) | `**kwargs` |
| 4 | [Function with Callback](#4-function-with-callback) | Callbacks |
| 5 | [Function that Returns a Function](#5-function-that-returns-a-function) | Closures |
| 6 | [Function with Decorators](#6-function-with-decorators) | Decorators |
| 7 | [Higher-Order Function for Filtering and Mapping](#7-higher-order-function-for-filtering-and-mapping) | Higher-Order Functions |
| 8 | [Function Composition](#8-function-composition) | Function Composition |
| 9 | [Partial Function Application](#9-partial-function-application) | `functools.partial` |
| 10 | [Function with Error Handling](#10-function-with-error-handling) | Exception Handling |
| 11 | [Function with Generators](#11-function-with-generators) | Generators |
| 12 | [Currying](#12-currying) | Currying |
| 13 | [Function with Context Manager](#13-function-with-context-manager) | Context Managers |
| 14 | [Function with Multiple Return Types](#14-function-with-multiple-return-types) | Multiple Return Values |
| 15 | [Function with State](#15-function-with-state) | Stateful Functions |

## 🚀 Getting Started

### Prerequisites
- Python 3.7+

### Running the Assignments
Each assignment is self-contained. Clone the repo and run any file directly:

```bash
python assignment_01_fibonacci.py
```

Or copy the snippet into a Python shell / Jupyter notebook.

## 📖 Assignments

### 1. Fibonacci Sequence with Memoization
Recursive function to calculate the nth Fibonacci number using memoization for efficient repeated calls.
```python
print(fibonacci(10))  # 55
print(fibonacci(15))  # 610
```

### 2. Function with Nested Default Arguments
Adds a key-value pair to a dictionary argument, safely avoiding the mutable default argument pitfall.
```python
print(add_to_dict(2))          # {2: 4}
print(add_to_dict(3, {1: 1}))  # {1: 1, 3: 9}
```

### 3. Function with Variable Keyword Arguments
Filters keyword arguments, returning only those whose values are integers.
```python
print(filter_integers(a=1, b='two', c=3, d=4.5))  # {'a': 1, 'c': 3}
```

### 4. Function with Callback
Applies a callback function to every integer in a list.
```python
print(apply_callback(lambda x: x**2, [1, 2, 3, 4]))  # [1, 4, 9, 16]
```

### 5. Function that Returns a Function
Demonstrates closures by returning an inner function that squares its input.
```python
square = outer_function()
print(square(5))  # 25
```

### 6. Function with Decorators
A `timer_decorator` measures and prints the execution time of the decorated function.
```python
@timer_decorator
def complex_calculation(n):
    return sum(x**2 for x in range(n))
```

### 7. Higher-Order Function for Filtering and Mapping
Filters a list with one function and maps the results with another.
```python
print(filter_and_map(lambda x: x % 2 == 0, lambda x: x ** 2, [1, 2, 3, 4, 5]))  # [4, 16]
```

### 8. Function Composition
Composes two functions `f` and `g` into `f(g(x))`.
```python
h = compose(f, g)
print(h(3))  # 7
```

### 9. Partial Function Application
Uses `functools.partial` to fix one argument of a function, creating a specialized version.
```python
multiply_by_2 = partial(lambda x, y: x * y, 2)
print(multiply_by_2(3))  # 6
```

### 10. Function with Error Handling
Calculates the average of a list, gracefully returning `None` for an empty list.
```python
print(average([1, 2, 3, 4, 5]))  # 3.0
print(average([]))               # None
```

### 11. Function with Generators
An infinite Fibonacci generator using `yield`.
```python
fib_gen = fibonacci_generator()
for _ in range(10):
    print(next(fib_gen))
```

### 12. Currying
A curried function that takes three arguments one at a time and returns their product.
```python
print(curry_product(2)(3)(4))  # 24
```

### 13. Function with Context Manager
Writes a list of integers to a file using a `with` block, handling I/O errors.
```python
write_to_file([1, 2, 3, 4, 5], 'output.txt')
```

### 14. Function with Multiple Return Types
Separates a mixed-type list into three lists: integers, strings, and floats.
```python
print(separate_types([1, 'a', 2.5, 3, 'b', 4.0, 'c']))
# ([1, 3], ['a', 'b', 'c'], [2.5, 4.0])
```

### 15. Function with State
Maintains call-count state across invocations using a mutable default argument.
```python
print(call_counter())  # 1
print(call_counter())  # 2
```

## 🛠️ Concepts Covered
- Recursion & memoization
- Closures and factory functions
- Decorators
- `*args` / `**kwargs`
- Generators & `yield`
- Currying & partial application
- Function composition
- Context managers
- Exception handling

## 📄 License
This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing
Contributions, issues, and feature requests are welcome. Feel free to open a pull request.
