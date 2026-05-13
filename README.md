# Machine-Learning-Based Prediction of Alloy Mechanical Properties

This repository provides a Jupyter Notebook for a classroom practice case on predicting alloy mechanical properties using machine learning models.

The main goal of this project is to demonstrate a complete machine learning workflow in materials science, from reading alloy composition data to training regression models, evaluating prediction performance, analyzing feature importance, and performing a simple composition optimization exercise.

## Project Overview

In this case, the chemical composition of steels is used as the input, and several mechanical properties are used as the prediction targets.

The general mapping is:

```text
Alloy composition  -->  Mechanical properties
```

Input features include elemental contents such as Fe, C, Mn, Si, Cr, Ni, Mo, V, N, Nb, Co, W, Al, and Ti.

Prediction targets include:

- Yield strength
- Tensile strength
- Elongation

The notebook compares several machine learning models and provides a step-by-step classroom exercise for optimizing alloy composition based on a trained random forest model.

## Repository Structure

```text
.
├── Machine_Learning_Based_Prediction_of_Alloy_Mechanical_Properties.ipynb
├── steel_strength.csv
└── README.md
```

## Files

### `Machine_Learning_Based_Prediction_of_Alloy_Mechanical_Properties.ipynb`

This is the main Jupyter Notebook. It includes:

1. Data loading and inspection
2. Feature and target selection
3. Missing value treatment
4. Training and test set splitting
5. Model training and evaluation
6. Comparison of different machine learning models
7. Visualization of predicted values versus actual values
8. Feature importance analysis
9. Prediction of new alloy compositions
10. A classroom exercise on composition optimization for target yield strength

### `steel_strength.csv`

This file contains the alloy composition and mechanical property data used in the notebook.

The dataset includes elemental composition columns and mechanical property columns, such as:

- `Fe`, `c`, `mn`, `si`, `cr`, `ni`, `mo`, `v`, `n`, `nb`, `co`, `w`, `al`, `ti`
- `yield strength`
- `tensile strength`
- `elongation`

Please make sure this file is placed in the same folder as the notebook.

## Machine Learning Models

The notebook compares the following models:

1. Linear Regression
2. Random Forest
3. Gradient Boosting
4. Neural Network, implemented using `MLPRegressor` from scikit-learn

The models are evaluated using:

- R² score
- Mean Absolute Error, MAE
- Root Mean Squared Error, RMSE

## Classroom Exercise

The notebook also includes a classroom exercise titled:

```text
Composition optimization for target yield strength using a random forest model
```

In this exercise, students are asked to adjust alloying elements step by step according to feature importance.

The target is:

```text
Predicted yield strength >= 1900 MPa
```

The exercise follows these rules:

1. Check the feature importance of the random forest model for yield strength prediction.
2. Adjust alloying elements according to their importance order.
3. Select element contents only from the given candidate values.
4. Add only one new element at each step.
5. If the target is not reached, carry the best composition from the current step to the next step.
6. Stop once the predicted yield strength reaches the target value.

This design allows students to understand how machine learning models can be used for materials property prediction and simple composition screening.

## Requirements

The notebook requires the following Python packages:

```text
numpy
pandas
matplotlib
scikit-learn
jupyter
```

You can install them using:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

No TensorFlow or PyTorch installation is required, because the neural network model is implemented using `scikit-learn`.

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

2. Install the required packages:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the notebook:

```text
Machine_Learning_Based_Prediction_of_Alloy_Mechanical_Properties.ipynb
```

5. Run the notebook from the beginning to Section 16.6. In Section 16.7, replace `None` with candidate values from the provided table before running each trial step.

## Notes

This project is designed for teaching and demonstration purposes.

The model predictions reflect statistical relationships learned from the dataset. They should not be directly interpreted as strict physical causality or used as final alloy design conclusions without further experimental or theoretical validation.

Feature importance from the random forest model provides a useful reference for understanding model behavior, but it does not prove that a specific element is the only physical cause of property changes.

## Suggested Repository Name

A suitable GitHub repository name could be:

```text
Machine-Learning-Alloy-Mechanical-Properties
```

or

```text
ML-Alloy-Property-Prediction
```

## License

If this repository is used for teaching, coursework, or public sharing, it is recommended to add an appropriate license, such as the MIT License, depending on how you want others to use the code and data.
