# Whack-a-Mole SVG Game (JavaScript & HTML)

A simple interactive **Whack-a-Mole** game built using **SVG, HTML, CSS, and JavaScript**.  
Click on the mole as it randomly appears on the board to increase your score!

---

## Demo

- The mole randomly appears in 9 different positions on the board.
- Click on the mole to "whack" it and increase your score.
- The score is displayed at the top and is **not selectable**.

---

## Features

- **Interactive SVG game board**: The game uses ellipses as holes and a circle as the mole.
- **Random mole movement**: The mole moves to a new random hole every second.
- **Score tracking**: Clicking the mole increases your score.
- **Responsive design**: Works on desktop and mobile.
- **Hover effects and transitions**: The mole and holes highlight on hover.

---

## How It Works

- The game board is an **SVG element** with 9 holes (ellipses) and one mole (circle).  
- **JavaScript functions:**
  - `moveMoleRandomly()` – Randomly moves the mole to one of the 9 positions every second.
  - `whackMole()` – Called when the mole is clicked; hides the mole and increments the score.
  - `showMole()` – Makes the mole visible again after each interval.
- **CSS** handles styling, responsive scaling, and hover effects.

---

## Usage

1. Clone the repository or download the `index.html`.
2. Open `index.html` in a modern web browser.
3. Click on the mole as it appears to increase your score.

---

## Requirements

- Modern web browser (Chrome, Firefox, Edge, Safari)
- No external libraries needed; plain **HTML, CSS, and JavaScript**.

---

## Author

Sándor Viktor

---

## Future Improvements

- Add a timer and game-over screen.
- Add sound effects when the mole is clicked.
- Animate the mole popping out of the holes for a more realistic feel.