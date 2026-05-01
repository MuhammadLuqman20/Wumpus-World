# Wumpus World Agent 🤖

A **Knowledge-Based AI Agent** that navigates the classic Wumpus World environment using **Propositional Logic** and **Resolution Refutation**. Built as a fully interactive web application with real-time visualization.

---

## Live Demo
> Deploy link goes here after Vercel deployment

---

## Features

- **Dynamic Grid Sizing** — Configure rows × columns at runtime (3×3 up to 8×8)
- **Random Hazard Placement** — Pits, a Wumpus, and Gold are randomly placed each episode
- **Propositional Logic KB** — Agent maintains a full Knowledge Base with CNF clauses
- **Resolution Refutation** — Automated inference engine proves cell safety before moving
- **Real-Time Metrics Dashboard** — Tracks inference steps, KB size, steps taken, percepts
- **Grid Visualization** — Color-coded cells: Safe (green), Unknown (gray), Danger (red), Agent (blue)
- **Step / Auto-Run modes** — Step through manually or let the agent run autonomously
- **Reveal Map** — Toggle to expose hidden hazards for debugging

---

## How It Works

### Percept Generation
When the agent visits a cell, it receives:
- **Breeze** → at least one adjacent Pit
- **Stench** → Wumpus is adjacent
- **Glitter** → Gold is in this cell

### Knowledge Base (KB)
The KB stores two types of knowledge:
1. **Facts** (unit clauses): `NOPIT_2_1`, `SAFE_3_3`, `BREEZE_1_2`, etc.
2. **Disjunctive Clauses** (CNF): `[PIT_2_1 ∨ PIT_1_2]` from a Breeze percept

**TELL operation** — When `¬Breeze` at `(r,c)`, the agent tells:
```
NOPIT(r', c') for all neighbors (r', c')
SAFE(r', c') for all neighbors
```

When `Breeze` at `(r,c)`:
```
CNF clause: PIT(n1) ∨ PIT(n2) ∨ … (at least one neighbor has a pit)
```

### Resolution Refutation
Before moving to `(r,c)`, the agent **ASKs** the KB: `⊢ SAFE(r,c)`

Algorithm:
1. Check direct facts: `NOPIT` ∧ `NOWUMPUS` → **SAFE**
2. Check confirmed dangers: `PIT` ∨ `WUMPUS` → **DANGER**
3. Resolution step: if cell appears in a pit clause, check if all other literals are disproved — if yes, cell **must** be the pit
4. If cell appears in risky clauses → **UNKNOWN_RISKY**
5. Otherwise → **UNKNOWN**

### Move Strategy
1. Safe unvisited **neighbor** cells (highest priority)
2. Safe unvisited cells anywhere on grid
3. Unknown-risky neighbor (last resort when no safe moves exist)

---

## Project Structure

```
wumpus-world/
├── src/
│   ├── App.jsx        # Main component + KnowledgeBase class + grid logic
│   ├── App.css        # Dark terminal theme
│   ├── main.jsx       # React entry point
│   └── index.css      # Global reset
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## Deploying to Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy (from project root)
vercel

# Follow the prompts:
# - Set up and deploy? Yes
# - Which scope? (your account)
# - Link to existing project? No
# - Project name: wumpus-world-agent
# - Directory: ./
# - Override settings? No

# Your live URL will be shown after deployment
```

---

## Propositional Logic Reference

| Percept       | KB Update (CNF)                                          |
|---------------|----------------------------------------------------------|
| ¬Breeze at (r,c) | ∀ neighbor (n): `NOPIT_n`, `SAFE_n`                |
| Breeze at (r,c)  | `PIT_n1 ∨ PIT_n2 ∨ …` (disjunctive clause)         |
| ¬Stench at (r,c) | ∀ neighbor (n): `NOWUMPUS_n`, optionally `SAFE_n`  |
| Stench at (r,c)  | `WUMPUS_n1 ∨ WUMPUS_n2 ∨ …`                        |

---

## Tech Stack

- **React 18** — UI framework
- **Vite** — Build tool
- **Vanilla CSS** — Styling (no UI library dependencies)
- **Vercel** — Deployment

---

## Academic Context

This project implements core concepts from *Artificial Intelligence: A Modern Approach* (Russell & Norvig), Chapter 7: Logical Agents. The Wumpus World is the canonical benchmark for demonstrating propositional logic reasoning in partially observable environments.
