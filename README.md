# 🎓 Student Performance Analysis using Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project analyzes student performance data to identify key factors influencing academic success (GPA). Using Exploratory Data Analysis (EDA), we uncover patterns and insights that help educational institutions understand what drives student performance.

---

## 🎯 Business Problem
Educational institutions need actionable insights into the factors affecting student success.

**Goal:**  
Analyze student data to discover patterns and identify the most important drivers of GPA.

---

## 📊 Dataset Overview
- 👥 999 Students  
- 📈 15 Variables  
- 🎯 Target Variable: GPA  

### Feature Categories:
- Academic Behavior (Study Time, Absences)
- Family Factors (Parental Support)
- Lifestyle & Activities (Sports, Music, Volunteering)
- Demographics (Gender)

---

## 🛠️ Tools & Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---

## 🔎 Project Steps

### 1️⃣ Data Loading
- Loaded dataset using Pandas  
- Previewed data using `.head()`

### 2️⃣ Data Inspection
- Checked data types using `df.info()`  
- Statistical summary using `df.describe()`  
- Verified missing values using `df.isnull().sum()`

### 3️⃣ Data Cleaning
- No missing values found  
- Removed `StudentID` column (irrelevant for analysis)

---

## 📈 Exploratory Data Analysis

### 📌 Univariate Analysis
- Majority of students fall in the mid-performance GPA range.

---

## 📊 Key Visualizations

### 1️⃣ Absences vs GPA
**Finding:** Higher absences strongly reduce GPA.  
👉 Attendance is the most critical performance factor.

### 2️⃣ Study Time vs GPA
**Finding:** More study time generally leads to higher GPA.  
👉 Study time contributes to success but is not the only determinant.

### 3️⃣ Parental Support & Tutoring
- Higher parental support → Better GPA  
- Tutoring shows positive academic impact  

### 4️⃣ Correlation Heatmap
Top Influencers of GPA:
1. Absences (Strong Negative Impact)  
2. Parental Support (Positive Impact)  
3. Study Time (Important Contributor)  

---

## 🧩 Student Segmentation

Students grouped into:

- 🟢 High Performers: GPA > 3  
- 🟡 Average Students: GPA between 2–3  
- 🔴 At-Risk Students: GPA < 2  

**Observation:**  
At-risk students typically have more absences and lower parental support.

---

## 📊 Visual Outputs

### Graphs
- Absences vs GPA  
- Study Time vs GPA  
- Correlation Heatmap  

### Pie Charts
- Gender Distribution  
- Tutoring Participation  
- Extracurricular Participation  

---

## 📌 Key Insights

✅ Attendance is the strongest predictor of academic success  
✅ Parental support significantly improves performance  
✅ Study time positively affects GPA  
✅ Extracurricular activities do NOT harm academic performance  

---

## 🚀 Conclusion
This project demonstrates how Exploratory Data Analysis (EDA) can transform raw student data into meaningful educational insights. The findings help institutions focus on improving attendance, increasing parental engagement, and supporting students academically.

---

## 📂 Project Structure

Student-Performance-Analysis/
│
├── Student_performance_data.xlsx
├── student_performance_analysis.py
├── README.md
└── Project_Presentation.pptx


---

## 👩‍💻 Author
+ **Tanvi Barve**  
+ **Aspiring Data Analyst**
