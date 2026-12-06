# 🎓 Student Information Portal

A responsive, single-page student portal website built with **HTML5, CSS3 and vanilla JavaScript**.
It shows a student profile, subject-wise attendance, college notices, examination results and a quick registration form, all in one file with no libraries or server.

> **B.Tech 1st Year – Web Development Mini Project**
> All data on the page (names, marks, attendance, notices) is **sample demonstration data**.

---

## 📸 Screenshots

| Desktop (full page) | Mobile |
|---|---|
| ![Full page](screenshots/01_full_page.png) | ![Mobile view](screenshots/09_mobile_view.png) |

More screenshots are in the [`screenshots/`](screenshots) folder, and a full report is in `Student_Portal_Documentation.docx`.

---

## ✨ Features

- **Sticky navigation bar** with smooth scrolling to each section (Profile, Attendance, Results, Notices, Register)
- **Hero banner** with a blue gradient and three statistic boxes (90% attendance, 8.85 SGPA, 6 subjects)
- **Student profile card** with an initials avatar (AS) and student details
- **Attendance progress bars** for four subjects
- **College notices** displayed as cards
- **Examination results table** with grades and green PASS badges
- **Registration form** (Full Name, Roll Number, Email, Branch) with browser validation
- **JavaScript feedback**: a green success message appears after submitting, and the form is cleared
- **Responsive design** using CSS Grid and Flexbox (works on desktop, tablet and mobile)

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure and form fields |
| CSS3 | Styling, layout (Grid and Flexbox), gradients, shadows, hover effects |
| JavaScript (ES6) | Form submit handling and success message |

---

## 📁 Project Structure

```
student-portal/
├── index.html                       # Complete website (HTML + CSS + JS)
├── README.md                        # This file
├── Student_Portal_Documentation.docx
└── screenshots/                     # Output screenshots
```

---

## 🚀 How to Run

1. Download or save the code as `index.html`.
2. Double-click the file to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. That's it. No installation, internet connection or server is needed.

*Optional:* open the folder in VS Code and use the **Live Server** extension.

---

## 📄 Page Sections

| Section | ID | Description |
|---|---|---|
| Header | – | Logo and navigation links |
| Hero | `#home` | Title, tagline and statistics |
| Student Profile | `#profile` | Ananya Sharma (Demo Student), Roll No. 26CSE1042, B.Tech 1st Year CSE, mentor Dr. R. K. Verma |
| Attendance | `#attendance` | Web Technologies 94%, C Programming 91%, Engineering Mathematics 86%, Applied Physics 88% |
| College Notices | `#notices` | Mid-II Exams start 18 Dec; Web Lab mini-project submission by 15 Dec |
| Examination Results | `#results` | CS101 (93, O), CS102 (88, A+), MA101 (84, A+), PH101 (79, A), all PASS |
| Student Registration | `#register` | Four-field form with a success message |

---

## 🎨 Colour Theme

| Colour | Hex |
|---|---|
| Navy | `#0F2A4A` |
| Royal blue | `#1D4ED8` |
| Page background | `#F4F7FB` |
| Text | `#1E293B` |
| Success green | `#15803D` |

---

## ⚙️ How the Registration Form Works

1. The browser checks that all fields are filled and that the email is valid.
2. JavaScript prevents the page from reloading (`e.preventDefault()`).
3. It reads the name, roll number and branch.
4. It shows: **"Registration successful for `<name>` (`<roll>` - `<branch>`)!"** in green.
5. The form is reset.

The data is **not stored or sent anywhere** because the project has no back end.

---

## ⚠️ Notes

- The hero shows **6 subjects**, but only **4** are listed in the attendance and results sections.
- The **SGPA (8.85)** and **overall attendance (90%)** are typed values, not calculated by the code.
- The `.grid-3` CSS class is defined but not used.

---

## 🔮 Future Enhancements

- Calculate attendance and SGPA automatically with JavaScript
- Add a login page and load student data from JSON or a database
- Save registrations using `localStorage` or a back-end server
- Add a timetable section and a dark mode

---

## 📜 License

This is an academic mini project made for learning purposes.
