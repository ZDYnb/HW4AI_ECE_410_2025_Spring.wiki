# Challenge #13
**Eric Zhou**  
**April 25, 2025**

# Introduction
In Challenge 11, we explored GPU acceleration performance using the FrozenLake environment. We observed that GPU usage provides significant benefits, particularly when the code involves heavy multiplication and accumulation operations. Furthermore, as the problem size increases, the advantages of GPU acceleration become even more pronounced.

In Challenge 13, we aim to dive deeper into GPU programming and optimization through the SAXPY problem. The learning objectives for this challenge include setting up and modifying example CUDA code, profiling and optimizing the implementation, and comparing and visualizing performance as the problem size increases.

# SAXPY Problem

In this challenge, we focus on the example code from [NVIDIA's Easy Introduction to CUDA C](https://developer.nvidia.com/blog/easy-introduction-cuda-c-and-c).

SAXPY stands for **"Single-precision A × X Plus Y"** and serves as a classic "hello world" example for parallel computation.

In the SAXPY operation, we have data Xi and Yi, each element \( i \) performs its own independent computation:

\[
y[i] = a \times x[i] + y[i]
\]

There are no dependencies between elements, meaning each element can be computed independently and in parallel.


# CUDA Kernel
A kernel is a perfect fit because it can run many threads at once, with each thread assigned to one element. Since there are no dependencies between elements, all threads can safely work in parallel without needing to coordinate with each other. This perfectly matches how GPUs are designed — they are built to handle many simple, independent threads working simultaneously, making them ideal for parallel computing tasks like SAXPY.

see details in 
https://github.com/ZDYnb/HW4AI_ECE_410_2025_Spring/blob/main/Challenge_lists/Challenge%2313/Code/SAXPY_Cuda.ipynb

