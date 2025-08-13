# ❤️ Heart Disease Prediction

This project implements a **Logistic Regression** model to predict the presence of heart disease based on various health parameters. It provides a foundational example of a binary classification task in machine learning, covering data loading, preprocessing, model training, and evaluation.

## **📊 Dataset**

The dataset used is `heart_disease_data.csv`, which contains various clinical parameters and a target variable indicating the presence or absence of heart disease.

**Key features in the dataset include:**

* `age`
* `sex`
* `cp` (chest pain type)
* `trestbps` (resting blood pressure)
* `chol` (serum cholesterol)
* `fbs` (fasting blood sugar)
* `restecg` (resting electrocardiographic results)
* `thalach` (maximum heart rate achieved)
* `exang` (exercise induced angina)
* `oldpeak` (ST depression induced by exercise relative to rest)
* `slope` (the slope of the peak exercise ST segment)
* `ca` (number of major vessels colored by fluoroscopy)
* `thal` (thalassemia)
* `target` (0 = no heart disease, 1 = heart disease)

## **✨ Features**

* **Data Loading & Initial Exploration**: Loads the dataset into a pandas DataFrame and displays initial rows, shape, and information to understand the data structure.
* **Missing Value Check**: Verifies the absence of missing values to ensure data quality.
* **Statistical Summary**: Provides descriptive statistics of the numerical features, offering insights into their distribution.
* **Target Variable Distribution**: Analyzes the balance of the `target` variable (heart disease presence vs. absence).
* **Data Splitting**: Separates features (X) from the target (Y) and divides the dataset into training and testing sets (80% training, 20% testing) to ensure robust model evaluation.
* **Model Training**: Trains a **Logistic Regression** model on the preprocessed training data.
* **Model Evaluation**: Calculates and displays the **accuracy score** of the trained model on both the training and unseen test datasets.
* **Predictive System**: Includes a practical example of how to use the trained model to predict heart disease for a new set of input data.

## **🛠️ Technologies Used**

* **Python**
* **pandas**: For efficient data loading and manipulation.
* **numpy**: For numerical operations, especially when reshaping data for predictions.
* **scikit-learn**: For core machine learning functionalities, including:
  * `train_test_split`: For dividing data.
  * `LogisticRegression`: For the classification model.
  * `accuracy_score`: For evaluating model performance.

## **📦 Requirements**

To run this project, you will need the following Python libraries:

* `pandas`
* `numpy`
* `scikit-learn`

## **🚀 Getting Started**

Follow these steps to get a copy of this project up and running on your local machine:

### **Installation**

1. **Clone the repository (if applicable):**

```
git clone <repository_url>
cd <repository_name>
```

2. **Install the required Python packages:**

```
pip install pandas numpy scikit-learn
```

### **Usage**

1. **Place the dataset**: Ensure the `heart_disease_data.csv` file is located in the same directory as the Jupyter notebook (`Heart_Disease_Prediction.ipynb`).

2. **Run the Jupyter Notebook**: Open and execute the cells in the `Heart_Disease_Prediction.ipynb` notebook using a Jupyter environment (e.g., Jupyter Lab, Jupyter Notebook, Google Colab).

The notebook will:
* Load and prepare the heart disease data.
* Train the Logistic Regression model.
* Output the model's accuracy on training and test data.
* Demonstrate a prediction for a sample input.

## **📈 Results**

The notebook provides accuracy scores for the Logistic Regression model. Based on the provided snippets, the model achieves good performance in classifying heart disease:

* **Accuracy on Training Data**: Approximately 0.8512 (85.12%)
* **Accuracy on Test Data**: Approximately 0.8197 (81.97%)

These results indicate that the model is effective in predicting heart disease and generalizes well to unseen data.

## **🧑‍💻 Contributing**

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit pull requests.

1. Fork the repository.
2. Create a new branch (git checkout -b feature/your-feature-name).
3. Make your changes.
4. Commit your changes (git commit -m 'Add new feature').
5. Push to the branch (git push origin feature/your-feature-name).
6. Open a Pull Request.

## **📄 License**

This project is open-source and available under the MIT License.
