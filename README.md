Got it — here’s a **pre-deployment README.md** (clean, no live link yet, no Vercel section, ready to update later):

---

````md id="predeploy01"
# Wumpus World Agent 🤖

A Knowledge-Based AI Agent that solves the classic Wumpus World environment using Propositional Logic and Resolution Refutation. The project demonstrates intelligent decision-making in a partially observable world using symbolic AI techniques.

---

## ✨ Features

- Dynamic grid generation (3×3 to 8×8)
- Random placement of Wumpus, Pits, and Gold
- Knowledge Base using Propositional Logic (CNF format)
- Resolution Refutation for logical inference
- Real-time AI decision visualization
- Step-by-step and auto-run simulation modes
- Color-coded grid:
  - Safe cells
  - Unknown cells
  - Dangerous cells
  - Agent position
- Debug mode to reveal full environment

---

## 🧠 How It Works

### Percepts
The agent receives percepts when entering a cell:

- Breeze → At least one adjacent pit exists  
- Stench → Wumpus is nearby  
- Glitter → Gold is in the current cell  

---

### Knowledge Base (KB)

The agent maintains a logical knowledge base:

- **Facts**
  - SAFE(x, y)
  - NOPIT(x, y)
  - NOWUMPUS(x, y)

- **Rules (CNF Clauses)**
  - Breeze implies at least one adjacent pit:
    ```
    PIT(n1) ∨ PIT(n2) ∨ ...
    ```
  - No Breeze implies all neighbors are safe:
    ```
    NOPIT(n1), NOPIT(n2), ...
    ```

---

### Inference Mechanism

Before moving to a cell (x, y), the agent checks:

- If SAFE(x, y) is provable → move
- If PIT or WUMPUS is provable → avoid
- Otherwise:
  - Apply resolution refutation on CNF clauses
  - Classify as UNKNOWN or UNKNOWN_RISKY

---

### Movement Strategy

1. Prioritize safe unvisited cells  
2. Explore remaining safe cells  
3. If no safe move exists, cautiously explore unknown cells  

---

## 📁 Project Structure

````

wumpus-world/
├── src/
│   ├── App.jsx        # Main AI logic + Knowledge Base
│   ├── App.css        # UI styling (dark theme)
│   ├── main.jsx       # React entry point
│   └── index.css      # Global styles
├── index.html
├── package.json
├── vite.config.js
└── README.md

````

---

## 💻 Local Setup

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
````

---

## 🛠️ Tech Stack

* React 18
* Vite
* JavaScript (ES6+)
* CSS3

---

## 📚 Academic Context

Based on:

**Artificial Intelligence: A Modern Approach (Russell & Norvig)**

Key concepts implemented:

* Knowledge-Based Agents
* Propositional Logic
* Partial Observability
* Resolution Refutation

---

## 🎯 Objective

To simulate an AI agent capable of:

* Logical reasoning in uncertain environments
* Building and updating a knowledge base
* Inferring hidden hazards
* Making safe decisions using symbolic AI techniques

```

