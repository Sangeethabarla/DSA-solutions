# Scientific Format

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

There are times when your answer is a  **double** data type and you want to show the same in scientific format. You need to take a double data type variable as   **a** and output its value in scientific format upto 4 precision **.** 

 **Examples :** 

```
Input: a = 5.43 
Output: 5.4300e+00
```

## Solution

**Language:** Python  
**Runtime:** 0.01 s  
**Memory:** N/A  
**Submitted:** 2027-01-01T15:17:57.246Z  

```py
# code here
a = float(input().strip())
print(f"{a:.4e}")
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/scientific-format--141631/1)