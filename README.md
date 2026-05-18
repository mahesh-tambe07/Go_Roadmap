# 🐹 Go Backend Developer — Complete Roadmap

An interactive roadmap to take you from Go beginner to production-ready backend developer, with topic-wise **interview Q&As** included. Built as a React app.

![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-18+-61DAFB?style=flat&logo=react&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

---

## 📸 Preview

> 10 phases · 25+ weeks of structured learning · interview-ready Q&As per topic

---

## 🗺️ What's Inside

| Phase | Topic | Duration |
|-------|-------|----------|
| 1 | Go Language Fundamentals | 3–4 weeks |
| 2 | OOP Patterns & Interfaces | 2–3 weeks |
| 3 | Concurrency (goroutines, channels, sync, context) | 3–4 weeks |
| 4 | Standard Library & I/O | 2 weeks |
| 5 | HTTP & REST API Development | 3–4 weeks |
| 6 | Database & Persistence (SQL, GORM, Redis) | 3–4 weeks |
| 7 | Authentication & Security | 2 weeks |
| 8 | Testing (unit, mocks, benchmarks, fuzz) | 2 weeks |
| 9 | Microservices & gRPC | 3–4 weeks |
| 10 | DevOps & Production (Docker, K8s, pprof, OTel) | 2–3 weeks |

Each phase includes:
- Structured subtopics to study
- Most-asked interview questions with answers

---

## 🚀 Getting Started

### Option 1 — Create React App

```bash
npx create-react-app go-roadmap
cd go-roadmap
```

Replace `src/App.js` with `golang_backend_roadmap.jsx`, then:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000)

---

### Option 2 — Vite (recommended, faster)

```bash
npm create vite@latest go-roadmap -- --template react
cd go-roadmap
npm install
```

Copy `golang_backend_roadmap.jsx` into `src/`, then update `src/main.jsx`:

```jsx
import App from './golang_backend_roadmap'
```

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## 🎨 CSS Variables (required for local dev)

The component uses CSS variables from Claude's design system. Add these to your `src/index.css` or `src/App.css` to make it work locally:

```css
:root {
  --color-text-primary: #0d1117;
  --color-text-secondary: #57606a;
  --color-background-primary: #ffffff;
  --color-background-secondary: #f6f8fa;
  --color-border-tertiary: rgba(0, 0, 0, 0.12);
  --color-border-secondary: rgba(0, 0, 0, 0.25);
  --border-radius-md: 8px;
  --border-radius-lg: 12px;
}
```

---

## 🧭 How to Use the App

- **Phase tabs** (P1–P10) at the top — click to switch phases
- **Topics tab** — shows all subtopics for that phase
- **Interview Qs tab** — shows most-asked interview questions; click any question to reveal the answer
- **Prev / Next** buttons to navigate phases sequentially
- **Progress bar** shows how far through the roadmap you are

---

## 📚 Study Tips

1. **Don't skip Phase 3 (Concurrency)** — it's Go's biggest differentiator and is heavily tested in interviews
2. **Phase 5 + 6 together** are the core of any backend role — spend extra time here
3. **Phase 9 (gRPC + Microservices)** is what separates mid-level from senior roles
4. After each phase, revisit the interview questions without looking at the answers
5. Build a small project after each phase to solidify the concepts

---

## 🛠️ Tech Stack

- **React 18** — UI framework
- **Vite / CRA** — build tooling
- No external UI libraries — pure CSS variables + inline styles

---

## 📁 Project Structure

```
go-roadmap/
├── src/
│   ├── golang_backend_roadmap.jsx   # Main roadmap component
│   ├── index.css                    # CSS variables (add manually)
│   └── main.jsx                     # Entry point
├── public/
├── package.json
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! If you want to:
- Add more interview questions
- Add a new phase (e.g., GraphQL, WebSockets)
- Improve the UI

Please open an issue or submit a pull request.

---

## 📄 License

MIT — free to use, share, and modify.

---

> Made with ❤️ for the Go community. If this helped you land a job, drop a ⭐ on the repo!
