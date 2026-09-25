# Predicting Patient Satisfaction Levels from Online Hospital Reviews to Improve Service Quality

## 1. Project Overview

This project analyses publicly available online hospital reviews to understand patient satisfaction and identify service-related factors mentioned in patient feedback.

The project combines **sentiment analysis, exploratory data analysis, feature engineering, and machine learning** to classify patient satisfaction into three categories:

- Low
- Medium
- High

The analysis focuses on service-related themes such as:

- Waiting time
- Staff behaviour
- Billing
- Doctor communication
- Cleanliness

---

## 2. Problem Statement

Hospitals receive large amounts of patient feedback through online platforms such as Google Maps. Although star ratings provide a quick indication of patient satisfaction, they do not explain the specific experiences behind those ratings.

Patients may be satisfied with the medical treatment but report problems related to waiting time, staff behaviour, billing, doctor communication, or cleanliness.

Therefore, this project aims to convert **unstructured online hospital review text into structured service-quality information** and classify reviews into **Low, Medium, and High satisfaction levels** using machine-learning techniques.

---

## 3. Objectives

- Identify important service factors discussed in online hospital reviews.
- Classify patient satisfaction into Low, Medium, and High categories.
- Analyse the relationship between review sentiment and satisfaction.
- Compare different machine-learning models for satisfaction classification.
- Identify important features associated with patient satisfaction.
- Generate business insights from patient reviews.
- Provide data-driven insights that can support hospital service-quality improvement.

---

## 4. Dataset

The dataset contains **10,896 publicly available hospital review records** collected from Google Maps for selected hospitals in Trivandrum.

The reviews were collected using the **Apify Google Maps Reviews Scraper**.

The dataset contains review-related information such as:

- Hospital name
- Star rating
- Review text
- Review date
- Likes
- Other scraper-provided metadata

### Dataset Preparation

| Stage | Records |
|---|---:|
| Raw collected reviews | 10,896 |
| Reviews with usable review text | 10,852 |
| Records removed due to unusable review text | 44 |
| Final predictive feature matrix | 10,852 × 7 |

### Satisfaction Classification

The star ratings are grouped into three satisfaction categories:

| Star Rating | Satisfaction Level |
|---|---|
| 1–2 stars | Low |
| 3 stars | Medium |
| 4–5 stars | High |

### Satisfaction Distribution

| Satisfaction | Reviews | Percentage |
|---|---:|---:|
| High | 6,978 | 64.3% |
| Low | 2,400 | 22.1% |
| Medium | 1,474 | 13.6% |
| **Total** | **10,852** | **100%** |

---

## 5. Features

The final predictive feature matrix contains seven features:

| Feature | Description |
|---|---|
| `sentiment_score` | VADER compound sentiment score representing the emotional tone of the review |
| `word_count` | Number of words in the review |
| `wait_time_flag` | Indicates waiting-time-related language |
| `staff_flag` | Indicates staff-related language |
| `billing_flag` | Indicates billing, payment, or cost-related language |
| `doctor_communication_flag` | Indicates doctor communication or interaction-related language |
| `cleanliness_flag` | Indicates cleanliness or hygiene-related language |

The service-related variables are binary indicators:

- `1` → relevant service-related language detected
- `0` → relevant service-related language not detected

---

## 6. Methodology

The analytical workflow followed in the project is:

```text
Public Google Maps Reviews
          ↓
      Data Collection
          ↓
       Data Cleaning
          ↓
 Satisfaction Classification
          ↓
    Sentiment Analysis
          ↓
    Feature Engineering
          ↓
 Exploratory Data Analysis
          ↓
   Machine Learning Models
          ↓
     Model Evaluation
          ↓
    Business Insights