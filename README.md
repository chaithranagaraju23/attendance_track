# 📚 EduTrack — Student Academic Manager

A simple, lightweight web app built for  engineering students to track **attendance** and **manage tasks/assignments** — all in one clean dashboard.

![Status](https://img.shields.io/badge/status-active-success)
![Made with](https://img.shields.io/badge/made%20with-HTML%2FCSS%2FJS-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 🎯 Problem Statement
 engineering students often struggle with:
- Tracking attendance percentage to stay above the required **75% minimum**
- Managing multiple assignments, lab reports, and deadlines across subjects
- Getting a quick overview of academic status without manual calculations

**EduTrack** solves this with a simple, no-login-required dashboard that runs entirely in your browser.

---

## ✨ Features

### 📊 Dashboard
- Quick overview of total subjects, average attendance, and pending tasks
- Real-time attendance warnings for subjects below 75%
- Upcoming task list sorted by due date

### ✅ Attendance Tracker
- Add unlimited subjects
- Mark **Present/Absent** with one click
- Auto-calculated attendance percentage
- Smart alert: *"You can skip X more classes and stay above 75%"*
- Visual progress bar (red if below 75%, blue if safe)

### 📝 Task Manager
- Add tasks with subject name and due date
- Cycle task status: **Pending → In Progress → Done**
- Tasks automatically sorted by nearest due date
- Delete completed/unnecessary tasks

### 💾 Data Persistence
- Uses browser **LocalStorage**
- Your data is saved automatically — no backend, no sign-up needed
- Data stays even after closing the browser tab

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling & responsive design |
| JavaScript (Vanilla) | Logic & interactivity |
| LocalStorage API | Data persistence (no database needed) |

No frameworks, no dependencies, no build tools — **just open and use.**

---

## 🚀 Getting Started

### Option 1: Run Locally
1. Clone or download this repository
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge)
3. Start adding subjects and tasks — that's it!
   
### Option 2: Live Demo



## 📖 How to Use

### Adding a Subject (Attendance)
1. Go to the **Attendance** tab
2. Type the subject name → click **+ Add Subject**
3. Click **Present** or **Absent** after each class to log attendance

### Adding a Task
1. Go to the **Tasks** tab
2. Enter task title, subject, and due date → click **+ Add Task**
3. Click the status badge to cycle through Pending → In Progress → Done

### Dashboard
- Automatically updates based on your attendance and task data
- Highlights subjects below 75% attendance
- Shows your 5 nearest upcoming tasks

---

## 📂 Project Structure
edutrack/ ├── index.html      # Main application file (HTML + CSS + JS) 
        └── README.md        # Project documentation

---

## 🗺️ Roadmap / Future Features

- [ ] CGPA/SGPA Calculator
- [ ] Weekly Timetable view
- [ ] Push/email reminders for upcoming deadlines
- [ ] Multi-user support with login (Firebase)
- [ ] Dark/Light theme toggle
- [ ] Export attendance report as PDF
- [ ] Mobile app version (React Native)

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**CHAITHRA.N**

- Email: chaithranagaraju23@email.com

---

## 🙏 Acknowledgements

Built as a personal project to solve a real problem faced during second-year engineering — managing attendance and deadlines without expensive or complicated tools.

---

⭐ **If you find this useful, consider starring the repo!**
