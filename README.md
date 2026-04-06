# 🌱 Sustainable Habit Tracker Web App

A thoughtfully designed, minimal, and user-friendly habit tracking application built using pure HTML, CSS, and JavaScript — with a focus on sustainability, consistency, and human-centered design.

---

## 📌 Project Overview

This app helps users build eco-friendly habits in a calm, non-judgmental way.  
Instead of focusing on perfection, it promotes **small consistent actions** using principles like:

- 2-minute rule
- "Miss once, never twice"
- Identity-based habits

---

## ✨ Features

### 🧩 Habit Management
- Add habits with name, cue, frequency, and difficulty
- Edit and delete habits
- Limit of 5 habits to avoid overload

### ✅ Daily Check-in
- One-tap habit completion
- "Too hard today" option (counts as progress)
- Gentle prompts instead of guilt messages

### 🔥 Streak & Progress Tracking
- Current and longest streak
- Weekly completion rate
- Visual progress tracking (heatmap/bar style)

### 🔔 Smart Nudges
- Reminder system (local-based)
- Encouraging micro-copy (no toxic motivation)
- Suggests habit reduction if consistency drops

### 📊 Weekly Review
- Weekly summary (best day, hardest habit)
- Reflection input stored locally
- Option to adjust habits for next week

---

## 🎯 Sustainability Principles

- Start with only 1–3 habits
- Focus on identity: *“I am someone who…”*
- No punishment UI (no red alerts ❌)
- Celebrate consistency over perfection

---

## 🎨 UI/UX Design

- Clean and calming interface 🌿
- Soft green color palette
- Mobile-first design (max-width: 420px)
- Smooth navigation between screens
- Bottom navigation bar:
  - Today
  - Habits
  - Progress
  - Review

---

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- LocalStorage (for data persistence)

---

## 💾 Data Storage

All data is stored locally in the browser using:

- `habits[]` → habit details
- `logs[]` → daily tracking
- `reviews[]` → weekly reflections

No external database required.

---

## 🚀 How to Run

1. Download or clone the repository
2. Open the file:

```bash
index.html
