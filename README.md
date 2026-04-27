# Sparse Matrix-Vector Multiplication (SpMV) using CSR and OpenMP

## Overview
This project analyzes the performance of Sparse Matrix-Vector Multiplication (SpMV) using the Compressed Sparse Row (CSR) format. It compares serial and parallel (OpenMP) implementations.

## Features
- CSR-based sparse matrix representation
- Serial SpMV implementation
- Parallel SpMV using OpenMP
- Performance analysis (time, speedup, efficiency)
- Correctness validation

## Technologies
- C++
- OpenMP
- STL (vector, chrono)

## Problem
Compute:
y = A × x

Where A is a sparse matrix stored in CSR format.

## CSR Structure
- values[] → non-zero elements  
- col_idx[] → column indices  
- row_ptr[] → row pointers  

## Dataset
- Matrix size: 8000 × 8000  
- Non-zeros per row: 16  
- Total non-zeros: 128000  
- Threads: 1, 2, 4, 8  

## Results
| Threads | Speedup | Efficiency |
|--------|--------|-----------|
| 1 | 0.97 | 0.97 |
| 2 | 1.51 | 0.75 |
| 4 | 2.21 | 0.55 |
| 8 | 1.21 | 0.15 |

Best performance at 4 threads.

## Compile
g++ -fopenmp parallel_spmv.cpp -o spmv

## Run
./spmv

## Authors
- Rishabh Garg
- Jasmol Arora
- Swastik Sharma

## Conclusion
Parallel SpMV improves performance up to a limit. Beyond that, memory bandwidth and overhead reduce efficiency.
