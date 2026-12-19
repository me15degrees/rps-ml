# AI Battle — Can you beat the human brain?

Machine Learning mini-project — **INSA Centre Val de Loire (4th year)**

## Overview

This repository contains the notebook for the **AI Battle** challenge. The goal is to design, implement, and experimentally evaluate an intelligent agent that plays **Rock-Paper-Scissors** (*Pierre-Feuille-Ciseaux*).

While a purely random opponent is unpredictable, human and algorithmic players often exhibit habits, biases, or patterns. This project explores when an ML-based agent can outperform a random baseline and adapt to unseen opponents.

## Objectives

1. Formulate the problem and justify the chosen strategy.
2. Build or acquire data (simulated or collected with consent, no personal data).
3. Implement at least one Machine Learning method (offline, online, or hybrid).
4. Define an experimental protocol comparing the agent to a random baseline and testing generalization.
5. Analyze results, discuss limitations, and propose improvements.

## Rules and Constraints

- Moves: `0` = Rock, `1` = Paper, `2` = Scissors.
- Scoring: Win = `+1`, Draw = `0`, Loss = `-1` (metric: average score per round $S/N$).
- Built with **Python** and **Google Colab** only.
- No access to the opponent's current move, random seeds, internal identity, or source code.
- Session-specific mutable state must reset inside `creer_agent_etudiant()`.
- Results must be reproducible, with no hyperparameter tuning on the final test set.

## How to Run

1. Open `Mini_Projet_AI_Battle_INSA_4A_Colab.ipynb` in [Google Colab](https://colab.research.google.com/) and save a copy.
2. Run the cells in order:
   - `FOURNI` cells provide the simulation engine, public opponents (`Aléatoire`, `Cyclique`, `Biaisé`, `Réactif`), and interactive interfaces.
   - `À COMPLÉTER` cells are reserved for your solution, experiments, and analysis.
3. Implement your agent inside `creer_agent_etudiant()` and set `AGENT_PERSONNALISE = True`.

**Dependencies:** `numpy`, `pandas`, `matplotlib`, and `ipywidgets` (optional; text mode is available via `jouer_texte()`).

## Repository Structure

```
.
├── Mini_Projet_AI_Battle_INSA_4A_Colab.ipynb
└── README.md
```

## Authors
