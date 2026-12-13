# ChessLens: finding weak spots in blitz chess

ChessLens predicts the risk of a blunder and looks for situations where players blunder more than expected.

A **blunder** is a move that lowers the winning chance by 20 points or more.

## How to run
1. Open [Google Colab](https://colab.research.google.com), choose **File → Open notebook → GitHub**, paste this repository's link and open `ChessLens.ipynb`.
2. Choose **Runtime → Run all**. An internet connection is needed to download the games.
3. At the bottom, pick a rating group in the demo menu.

To run it locally instead: `pip install -r requirements.txt jupyter`, then `jupyter notebook ChessLens.ipynb`.

## Data
The first 5,000 Lichess 3+0 games with engine evaluations and clocks from the May 2026 [Lichess database](https://database.lichess.org): 335,931 moves, about 4% blunders.

## Model results (players not seen in training)
| Model | Log loss (lower is better) | AUC |
|---|---|---|
| Constant (baseline) | 0.166 | – |
| Logistic regression | 0.155 | 0.720 |
| Neural network (MLP) | 0.141 | 0.808 |
| **LightGBM** | **0.136** | **0.828** |

## Finding weak spots
For each move, the model estimates the blunder risk with both ratings raised by 200. A situation is a weak spot if the gap between real and expected blunders there is bigger than the group's overall gap. Ranges come from resampling games (95%).

| Rating | Clear weak spot | Extra blunders (percentage points) |
|---|---|---|
| 1000–1199 | winning position (barely) | +0.7 |
| 1200–1799 | none | – |
| 1800–1999 | early time burn | +1.1 |
| 1800–1999 | winning position | +0.6 |

## Limitations
- Results are for rating groups, not individual players: no player in the data has 30 or more games.
- 25 comparisons were made without correction, so some "clear" results may be luck.
- "200 points stronger" is a simulation made by changing the model's rating inputs.
- The ranges do not include the model's own uncertainty.
- One month, one time control, and only games with engine analysis.
- It is not tested whether fixing a weak spot raises rating.
