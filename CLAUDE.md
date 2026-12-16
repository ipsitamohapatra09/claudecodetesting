# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working with this user
- Save all code (websites, games, scripts) as real files in this folder. Do not only publish it as an online artifact.
- After creating or changing files, list the file names that were saved.
- Explain things simply: the user is new to coding.

## Project
`tictactoe.html` is a self-contained tic-tac-toe game: HTML, CSS and JavaScript all in one file. There is no build step, no dependencies (except the Google Fonts "Fredoka" stylesheet) and no tests. Run it with `open tictactoe.html`.

## How the game script works
- State lives in a few variables: `board` (9 cells: 'X', 'O' or null), `history` (cell indexes in move order), `turn`, `over` (result of `winner()`), and `starter` (alternates after each finished game). `opts` and `score` are saved in localStorage under the keys `ttt-opts` and `ttt-score`.
- `render()` redraws the whole UI from that state. It is called after every change, so change the state and then call `render()`; don't edit the DOM directly.
- The computer always plays O. `cpuMove()` uses `minimax()` (scores ±10, shrinking with depth so it prefers faster wins). "Easy" plays a random move 60% of the time. The computer moves after a 420 ms `setTimeout` (`cpuTimer`), which `newGame()` and `undo()` must clear.
- In vs-computer mode, `undo()` takes back two moves (the computer's and the player's). Undoing a finished game also reverses its score and `starter`.
- Switching mode resets the score.
- Keyboard: 1–9 place a mark, N starts a new game, U undoes.
