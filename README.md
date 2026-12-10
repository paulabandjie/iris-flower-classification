# Iris Flower Classification

## Project Overview

This project focuses on building and evaluating machine learning classification models to predict the species of an Iris flower based on its physical measurements.

The project uses the Iris dataset and compares two classification algorithms: Logistic Regression and Decision Tree.

## Dataset

The dataset contains 150 observations across three Iris species:

- Setosa
- Versicolor
- Virginica

Four features are used for classification:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## Tools and Libraries

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology

1. Data loading and exploration.
2. Separation of features and target variable.
3. Splitting the dataset into 80% training data and 20% testing data.
4. Feature scaling using StandardScaler for Logistic Regression.
5. Training Logistic Regression and Decision Tree classifiers.
6. Evaluating model performance using accuracy, precision, recall and F1-score.
7. Visualising confusion matrices and decision boundaries.

## Models Used

- **Logistic Regression:** A classification algorithm used to predict the flower species.
- **Decision Tree:** A tree-based classification algorithm that makes predictions using feature-based decisions.

## Results

Both models achieved 100% accuracy on the test dataset used in this experiment.

Precision, recall and F1-score were also evaluated for each class.

## Project Structure

    Iris_Flower_Classification/
    ├── ML_Practice_2_Final.ipynb
    ├── iris.csv
    └── README.md

## How to Run

1. Download or clone this repository.
2. Ensure that `iris.csv` and the notebook are in the same folder.
3. Install the required libraries.
4. Open the notebook using Jupyter Notebook.
5. Run all cells.

Install the libraries using:

    pip install pandas scikit-learn matplotlib seaborn notebook

## Conclusion

This project provided practical experience in data exploration, preprocessing, model training, evaluation and visualisation using Python and Scikit-learn.
