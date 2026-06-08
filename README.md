# Smart-Grid-Energy-Allocation-AI-Agent

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![SDG Alignment](https://img.shields.io/badge/SDG-7%20%7C%2011-orange.svg)](https://sdgs.un.org/goals)

An Artificial Intelligence Agent that solves a multi-zone grid electricity resource allocation problem under capacity constraints using **Game Theory** concepts. The agent models building zones as rational, competing players and resolves electrical demand contention (limited total megawatt capacity) by solving for the **Pure Strategy Nash Equilibrium (PSNE)**.

---

## 📌 Project Overview

With the growth of sustainable urban environments, modern smart grids must distribute limited renewable power sources dynamically. Traditional centralized resource queues do not model the strategic, cost-sensitive demands of local zones.

This project implements a complete, lightweight, and offline-capable Python simulation of an **AI Agent** managing a grid microgrid. Building zones are modeled as strategic players that submit power requests. The allocator utilizes game-theoretic utility curves, transmission costs, and blackout penalties to find a stable Nash Equilibrium where players choose their optimal strategies (storing energy or requesting) under competition.

---

## 🎯 Sustainable Development Goals (SDG) Alignment

This project directly aligns with the United Nations Sustainable Development Goals:
*   **SDG 7: Affordable and Clean Energy** - Encourages smart consumption and prioritizes renewable energy deployment to zones with the highest efficiency utility.
*   **SDG 11: Sustainable Cities and Communities** - Balances power grids dynamically to protect critical municipal infrastructure and residential complexes from blackout conditions.

---

## 🧩 AI Agent Architecture

The agent is structured using a modular cognitive architecture:

```
+-------------------------------------------------------------+
|                     AI Agent Lifecycle                      |
+-------------------------------------------------------------+
|                                                             |
|   1. Perception: Observe building loads (demand levels) &   |
|      grid capacity bounds from Environment                  |
|      [src/environment.py]                                   |
|                                                             |
|                            │                                |
|                            ▼                                |
|                                                             |
|   2. Reasoning: Compute base utilities representing power   |
|      urgency and health/safety risk                         |
|      [src/models.py]                                        |
|                                                             |
|                            │                                |
|                            ▼                                |
|                                                             |
|   3. Decision-Making: Find Pure Strategy Nash Equilibrium    |
|      using Game Theory Allocator                            |
|      [src/game_theory.py]                                   |
|                                                             |
|                            │                                |
|                            ▼                                |
|                                                             |
|   4. Action: Generate and execute grid power deployment plan|
|      [src/agent.py]                                         |
|                                                             |
+-------------------------------------------------------------+
```

---

## 🎮 Game Theory Concepts Used

### 👥 Players
The **players** are the building zones: **Zone A, Zone B, Zone C, Zone D, Zone E**.

### 🛠️ Strategies
Each zone $i$ selects a strategy $s_i \in \{\text{DELAY}, \text{REQUEST}, \text{REQUEST\_ADDITIONAL}\}$:
*   **DELAY (D):** The zone voluntarily delays request or uses local battery storage. Cost is $0$.
*   **REQUEST (R):** The zone requests $1$ MW of grid power. Cost is $c_1$.
*   **REQUEST_ADDITIONAL (A):** The zone requests $2$ MW (surge heating/cooling). Cost is $c_2$.

### 📈 Utility Function
$$\text{Utility}_i = (\text{demand\_level}_i \times \text{priority}_i) + \text{population\_weight}_i$$

### 💰 Payoffs & Matrix Formulation
1.  **No Power Allocated ($a_i = 0$):**
    *   Played **DELAY**: Payoff $P_i = -0.2 \times U_i$ (local battery depletion).
    *   Played **REQUEST**: Payoff $P_i = -1.5 \times U_i - \text{Cost}(s_i)$ (blackout penalty).
2.  **Power Allocated ($a_i = 1$):**
    *   Payoff: $P_i = U_i - \text{Cost}(s_i)$ (power delivered).
3.  **Surge Power Allocated ($a_i = 2$):**
    *   Payoff: $P_i = (1.2 \times U_i) - \text{Cost}(s_i)$ (maximum heating/cooling).

---

## 📂 Project Structure

```
Smart-Grid-Energy-Allocation-AI-Agent/
├── README.md               # Professional documentation
├── requirements.txt         # Project dependencies (Standard Library only)
├── .gitignore               # Git configurations
├── main.py                  # Entrypoint script
├── data/
│   └── zones.csv            # Default dataset for building zones
├── src/
│   ├── __init__.py          # Package initialization
│   ├── agent.py             # Agent Perception, Reasoning, Action loops
│   ├── environment.py       # Grid state and resource limits
│   ├── game_theory.py       # Grid payoff calculations & Nash Solver
│   ├── models.py            # Zone class and Utility calculations
│   └── utils.py             # Helper tools and formatting
└── tests/
    ├── __init__.py          # Test package initialization
    └── test_agent.py        # Complete unit test suite
```

---

## ⚙️ Installation & Usage

### Prerequisites
*   Python 3.8 or higher.
*   Runs completely offline.

### Setup
```bash
git clone https://github.com/your-username/Smart-Grid-Energy-Allocation-AI-Agent.git
cd Smart-Grid-Energy-Allocation-AI-Agent
```

### Running the Agent
```bash
python main.py
```

### Running Unit Tests
```bash
python -m unittest discover -s tests
```

---

## 📊 Sample Output

```text
==================================================
SMART GRID ENERGY RESOURCE ALLOCATION AI AGENT
=============================================

[PERCEPTION]

Reading building zone energy data...

Zone A -> Load Demand: 85%
Zone B -> Load Demand: 40%
Zone C -> Load Demand: 95%
Zone D -> Load Demand: 60%
Zone E -> Load Demand: 75%

[REASONING]

Calculating electrical utilities...

Zone A Utility = 437
Zone B Utility = 170
Zone C Utility = 490
Zone D Utility = 250
Zone E Utility = 395

[DECISION MAKING]

Available Grid Capacity: 3 MW

Selected Zones for Power Distribution:

1. Zone C
2. Zone A
3. Zone E

[ACTION]

Grid Power Allocation Plan Generated

1 MW Block 1 -> Zone C
1 MW Block 2 -> Zone A
1 MW Block 3 -> Zone E

Power Allocation Complete

------------------------------------------------------------
GRID PAYOFF MATRIX SUMMARY (Example strategic decisions)
------------------------------------------------------------
Profile (A, B, C, D, E)        | Payoffs (A, B, C, D, E)       
------------------------------------------------------------
All Delay (Store Local Energy) | (D,D,D,D,D) -> Payoffs: (-87,-34,-98,-50,-79)
Nash Equilibrium (A,C,E Request) | (R,D,R,D,R) -> Payoffs: (427,-34,480,-50,385)
All Request (Surge/Blackout)   | (R,R,R,R,R) -> Payoffs: (427,-265,480,-385,385)
------------------------------------------------------------
```
