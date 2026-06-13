# Engineering Probability and Statistics

This repository contains my programming assignments and the final stochastic simulation project for the **Engineering Probability and Statistics** course at Sharif University of Technology.

## 📂 Repository Structure

### 1. Homeworks
Contains Jupyter notebooks for statistical analysis and probabilistic simulations.
* **HW1: Monte Carlo Simulation & Geometric Probability:** Simulating 3D spatial probabilities and implementing algorithms to determine spatial bounds (e.g., checking if the origin falls inside a randomly generated tetrahedron).
* **HW2: Random Variables & Joint Distributions:** Analyzing correlation, covariance, and linear independence between multiple random variables with comprehensive histogram and scatter visualizations.
* **HW3: Limit Theorems & Statistical Inference:** Empirical verification of the Law of Large Numbers (LLN) and Central Limit Theorem (CLT), alongside confidence interval estimations and significance testing.

### 2. Course Project: Queueing Theory & Stochastic Simulation
A comprehensive two-phase project focusing on Markov Chains and Event-Driven Simulation for multi-server computing architectures.
* **Theoretical Analysis:** Conducted mathematical analysis on steady-state probabilities, continuous/discrete-time Markov Chains, transition matrices, and Little's Law.
* **Edge-Server Simulation (M/M/1/N with Feedback):** Implemented a stochastic event-driven simulator from scratch to model network traffic and job scheduling.
* **Multi-Tier Architecture Optimization:** Simulated complex queuing networks involving edge servers, collecting servers, and a main central server. Analyzed denial rates, expected queue lengths, and optimized the service rate ($\mu$) against a defined cost function using regression models.

**Files:**
* `Scripts/`: Python implementations for simulating individual queues, parallel processing systems, and multi-tier network topologies.
* `Reports/`: Detailed mathematical proofs and simulation outcome analyses.

## 🛠️ Tools & Libraries
* **Language:** Python
* **Scientific Computing:** NumPy, SciPy
* **Visualization:** Matplotlib
