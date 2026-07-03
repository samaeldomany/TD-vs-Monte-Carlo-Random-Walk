# TD-vs-Monte-Carlo-Random-Walk
Random Walk Value Prediction using Reinforcement Learning

A Python implementation of classic Reinforcement Learning prediction algorithms on the Random Walk environment from Sutton & Barto's *Reinforcement Learning: An Introduction*.

The project compares **Batch Temporal Difference (TD(0))**, **Monte Carlo (MC)**, and **n-step Temporal Difference (n-step TD)** methods for estimating state values and analyzes their performance using RMS error metrics.

---

## Overview

This project investigates how different Reinforcement Learning prediction algorithms estimate the value function of a random walk environment.

The implementation includes:

- Batch TD(0)
- Batch Monte Carlo Prediction
- n-step Temporal Difference Learning
- Performance comparison using RMS Error
- Hyperparameter analysis for different learning rates and n-step values
- Heatmap visualization for parameter tuning

The implementation closely follows the experiments presented in Sutton & Barto's Reinforcement Learning textbook.

---

## Features

- Random Walk environment simulation
- True state value computation
- Batch Monte Carlo prediction
- Batch TD(0) prediction
- Generalized n-step TD algorithm
- RMS error evaluation
- Learning curve visualization
- Heatmap analysis for α (learning rate) and n values
- Multiple independent runs for statistically reliable results

---

## Algorithms Implemented

### Batch Temporal Difference (TD(0))

- Bootstrapping updates
- Value estimation using one-step lookahead
- Batch convergence

---

### Batch Monte Carlo

- Episode-based learning
- Returns-based updates
- Batch optimization

---

### n-step Temporal Difference

Generalized TD algorithm supporting:

- TD(1)
- TD(2)
- TD(4)
- TD(8)
- TD(16)
- TD(32)
- TD(64)
- TD(128)

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- Seaborn
- tqdm

---

## Project Structure

```
Project/
│
├── Project_Code.ipynb
├── Figures/
│   ├── Batch_TD_vs_MC.png
│   ├── NStep
