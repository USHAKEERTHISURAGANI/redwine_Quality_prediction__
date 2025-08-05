
# 🍷 Wine Quality Prediction using Random Forest

This machine learning project predicts the quality of red wine using a Random Forest Classifier. The dataset used includes physicochemical features such as acidity, sugar, pH, and alcohol content. Based on these features, the model classifies wine as either **Good Quality** or **Bad Quality**.

---

## 📊 Features

- 📈 Data analysis and visualization of key wine properties
- 🔍 Correlation heatmap to understand feature relationships
- 🤖 Binary classification: Good (quality ≥ 7), Bad (quality < 7)
- 📦 Model built using Random Forest Classifier from scikit-learn
- 🧪 Accuracy evaluation on test data
- 🔮 Real-time wine quality prediction from user input

---

## 📁 Dataset

- **File used**: `winequality-red.csv`
- Includes features such as:
  - Fixed Acidity
  - Volatile Acidity
  - Citric Acid
  - Residual Sugar
  - Chlorides
  - Free Sulfur Dioxide
  - Total Sulfur Dioxide
  - Density
  - pH
  - Sulphates
  - Alcohol
  - Quality (target label)

---

## 🛠️ Technologies Used

- Python 3.x
- Pandas & NumPy
- Seaborn & Matplotlib (for visualization)
- scikit-learn (RandomForestClassifier)

---

## ⚙️ How It Works

1. Load and inspect the dataset
2. Analyze class distribution and visualize relationships
3. Binarize the `quality` column (good/bad)
4. Split dataset into training and testing sets
5. Train the Random Forest model
6. Predict and evaluate on test data
7. Accept custom user input for wine quality prediction

---

## 🧪 Sample Input

```python
input_data = (7.5, 0.5, 0.36, 6.1, 0.071, 17.0, 102.0, 0.9978, 3.35, 0.8, 10.5)
```
Output:
```
Good Quality Wine
```

---

## 📊 Visualizations

- Count plot for wine quality distribution
- Bar plots: Quality vs Volatile Acidity, Citric Acid, etc.
- Heatmap showing correlation between features

---

## 📈 Accuracy

- Achieved high classification accuracy using Random Forest on test data.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙌 Contributions

Pull requests and suggestions are welcome. Please ensure your changes are well-documented.

---

## 🔗 Links

- [Dataset on UCI Repository](https://archive.ics.uci.edu/ml/datasets/wine+quality)
