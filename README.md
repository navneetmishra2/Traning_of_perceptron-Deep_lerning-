# 🧠 Training of Perceptron (Deep Learning)

A beginner-friendly implementation of a Single-Layer Perceptron using Python and Scikit-learn. This project demonstrates how a perceptron learns a linear decision boundary to perform binary classification on a student placement dataset.

## 📌 Project Overview

The objective of this project is to understand the fundamentals of Artificial Neural Networks (ANNs) through the implementation of a Perceptron model.

The model uses:
- CGPA
- IQ

to predict:

- Placement Status (0 = Not Placed, 1 = Placed)

## 🚀 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Mlxtend

## 📊 Workflow

1. Load the placement dataset
2. Perform data visualization
3. Select input features and target variable
4. Train a Perceptron model
5. Analyze weights and bias
6. Visualize decision boundaries
7. Make predictions on new data

## 📈 Model Training

```python
from sklearn.linear_model import Perceptron

p = Perceptron()
p.fit(X, y)
```

## 🔍 Prediction

```python
new_student = [[7.5, 120]]
prediction = p.predict(new_student)

print(prediction)
```

## 📉 Decision Boundary Visualization

```python
from mlxtend.plotting import plot_decision_regions

plot_decision_regions(X.values, y.values, clf=p, legend=2)
```

## 🎯 Key Concepts Covered

- Perceptron Learning Algorithm
- Artificial Neural Networks (ANN)
- Linear Classification
- Weights and Bias
- Decision Boundary
- Binary Classification
- Linear Separability

## 📚 Learning Outcomes

After completing this project, you will understand:

- How a perceptron learns from data
- The role of weights and bias
- How decision boundaries are formed
- Why linear separability matters
- Limitations of single-layer perceptrons

## 👨‍💻 Author

**Navneet Mishra**

---

⭐ If you found this project helpful, consider giving it a star!
