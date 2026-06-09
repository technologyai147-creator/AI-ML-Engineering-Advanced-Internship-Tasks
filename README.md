# AI-ML-Engineering-Advanced-Internship-Tasks


This repository contains machine learning projects completed as part of the AI/ML Engineering Internship.

## Tasks Included

### Task 2: Future Stock Price Prediction

**Objective:**
Predict future stock prices using historical stock market data.

**Techniques Used:**

* Data preprocessing
* Feature selection
* Train-test split
* Regression model training
* Performance evaluation

**Libraries:**

* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

### Task 3: Heart Disease Prediction

**Objective:**
Build a classification model to predict whether a patient has heart disease.

**Dataset:**
Heart Disease Dataset (Cleveland)

**Techniques Used:**

* Data cleaning and preprocessing
* Logistic Regression
* Classification metrics
* ROC Curve
* ROC-AUC Score
* Feature Importance Analysis

**Results:**

* Accuracy: ~73%
* ROC-AUC Score: ~0.84

**Libraries:**

* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

**Task 5: Auto Tagging Support Tickets Using LLM**

**Project Overview**
This project automatically tags free-text support tickets into relevant categories using Large Language Model (LLM) techniques — specifically Zero-Shot and Few-Shot prompt engineering.

File Structure
Task5_AutoTagging_SupportTickets_LLM.ipynb   <- Main notebook
README.md                                     <- This file

**Objective**
Classify support tickets into the following categories:
TagDescriptionbillingPayment, invoice, refund issuestechnicalBugs, crashes, app errorsaccountLogin, password, profile issuesshippingDelivery, tracking, packagesgeneral_inquiryGeneral questions and feedback
Each ticket outputs the top 3 most probable tags in ranked order.

**Techniques Used**
Zero-Shot Learning — No examples are given to the model. It classifies based purely on the prompt instructions and its pre-trained knowledge.
Few-Shot Learning — Five labeled example tickets are included inside the prompt. This gives the model context and improves accuracy noticeably.

**How to Run**
Open the notebook in Google Colab, then go to Runtime and select Run All. No API key is required — the LLM output is simulated using keyword-based scoring that mirrors how a language model weighs each category.

**Results**
MethodTop-1 AccuracyTop-3 AccuracyZero-ShotModerateGoodFew-ShotHigherBetter
Few-Shot outperforms Zero-Shot because the in-prompt examples give the model a clearer understanding of category boundaries.

Requirements
pandas
numpy
scikit-learn
matplotlib
transformers   (optional, for real LLM inference)
openai         (optional, for GPT integration)

**Next Steps**

Connect to OpenAI API or HuggingFace Inference API for real LLM predictions
Fine-tune a small model such as BERT or DistilBERT on labeled support tickets
Implement multi-label classification for tickets that span multiple categories
Build a real-time ticket tagging pipeline
