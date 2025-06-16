# 🌟 HW4AI_ECE_410_2025_Spring Wiki

This GitHub wiki documents my learning and development journey in **ECE 410: AI Hardware Design** during Spring 2025.

---

## 📌 Weekly Challenges

Each week, we explored new concepts in AI or AI hardware systems.  
I picked topics that interested me most and created small-scale implementations to deepen my understanding.

Here is the list of completed challenges:

| Challenge | Summary |
|----------|---------|
| [Challenge #3](../tree/main/Challenge_lists/Challenge%233)  |  identify physical systems that inherently solve differential equations |
| [Challenge #5](../tree/main/Challenge_lists/Challenge%235)   |Python Workload Analysis Example |
| [Challenge #9](../tree/main/Challenge_lists/Challenge%239)   |profiling the Python workflow for my project - the transformer block |
| [Challenge #10](../tree/main/Challenge_lists/Challenge%2310) | co-design project example - the Frozen Lake Question bottleneck Identification|
| [Challenge #11](../tree/main/Challenge_lists/Challenge%2311) | CPU vs. GPU under Q-learning |
| [Challenge #12](../tree/main/Challenge_lists/Challenge%2312) | Explored  tools for hardware accelerator projects |
| [Challenge #13](../tree/main/Challenge_lists/Challenge%2313) | Why GPU? - the SAXPY problem |
| [Challenge #14](../tree/main/Challenge_lists/Challenge%2314) | HOW GPU? - discussion with The Fibonacci sequence |
| [Challenge #15](../tree/main/Challenge_lists/Challenge%2315) | map my GPT-2 (actually tiny) algorithm to hardware! |
| [Challenge #18](../tree/main/Challenge_lists/Challenge%2318) | Openlane 2 trial to convert my rtl design to actual chip (failed) |
| [Challenge #19](../tree/main/Challenge_lists/Challenge%2319) | Implement a binary LIF neuron |
| [Challenge #20](../tree/main/Challenge_lists/Challenge%2320) | Implement a resistive crossbar |
| [Challenge #25](../tree/main/Challenge_lists/Challenge%2325) | Wrape our design with SPI interface (failed) |

> You can also explore each challenge in the [`Challenge_lists`](../tree/main/Challenge_lists) folder.

---

## 🚀 Final Project: 16x16 Tiny Transformer Accelerator

Parallel to the weekly challenges, I gradually developed a **16×16 Transformer hardware accelerator** using Verilog and AI assistance.  

Key steps included:
- Software-level profiling to estimate performance needs [Challenge #9](../tree/main/Challenge_lists/Challenge%239) 
- Block design of Transformer using fixed-point computation [Challenge #12](../tree/main/Challenge_lists/Challenge%2312)
- Implementing modules in Verilog and Testing via **Cocotb** testbenches (Softmax, GELU, Layernorm and Systolic Array) [Challenge #15](../tree/main/Challenge_lists/Challenge%2315)
- Attempted OpenLane flow for synthesis and tape-out [Challenge #18](../tree/main/Challenge_lists/Challenge%2318)
- Attempted for SPI wrapper for overral design esitmation and Performance analysis and comparison with CPU baseline [Challenge #25](../tree/main/Challenge_lists/Challenge%2325)



