<p align="center">
  <img src="https://i.imgur.com/zLkCqVY.png" alt="666Tool" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/TypeScript-5.3+-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge" alt="License" />
</p>

<h1 align="center">🔮 666Tool — Discord Quest <sup>Updated</sup></h1>

<p align="center">
  <strong>A tool for automating Discord Quest progress and reward claims.</strong><br />
  <em>Auto-complete and auto-claim Discord Quests — fast, simple, and effortless.</em>
</p>

---

## ✨ Introduction

**666Tool** is a TypeScript command-line interface (CLI) project designed to help manage Discord Quest progress and reward claims.

### 🎯 Key Features

| Feature | Description |
|:--|:--|
| 🎬 **Auto Watch Video** | Displays progress for supported video quests. |
| 🎮 **Auto Play on Desktop** | Supports desktop game quest workflows. |
| 📡 **Auto Stream** | Supports desktop streaming quest workflows. |
| 🕹️ **Auto Play Activity** | Supports supported Activity-based quest workflows. |
| ⭐ **Auto Claim Rewards** | Provides reward-claim functionality when a quest is complete. |
| 🔮 **Orbs Tracking** | Tracks Orbs totals before and after quest completion. |
| 📊 **Live Dashboard** | Displays quest status and progress in the terminal. |

---

## 📋 System Requirements

- **Node.js** 18 or later
- **npm** (included with Node.js)
- A Discord account, authenticated only through a supported and authorized method

---

## 🚀 Installation & Usage

### Step 1: Clone or download the source code

```bash
git clone https://github.com/Nguoibianhz/Discord-Auto-Quests.git
cd Discord-Auto-Quests
```

### Step 2: Install dependencies

```bash
npm install
```

### Step 3: Configure authentication

Set up authentication using a supported, official Discord authorization method. Never extract, paste, or share your personal Discord user token. Do not place account credentials in source code or commit them to Git.

### Step 4: Run the tool

```bash
npm run go
```

Or run it directly:

```bash
npx tsx farm.ts
```

---

## 🖥️ Dashboard Preview

When launched, the tool displays a dashboard in the terminal. The following is an illustrative example:

```text
   __  __   ____   ______   __  __   ______   ____    ____    __
  / / / /  /  _/  / ____/  / / / /  /_  __/  / __ \  / __ \  / /
 / /_/ /  / /   / /      / / / /   / /   / / / / / / / /
/ __  /  / /   / /___   / /_/ /   / /   / /_/ / / /_/ / / /___
/_/ /_/  \___/  \____/   \____/   /_/    \____/ \____/  /_____/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 ⦿ Account: username | ID: 123456 | Orbs: 🔮 500 | 12:00:00
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┌────┬──────────────────────┬────────┬──────────┬──────────┬──────────┐
│ #  │ QUEST                │ TYPE   │ REWARD   │ REMAINING│ STATUS   │
├────┼──────────────────────┼────────┼──────────┼──────────┼──────────┤
│ 1  │ Watch Trailer        │ 🎬     │ 50 Orbs  │ 2m 30s   │ RUNNING  │
│ 2  │ Play Game X          │ 🎮     │ 100 Orbs │ DONE     │ CLAIM    │
└────┴──────────────────────┴────────┴──────────┴──────────┴──────────┘

 Progress: ████░░ 1/2 (1 active)

 Press Ctrl+C to stop
```

---

## 📁 Project Structure

```text
farmdiscord/
├── farm.ts           # Entry point — dashboard and orchestration
├── src/
│   └── engine.ts     # Core engine — Discord API and Quest logic
├── .env              # Local configuration (never commit credentials)
├── package.json      # Dependencies and scripts
├── tsconfig.json     # TypeScript configuration
├── LICENSE           # License information
└── README.md         # Project documentation
```

---

## ❓ Frequently Asked Questions

<details>
  <summary><strong>How do I authenticate with Discord?</strong></summary>

Use a supported, official Discord authorization method and grant only the permissions the application needs. Never extract or share your personal Discord user token. Treat all account credentials like passwords.

</details>

<details>
  <summary><strong>Is the tool safe?</strong></summary>

Automating actions through a personal Discord account may violate Discord's Terms of Service. This could put your account at risk of restrictions or suspension. Review Discord's current rules before using third-party automation tools.

</details>

<details>
  <summary><strong>Why are some quests skipped?</strong></summary>

A quest may be unsupported, expired, unavailable to your account, or already completed. The tool's behavior depends on the quest types implemented in the source code.

</details>

---

## 👨‍💻 Author

<p align="center">
  <a href="https://vonx.xo.je/">
    <img src="https://i.imgur.com/zLkCqVY.png" alt="ZoneXVon website" />
  </a>
</p>

| | Information |
|:--|:--|
| 👤 **Name** | **ZoneXVon** |
| 🌐 **Website** | [vonx.xo.je](https://vonx.xo.je/) |
| 🛠️ **Project** | 666Tool — Discord Quest Auto Claim |

<p align="center">
  <sub>Made with ❤️ by <a href="https://vonx.xo.je/">vonx and zero Hiếu</a></sub>
</p>

---

## 📜 Copyright

Copyright © 2024–2026 **ZoneXVon**. All rights reserved.

See the [LICENSE](./LICENSE) file for details.
