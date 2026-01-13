# FUTURE_DS_03
# 🎓 College Event Feedback Analysis – Task 3

## Internship Program
**Data Science & Analytics Internship**  
**Organization:** Future Interns  

---

## 📌 Project Overview
College events such as tech fests, workshops, seminars, and cultural programs often collect student feedback, but this data is rarely analyzed in depth.  
This project focuses on analyzing **student feedback data** to understand satisfaction levels and identify areas for improvement using **data analytics and basic Natural Language Processing (NLP)** techniques.

The goal is to transform raw feedback into **actionable insights** that can help colleges improve future events.

---

## 🎯 Objectives
- Analyze student ratings (1–5 scale) for college events  
- Perform sentiment analysis on textual feedback comments  
- Understand overall student satisfaction levels  
- Compare feedback across events and departments  
- Provide data-driven recommendations for improvement  

---

## 📂 Dataset
- **File Name:** `College_Event_Feedback_Task3_150rows.csv`
- **Format:** CSV  
- **Source:** Simulated Google Forms–style feedback data  

### Dataset Description
The dataset contains student feedback collected after attending college events, including ratings and textual comments.

---

## 🛠️ Tools & Technologies Used
- **Google Colab** – Online Python environment (no installation required)  
- **Python**  
- **pandas** – Data manipulation and analysis  
- **matplotlib / seaborn** – Data visualization  
- **TextBlob** – Sentiment analysis (NLP)  

---

## 🔍 Data Cleaning & Preparation
The dataset was cleaned and prepared using pandas by:
- Loading CSV data into a DataFrame  
- Verifying data types and structure  
- Checking for missing or null values  
- Ensuring ratings were numeric and feedback comments were text  

No missing values were found in the dataset.

---

## 📊 Analysis Performed
- Rating distribution analysis to understand satisfaction levels  
- Event-wise average rating comparison  
- Department-wise feedback analysis  
- Sentiment analysis of feedback comments (Positive / Neutral / Negative)  
- Comparison between sentiment and numerical ratings  
- Visualization of trends using bar charts and count plots  

---

## 📈 Sentiment Analysis
Sentiment analysis was performed on feedback comments using **TextBlob** to classify feedback into:
- **Positive**
- **Neutral**
- **Negative**

This helped identify students’ emotions and opinions beyond numerical ratings.

---

## 💡 Key Insights
- Most students provided ratings of 4 or 5, indicating overall satisfaction.  
- Tech Fests and Workshops received higher average ratings compared to other events.  
- Positive sentiment strongly correlates with higher ratings.  
- Negative feedback highlights issues such as organization and session length.  
- Satisfaction levels vary across departments, indicating different expectations.

---

## 📌 Recommendations
- Improve event planning and time management based on negative feedback.  
- Focus more on event types that receive consistently high ratings.  
- Address department-specific concerns highlighted in feedback.  
- Use feedback analysis regularly to improve student engagement.

---

## 🖥️ Project Files
FUTURE_DS_03/
│
├── data/
│ └── College_Event_Feedback_Task3_150rows.csv
│
├── notebook/
│ └── College_Event_Feedback_Analysis_Task3.ipynb
│
├── screenshots/
│ └── visualizations.png
│
└── README.md

yaml
Copy code

---

## ✅ Conclusion
This project demonstrates how student feedback data can be analyzed using data science and NLP techniques to gain meaningful insights.  
By combining ratings and sentiment analysis, colleges can better understand student experiences and make informed decisions to enhance future events.

---

## 🙌 Acknowledgement
I would like to thank **Future Interns** for providing this opportunity to apply data analytics and NLP concepts to a real-world problem.
