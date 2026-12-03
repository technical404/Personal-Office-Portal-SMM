<div align="center">

# 🏢 Personal Office Portal — SMM Edition

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/Platform-Web-orange?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Made%20with-Vanilla%20JS%20%2B%20Chart.js-purple?style=flat-square" alt="Tech Stack">
</p>

**A lightweight, browser-based Social Media Manager office dashboard for tracking attendance, content creation, engagement, leads, goals, and daily reporting — all in one place.**

[🚀 Live Demo](#) · [📥 Download](#) · [🐛 Report Bug](../../issues) · [✨ Request Feature](../../issues)

</div>

---

## 📸 Screenshots

> Screenshots are not included yet. Add images under `docs/screenshots/` and reference them here.

---

## ✨ Features

### 🏠 Dashboard
- **Live Clock-in / Clock-out** — One-click login/logout with automatic timestamp capture.
- **Today's Activity Feed** — A chronological timeline of everything you did today: logins, work reports, creations, engagement, delegated tasks, and new leads.
- **Quick Action Bar** — Jump directly to any form without navigating menus.
- **Real-time Counters** — Instantly see work reports, posts created, comment replies, and DM replies for the current day.

### 👤 Employee Management
- **Attendance Logger** — Record daily login/logout times with manual override support.
- **Leave Tracker** — Log *Late Join*, *Leave*, or *College Leave* entries with reasons/mail subjects.
- **4-Time Work Reports** — Structured reporting at **12 PM, 2 PM, 4 PM, and 6 PM** plus an *Other* notes field.
- **Unified History Table** — View attendance, leave status, and work reports in a single sortable table with color-coded status badges.

### 💬 Engagement Analytics
- **Daily Engagement Log** — Track comment replies, DM replies, and account reach per platform (Instagram, Facebook, LinkedIn, Twitter/X, YouTube, Other).
- **Monthly Platform Totals** — Auto-aggregated stats showing total replies and reach for each platform.
- **Interactive Charts** — Stacked bar chart (Comments + DMs) with a line overlay for Reach, powered by **Chart.js**.
- **Edit on the Fly** — Click any engagement row to edit values instantly.

### 🎨 Creation Tracker
- **Content Logging** — Log design pieces by type: *Static, Carousel, Reel Cover, New Joiner, Achievement, Anniversary*.
- **Count Aggregation** — Automatically sums creation counts by type.
- **Doughnut Visualization** — Visual breakdown of your creative output distribution.
- **History & Editing** — Full CRUD for every creation entry.

### 📝 Post Calendar
- **Post Scheduler Log** — Record posts with date, time, platform, type, and caption.
- **Platform Distribution Chart** — Bar chart showing post volume per platform.
- **Calendar View Table** — Browse all past and upcoming posts in a clean table format.

### 🎯 Monthly Goals
- **Target Setting** — Define monthly targets for:
  - 📌 Posts
  - 💬 Engagement Replies
  - 🎨 Creation Pieces
- **Visual Progress Bars** — Color-coded progress indicators (green when goal is hit).
- **Month Selection** — Review or set goals for any month.

### 📋 Delegated Tasks
- **Task Logger** — Record who gave you a task, what it was, and when.
- **Sortable History** — View all delegated tasks sorted by date/time.
- **Edit / Delete** — Full control over your task records.

### 🧲 Lead Generation
- **Lead Capture Form** — Store Name, Phone, Email, Platform, and Date.
- **Platform Stats** — See how many leads came from each platform this month.
- **Excel Export** — Download leads for a **single day** or an **entire month** as `.xls` files.
- **Searchable History** — Browse and manage all captured leads.

### 📊 Data Store & Reports
- **Global Search** — Search across **every dataset** (attendance, leaves, reports, engagement, creation, posts, tasks, leads) from one search bar.
- **Dataset Viewer** — Filter any dataset by month and browse up to 100 rows inline.
- **Month-to-Month Comparison** — Compare metrics between two months for:
  - Engagement (replies & reach)
  - Creation (by type)
  - Posts (total count)
  - Leads (by platform)
- **Bulk Exports** — One-click CSV export for every module.

### 📁 Output & Reports
- **Attendance & Leave Report (.xls)** — Monthly Excel export with status, leave types, and reasons.
- **Daily Work Update (.xls)** — Month-long grid showing all four daily reports (12 PM → 6 PM) plus notes.
- **Quick CSV Exports** — Instant CSV downloads for all 8 data modules.

### 🎨 UI / UX
- **🌗 Dark / Light Mode** — Seamless theme toggle with full CSS variable theming.
- **📱 Responsive Design** — Collapsible sidebar and fluid grids for mobile & tablet.
- **⚡ Zero Backend** — 100% client-side; all data persists via browser storage.
- **🖱️ Hover Actions** — Edit/Delete buttons appear only on row hover for a cleaner interface.

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| **Charts** | [Chart.js](https://www.chartjs.org/) v4.4.0 |
| **Styling** | CSS Custom Properties (Variables) |
| **Storage** | Browser Local Storage API |
| **Export** | Native Blob / XML Spreadsheet (`.xls`) + CSV generation |
| **Icons** | Inline SVG |

---

## 🚀 Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Edge, Safari)
- No server, no build step, no dependencies to install!

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Personal-Office-Portal-SMM.git
   cd Personal-Office-Portal-SMM
   ```

2. **Open in browser**
   ```bash
   # Simply open the file directly
   open index.html        # macOS
   start index.html       # Windows
   xdg-open index.html    # Linux
   ```

   *Or* drag `index.html` into any browser window.

3. **Optional: Host it live**
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js (npx serve)
   npx serve .
   ```
   Then visit `http://localhost:8000/index.html`

   > **File sync note:** Optional file-backed persistence (auto-save to a chosen `portal-data.json`) requires serving the app over `http://localhost` (e.g. `python -m http.server 8000`) in Chrome/Edge. Opening `index.html` via `file://` disables file sync; browser storage and JSON export/import still work.
   >
   > **Import / open safety:** When a JSON backup or data file already contains records, the app shows a preview with per-dataset counts and asks you to **Merge** (keep both; existing records win on id clashes and the current theme stays), **Replace** (use the incoming file exactly), or **Cancel**. Files from a newer app version are refused; an empty file only replaces existing data after confirmation; on startup an older file never silently replaces newer browser data.

---

## 📖 Usage Guide

| You want to... | Go to... | How |
|----------------|----------|-----|
| Clock in for the day | **Dashboard** → Click *Log in now* | Auto-captures current time |
| Submit your 4-time report | **Employee** → Fill 12/2/4/6 PM fields | One report per day |
| Log a design you made | **Creation** → Select type & count | Hit *Save creation* |
| Check if you hit monthly goals | **Dashboard** → Goal Progress | Or visit **Goals** tab |
| Export leads for your manager | **Leads** → Select month → *Download month's leads* | Generates `.xls` instantly |
| Compare this month vs last month | **Data Store** → Month-to-month comparison | Pick dataset & two months |

---

## 🗂️ Project Structure

```
Personal-Office-Portal-SMM/
├── index.html             # Main application (single-file)
├── README.md              # You are here
├── LICENSE                # MIT License
└── docs/
    └── screenshots/       # Place your screenshots here
        ├── dashboard.png
        ├── employee.png
        ├── engagement.png
        ├── creation.png
        ├── posts.png
        ├── goals.png
        ├── tasks.png
        ├── leads.png
        └── datastore.png
```

> **Note:** This is a **single-page application** contained entirely in `index.html`. No external assets besides the Chart.js CDN are required.

---

## 🧪 Data Storage Notice

All data is stored **locally in your browser** using the Storage API. 

⚠️ **Important:** Clearing browser data / cache will erase your portal data. For long-term backup, regularly use the **CSV / Excel export** features in the **Output** tab.

---

## 🤝 Contributing

Contributions are welcome! Whether it's a bug fix, new feature, or UI improvement:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure your code follows the existing CSS variable theming pattern for dark/light mode compatibility.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙋 Support

If you found this useful, please consider giving it a ⭐ on GitHub!

For questions or suggestions, open an [issue](../../issues) or reach out.

<div align="center">
  <sub>Built with ☕ and vanilla JS by a Social Media Manager, for Social Media Managers.</sub>
</div>
