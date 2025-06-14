# 🌟 HW4AI_ECE_410_2025_Spring Wiki

This GitHub wiki documents my learning and development journey in **ECE 410: AI Hardware Design** during Spring 2025.

---

## 📌 Weekly Challenges

Each week, we explored new concepts in AI or AI hardware systems.  
I picked topics that interested me most and created small-scale implementations to deepen my understanding.

Here is the list of completed challenges:

| Challenge | Summary |
|----------|---------|
| [Challenge #1](../tree/main/Challenge_lists/Challenge#1) | Introduction to Verilog + simple MAC unit |
| [Challenge #10](../tree/main/Challenge_lists/Challenge#10) | Simulated transformer attention path with fixed-point precision |
| [Challenge #11](../tree/main/Challenge_lists/Challenge#11) | GELU approximator with lookup-table implementation |
| [Challenge #12](../tree/main/Challenge_lists/Challenge#12) | Verilator + C++ environment integration |
| [Challenge #13](../tree/main/Challenge_lists/Challenge#13) | Pipelined softmax Verilog implementation |
| [Challenge #14](../tree/main/Challenge_lists/Challenge#14) | Cocotb testbench for linear layer |
| [Challenge #15](../tree/main/Challenge_lists/Challenge#15) | Profiling transformer throughput using Verilator |
| [Challenge #16](../tree/main/Challenge_lists/Challenge#16) | Begin full block integration: 16x16 transformer |
| [Challenge #18](../tree/main/Challenge_lists/Challenge#18) | Optional final tuning and polish |

> You can also explore each challenge in the [`Challenge_lists`](../tree/main/Challenge_lists) folder.

---

## 🚀 Final Project: 16x16 Tiny Transformer Accelerator

Parallel to the weekly challenges, I gradually developed a **16×16 Transformer hardware accelerator** using Verilog and AI assistance.  

Key steps included:
- Software-level profiling to estimate performance needs
- Block design of Transformer using fixed-point computation
- Implementing modules in Verilog (Softmax, GELU, Linear layers)
- Testing via **Cocotb** testbenches
- Performance analysis and comparison with CPU baseline
- Attempted OpenLane flow for synthesis and tape-out

🧠 Read the full process here: [🧠 Project Process](../blob/main/main/project/README.md)


---

## 🧠 Lecture Reviews & Tasks

I also reviewed lecture topics and maintained task tracking:

- [`Lecture_topic_review`](../tree/main/Lecture_topic_review)
- [`Tasks`](../tree/main/Tasks)
