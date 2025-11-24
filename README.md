# ⚔️ Quest Manager

> Gamified task manager with RPG-style leveling, subtasks, drag & drop reordering, daily streaks, and Chart.js visualizations

[![Live Demo](https://img.shields.io/badge/demo-live-success?style=flat-square&logo=github)](https://karlcamarodev.github.io/quest-manager/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

---

## 🎮 Overview

**Quest Manager** transforms your boring to-do list into an epic adventure. Complete tasks to gain XP, level up your character, build daily streaks, and watch your productivity soar with RPG-inspired mechanics.

### 🌟 Why Quest Manager?

- **Gamification** - Earn XP and level up just like in your favorite RPG
- **Motivation** - Daily streak system keeps you coming back
- **Organization** - Subtasks, priorities, and drag-to-reorder keep everything structured
- **Visual Progress** - Chart.js visualizations show your productivity journey
- **Zero Setup** - No accounts, no servers - just open and start

---

## ✨ Features

### 🎯 Core Mechanics

- **XP & Leveling System**
  - Low Priority: 10 XP
  - Medium Priority: 25 XP  
  - High Priority: 50 XP
  - Level up every 100 XP

- **Daily Streak Tracking**
  - Complete at least one quest per day
  - Watch your streak grow
  - Visual streak counter

- **Subtasks & Checklists**
  - Break down complex quests
  - Check off individual steps
  - Track partial progress

### 🎨 User Experience

- **Drag & Drop Reordering**
  - Grab handle (⠿) to reorder quests
  - Touch-friendly on mobile
  - Smooth animations

- **Priority-Based Visual System**
  - 🟢 Low Priority (Green)
  - 🟡 Medium Priority (Yellow)
  - 🔴 High Priority (Red)

- **Light/Dark Theme Toggle**
  - Modern glassmorphism design
  - Comfortable for day or night
  - Preference saved locally

### 💾 Data Management

- **LocalStorage Persistence**
  - All data saved automatically
  - No server needed
  - Works offline

- **Import/Export JSON**
  - Backup your progress
  - Transfer between devices
  - Restore from file

- **Undo Last Delete**
  - Made a mistake? No problem
  - One-click restoration
  - Safety net for accidents

### 📊 Statistics & Insights

- **Chart.js Doughnut Chart**
  - Completed vs pending quests
  - Visual progress tracking
  - Interactive legend

- **Player Stats Dashboard**
  - Current level & XP
  - Total quests completed
  - Daily streak counter
  - Progress to next level

---

## 🚀 Live Demo

👉 **[Try Quest Manager Now](https://karlcamarodev.github.io/quest-manager/)**

No installation required - just click and start managing your quests!

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic structure with ARIA accessibility |
| **CSS3** | Modern styling with CSS variables and gradients |
| **JavaScript ES6+** | Pure vanilla JS with class-based architecture |
| **Chart.js** | Data visualization for statistics |
| **LocalStorage API** | Client-side data persistence |
| **Font Awesome** | Professional iconography |
| **No Frameworks** | Zero dependencies for maximum performance |

---

## 📦 Installation & Usage

### Option 1: Use Online (Easiest)
Visit **[karlcamarodev.github.io/quest-manager](https://karlcamarodev.github.io/quest-manager/)** and start immediately.

### Option 2: Download & Run Locally

```bash
# Clone the repository
git clone https://github.com/Karlcamarodev/quest-manager.git

# Navigate to project
cd quest-manager

# Open in browser
open index.html
# or
start index.html
# or simply double-click index.html
```

### Option 3: Local Development Server

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000

# Then visit: http://localhost:8000
```

---

## 🎯 How to Use

### Creating Your First Quest

1. **Enter Title** - Name your quest (e.g., "Complete project documentation")
2. **Add Description** (optional) - Additional details, links, or notes
3. **Add Subtasks** (optional) - Break down into smaller steps
4. **Set Priority** - Choose Low (10 XP), Medium (25 XP), or High (50 XP)
5. **Click "Añadir Quest"** - Your quest appears in the list!

### Managing Quests

- **✅ Complete** - Click green checkmark to finish and gain XP
- **🗑️ Delete** - Remove quest (with undo option)
- **⠿ Reorder** - Drag by handle to change order
- **☑️ Subtasks** - Check off individual steps

### Tracking Progress

- Watch your **XP bar** fill up
- See your **Level** increase every 100 XP
- Maintain your **Daily Streak** by completing at least one quest per day
- View your **Statistics Chart** showing completed vs pending quests

### Backup & Restore

- **Export JSON** - Download your data as a backup file
- **Import JSON** - Restore from a previous backup
- **Clear All** - Start fresh (confirmation required)
- **Reset Progress** - Clear quests AND player progress

---

## 🎨 Design Philosophy

### Visual Hierarchy
- **Gradient backgrounds** create depth and interest
- **Glassmorphism cards** for modern, clean aesthetics
- **Color-coded priorities** for instant recognition
- **Smooth animations** enhance user feedback

### Accessibility
- **ARIA labels** for screen readers
- **Keyboard navigation** support
- **Focus indicators** for keyboard users
- **Semantic HTML** for better structure

### Performance
- **Vanilla JavaScript** - No framework overhead
- **LocalStorage** - Instant data access
- **Optimized rendering** - Smooth even with 100+ quests
- **Lazy loading** - Only render what's visible

---

## 🗂️ Project Structure

```
quest-manager/
├── index.html           # Single-file application (HTML + CSS + JS)
├── img/                 # Favicons and icons
│   ├── favicon.ico
│   ├── favicon-16x16.png
│   ├── favicon-32x32.png
│   ├── apple-touch-icon.png
│   └── site.webmanifest
├── README.md            # This file
├── LICENSE              # MIT License
└── .gitignore           # Git ignore rules
```

### Code Architecture

**ES6 Class-Based Design:**
- `QuestManager` - Main application class
- Clean separation of concerns
- Event-driven architecture
- Functional programming principles

**Key Methods:**
- `addFromForm()` - Create new quest
- `completeQuest(id)` - Mark as done, award XP
- `checkLevelUp()` - Handle leveling logic
- `updateDailyStreak()` - Streak calculation
- `persistOrderFromDOM()` - Save drag-drop changes

---

## 🔮 Future Enhancements

### Planned Features
- [ ] **Categories/Tags** - Organize quests by project or area
- [ ] **Quest Templates** - Save and reuse common tasks
- [ ] **Statistics Dashboard** - Detailed analytics and insights
- [ ] **Cloud Sync** - Optional account system for multi-device
- [ ] **Recurring Quests** - Daily, weekly, monthly tasks
- [ ] **Time Tracking** - Pomodoro integration
- [ ] **Achievements System** - Unlock badges and rewards
- [ ] **Mobile App** - Native iOS/Android versions
- [ ] **Collaborative Quests** - Share tasks with others
- [ ] **Custom XP Rewards** - User-defined point system

### Community Requests
Want to see a feature? [Open an issue](https://github.com/Karlcamarodev/quest-manager/issues) or contribute!

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Reporting Bugs
1. Check [existing issues](https://github.com/Karlcamarodev/quest-manager/issues)
2. Create detailed bug report with:
   - Steps to reproduce
   - Expected vs actual behavior
   - Browser/device information
   - Screenshots if applicable

### Suggesting Features
- Open an issue with `[Feature Request]` prefix
- Describe the use case and expected behavior
- Explain why it would benefit users

### Submitting Code
```bash
# Fork the repository
# Create a feature branch
git checkout -b feature/amazing-feature

# Make your changes
# Test thoroughly

# Commit with descriptive message
git commit -m "feat: add amazing feature"

# Push and create Pull Request
git push origin feature/amazing-feature
```

**Contribution Guidelines:**
- Follow existing code style
- Add comments for complex logic
- Test on multiple browsers
- Update README if needed

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**TL;DR:** Free to use, modify, and distribute. Attribution appreciated but not required.

---

## 👨‍💻 Author

**Karl Hervin Camaro Porta**

- 🌐 Portfolio: [Coming Soon]
- 💼 LinkedIn: [Karl Camaro](https://linkedin.com/in/karl-hervin-camaro-porta-15b443395)
- 🐙 GitHub: [@Karlcamarodev](https://github.com/Karlcamarodev)
- 📧 Email: camaroportakarlhervin@gmail.com
- 📍 Location: Varese, Italy 🇮🇹

### About Me
Self-taught developer passionate about creating tools that make everyday tasks more engaging. Quest Manager combines gamification psychology with practical productivity to help users stay motivated and organized.

---

## 🙏 Acknowledgments

- **Chart.js** - Beautiful, responsive charts
- **Font Awesome** - Comprehensive icon library
- **Community** - Thanks to everyone who provided feedback!

---

## 📚 Related Projects

Explore my other work:

- 📊 **[TikTok Dashboard](https://github.com/Karlcamarodev/tiktok-dashboard)** - Analytics platform for content creators
- 🛡️ **[Content Guardian](https://github.com/Karlcamarodev/content-guardian)** - AI-powered content moderation (coming soon)
- 💼 **[Portfolio](https://github.com/Karlcamarodev/portfolio)** - Personal website (in development)

---

## 📊 Stats

![GitHub stars](https://img.shields.io/github/stars/Karlcamarodev/quest-manager?style=social)
![GitHub forks](https://img.shields.io/github/forks/Karlcamarodev/quest-manager?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/Karlcamarodev/quest-manager?style=social)

---

<div align="center">

**⭐ If Quest Manager helps you level up your productivity, please give it a star!**

Made with ❤️ and ⚔️ by [Karl Camaro](https://github.com/Karlcamarodev)

[Report Bug](https://github.com/Karlcamarodev/quest-manager/issues) • [Request Feature](https://github.com/Karlcamarodev/quest-manager/issues) • [View Demo](https://karlcamarodev.github.io/quest-manager/)

</div>