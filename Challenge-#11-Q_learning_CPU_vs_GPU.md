# Challenge #11
**Eric Zhou**  
**April 20, 2025**

# Introduction
After getting some sense of our In “computational bottlenecks” in the FrozenLake RL code, In Challenge 11, we will explore the benefit of GPU acceleration.

# GPU optimization
I ask GPT with Code atteched for optimization of my RL code:
**Please help me optimize code below for GPU acceleration implementation!**

# Benchmark
I benchmark both the pure Python and the GPU-accelerated versions and compare. 
I found for 5*5 Small grids, small Q-table - CPU faster!

I asked gpt for why actually so called GPU acceleration cannot bring better result:

GPT suggests me to test with bigger maps.

I tested grids of size 25×25 and 100×100, and found that larger maps require significantly more episodes for the agent to effectively explore and reach the target. As the map size increased, the GPU's performance began to noticeably outperform the CPU.


Source file at [Code/Q_learning_implementation.ipynb](https://github.com/ZDYnb/HW4AI_ECE_410_2025_Spring/blob/main/Challenge_lists/Challenge%2311/Code/Q_learning_CPU_vs_GPU.ipynb)