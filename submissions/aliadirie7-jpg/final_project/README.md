# Final NLP Project: News Article Classification

**Student:** Alia Ali Dirie  
**GitHub Username:** aliadirie7-jpg  
**Bootcamp:** NLP for Machine Learning Bootcamp  
**Project Title:** Automated News Article Classification Using Natural Language Processing and Machine Learning

## 1. Project Overview

This project focuses on building an automated news article classification system using Natural Language Processing (NLP) and Machine Learning.

The system classifies news articles into four categories:

- World
- Sports
- Business
- Sci/Tech

The project uses the AG News dataset and compares three machine learning algorithms to identify the best-performing classification model.

## 2. Dataset

The project uses the AG News Classification Dataset.

- Training samples: 120,000
- Testing samples: 7,600
- Total articles: 127,600
- Number of categories: 4

Dataset source: [AG News Dataset on Kaggle](https://www.kaggle.com/datasets/amananandrai/ag-news-classification-dataset)

## 3. Methodology

The following steps were performed:

1. Data loading and exploration.
2. Text cleaning and preprocessing.
3. Text vectorization using TF-IDF.
4. Training three machine learning models.
5. Model evaluation and comparison.
6. Error analysis.
7. Manual prediction and sanity checks.

## 4. Machine Learning Models

Three algorithms were implemented and evaluated:

- Logistic Regression
- Multinomial Naive Bayes
- Linear Support Vector Machine (Linear SVM)

## 5. Model Performance

| Model | Accuracy |
|---|---:|
| Linear SVM | 91.07% |
| Logistic Regression | 90.95% |
| Naive Bayes | 88.75% |

**Best Model:** Linear SVM

Linear SVM achieved the highest accuracy of 91.07% and a weighted F1-score of 91.05%.

## 6. Error Analysis and Sanity Checks

The selected model was evaluated using a confusion matrix and classification report.

A total of 679 incorrect predictions were identified among the 7,600 test articles. Five misclassified examples were examined to understand possible classification errors.

Three manually written news examples were also tested. The model correctly classified all three examples.

## 7. Project Repository

The complete project source code, dataset files, trained models, evaluation results, and documentation are available here:

[News Article Classification – GitHub Repository](https://github.com/aliadirie7-jpg/News-Article-Classification)

## 8. Project Paper

The detailed project report is available in the main project repository:

[Read Project Paper](https://github.com/aliadirie7-jpg/News-Article-Classification/blob/main/project_paper.md)

## 9. Conclusion

This project demonstrates how NLP and Machine Learning can be used to automatically classify news articles.

Among the three evaluated models, Linear SVM achieved the best overall performance with 91.07% accuracy.

The project provided practical experience in text preprocessing, feature extraction, machine learning, model evaluation, error analysis, and real-world text classification.

**Author:** Alia Ali Dirie  
**GitHub:** [aliadirie7-jpg](https://github.com/aliadirie7-jpg)
