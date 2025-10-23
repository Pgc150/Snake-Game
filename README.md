# 🐍 Snake Game (React + TailwindCSS)

A simple, fun Snake Game built using **React** and **TailwindCSS**.  
The snake moves automatically, eats food to grow longer, and the score increases with each bite.  
Game ends when the snake hits a wall or itself.

---

## 🚀 Features
- Classic snake movement with arrow keys  
- Auto movement using React state updates  
- Collision detection (walls & self)  
- Score tracking  
- Restart option  
- Responsive grid UI with TailwindCSS

---

## 🧠 How It Works
- The snake’s body is stored as a list of coordinates.  
- Every few milliseconds, the snake moves one step in its current direction.  
- When it eats food:
  - The snake grows longer.
  - A new random food is generated.
  - The score increases.
- If it hits the wall or itself → Game Over.

---

## 🛠️ Technologies Used
- **React.js** – UI logic & state management  
- **TailwindCSS** – Styling and layout  
- **JavaScript (ES6)** – Game logic  

---

## ▶️ Run Locally
```bash
# Clone the repository
git clone https://github.com/yourusername/snake-game.git

# Go to the project directory
cd snake-game

# Install dependencies
npm install

# Start the development server
npm run dev
***********************************************************************************


💡 Learnings

Managing game state and intervals using React hooks (useState, useEffect)

Handling keyboard events for movement

Implementing grid-based animations

Applying conditional rendering with TailwindCSS

<img width="1887" height="870" alt="image" src="https://github.com/user-attachments/assets/2715ca65-e62f-48b4-b89e-f1c9eac1d850" />







