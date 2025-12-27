📄 CredResolve Intelligence Challenge – Next Best Action📌 Project Overview

This project solves the CredResolve Intelligence Challenge – “Next Best Action”, where the goal is to predict the probability of recovery success for a suggested action (e.g., AI Bot Call, Human Call, Field Visit, WhatsApp, SMS) for each borrower.
The solution builds a Customer 360 view by aggregating multi-channel interaction logs and combining them with borrower metadata to train a machine learning model that outputs a probability score (TARGET) for decision-making.

🎯 Problem Statement
Debt recovery requires choosing the right action at the right time for each borrower.
Borrowers interact with lenders across multiple channels, generating complex, relational, and time-based data.
This project aims to:


Aggregate multi-channel interaction data


Engineer meaningful behavioral features


Predict the probability of success for a given recovery action


Support data-driven recovery strategy optimization



🧠 Solution Approach1️⃣ Data Sources

The project uses 9 relational datasets:
Core Files


train.xlsx – training data with TARGET


test.xlsx – test data for prediction


metaData.xlsx – static borrower & loan attributes


sample_submission.xlsx


Ecosystem (Interaction Logs)


whatsapp_activity.xlsx


teleco_call_back.xlsx (AI bot calls)


call_placed.xlsx (human agent calls)


mobile_app_data.xlsx (field visits)


AI_sms_callback.xlsx



2️⃣ Customer 360 Aggregation


Joined all datasets using lead_code


Aggregated interaction history per borrower


Captured recency, frequency, outcome, and duration signals



3️⃣ Feature Engineering


Call answered / missed counts


WhatsApp read / response indicators


Last interaction outcome per channel


Field visit results (met customer, door locked, shifted)


Loan attributes (DPD bucket, total due, state)



4️⃣ Modeling


Trained ML models to predict TARGET (0–1 probability)


Action-aware modeling using suggested_action


Optimized for probabilistic prediction quality



5️⃣ Inference & Submission


Generated predictions on test dataset


Created final submission.xlsx in required format



🛠️ Tech Stack


Language: Python


Data Handling: Pandas, NumPy


Modeling: Machine Learning (tree-based / ensemble)


Feature Engineering: Aggregations, temporal features


Environment: Jupyter Notebook



📂 Project Structure
CredResolve-Next-Best-Action/
│
├── LoanRecovery.ipynb
├── train.xlsx
├── test.xlsx
├── metaData.xlsx
├── whatsapp_activity.xlsx
├── teleco_call_back.xlsx
├── call_placed.xlsx
├── mobile_app_data.xlsx
├── AI_sms_callback.xlsx
├── sample_submission.xlsx
├── submission.xlsx
└── README.md


📊 Output


TARGET: Probability (0.00 – 1.00) of successful recovery


submission.xlsx: Final predictions for competition submission



✅ Key Highlights


Real-world fintech debt recovery use case


Complex relational + event-based data


Strong feature engineering (Customer 360)


Probabilistic modeling for business decisions


End-to-end ML pipeline from raw logs to submission



📌 Project Status
Completed ✅


👨💻 Author
Nikhil Sai
B.Tech – Electronics and Computer Engineering
Machine Learning | Data Science | Fintech Analytics

🔮 Future Improvements


Action recommendation optimization (uplift modeling)


SHAP-based explainability


Time-aware sequence models


Production deployment (API / dashboard)
