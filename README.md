# CodeAdapt AI (AdaptAI) 🚀

> **Every student gets the right problem at the right time.**  
> An adaptive diagnostic and personalized coding mastery platform with isolated multi-language code execution.

[![License: MIT](https://shields.io)](https://opensource.org)
[![Next.js](https://shields.io)](https://nextjs.org)
[![TypeScript](https://shields.io)](https://typescriptlang.org)
[![Tailwind CSS](https://shields.io)](https://tailwindcss.com)

---

## 🌟 Overview

**CodeAdapt AI** is an intelligent coding platform engineered to eliminate one-size-fits-all coding education. By tracking student micro-behaviors, syntax mistakes, execution speed, and pass/fail distributions, CodeAdapt dynamically calculates continuous rolling exponential mastery scores and serves targeted problem variations.

### Key Capabilities:
- ⚔️ **1v1 Live Code Duel (Speed Battle)**: Real-time split-screen PvP racing where students compete against peers or AI challengers to pass test cases first, earning Elo rating points!
- 🐛 **Spot the Bug (Debugger Blitz)**: 60-second code-hunting rush to fix hidden pointer, recursion, and off-by-one errors for fast XP and combo streaks.
- 👥 **Multi-Account Profile Switcher**: Switch instantly between preloaded demo student profiles (Arjun, Riya, Dev, Sanidhya) or create custom student accounts with isolated progress data.
- 🏆 **Arena Leaderboard & XP Leagues**: Dynamic tiered competition (Bronze 🥉, Silver 🥈, Gold 🥇, Diamond 💎, Grandmaster 👑) with an animated Top-3 podium and weekly sprints.
- 🔥 **Daily DSA Blitz Quizzes**: 3 daily algorithmic MCQs with countdown timers, instant explanations, confetti celebrations, and streak preservation.
- 💬 **Discord-Style Code Lounge**: Community chat with channels (`#general-chat`, `#doubt-solver`, `#daily-quiz-chat`, `#code-flex`, `🎧 lo-fi-focus-room`), syntax-highlighted code sharing, emoji reactions, and interactive `@CodeAdaptBot` AI hint assistant.
- 🎯 **Adaptive Diagnostic Baseline**: Dynamically evaluates initial learner competencies across algorithmic and data structure domains.
- 💻 **In-Browser Monaco Code Editor**: Feature-packed coding experience with syntax highlighting, auto-completion, and multi-language support (Python, C++, Java).
- ⚡ **Isolated Code Execution**: Robust sandboxed code execution powered by the **Piston Engine** with automatic zero-downtime compiler failover.
- 🧠 **Dynamic Algorithmic Mastery Engine**: Continuous rolling mastery calculation with prerequisite DAG traversal and transparent recommendation reason codes.
- 📊 **Real-Time Analytics & Dashboards**: Track time-to-solve, test case pass rates, learning streaks, and mastery progress.

---

## 🏗 Architecture & Core Loop

```text
  ┌───────────► [ 1. Assess ] (Diagnostic Baseline)
  │                   │
  │                   ▼
[ 5. Recommend ]   [ 2. Practice ] (In-Browser Monaco Editor)
  ▲                   │
  │                   ▼
[ 4. Update Mastery ] ◄── [ 3. Evaluate ] (Isolated Sandbox Execution)
