🍷 Wine Quality Prediction using Random Forest
This project builds a machine learning model to predict the quality of red wine based on its physicochemical features like acidity, sugar content, pH, and alcohol. It uses Random Forest Classifier to classify wines as either "Good Quality" or "Bad Quality".

🚀 Features
Loads and analyzes a red wine quality dataset

Visualizes key relationships (e.g., acidity vs. quality)

Computes correlations and heatmaps for feature analysis

Preprocesses and binarizes quality scores

Trains a Random Forest model to predict wine quality

Evaluates the model using accuracy score

Accepts custom user input for real-time prediction

🛠️ Technologies Used
Python

Pandas & NumPy

Seaborn & Matplotlib

Scikit-learn (RandomForestClassifier)

📈 Model Accuracy
Achieved high test accuracy on unseen data using Random Forest

Binary classification:

Good Wine = Quality ≥ 7

Bad Wine = Quality < 7

📥 Input Example
python
Copy
Edit
input_data = (7.5, 0.5, 0.36, 6.1, 0.071, 17.0, 102.0, 0.9978, 3.35, 0.8, 10.5)
The system predicts whether the wine is Good Quality or Bad Quality based on this input.

📊 Visualizations Included
Count plots for wine quality

Bar plots for key features

Correlation heatmap

