# Daily Order Volume Forecasting
### Week 8 — Quantitative AI System

**Student:** Oscar I. Bustos IV  
**Course:** CSCI 130  
**Project:** Week 8 Forecasting Capstone  
**Tools:** Python, NumPy, Matplotlib, TensorFlow, Keras

---

## Project Overview

The purpose of this project is to forecast daily order volume for a small business using historical data and various machine learning approaches.

The dataset contains 365 days of artificially generated order volume, incorporating three components:

- **Trend:** Gradual growth in daily orders.
- **Weekly seasonality:** Repeating fluctuations over a seven-day cycle.
- **Random noise:** Unpredictable variation in daily order volume.

This project compares several forecasting approaches, including three baseline methods, two linear regression models, and three neural network configurations. The goal is to determine how different modeling techniques and input features affect prediction accuracy.

The neural network experiments explore whether increasing model complexity improves forecasting performance and how much weekday information contributes to accurate predictions. All models are evaluated using Mean Absolute Error (MAE) on the same training and testing split to ensure a consistent comparison.

The results demonstrate that more complex models do not necessarily produce significantly better predictions. Instead, identifying meaningful patterns and providing relevant input features can have a greater impact on model performance.

## Project Objectives

1. Visualize daily order volume and identify patterns.
2. Establish three baseline forecasting methods.
3. Evaluate a linear regression model.
4. Improve predictions by incorporating weekday information.
5. Compare model performance using Mean Absolute Error (MAE).
6. Build and evaluate neural networks with different architectures.
7. Investigate how input features and model complexity affect forecasting accuracy.

## Dataset and Methodology

The project uses 365 days of artificially generated order volume.

- **Training set:** First 300 days.
- **Testing set:** Final 65 days.
- **Random seed:** 42.
- **Evaluation metric:** Mean Absolute Error (MAE).

The same dataset and training/testing split were maintained across the experiments to ensure fair comparisons.

## Models and Results

The following table ranks all eight models from best to worst based on their test MAE.

| Rank | Model | Test MAE |
|---:|---|---:|
| 1 | Larger Neural Network (128, 64) | **6.45** |
| 2 | Neural Network (32, 16) | 6.52 |
| 3 | Linear Regression (weekday features) | 6.59 |
| 4 | Seasonal Naive | 8.99 |
| 5 | Naive (tomorrow equals today) | 14.25 |
| 6 | Neural Network (without weekday features) | 14.55 |
| 7 | Linear Regression (time only) | 14.58 |
| 8 | Average Baseline | 28.59 |

## Part 4 — The Verdict

### 4.1 Did the Neural Network Win?

The neural network technically outperformed the linear regression model that included weekday features. The standard neural network achieved a Mean Absolute Error (MAE) of 6.52, while the larger neural network achieved 6.45. The weekday linear regression model had an MAE of 6.59.

However, these differences are extremely small. The larger neural network only improved the MAE by 0.14 compared to the weekday linear regression model. Considering that the approximate noise floor of the dataset is 6.4, this improvement is not significant enough to suggest that the neural network discovered a substantially better forecasting approach.

In my opinion, the neural network won technically, but not convincingly. The simpler linear regression model produced nearly identical results without requiring the additional complexity of a neural network.

### 4.2 What Actually Made the Difference?

Based on my results, the information provided to the model mattered much more than the model's complexity. The smaller neural network achieved an MAE of 6.52 when using weekday features, while increasing the hidden layers from 32 and 16 neurons to 128 and 64 neurons only improved the result to 6.45. This was a very small improvement.

However, removing the weekday features caused the smaller neural network's MAE to increase to 14.55. This is a much larger difference than anything achieved by increasing the network's size. The linear regression models showed almost exactly the same pattern. Linear regression with weekday features achieved an MAE of 6.59, compared to 14.58 when using time alone.

These results suggest that knowing the day of the week was extremely important for predicting order volume. Simply giving a model more neurons did not compensate for missing information. In a real project, I would spend more time understanding the data, identifying useful features, and improving the quality of the inputs before trying to make the model more complicated. A larger model is not automatically a better model.

### 4.3 When Would You Reach for the Network?

I would reach for a neural network when I am working with a problem that involves complicated relationships or patterns that may be difficult to capture with simpler models. For example, in Assignment 5, I used a Convolutional Neural Network (CNN) to recognize different objects in images, including pens, phones, and mugs. A CNN was useful because it could learn visual patterns and features from image data.

The forecasting assignment was different because it involved predicting a numerical value using a relatively small dataset with only 365 days of observations. A simpler linear regression model was already capable of identifying the importance of weekday patterns and achieving nearly the same accuracy as the neural network.

The main difference between these problems was the type of data and the complexity of the patterns being analyzed. Image recognition benefits from models designed to recognize visual features, while this forecasting problem could be handled effectively with simpler statistical methods.

I would not automatically choose a neural network for every problem. I would first examine the data, understand the problem, and establish a baseline using a simpler model. If the simpler approach cannot capture the patterns in the data, I would consider using a more advanced model.

---

## Final Conclusion

This project demonstrated that different machine learning approaches can produce very different forecasting results depending on the information provided to them. Although the larger neural network achieved the lowest MAE, its improvement over weekday linear regression was minimal. The experiments showed that identifying meaningful features, particularly weekday patterns, was more important than simply increasing model complexity. Overall, this project helped me better understand the strengths and limitations of traditional regression models and neural networks when working with predictive systems.