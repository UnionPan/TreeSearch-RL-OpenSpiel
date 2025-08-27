# TreeSearch-RL-OpenSpiel

A comprehensive implementation and comparison framework for tree search and reinforcement learning algorithms using OpenSpiel environments.

## Overview

This project provides implementations of various tree search algorithms (MCTS, Minimax, etc.) and reinforcement learning approaches (DQN, PPO, AlphaZero, etc.) for game-playing AI. The framework allows for easy experimentation and comparison across different algorithms and game environments provided by OpenSpiel.

## Project Structure

```
├── algorithms/           # Algorithm implementations
│   ├── tree_search/     # Tree search algorithms (MCTS, Minimax, etc.)
│   ├── reinforcement_learning/  # RL algorithms (DQN, PPO, AlphaZero, etc.)
│   └── hybrid/          # Hybrid approaches combining tree search and RL
├── environments/        # OpenSpiel environment wrappers
├── networks/           # Neural network architectures
├── utils/              # Utility functions and helpers
├── experiments/        # Experiment configurations and scripts
├── evaluation/         # Evaluation metrics and tournament management
├── tests/              # Unit and integration tests
└── notebooks/          # Jupyter notebooks for analysis and demos
```

## Features

- **Tree Search Algorithms**: MCTS, Minimax with Alpha-Beta pruning, Expectimax, UCT
- **Reinforcement Learning**: DQN, PPO, A2C, AlphaZero, MuZero
- **Hybrid Approaches**: RL-guided tree search, MCTS+RL combinations
- **OpenSpiel Integration**: Support for various game environments
- **Comprehensive Evaluation**: Tournament-style evaluation and statistical analysis
- **Visualization Tools**: Tree visualization and game analysis notebooks

## Getting Started

### Prerequisites

- Python 3.8+
- PyTorch
- OpenSpiel
- Additional dependencies will be specified in requirements.txt

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd TreeSearch-RL-OpenSpiel
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Install OpenSpiel following the official installation guide.

## Usage

Coming soon...

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.