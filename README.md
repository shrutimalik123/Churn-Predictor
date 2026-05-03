# 📉 The Churn Predictor - Predictive Modeling Sim

A behavioral analysis simulation designed to teach the fundamentals of Machine Learning (ML) inference and classification metrics. You play as a Data Scientist at a subscription-based health tech company. Your mission is to build a "Heuristic Model" that identifies high-risk customers before they cancel their subscriptions. By tuning your model's thresholds, you will learn how to balance the financial cost of false alarms against the operational cost of lost customers.

This project focuses on teaching:
* **The Confusion Matrix:** Categorizing predictions into True Positives, False Positives, False Negatives, and True Negatives.
* **Precision vs. Recall:** Understanding the mathematical trade-off between the accuracy of your alerts and the thoroughness of your search.
* **Heuristic Threshold Tuning:** Manually setting parameters to simulate how a Decision Tree or Logistic Regression model "learns" to split data.
* **Feature Importance:** Using behavioral data (Usage Hours and Support Tickets) to predict future outcomes.

---

## ✨ Features

* **Dynamic Inference Engine:** Simulates a "Model Run" where customer data is passed through your custom logic gates.
* **Automated Evaluation Metrics:** Calculates Precision and Recall in real-time to provide an objective score of your model's quality.
* **Business Logic Feedback:** Translates abstract stats into real-world consequences, such as "Wasted Discounts" or "Lost Revenue."
* **Threshold Interaction:** Allows the user to act as the "Algorithm" by inputting custom cutoff points for behavioral features.

---

## 🚀 How to Run the Game

### 1. Prerequisites
You need **Python 3** installed.

### 2. Setup and Execution
1.  **Save the Code:** Save the script as `churn_predictor.py`.
2.  **Open Terminal:** Navigate to the folder containing the file.
3.  **Run the Script:**
    ```bash
    python churn_predictor.py
    ```

### 3. Gameplay Instructions
1.  **Set Usage Threshold:** Decide the minimum number of hours a customer should use the app before they are flagged as "At Risk."
2.  **Set Ticket Threshold:** Decide the maximum number of support tickets a customer can file before they are considered "Frustrated."
3.  **Analyze the Matrix:** Review the "Hits," "Misses," and "False Alarms."
4.  **Optimize:** Try to achieve a **Recall > 0.80** (catching 80% of leavers) and a **Precision > 0.60** (staying right more than 60% of the time).



---

## 🧠 Code Structure Highlights

### The Heuristic Model (The Classifier)
This line of code acts as your "Classifier." It evaluates each customer's features against your input thresholds to return a Boolean (True/False) prediction.

```python
# The 'Brain' of our model
prediction = c['usage'] < usage_threshold or c['tickets'] > ticket_threshold

