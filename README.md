A simple and fun Tic Tac Toe Game built using HTML, CSS, and JavaScript.
This project demonstrates DOM manipulation, event handling, and basic game logic in JavaScript.
It runs in any web browser without installation.

🚀 Features

✔ Two-player game (X vs O)

✔ Detects all winning conditions

✔ Draw detection

✔ Reset game option

✔ Clean, responsive UI

✔ Works on mobile + desktop

🛠️ Technologies Used
Tech	Use
HTML5	Game structure
CSS3	Styling & layout
JavaScript (ES6)	Game logic & interactivity
📁 Project Structure
Tic-Tac-Toe/
│── index.html
│── style.css
│── script.js

📷 Game Preview

▶️ How to Play

Open index.html in any browser.

Player X starts the game.

Click any empty box to mark your move.

The turn automatically switches between X and O.

Game ends when:

Any player gets 3 in a row (win)

All boxes fill without winning (draw)

Click Reset to start a new match.

🧠 Game Logic Summary

Board is stored in a 9-element array

Each click updates:

UI

Board array

Game checks all winning combinations:

[0,1,2], [3,4,5], [6,7,8],
[0,3,6], [1,4,7], [2,5,8],
[0,4,8], [2,4,6]


If none match and board is full → Draw

🧩 Future Enhancements

⏳ Add timer

🤖 Add “Play vs Computer (AI mode)”

🎨 Add Light/Dark theme

🔢 Add scoreboard

🔊 Add sound effects
