# Yiğit Sarp Avcı

I like building things end to end: my own ski game with every mountain generated from code, my own stock exchange with a bot trading on its order book, a coach that reads my Garmin data. Most of the work is backend and systems; the projects below are where you can see it running.

---

### Try it now

| | |
| :-- | :-- |
| ⛷️ **Sidecountry, my alpine sports game** (in development) | [Download the newest build](https://github.com/yigitsarpavci/mountain-game/releases/latest) for macOS (Apple Silicon) or Windows |
| 🔢 **2048 compiled to WebAssembly** | [Play in the browser](https://yigitsarpavci.github.io/cross-platform-game-lab/): C++17 and Qt 6, no install |

---

### Featured Projects

**[Sidecountry: Open-World Alpine Sports Game](https://github.com/yigitsarpavci/mountain-game)** (in development, macOS and Windows): C#, Unity 6 (URP), HLSL, Blender (Python)

<img src="https://raw.githubusercontent.com/yigitsarpavci/mountain-game/main/Screenshots/snowboard.jpg" width="640" alt="Snowboarder carving at sunset">

One open map with four linked mountains, two villages, 58 pistes and link trails and 30 lifts: terrain, lifts and villages are built by C# code and Blender scripts, and the snow and sky are custom HLSL shaders; character base bodies and most sounds are CC0 assets. You can ride online with friends, race timed courses, climb ice and fly a wingsuit off the summits. Skiing, the speed-riding wing, horses and vehicles each run on their own small physics model, written as plain math so it can be tested without a scene. I am still working on it; the newest playable build is always on the [Releases page](https://github.com/yigitsarpavci/mountain-game/releases/latest).

**[Trading Platform](https://github.com/yigitsarpavci/trading-platform)**: Python, FastAPI, PostgreSQL, Next.js, Docker

<img src="https://raw.githubusercontent.com/yigitsarpavci/trading-platform/main/docs/screenshots/tour.gif" width="640" alt="Trading platform tour">

Instead of calling a broker API, the project runs its own exchange: a limit-order book matched by price and time, with a market maker keeping it liquid. The trading bot does not get a shortcut; it sends orders into that same book like any other user, so its fills, slippage and losses are real within the simulation.

**[Garmin Athlete Analytics Platform](https://github.com/yigitsarpavci/garmin-athlete-analytics-platform)**: Python, MCP, pandas, Swift

<img src="https://raw.githubusercontent.com/yigitsarpavci/garmin-athlete-analytics-platform/main/docs/screenshots/tour.gif" width="640" alt="Garmin analytics dashboard tour">

Built for my own training: it pulls raw watch data (second-by-second `.fit` streams, overnight HRV) through MCP, judges whether this week's load is safe against the last four weeks, and plans the next week. Everything fits on one screen, and a small native macOS app wraps it.

---

### Engineering decisions worth a look

- **No deadlocks without a global lock.** The pthread bank engine locks the two accounts of a transfer [always in ascending id order](https://github.com/yigitsarpavci/low-level-systems-lab/blob/d3a4e8b485437394569483307f76193bd49f3434/08-pthread-bank-transaction-engine/bank_engine.c#L428-L433), so two opposite transfers can never wait on each other, while unrelated transfers run in parallel.
- **One bot, however many servers.** With several API workers each would start its own trading loop and buy everything twice; a [PostgreSQL advisory lock](https://github.com/yigitsarpavci/trading-platform/blob/91c97a3d0da89b5cd72f5f2448cbf6c17b232ce1/backend/app/bot/runner.py#L316-L331) elects exactly one runner.
- **Fair matching.** The [order matcher](https://github.com/yigitsarpavci/trading-platform/blob/91c97a3d0da89b5cd72f5f2448cbf6c17b232ce1/backend/app/services/trading.py#L157) fills by price, then by arrival time, always at the resting order's price, as real exchanges do.
- **Staying signed in without hammering Garmin.** The [session keep-alive](https://github.com/yigitsarpavci/garmin-athlete-analytics-platform/blob/3dc3eacecbdda6b3c0c6c9ee97249c77d36d8a64/app/server.py#L265) checks every 4 minutes but only contacts Garmin after [14 quiet minutes](https://github.com/yigitsarpavci/garmin-athlete-analytics-platform/blob/3dc3eacecbdda6b3c0c6c9ee97249c77d36d8a64/app/server.py#L124), so the login survives without needless requests.
- **A whole world from one menu click.** [`PrototypeSceneBuilder`](https://github.com/yigitsarpavci/mountain-game/blob/3a27a04c1f64eb1fe38af6ccc33cb5b763244b35/Assets/Game/Editor/PrototypeSceneBuilder.cs) rebuilds the whole map, its lifts and both villages from code, so a design change never means hand-editing a scene.

---

### More Projects

- **[Enterprise Operations & Knowledge Platform](https://github.com/yigitsarpavci/enterprise-admin-dashboard):** task delegation, daily audits and an SOP knowledge base behind one signed session cookie (Next.js, Express 5, Prisma, TypeORM).
- **[Restaurant Table Management SaaS](https://github.com/yigitsarpavci/restaurant-floor-plan-saas):** drag-and-drop floor plans, reservations and a live host console, with each restaurant's data kept apart (Next.js, Prisma, Zod).
- **[Low-Level Systems & Architecture Lab](https://github.com/yigitsarpavci/low-level-systems-lab):** from a scheduler with no C library at all to bare-metal RISC-V, a C command interpreter, CPU pipeline and cache studies, and the pthread bank above (x86-64 and RISC-V assembly, C11).
- **[Data Structures & Algorithms Suite](https://github.com/yigitsarpavci/data-structures-and-algorithms-suite):** routing, heap-based matching, a small language interpreter, complexity proofs checked by brute force, parallel DNA search with MPI, and randomized 3-SAT solvers (Java, Python).
- **[Cross-Platform & WebAssembly Game Lab](https://github.com/yigitsarpavci/cross-platform-game-lab):** the 2048 above and a React Native Minesweeper (C++17, Qt 6, TypeScript).
- **[Probability & Statistics Project](https://github.com/yigitsarpavci/probability-and-statistics-project):** one executed notebook that models arrivals with a Poisson fit, picks the cheapest number of stations, classifies with Naive Bayes, tests two methods and forecasts with prediction intervals (Python, SciPy, pandas).

---

### Technical Skills

- **Languages:** Python, Java, C#, HLSL, Swift, TypeScript, C/C++, SQL, Bash, JavaScript, x86-64 and RISC-V Assembly, SystemVerilog (RTL analysis)
- **Backend & Data:** FastAPI, Quarkus, Express, REST APIs, WebSockets, MCP, MPI, pandas, NumPy, SciPy, PostgreSQL, SQLite, SQLAlchemy, Prisma, TypeORM
- **Frontend, Mobile & Graphics:** Next.js (App Router), React, React Native, Expo, Tailwind CSS, Zustand, Unity 6 (URP), Blender (Python), WebAssembly, Qt 6
- **DevOps & Observability:** Docker, Docker Compose, GitHub Actions, Linux/POSIX, pthreads, Git, Dynatrace, Grafana, Verilator, CMake, Make
- **Testing & Security:** pytest, Jest, Vitest, Supertest, Playwright, CodeQL, Dependabot, JWT/bcrypt authentication, RBAC
