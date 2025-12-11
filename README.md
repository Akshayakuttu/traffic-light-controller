# traffic-light-controller
Verilog traffic light controller (one-hot encoded FSM) with testbench

# 🚦 Traffic Light Controller (Verilog HDL)

This project implements a **Traffic Light Controller** using a **Finite State Machine (FSM)** in **Verilog HDL**.  
The controller manages two roads: **North–South (NS)** and **West–East (WE)** using standard Red–Yellow–Green light sequencing.

The design uses:
- **One-hot encoded FSM** for faster decoding  
- **Synchronous state transitions**  
- **Testbench-based verification** using stimulus-driven simulation  

---

## Features

- Controls two sets of traffic lights (NS & WE)
- Six traffic states with safe transition logic
- Synchronous reset & clock-driven state updates
- Written in clean, modular Verilog
- Comes with a full testbench (`trafficlight_TB.v`)

---

## Architecture Overview

### **FSM State Definition (One-Hot Encoding)**

| State | NS Light | WE Light | 
|-------|----------|----------| 
| S0    | Green    | Red      |  
| S1    | Yellow   | Red      |  
| S2    | Red      | Red      | 
| S3    | Red      | Green    |  
| S4    | Red      | Yellow   |  
| S5    | Red      | Red      | 

##  Testbench Workflow

`trafficlight_TB.v` performs:

- Clock generation (`#5 clk = ~clk`)
- Reset pulse testing
- Duration simulation for full state-cycle
- Automatic finish (`$finish`)
- Optional VCD dump for waveform viewing

---
