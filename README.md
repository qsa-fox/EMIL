# EMIL: Episodic Memory-Guided Imitation Learning

Official implementation of **Episodic Memory-Guided Imitation Learning for Offline Policy Learning** (EMIL).

EMIL is a supervised offline policy learning method that learns task-agnostic decision components from suboptimal datasets and imitates expert behavior using very few expert demonstrations.

## Method Overview

1. **Goal-Conditioned Actor & Reachability Network** — Trained via supervised learning on suboptimal trajectory data.
2. **Graph Construction** — Transforms trajectory datasets into a directed graph using the learned reachability network.
3. **Graph-Based Planning** — Synthesizes expert-like trajectories by running shortest-path algorithms on the graph.
4. **Action Inference** — The planner selects subgoals from the expert graph, and the goal-conditioned actor generates actions conditioned on those subgoals.

## Supported Domains

The method is evaluated on D4RL benchmarks across four domains:
- **Gym** (MuJoCo locomotion: HalfCheetah, Hopper, Walker2d)
- **AntMaze** (maze navigation with Ant robot)
- **Kitchen** (robotic kitchen manipulation)
- **Adroit** (dexterous manipulation: Pen, Door, Hammer)

## Files

| File | Description |
|------|-------------|
| `main.py` | Entry point for training and evaluation |
| `gcsl.py` | Goal-conditioned supervised learning (actor and reachability network) |
| `construct_graph.py` | Builds a reachability graph from trajectory states |
| `planning_graph.py` | Graph-based planning and action inference |
| `dataset_utils.py` | Data preprocessing and trajectory selection |
| `config/` | Hyperparameter configurations for each domain |

## Usage

```bash
python main.py
```

Configure the task domain and hyperparameters in `config/<domain>/config.json`. Set `task_name` in `main.py` to choose the domain (`gym`, `antmaze`, `kitchen`, `adroit`).
