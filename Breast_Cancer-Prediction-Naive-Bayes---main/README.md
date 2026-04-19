
# Breast Cancer Prediction - Naive Bayes

### Breast Tumor Classification: Is it Cancerous (Malignant Tumor) or Non-Cancerous (Benign Tumor)?

**Features used in the prediction:**

* **radius\_mean** → The average radius of the tumor's core cell.
* **texture\_mean** → The average texture of the tumor cells.
* **perimeter\_mean** → The average perimeter of the tumor cells.
* **area\_mean** → The average area of the tumor's core cells.
* **smoothness\_mean** → The smoothness level of the tumor cells.
* **compactness\_mean** → The compactness (density) of the tumor's core.
* **concavity\_mean** → The depth of the tumor's cell concavity.
* **symmetry\_mean** → The symmetry level of the tumor cells.
* **diagnosis** → (Class label: "M" = Malignant, "B" = Benign)

This set of features is used to predict whether a breast tumor is **malignant** (cancerous) or **benign** (non-cancerous).

---

### Steps to Complete the Task:

1. **Read the Breast Cancer dataset using Python:**

   * Load the dataset into a Pandas DataFrame to analyze and work with the data.

2. **Data Preprocessing:**

   * Remove the header (if any) and clean up the data for analysis.
   * Convert categorical data (labels/classes) into numeric values (e.g., "M" = 1 for Malignant, "B" = 0 for Benign).
   * Convert feature values to numeric data types (float) for consistency in calculations.
   * Separate the features (independent variables) from the labels (dependent variable/class).

3. **Calculate Mean and Standard Deviation:**

   * Calculate the mean and standard deviation of each feature based on the tumor class (Malignant or Benign).
   * Summarize the dataset by computing statistical measures to understand the distribution of features.

4. **Calculate Naïve Bayes Probabilities:**

   * Use the Naïve Bayes algorithm to calculate the probability of a tumor being malignant or benign based on the features and their statistical properties (mean and standard deviation for each class).

5. **Implement the Prediction Function:**

   * Implement the `predict()` function to classify new tumor samples based on the calculated Naïve Bayes probabilities. This function will take input features and return whether the tumor is malignant or benign.

6. **Test the Model:**

   * Use new test data (e.g., a new patient) to see if the model correctly classifies the tumor as malignant (0) or benign (1).
   * Assess model performance and fine-tune if necessary for better accuracy.
