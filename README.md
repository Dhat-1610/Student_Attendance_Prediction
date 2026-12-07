**🎓 Student Attendance Prediction**

Topics : machine-learning, power-bi, python, scikit-learn, data-science , Linear Regression , Gradient Descent

A simple machine learning project that predicts a student's attendance and finds students who may have low attendance (below 75%). The results are shown in a Power BI dashboard.

**1. What problem does this solve?**

Colleges often find out about low attendance too late. This project helps by answering two questions:

How much attendance will a student have? (a number, like 82%)
Is the student at risk? (Yes or No, at risk means below 75%)

**2. The data**

I created a fake (synthetic) dataset of 1,500 students using Python, so no real student information is used.
Each student has details like:

Department, semester, age, gender
Previous attendance, marks, study hours
Distance from college, transport
Part-time job, health issues, parental support

The last two columns are what we predict: attendance_pct and at_risk.

**3. How it works :**
   
Create the data and look at it with charts (EDA)
Clean the data (fill missing values, convert text to numbers)
Split the data: 80% to teach the model, 20% to test it
Train models and pick the best one
Check the results using simple scores
Save predictions to a Google Sheet
Show them in a Power BI dashboard

**4. Models used**

Predict attendance -	Linear Regression, Random Forest, Gradient Boosting
Find at-risk students	- Logistic Regression, Random Forest

**5. Results**

Linear Regression: RMSE : 0.81 , R² : 4.1 
Gradient Boosting : RMSE : 0.79 , R²: 4.5
Random Forest : RMSE : 0.74 ,  R² : 4.9

What I found:

Students with low previous attendance are more likely to be at risk
Long distance from college, part-time jobs and health problems lower attendance

**6.Power BI dashboard**

The dashboard shows:

Total students, average attendance, and number of high-risk students
Charts by department, date, risk level and distance
Filters (slicers) for department, semester, risk level and gender
Dashboard

**7. Files in this project**
File	What it is
Student_Attendance_Prediction.ipynb	The Google Colab notebook with all the code
StudentAttendance.pbix	The Power BI dashboard
requirements.txt	List of libraries needed
PowerBI_Dashboard/	Pictures of the dashboard

**8. Libraries used**
pandas	- Work with data tables
numpy	- Math and random data
scikit-learn	- Build and test the models
matplotlib	- Draw charts
seaborn -	Make nicer charts
joblib -	Save the trained model
gspread -	Connect Python to Google Sheets


Author: Dhat-1610
