# Tic-Tac-Toe ✏️
[![Play the Game](https://img.shields.io/badge/PLAY_THE_GAME-315C9B?style=for-the-badge&logo=github&logoColor=white)](https://debasmita-chatterjee-1212.github.io/tictactoe/)

*A little nostalgia, a little logic, and a lot of fun.*

Remember playing Tic-Tac-Toe on the last page of
a school notebook?

This little project brings that experience to the
browser, complete with graph paper, handwritten
crosses and noughts, blue and red ink, and animated
pen strokes.

Built simply for the joy of creating something fun.

## 🎮 Features

- **Easy Mode** — Play against a computer that
  occasionally makes mistakes.
- **Hard Mode** — Challenge a computer powered
  by the Minimax algorithm.
- **Two Players** — Play against a friend on
  the same device.
- **Live Scoreboard** — Keep track of wins,
  losses and draws.
- **Undo** — Take back a move and rethink
  your strategy.
- **New Round** — Start another game without
  losing your scores.
- **Score Persistence** — Scores and opponent
  preferences are saved using local storage.
- **Light and Dark Mode** — Automatically adapts
  to your system's appearance.
- **Notebook Aesthetic** — Graph-paper background,
  handwritten typography and animated ink strokes.
- **Responsive Design** — Play on desktop,
  tablet or mobile.

## 🧠 Behind the Game

The computer opponent uses two different strategies:

### Easy Mode

A combination of randomized moves and basic
decision-making to identify immediate winning
moves or block the opponent.

### Hard Mode

The Minimax algorithm recursively evaluates
possible future game states to select an optimal
move.

It prioritizes winning, avoids losing and makes
the computer unbeatable from a fresh game under
standard play.

## 🛠️ Built With

- HTML5
- CSS3
- Vanilla JavaScript
- SVG animations
- Web Storage API
- Google Fonts — Kalam and Nunito

No frameworks, package installations or build
tools required.

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/debasmita-chatterjee-1212/tictactoe.git
cd tictactoe
```

Open `index.html` in a modern web browser.

That's it. You're ready to play!

The game initially opens with a sample game in
progress. Select **New round** and **Reset score**
to start afresh.

## 📁 Project Structure

```text
tictactoe/
├── index.html
└── README.md
```

The entire game, including its interface,
styling, animations and game logic, lives
inside a single HTML file.
