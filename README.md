```{=html}
<p align="center">
```
`<img src="https://i.imgur.com/zLkCqVY.png" alt="Version"/>`{=html}
`<img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node"/>`{=html}
`<img src="https://img.shields.io/badge/TypeScript-5.3+-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>`{=html}
`<img src="https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge" alt="License"/>`{=html}
```{=html}
</p>
```
```{=html}
<h1 align="center">
```
🔮 666Tool --- Discord Quest \[Updated\]
```{=html}
</h1>
```
```{=html}
<p align="center">
```
`<b>`{=html}A tool for automatically completing and claiming Discord
Quest rewards`</b>`{=html}`<br/>`{=html} `<i>`{=html}Auto-complete &
auto-claim Discord Quests --- fast, silent, and effortless.`</i>`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## ✨ Introduction

**666Tool** is a TypeScript command-line interface (CLI) tool designed
to **automatically complete** Discord Quests and **claim rewards**
without requiring manual interaction.

### 🎯 Key Features

  -----------------------------------------------------------------------
  Feature                       Description
  ----------------------------- -----------------------------------------
  🎬 **Auto Watch Video**       Automatically simulates progress for
                                video quests

  🎮 **Auto Play on Desktop**   Simulates heartbeats for desktop game
                                quests

  📡 **Auto Stream**            Supports desktop streaming quests

  🕹️ **Auto Play Activity**     Supports Activity-based game quests

  ⭐ **Auto Claim Rewards**     Automatically claims rewards as soon as a
                                quest is completed

  🔮 **Orbs Tracking**          Tracks the number of Orbs before and
                                after completion

  📊 **Live Dashboard**         Real-time CLI interface displaying the
                                progress of each quest
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📋 System Requirements

-   **Node.js** \>= 18
-   **npm** (included with Node.js)
-   **Discord account authorization** through a supported, official
    authentication flow

------------------------------------------------------------------------

## 🚀 Installation & Usage

### Step 1: Clone or download the source code

``` bash
git clone https://github.com/Nguoibianhz/Discord-Auto-Quests.git
cd Discord-Auto-Quests
```

### Step 2: Install dependencies

``` bash
npm install
```

### Step 3: Configure authentication

Configure authentication only through a supported, official Discord
authorization flow. Do not extract, paste, or share your Discord user
token, and do not store account credentials in source files or commit
them to Git.

### Step 4: Run the tool

``` bash
npm run go
```

Or run it directly:

``` bash
npx tsx farm.ts
```

------------------------------------------------------------------------

## 🖥️ Dashboard Preview

When launched, the tool displays a real-time dashboard in the terminal:

       __  __   ____   ______   __  __   ______   ____    ____    __
      / / / /  /  _/  / ____/  / / / /  /_  __/  / __ \  / __ \  / /
     / /_/ /  / /   / /      / / / /   / /   / / / / / / / /
    / __  /  / /   / /___   / /_/ /   / /   / /_/ / / /_/ / / /___
    /_/ /_/  \___/  \____/   \____/   /_/    \____/ \____/  /_____/

    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     ⦿ Account: username | ID: 123456 | Orbs: 🔮 500 | 12:00:00
    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    ┌────┬──────────────────────┬────────┬──────────┬──────────┬──────────┐
    │ #  │ QUEST                │ TYPE   │ REWARD   │REMAINING │ STATUS   │
    ├────┼──────────────────────┼────────┼──────────┼──────────┼──────────┤
    │ 1  │ Watch Trailer        │  🎬    │ 50 Orbs  │ 2m 30s   │ ⟳ RUN    │
    │ 2  │ Play Game X          │  🎮    │ 100 Orbs │ ● DONE   │ ★ CLAIM  │
    └────┴──────────────────────┴────────┴──────────┴──────────┴──────────┘

     Progress ████░░ 1/2 (1 active)

     Press Ctrl+C to stop

------------------------------------------------------------------------

## 📁 Project Structure

    farmdiscord/
    ├── farm.ts           # Entry point — UI dashboard & orchestration
    ├── src/
    │   └── engine.ts     # Core engine — Discord API and Quest logic
    ├── .env              # Configuration (do not commit to Git!)
    ├── package.json      # Dependencies & scripts
    ├── tsconfig.json     # TypeScript configuration
    ├── LICENSE           # Usage license
    └── README.md         # This documentation

------------------------------------------------------------------------

## ❓ Frequently Asked Questions (FAQ)

```{=html}
<details>
```
```{=html}
<summary>
```
`<b>`{=html}How do I authenticate with Discord?`</b>`{=html}
```{=html}
</summary>
```
Use Discord's supported authorization methods and only grant the
permissions required by the application. Never extract or share your
personal Discord user token. A user token provides access to your
account and should be treated like a password.

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<b>`{=html}Is the tool safe?`</b>`{=html}
```{=html}
</summary>
```
The tool reportedly works by simulating API requests similar to those
made by the official Discord client. However, automating actions with a
personal user account may violate Discord's Terms of Service. **Using it
may put your account at risk of suspension or termination.**

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<b>`{=html}Why are some quests skipped?`</b>`{=html}
```{=html}
</summary>
```
Some quests may be unsupported or expired. The tool only processes
quests that are active and have not yet been completed.

```{=html}
</details>
```

------------------------------------------------------------------------

## 👨‍💻 Author

```{=html}
<p align="center">
```
`<a href="https://vonx.xo.je/">`{=html}
`<img src="https://i.imgur.com/zLkCqVY.png" alt="Website"/>`{=html}
`</a>`{=html}
```{=html}
</p>
```
  -----------------------------------------------------------------------------------------------
                                      Information
  ----------------------------------- -----------------------------------------------------------
  👤 **Name**                         **ZoneXVon**

  🌐 **Website**                      [vonx.org](https://vonx.xo.je/)

  🛠️ **Project**                      666Tool --- Discord Quest Auto Claim
  -----------------------------------------------------------------------------------------------
s

```{=html}
<p align="center">
```
`<sub>`{=html}Made with ❤️ by
`<a href="https://vonx.xo.je">`{=html}vonx and zero
Hiếu`</a>`{=html}`</sub>`{=html}
```{=html}
</p>
```
