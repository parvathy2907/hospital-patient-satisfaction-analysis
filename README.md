# Predicting Patient Satisfaction Levels from Online Hospital Reviews to Improve Service Quality

## 1. Problem Statement

Hospitals receive large amounts of patient feedback through online platforms such as Google Maps. Although star ratings provide a quick indication of patient satisfaction, they do not explain the specific experiences behind those ratings.

Patients may be satisfied with the medical treatment but report problems related to waiting time, staff behaviour, billing, doctor communication, or cleanliness.

Therefore, this project aims to convert **unstructured online hospital review text into structured service-quality information** and classify reviews into **Low, Medium, and High satisfaction levels** using machine-learning techniques.

---

## 2. Project Overview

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

- `1` → Relevant service-related language detected
- `0` → Relevant service-related language not detected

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
```

---

## 7. Business Insights

The analysis provides the following business insights:

- **Staff behaviour is a major service theme**, with staff-related language appearing frequently in patient reviews.
- **Doctor communication** is another important factor discussed by patients and can influence their overall experience.
- **Waiting time** is a significant operational concern and is associated with a considerable proportion of low-satisfaction reviews.
- **Billing and payment-related issues** provide additional information about the non-clinical patient experience.
- **Cleanliness and hygiene** are important service-quality dimensions mentioned in patient feedback.
- **Sentiment score is a strong predictive feature**, indicating that the emotional tone of a review is closely associated with its satisfaction category.
- **Review length provides additional information** about the amount of detail patients include when describing their experiences.
- Analysing service-specific themes provides **more actionable information than relying only on overall star ratings**.
- Hospitals can use these insights to identify recurring concerns and monitor areas that may require service-quality improvement.

### Service Factor Frequency

| Service Factor | Number of Reviews |
|---|---:|
| Staff | 6,740 |
| Doctor Communication | 4,699 |
| Waiting Time | 2,881 |
| Billing | 1,923 |
| Cleanliness | 1,312 |

### Satisfaction by Service Factor

| Service Factor | Low | Medium | High |
|---|---:|---:|---:|
| Waiting Time | 38.01% | 25.93% | 36.06% |
| Staff | 17.98% | 5.86% | 76.16% |
| Billing | 10.76% | 19.81% | 69.42% |
| Doctor Communication | 26.90% | 9.30% | 63.80% |
| Cleanliness | 3.58% | 0.84% | 95%+ |

### Sentiment and Satisfaction

The average sentiment score increases with star rating:

| Star Rating | Average Sentiment |
|---|---:|
| 1 star | -0.354 |
| 2 stars | -0.337 |
| 3 stars | 0.370 |
| 4 stars | 0.739 |
| 5 stars | 0.791 |

This indicates a clear relationship between the emotional tone of reviews and the satisfaction level assigned from star ratings.

---

## 8. Model Performance

The machine-learning models were evaluated using accuracy, macro precision, macro recall, and macro F1-score.

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.970 | 0.960 | 0.958 | 0.959 |
| Balanced Logistic Regression | 0.956 | 0.927 | 0.952 | 0.938 |
| Decision Tree | 0.966 | 0.956 | 0.953 | 0.954 |

The results show that the models achieved high predictive performance on the evaluated dataset.

### Decision Tree Feature Importance

| Feature | Importance |
|---|---:|
| `sentiment_score` | 0.835712 |
| `cleanliness_flag` | 0.088728 |
| `word_count` | 0.071957 |
| `wait_time_flag` | 0.002767 |
| `doctor_communication_flag` | 0.000661 |
| `staff_flag` | 0.000146 |
| `billing_flag` | Very small |

The feature importance analysis shows that `sentiment_score` is the dominant feature in the Decision Tree model.

---

## 9. Recommendations

Based on the analysis, hospitals can:

1. Monitor patient satisfaction using review-based dashboards.
2. Analyse low-satisfaction reviews to identify recurring concerns.
3. Track waiting time, staff behaviour, billing, doctor communication, and cleanliness separately.
4. Monitor service-quality trends over time instead of relying only on overall star ratings.
5. Use sentiment analysis to organise and prioritise large volumes of patient feedback.
6. Use machine-learning models as decision-support tools for analysing patient reviews.

---

## 10. Conclusion

This project demonstrates how publicly available online hospital reviews can be transformed into structured information about patient satisfaction and service quality.

By combining **sentiment analysis, feature engineering, exploratory data analysis, and machine learning**, the project classifies reviews into **Low, Medium, and High satisfaction levels** and identifies important service-related themes such as staff behaviour, doctor communication, waiting time, billing, and cleanliness.

The analysis shows that **sentiment score is a strong signal for satisfaction classification**, while service-specific indicators provide additional information about the areas discussed by patients.

Overall, the project demonstrates that online patient reviews can be used as a **data-driven source for monitoring patient experience**, identifying recurring service concerns, and supporting evidence-based hospital service-quality improvement.