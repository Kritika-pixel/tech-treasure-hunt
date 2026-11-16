# 🏴‍☠️ TECH TREASURE HUNT
### The Lost Archives of Code

<p align="center">
  <strong>Decode. Debug. Discover. Conquer.</strong>
</p>

<p align="center">
  A technology-themed treasure hunt where logic meets adventure, challenges test your skills, and every solved puzzle brings you closer to the ultimate treasure.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-Interactive%20Project-00C9A7?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

---

## 🧭 THE MISSION

Welcome to **DEVVERSE ARCHIVES**, a mysterious digital world where forgotten files, corrupted systems, encrypted messages, and hidden secrets await discovery.

Tech Treasure Hunt is an interactive, team-based technical adventure designed to challenge participants through a series of puzzles, coding problems, logical challenges, and cybersecurity scenarios.

Players must work together, think critically, crack challenges, and progress through five unique levels to uncover the lost archives.

**The objective?** Complete every trial, collect your rewards, and claim your place on the leaderboard.

---

## ⚔️ THE FIVE TRIALS

Every level introduces a different challenge. Each solved puzzle takes your team one step closer to the treasure.

| Level | Challenge | What Awaits You |
|---|---|---|
| 01 | 🔐 The Cipher Crypt | Decode encrypted messages and uncover hidden information. |
| 02 | ⚙️ The Broken Machine | Debug broken logic and restore corrupted systems. |
| 03 | 🧩 Chamber of Riddles | Solve tricky riddles and exercise your logical thinking. |
| 04 | 🎭 Scam Sleuths | Identify suspicious messages, phishing attempts, and digital deception. |
| 05 | 💻 Crack the Logic | Put your programming and problem-solving skills to the ultimate test. |

**35 challenges. 5 levels. One ultimate mission.**

---

## ✨ FEATURES

- **Team-Based Gameplay:** Collaborate with teammates and solve challenges together.
- **Interactive Challenges:** Explore puzzles involving cryptography, debugging, logical reasoning, cybersecurity, and programming.
- **Authentication System:** Secure user authentication and session handling.
- **Character Selection:** Choose character archetypes and avatars.
- **Countdown Timer:** Race against time to complete the mission.
- **Progress Tracking:** Monitor your team's journey through the five levels.
- **Challenge Validation:** Submit answers and receive server-validated results.
- **Leaderboard:** Compete with other teams and track rankings.
- **Rewards System:** Earn coins, gems, and diamonds as part of the treasure-hunt experience.
- **Organizer Controls:** Support for event configuration and challenge seeding.
- **Optional AI Integration:** OpenAI-powered assistance for challenge evaluation.
- **Code Execution Integration:** Optional Judge0 integration for programming challenges.

---

## 🛠️ TECH STACK

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Frontend development and build tooling |
| Node.js | Backend runtime |
| Express.js | REST API and server-side logic |
| PostgreSQL 16 | Relational database |
| Docker | Database containerization |
| JWT / Cookies | Authentication and session management |
| Framer Motion | Interface animations |
| Lucide React | Icons and visual elements |
| OpenAI API | Optional AI-powered evaluation |
| Judge0 | Optional code execution |

---

## 🏗️ PROJECT ARCHITECTURE

```text
TECH TREASURE HUNT
│
├── client/
│   ├── React + Vite
│   ├── User Interface
│   ├── Authentication
│   ├── Challenge Screens
│   ├── Team Progress
│   └── Leaderboard
│
├── server/
│   ├── Express API
│   ├── Authentication
│   ├── Challenge Validation
│   ├── Team Management
│   ├── Game Logic
│   └── Database Integration
│
├── Database/
│   ├── PostgreSQL
│   ├── Database Migrations
│   └── Challenge Data
│
├── docker-compose.yml
├── .env.example
└── package.json
```

---

## 🚀 GETTING STARTED

Want to explore the project locally? Follow these steps.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v20 or later)
- [npm](https://www.npmjs.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

### 1. Clone the repository

```bash
git clone https://github.com/Kritika-pixel/tech-treasure-hunt.git
```

### 2. Navigate to the project

```bash
cd tech-treasure-hunt
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create your environment configuration using the provided example:

```bash
cp .env.example .env
```

Configure the required database credentials, authentication secrets, and other environment variables.

Default development configuration:

```env
PORT=5000
CLIENT_URL=http://localhost:5173
DEFAULT_EVENT_DURATION_MINUTES=70
MAX_TEAM_SIZE=5
MAX_TEAMS=20
```

Add optional API credentials only if you intend to use the corresponding integrations.

**Important:** Never commit your actual `.env` file or expose API keys and authentication secrets.

### 5. Start the database

```bash
docker compose up -d
```

This starts the PostgreSQL database using Docker Compose.

### 6. Run database migrations and seed data

```bash
npm run db:migrate
npm run db:seed
```

### 7. Start the backend

Open a terminal:

```bash
npm run dev:server
```

Backend: `http://localhost:5000`

### 8. Start the frontend

Open another terminal:

```bash
npm run dev:client
```

Frontend: `http://localhost:5173`

And you're ready to enter the DEVVERSE ARCHIVES!

---

## 🎮 GAME CONFIGURATION

| Configuration | Default Value |
|---|---|
| Number of Levels | 5 |
| Challenges | 35 |
| Maximum Team Size | 5 |
| Maximum Teams | 20 |
| Default Event Duration | 70 Minutes |
| Database | PostgreSQL 16 |

---

## 🔮 WHAT MAKES IT DIFFERENT?

Tech Treasure Hunt combines technical learning with interactive gameplay.

Instead of simply answering questions, participants experience a journey through different technical environments.

From deciphering encrypted messages to identifying phishing attempts and debugging broken systems, every challenge encourages collaboration, creativity, and problem-solving.

It transforms technical concepts into an adventure.

---

## 🌱 FUTURE POSSIBILITIES

Some directions for expanding the project:

- More challenge categories and difficulty levels.
- Additional interactive game environments.
- Enhanced organizer and event management dashboards.
- More detailed team performance analytics.
- Expanded AI-powered challenge evaluation.
- Additional programming languages and execution support.

---

## 👩‍💻 CREATED BY

**Kritika P**

Computer Science & Engineering Student | Developer | Creative Problem Solver

I enjoy exploring technology, experimenting with ideas, and building projects that combine creativity with problem-solving.

This project is part of my journey of learning, building, and exploring the possibilities of technology.

<p align="center">
  <strong>Curiosity starts the journey. Logic unlocks the treasure.</strong>
</p>

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
