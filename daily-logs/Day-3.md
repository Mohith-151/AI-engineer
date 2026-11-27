# Daily Log Template
---

# Day-3 : vectors and matrix

**Date:** 27-11-2026

---

## What I learned (3-5 bullets)
- Vectors, matrices, tensor, tranposed, matrix multiplication, dot product, cosin similarity
- own build numpy matrix multipliare is faster than a@b fuction, cuz machine process numpy faster
- formula: cosin similarity: (a@b)/ np.linalg.norm(a)*np.linalg.norm(b)
- formula : matirx multiplication c[i,j] += A[i,k]*B[k,j]

## What I built or coded today
(link to the notebook or file in this repo)
- Built a matrix multiplier using numpy, which is inside the [day-3.ipynb](..\notebooks\Day-3.ipynb)

## What broke, and how I fixed it
- Problem: The core multiplication formula was broke
- Cause: i used sum() which casues a TypeError: 'numpy.int64' object is not iterable
- Fix: removing of the sum() cuz the k loop doing the addition action

## One thing I still don't understand
- where and eaxctly how this matri multiplication is used ?
- Where to use cosin similarity and where to use sematic similarity

## Self-test (answer without looking at notes)
1. Q: What does the norm ||a|| of a vector tell you? Give one place it's used in data science.
   A: ||a|| tells what is the lenght of the vector 'a', and this is used in data science field to measure the length of single vetor or to find the difference between 2 vector or the matrices.
2. Q: How is matrix multiplication related to the dot product? (One or two sentences.)
   A: A matirx Multiplication is a bunch of dot products, which is for each row&column
3. Q: What's the difference between A * B and A @ B?
   A: A*B a basic multiplication of each matrix item  to its corresponding index value in another matrix and both matrices should be same dimensions and output will be same dimension, in A@B the acutal matric multiplication where the inner dimension of both matrix should be same and the output/result matrix is defined by the outter dimensions of original matrix
matrix multiplication, the result matirx is (6,3)

## Tomorrow's first task
- Nothing, should start the day-4 fast

---
---