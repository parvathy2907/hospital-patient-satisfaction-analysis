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

The analysis uses **2,852 real, publicly available reviews** of nine hospitals in Trivandrum, collected from Google Maps.

The reviews were collected using the **Apify Google Maps Reviews Scraper**.

The dataset contains review-related information such as:

- Hospital name
- Star rating
- Review text
- Review date
- Likes
- Other scraper-provided metadata

To protect reviewers' privacy, their names, IDs, profile and review links, photos, and the hospitals' replies (which often name the reviewer) have been removed from the dataset.

### Dataset Preparation

| Stage | Records |
|---|---:|
| Rows in the raw file | 10,896 |
| Synthetic rows removed | 8,000 |
| Real reviews | 2,896 |
| Reviews without text removed | 44 |
| Final predictive feature matrix | 2,852 × 7 |

The raw file also contains 8,000 synthetic rows, marked `is_synthetic = True`, that repeat only 13 different texts. They are removed before any analysis, because identical reviews in both the training and test sets would inflate the scores.

> **Note:** Earlier versions of this project and `Case_Study_Report.pdf` included the synthetic rows and reported 97% accuracy. Both now use only the real reviews.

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
| High | 2,162 | 75.8% |
| Low | 614 | 21.5% |
| Medium | 76 | 2.7% |
| **Total** | **2,852** | **100%** |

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
- **Waiting time is the strongest warning sign**: 63.4% of reviews that mention it are Low satisfaction, compared with 21.5% of all reviews.
- **Billing is the second**: 54.1% of reviews that mention billing or cost are Low satisfaction.
- **Cleanliness and hygiene** are important service-quality dimensions mentioned in patient feedback.
- **Sentiment score is a strong predictive feature**, indicating that the emotional tone of a review is closely associated with its satisfaction category.
- **Review length provides additional information** about the amount of detail patients include when describing their experiences.
- Analysing service-specific themes provides **more actionable information than relying only on overall star ratings**.
- Hospitals can use these insights to identify recurring concerns and monitor areas that may require service-quality improvement.

### Service Factor Frequency

| Service Factor | Number of Reviews |
|---|---:|
| Staff | 1,605 |
| Doctor Communication | 1,419 |
| Cleanliness | 375 |
| Waiting Time | 358 |
| Billing | 268 |

### Satisfaction by Service Factor

| Service Factor | Low | Medium | High |
|---|---:|---:|---:|
| Waiting Time | 63.41% | 8.10% | 28.49% |
| Staff | 19.31% | 2.55% | 78.13% |
| Billing | 54.10% | 7.09% | 38.81% |
| Doctor Communication | 25.51% | 3.59% | 70.89% |
| Cleanliness | 12.53% | 2.93% | 84.53% |

### Sentiment and Satisfaction

The average sentiment score increases with star rating:

| Star Rating | Average Sentiment |
|---|---:|
| 1 star | -0.358 |
| 2 stars | -0.086 |
| 3 stars | 0.265 |
| 4 stars | 0.759 |
| 5 stars | 0.860 |

This indicates a clear relationship between the emotional tone of reviews and the satisfaction level assigned from star ratings.

---

## 8. Model Performance

The machine-learning models were evaluated using accuracy, macro precision, macro recall, and macro F1-score.

Results on a held-out test set of 571 reviews:

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.928 | 0.605 | 0.608 | 0.606 |
| Balanced Logistic Regression | 0.865 | 0.664 | 0.728 | 0.652 |
| Decision Tree | 0.832 | 0.632 | 0.677 | 0.609 |

5-fold cross-validation (mean ± standard deviation), with a baseline that always predicts High:

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Majority-class baseline | 0.758 ± 0.001 | 0.287 ± 0.000 |
| Logistic Regression | 0.915 ± 0.007 | 0.595 ± 0.007 |
| Balanced Logistic Regression | 0.836 ± 0.009 | 0.614 ± 0.011 |
| Decision Tree | 0.763 ± 0.037 | 0.573 ± 0.029 |

The models separate High from Low reviews well, and Logistic Regression clearly beats the baseline. They do not identify Medium reviews reliably: only 76 reviews have three stars, and Logistic Regression never predicts that class. Balanced Logistic Regression has the best Macro F1, but most of its Medium predictions are wrong.

### Decision Tree Feature Importance

| Feature | Importance |
|---|---:|
| `sentiment_score` | 0.671 |
| `word_count` | 0.198 |
| `wait_time_flag` | 0.092 |
| `doctor_communication_flag` | 0.020 |
| `billing_flag` | 0.019 |
| `staff_flag` | 0.000 |
| `cleanliness_flag` | 0.000 |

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
