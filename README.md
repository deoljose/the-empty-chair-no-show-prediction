# THE EMPTY CHAIR - Why Patients Book But Never Come?

Predicting medical appointment No-Shows using Machine Learning.

When a patient books but doesn't come, the chair stays empty, doctor time is wasted, and another patient who needed it can't get care.

## Problem
Can we predict which patients will miss their appointment?

## Dataset
Kaggle Medical Appointment No-Shows - 110,527 appointments, Brazil (2016)
- PatientId, AppointmentID, Gender, ScheduledDay, AppointmentDay, Age, Neighbourhood, Scholarship, Hypertension, Diabetes, Alcoholism, Handcap, SMS_received, No-show

## What I Did
1. **Cleaned Data:** Fixed negative Age (-1) - data entry error
2. **Feature Engineering:** Created `WaitingDays = AppointmentDay - ScheduledDay`
3. **Model:** Logistic Regression using only 3 features - Age, Gender, WaitingDays
4. **Why these 3?** Simple, interpretable, and available at booking time

## Result
**Accuracy: 79.48%**
Model predicts No-show correctly 79 times out of 100.

## Key Insight
Longer waiting time = higher chance of No-show. Early reminders and shorter wait can save appointments.

## Tech Stack
Python, Pandas, Scikit-learn, Logistic Regression

## How to Run
pip install pandas scikit-learn
python empty_chair.py

## Files
- `empty_chair.py` - Complete code
