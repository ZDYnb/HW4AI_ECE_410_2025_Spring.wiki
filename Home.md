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




## Final Digital System Architecture

```
          ┌─────────────────────────────┐
          │        Control FSM          │
          │   (23 states, 482 cycles)   │
          └──────────┬───────────┬──────┘
                     │           │
          ┌──────────▼─────┐     │
          │  Bus Control   │     │
          │   & MUX Logic  │     │
          └──────────┬─────┘     │
                     │           │
      ┌──────────────────▼───────────▼──────────────────┐
      │                Shared Buses                     │
      │   bus_matrix_a[255:0]   bus_matrix_b[255:0]     │
      └──────┬─────────┬─────────┬─────────┬────────────┘
             │         │         │         │
       ┌───────▼──┐ ┌────▼────┐ ┌──▼────┐ ┌──▼─────┐
       │ Matrix   │ │ Layer   │ │ Soft- │ │  GELU  │
       │ Mult     │ │ Norm    │ │ max   │ │  Unit  │
       │ Unit     │ │ Unit    │ │ Unit  │ │        │
       └───────┬──┘ └────┬────┘ └──┬────┘ └──┬─────┘
               │         │         │         │
       ┌───────▼──┐ ┌────▼────┐ ┌──▼────┐  ┌──▼─────┐
       │ mult_    │ │ ln_     │ │ sm_   │  │ gelu_  │
       │ matrix_c │ │ matrix_c│ │ matrix_c │ matrix_c│
       └──────────┘ └─────────┘ └────────┘ └────────┘
```

**Description:**  
- The **Control FSM** orchestrates the computation, sequencing through 23 states over 482 cycles.
- **Bus Control & MUX Logic** manages data flow on shared input buses (`bus_matrix_a`, `bus_matrix_b`).
- Four main compute units (Matrix Multiplier, LayerNorm, Softmax, GELU) share input buses but have dedicated output wires to avoid contention.
- Each compute unit outputs results on its own bus (`*_matrix_c`), ensuring race-free operation.
- This modular, bus-based architecture enables efficient resource sharing and clean integration for the full transformer pipeline.

---

# Performance Estimates
## Communication Time: 
I suspect the SPI interface will take about 2 milliseconds to transmit data in and out of the hardware.

## Software Baseline:
From Challenge #9, we profiled our reference software and found it takes an average of 21.877 milliseconds to process each sample (a 16×16 matrix).

## Hardware Processing Time: 
When the same sample goes through our Verilog code, it should take 476 clock cycles. With our ASIC running at 20 MHz, this works out to: 476 cycles ÷ 20,000,000 Hz ≈ 23.8 microseconds
Speed Improvement Calculation.

This gives us a significant speedup of approximately 919 times faster than the software implementation (21.877 ms ÷ 23.8 μs ≈ 919×), not counting the 2ms SPI communication overhead.
After counting the data transmission through SPI, the total hardware processing time becomes:

Processing time: 23.8 μs
SPI communication time: 2 ms
Total time: 2.024 ms


The accelerator successfully demonstrates efficient AI hardware design through systematic resource sharing, race-free bus architecture, and optimized fixed-point computation, well pipeline and parallism achieving far better performance compared with original software alone. 

