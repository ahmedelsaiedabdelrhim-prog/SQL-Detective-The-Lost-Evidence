# 🕵️‍♂️ SQL Detective: The Lost Evidence (محقق SQL: الدليل المفقود)

A cinematic 2D noir detective mystery game (1940s–1960s aesthetic) that teaches **real SQL** through criminal investigation — running 100% in the browser with **SQLite 3 WebAssembly (`sql.js`)**.
> 🤖 **Built with Gemini AI:** This entire game was designed, coded, and crafted from scratch using **Google Gemini AI**.

 

https://github.com/user-attachments/assets/05710e09-917e-4b11-91d8-3ca80c8895b8



---

## 🔍 About The Game
Step into the Special Criminal Investigation Department (Archive 1963) to solve **Case #1963-245: The Crimson Enigma** — the murder of Raymond Mitchell. Instead of multiple-choice quizzes, SQL is your primary investigative tool: query phone switchboards, bank transfers, witness statements, vehicle records, and crime scene evidence across **11 interconnected relational tables** to shatter false alibis and unmask the true killer.


## ✨ Key Features
- **Real SQLite 3 Engine (Read-Only Guarded):** Execute genuine SQL queries via `sql.js` WebAssembly with flexible result-set validation (accepts multiple valid SQL solutions), syntax highlighting, line numbers, schema explorer, table previews, and query history.
- **14 Story-Driven SQL Missions:** Progressive curriculum covering `SELECT`, `WHERE`, `ORDER BY`, `DISTINCT`, `AND/OR`, `LIKE`, `BETWEEN`, `COUNT`, `SUM`, `GROUP BY`, `HAVING`, `INNER JOIN`, multi-table `JOIN`s, and investigative synthesis.
- **Bilingual UI (English LTR / Arabic RTL) + Live Arabic Dataset Translator:** Switch seamlessly between English and Arabic without losing progress, and toggle instant Arabic translation for query result tables, columns, and row values while keeping SQL syntax strictly in English.
- **Interactive 2D Detective Office:** Case File dossier, 5 Suspect Profiles with assessment tags, draggable Living Evidence Board with real-time SVG red strings, interactive Crime Scene Map, Crime Timeline with loggable contradictions, and an auto-updating SQL Field Notebook.
- **Progression, Rewards & Save/Load:** XP system (with No-Hint bonuses), 5 Detective Ranks, 8 unlockable Achievements, Case Rating (`S / A / B / C`), Official Case Closure Certificate, and JSON Save Export/Import.
- **Cinematic Experience & Procedural Noir Audio:** Full-screen animated Case Opening, 4 narrative cliffhanger reveals, Final Interrogation Confrontation, animated rain/dust `<canvas>`, and procedural Web Audio API noir jazz, rain ambience, and tactile SFX.

## 🛠️ Tech Stack
- **Frontend:** Self-contained HTML5, CSS3, Vanilla JavaScript (zero build step, zero backend)
- **Database Engine:** SQLite 3 WebAssembly (`sql.js@1.10.3`)
- **Audio & Visuals:** Web Audio API (procedural noir soundtrack & SFX), HTML5 Canvas (rain & dust particles), SVG red-string Evidence Board

## 🚀 How to Play 

No installation, server, or database setup required — the game runs completely in your browser!

1. Download **`SQL Detective The Lost Evidence.html`** from this repository.
   *(Open the file on GitHub and click the **Download raw file** button, or clone/download the repo as a ZIP.)*
2. Double-click the downloaded `.html` file, or right-click → **Open with** any modern web browser (Chrome, Edge, Firefox, Safari).
3. Start investigating! The SQLite database (`sql.js` WebAssembly) loads automatically inside the browser.

> 💡 **Note:** Make sure you have an internet connection on first launch if `sql.js` loads from a CDN.



## 💾 Save & Load Progress 

Your investigation progress — including solved missions, XP, rank, and unlocked achievements — can be saved and restored so you never lose your work:

* **Auto-Save:** Your progress is automatically saved in your browser's local storage while you play.
* **Export / Save File:** Use the **Save / Export** option inside the game to download your progress as a backup file on your device (useful if you clear browser data or switch devices).
* **Import / Load File:** Use the **Load / Import** option and select your saved backup file to immediately continue from where you left off.
