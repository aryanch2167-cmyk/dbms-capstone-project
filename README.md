# dbms-capstone-project
🍽️ University Cafeteria Food Demand & Waste Management System
            http://localhost:5173/

Predict Demand. Cook the Right Amount. Waste Less.

A data-driven university cafeteria management system designed to forecast food demand, optimize meal preparation, reduce food wastage, and improve cafeteria operations.

---

👨‍💻 Project Team

Name| Roll Number
Aryan Choudhary| 2501010135
Yuvraj Bishnoi| 2501010101
Aman Yadav| 2501010108

---

📌 1. Project Overview

The University Cafeteria Food Demand & Waste Management System is a smart, data-driven solution designed to help university cafeterias predict food demand and minimize food wastage.

University cafeterias often prepare meals based on assumptions, previous experience, or estimated student attendance. This can lead to overproduction, food shortages, unnecessary expenses, and wastage.

Our proposed system uses historical sales data, academic schedules, menu information, events, and weather conditions to forecast meal-wise demand.

It helps cafeteria management prepare the right quantity of food, reduce unnecessary production, monitor leftovers, and improve resource utilization.

⚠️ 2. Problem Statement

University cafeterias face several challenges in managing daily food production:

- Unpredictable student attendance and cafeteria footfall.
- Overproduction of food leading to unnecessary wastage.
- Underproduction resulting in food shortages.
- Increased expenditure on ingredients and food preparation.
- Lack of proper food consumption tracking.
- Difficulty in planning meals during examinations, holidays, and university events.

Traditional cafeteria management methods often depend on guesswork rather than actual demand data.

Our project proposes an integrated solution to make cafeteria operations more efficient and sustainable.

🎯 3. Project Objectives

The primary objectives of this project are:

1. Forecast Food Demand: Predict daily meal-wise footfall and dish-level food requirements.
2. Reduce Food Waste: Monitor leftover food and plate waste to minimize wastage.
3. Optimize Costs: Improve ingredient procurement and food preparation planning.
4. Improve Food Availability: Reduce food shortages by preparing appropriate quantities.
5. Support Sustainability: Encourage surplus food redistribution and composting.
6. Generate Reports: Provide insights into food consumption, waste percentage, and cost savings.

🏗️ 4. System Architecture

The system follows a data-driven architecture consisting of the following stages:

1. Data Inputs

- Cafeteria swipe and POS sales data.
- Daily menu information.
- University timetable.
- Examination schedules.
- University events.
- Weather information.
- Historical food consumption records.

2. Data Processing

- Data collection and cleaning.
- Feature extraction.
- Data organization and storage.
- Preparation of historical datasets.

3. Forecast Engine

The forecasting module analyzes historical information and predicts food demand for different dishes and meal slots.

4. Dashboard

The dashboard provides:

- Recommended food preparation quantities.
- Demand forecasts.
- Surplus food alerts.
- Food waste reports.
- Cost and sustainability insights.

5. Feedback Loop

Actual food consumption and leftover records are fed back into the system to improve future predictions.

📊 5. Demand Forecasting Approach

The system uses historical cafeteria data and relevant external factors to estimate future food requirements.

Input Features

- Day of the week.
- Breakfast, lunch, and dinner slots.
- Academic calendar.
- Examination schedules.
- University events.
- Weather conditions.
- Previous cafeteria sales.

Forecasting Models

The proposed forecasting approach includes:

- Moving Average: Basic demand estimation.
- Linear Regression: Understanding relationships between demand factors.
- Random Forest: Predicting demand using multiple input features.
- XGBoost: Advanced predictive modelling.
- ARIMA / Prophet: Time-series demand analysis.

Model Evaluation

The following evaluation metrics can be used:

- MAE (Mean Absolute Error).
- RMSE (Root Mean Squared Error).
- MAPE (Mean Absolute Percentage Error).

Forecast Output

The system generates recommended food preparation quantities for each dish and meal slot, including an appropriate safety buffer.

♻️ 6. Waste Management System

The waste management module focuses on monitoring, reducing, and reporting cafeteria food waste.

Track

- Record prepared food quantities.
- Monitor served food quantities.
- Record leftover food.
- Categorize plate waste.

Act

- Generate surplus food alerts.
- Adjust food preparation during service.
- Identify opportunities for food redistribution.
- Support donation to NGOs and composting.

Report

Generate weekly reports showing:

- Food waste percentage.
- Estimated cost savings.
- Food consumption trends.
- Estimated CO₂ emissions avoided.

📈 7. Illustrative Demand Forecast

The following example demonstrates estimated lunch demand.

Day| Actual Plates| Forecast Plates
Monday| 420| 410
Tuesday| 460| 470
Wednesday| 440| 430
Thursday| 510| 500
Friday| 480| 490
Saturday| 260| 270

Note: These are illustrative values for demonstrating the forecasting approach, not verified campus data.

🌱 8. Expected Results and Impact

The project aims to achieve the following improvements:

- Target of 20–30% reduction in food waste.
- Better food availability for students.
- Reduced unnecessary ingredient purchases.
- Improved cafeteria resource utilization.
- Better demand-based meal planning.
- Improved sustainability and environmental awareness.

The reduction target is an expected project goal, not a measured result.

🛠️ 9. Technology and Methodology

The proposed system uses the following technical approaches:

Component| Purpose
Historical Sales Data| Demand analysis
Data Processing| Data cleaning and preparation
Forecasting Models| Food demand prediction
Academic Calendar| Attendance and demand factors
Dashboard| Visualization and reporting
Feedback Mechanism| Improving future predictions

🔮 10. Future Scope

The system can be enhanced with additional features:

1. Mobile application for student pre-ordering.
2. IoT-enabled smart dustbins for food waste monitoring.
3. Real-time cafeteria demand tracking.
4. Advanced machine learning models.
5. Automated ingredient procurement recommendations.
6. Integration with multiple university cafeterias.
7. Automated surplus food donation notifications.

🌍 11. Sustainable Development Goals (SDGs)

This project supports the following sustainability goals:

- SDG 2 – Zero Hunger: Encourages better food utilization and surplus food redistribution.
- SDG 12 – Responsible Consumption and Production: Reduces unnecessary food production and wastage.
- SDG 13 – Climate Action: Supports lower environmental impact through reduced food waste.

📝 12. Conclusion

The University Cafeteria Food Demand & Waste Management System proposes a smarter approach to university cafeteria operations.

By combining historical data, demand forecasting, food consumption tracking, and waste management, the system aims to reduce unnecessary food production, improve meal availability, and optimize cafeteria expenses.

The project demonstrates how data-driven technology can contribute to efficient university management and a more sustainable campus environment.

---

👥 Project Contributors

- Aryan Choudhary
- Yuvraj Bishnoi
- Aman Yadav

Project: University Cafeteria Food Demand & Waste Management System

Category: Database Management Systems (DBMS) Capstone Project

Repository: University Cafeteria Food Demand & Waste Management System

---

⭐ If you find this project interesting, consider giving this repository a star!

Thank You!
