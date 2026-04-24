# result-management
Python CLI app to manage student marks and generate reports
<div align="center">

# 📊 Student Result Management System

### A Python-based CLI app to manage student marks and generate reports

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![CSV](https://img.shields.io/badge/CSV-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

</div>

---

## 📖 About The Project

Managing student results manually is time-consuming and error-prone.
This CLI application automates the entire process — add students, enter
marks, compute GPA automatically, and export clean reports to CSV.
Built this as a mini project for my DBMS course! 🎓

---

## ✨ Features

- 👤 Add and manage student records
- 📝 Enter marks for multiple subjects
- 🧮 Automatic GPA calculation
- 📄 Export results to CSV file
- 🔍 Search student by roll number
- 📈 View class toppers and statistics

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| Python 3 | Core Application Logic |
| MySQL | Database Storage |
| CSV Module | Report Generation |
| Tabulate | Table Formatting in CLI |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.x installed
- MySQL installed
- pip package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/srujanayampati/result-management.git

# Go into the folder
cd result-management

# Install dependencies
pip install mysql-connector-python tabulate

# Run the app
python main.py
```

### Database Setup
```sql
CREATE DATABASE student_results;
USE student_results;
```

---

## 📁 Folder Structure
result-management/
├── main.py
├── database.py
├── student.py
├── report.py
├── results.csv
└── README.md
---

## 📸 How It Works
===== Student Result Management System =====

Add Student
Enter Marks
View Results
Generate Report
Exit

Enter your choice: 3
Roll No  Name              Maths  Physics  Chemistry  GPA
101      Yampati Srujana   92     88       95         9.1
102      Ravi Kumar        78     82       80         8.2
---

## 🎯 What I Learned

- Python file handling and CSV module
- MySQL database connectivity with Python
- Object-oriented programming in Python
- Building menu-driven CLI applications

---

## 👩‍💻 Author

**Yampati Srujana**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/srujanayampati)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yampatisrujana@gmail.com)

---

<div align="center">
⭐ If you like this project, give it a star! ⭐
</div>
