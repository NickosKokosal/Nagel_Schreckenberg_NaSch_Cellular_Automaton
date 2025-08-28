# Traffic Flow Simulation using Nagel–Schreckenberg (NaSch) Model

This repository contains a Python implementation of the **Nagel–Schreckenberg (NaSch) traffic flow model**, based on **Cellular Automata (CA)**.  
It was developed as part of my **MSc coursework in Intelligent Transportation & Electrification Systems**.  

The project explores traffic behavior on a one-dimensional road for different vehicle densities and boundary conditions, reproducing realistic effects such as **stop-and-go waves** and congestion.

---

# Project Overview

The Nagel–Schreckenberg (NaSch) model is a simple yet powerful **Cellular Automaton (CA)** model used in traffic flow studies.  
It simulates how driver behavior (acceleration, braking, random slowdown, and movement) can lead to emergent traffic phenomena.

# Key Features:
- Simulation of **1D traffic flow** with `road_length = 100` cells and `timesteps = 100`.
- **Vehicle densities** tested: 25, 50, and 75 cars.
- **Boundary conditions**:  
  - **Periodic** (circular road).  
  - **Zero boundary** (finite road).  
- **Driver behavior rules** implemented:
  1. **Acceleration** (increase speed up to vmax).  
  2. **Collision avoidance** (brake if another car is ahead).  
  3. **Random deceleration** (`p = 0.3`).  
  4. **Movement** based on updated velocity.  
- **Visualization** using `matplotlib` (`imshow`) for traffic density maps.  

---

# Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/yourusername/Nasch-Traffic-Model.git
cd Nasch-Traffic-Model
pip install -r requirements.txt
