<div align="center">

# 🧠 Neuro-Evolve

**Evolve neural architectures, not just weights.**

An end-to-end evolutionary **Neural Architecture Search (NAS)** system that automatically discovers high-performing neural network architectures using genetic algorithms — powered by search space exploration, mutation, crossover, and real-time performance feedback.

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

## 📖 Overview

Instead of manually tuning layers, neurons, activations, and optimizers, **Neuro-Evolve** lets you define a search space, and the system evolves the best architecture for your dataset. The entire process is visualized in a modern, real-time dashboard.

> **Why Neuro-Evolve?** Neural Architecture Search (NAS) is how modern AI labs find state-of-the-art models — but it usually requires massive compute. Neuro-Evolve makes the core idea accessible: a lightweight, CPU-friendly, fully transparent NAS system you can run on a laptop.

---

## ✨ Key Features

- 🔍 **Search Space Exploration** — Define what architectures are possible (layers, neurons, activations, optimizers).
- 🧬 **Genetic Evolution** — Powered by mutation, crossover, and tournament selection.
- 📊 **Real-Time Feedback** — Fitness is evaluated from actual training accuracy on your dataset.
- 🎨 **Beautiful Dashboard** — Live charts, architecture visualizer, and evolution logs.
- 🤖 **Gemini AI Insights** — Best architectures are explained and analyzed by AI.
- 💾 **Full History** — Every generation and individual is tracked in SQLite.
- 📤 **Export** — Download the best architecture as ready-to-run PyTorch code.
- 💻 **CPU Friendly** — Optimized to run on standard laptops without a GPU.

---

## 🛠 Tech Stack

**Backend:**
- [Python](https://www.python.org/) & [FastAPI](https://fastapi.tiangolo.com/)
- [PyTorch](https://pytorch.org/) (CPU version)
- [SQLAlchemy](https://www.sqlalchemy.org/) & SQLite

**Frontend:**
- [React](https://reactjs.org/) + [Vite](https://vitejs.dev/)
- [TailwindCSS](https://tailwindcss.com/) for styling
- [Recharts](https://recharts.org/) for data visualization
- [Framer Motion](https://www.framer.com/motion/) for animations

**AI Integration:**
- [Google Gemini API](https://deepmind.google/technologies/gemini/) for architecture insights.

---

## 🏗️ System Architecture

```text
[ React Frontend ] <--- (REST API / Polling) ---> [ FastAPI Backend ]
                                                          |
                                             +------------+------------+
                                             |                         |
                                     [ Evolution Engine ]       [ SQLite DB ]
                                     - Search Space            - Jobs
                                     - Mutation                - Generations
                                     - Crossover               - Architectures
                                     - Fitness (Train)         
                                             |
                                     [ Gemini API ] (Explanations)


                                     neuro-evolve/
├── backend/
│   ├── app/
│   │   ├── api/            # API routes
│   │   ├── core/           # Evolution engine (mutation, crossover, etc.)
│   │   ├── db/             # Database models and connection
│   │   ├── services/       # Gemini API, job manager
│   │   └── main.py         # FastAPI entry point
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/     # UI components, charts, visualizers
│   │   ├── pages/          # Dashboard, Live Monitor, History
│   │   └── App.jsx
│   └── package.json
└── README.md


git clone https://github.com/vishakha2121/neuro-evolve.git
cd neuro-evolve


cd backend
python -m venv venv
# Windows
venv\Scripts\activate
# Mac/Linux
# source venv/bin/activate

pip install -r requirements.txt


cd frontend
npm install
npm run dev