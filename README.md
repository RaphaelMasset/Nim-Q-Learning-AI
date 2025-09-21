# Nim Q-Learning AI

A Python implementation of a Q-learning AI that plays the classic game of Nim. Train the AI through self-play and compete against it as a human player.

## Overview

Implements the game of Nim with configurable piles.

Provides an AI agent using Q-learning with epsilon-greedy exploration.

Supports training the AI through self-play for any number of games.

Human player can compete against a trained AI.

Clean, modular Python implementation for reinforcement learning experimentation.

## Usage

### Windows

```cmd
python nim_game.py
```

### macOS / Linux

```bash
python3 nim_game.py
```

The program trains an AI (or loads a pre-trained model if implemented).

You can specify whether the human player goes first or second when prompted.

## Example Session

```bash
Piles:
Pile 0: 1
Pile 1: 3
Pile 2: 5
Pile 3: 7

Your Turn
Choose Pile: 3
Choose Count: 2

AI's Turn
AI chose to take 1 from pile 2.

...

GAME OVER
Winner is Human
```

Terminal shows current piles, turn order, and moves.

The game continues until all piles are empty, and the winner is announced.