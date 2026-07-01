# 📊 Student Performance Analyzer

A Python-based data analysis project that evaluates student performance using **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**. The project analyzes marks across multiple subjects, computes performance metrics, and generates insightful visualizations.

---

## 📁 Dataset Overview

The dataset contains student marks in the following subjects:

- Maths
- Science
- English
- Social Studies
- Language

### Example Data

| student_name | maths_marks | science_marks | english_marks | social_studies_marks | language_marks |
|--------------|------------|---------------|---------------|----------------------|----------------|
| Mr. Gregory Homenick | 69 | 24 | 52 | 4 | 83 |
| Marlene Leffler IV | 62 | 59 | 70 | 54 | 52 |
| Josephine Ebert | 29 | 76 | 13 | 8 | 19 |
| Dr. Irene Green | 44 | 66 | 14 | 2 | 14 |

---

## 🚀 Features

### 📊 Data Analysis
- Calculate total marks per student
- Compute percentage
- Identify top and lowest performers
- Subject-wise average performance
- Standard deviation and statistical summary

### 🏆 Student Evaluation
- Pass/Fail classification (minimum threshold logic)
- Grade assignment (A+, A, B, C, D, F)
- Ranking students based on total marks

### 📈 Data Visualization
- Bar charts (subject-wise averages)
- Histogram (marks distribution)
- Heatmap (correlation between subjects)
- Box plots (outlier detection)
- Pie chart (grade distribution)

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📦 Project Structure

```
Student-Performance-Analyzer/
│
├── Student_Performance_Analyzer.ipynb
├── students.csv
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ▶️ How to Run

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/akshaytyagi0007/student-performance-analyzer.git
cd student-performance-analyzer
```

---

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

---

### 3️⃣ Launch Jupyter Notebook
```bash
jupyter notebook
```

Open:
```
Student_Performance_Analyzer.ipynb
```

---

## 🧮 Key Calculations

### 📌 Total Marks
Sum of all subject marks per student.

### 📌 Percentage
```
percentage = total_marks / number_of_subjects
```

### 📌 Pass/Fail Criteria
- Pass: Minimum 35 in each subject
- Fail: If any subject < 35

### 📌 Grade System
- A+: 90+
- A: 80–89
- B: 70–79
- C: 60–69
- D: 50–59
- E: 35–49
- F: Below 35

---

## 📊 Visualizations Included

- 📉 Marks Distribution Histogram
- 📊 Subject-wise Average Bar Chart
- 🔥 Correlation Heatmap
- 📦 Box Plot for Outlier Detection
- 🧁 Grade Distribution Pie Chart

---

## 🎯 Learning Outcomes

This project demonstrates:

- Data cleaning and preprocessing using Pandas
- Numerical operations using NumPy
- Exploratory Data Analysis (EDA)
- Statistical calculations
- Data visualization techniques
- Real-world dataset handling

---

## 🔮 Future Improvements

- 🌐 FastAPI backend for student reports
- 📱 Streamlit dashboard for interactive UI
- 🤖 Machine Learning-based performance prediction
- 📄 Auto-generated PDF report cards
- 💾 Database integration (MySQL / SQLite)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push and create a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Your Name  
GitHub: https://github.com/akshaytyagi0007

---

⭐ If you like this project, don't forget to give it a star!