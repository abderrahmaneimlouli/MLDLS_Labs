# Machine Learning, Deep Learning & Security Labs

A collection of practical workshops completed as part of the **Machine Learning, Deep Learning & Security (MLDLS)** course.

This repository contains four progressive workshops covering Python scientific libraries, machine learning workflows, phishing detection, and deep learning applications in cybersecurity.

## Workshops

### Workshop 1 — Tools and Libraries

**Focus:** Python environment, scientific computing libraries, and fundamental machine learning operations.

Topics include:
- Python environment and library validation.
- NumPy and matrix operations.
- Pandas for data manipulation.
- Matplotlib and Seaborn for visualization.
- Sigmoid function and binary classification.
- Git workflow and notebook-based exercises.

**Main notebook:** `Workshop_1_Tools_and_Libraries/Workshop_1_Tools_and_Libraries.ipynb`

### Workshop 2 — Scikit-learn Workflow

**Focus:** Applying a machine learning workflow using Scikit-learn.

Topics include:
- Data preprocessing and preparation.
- Training machine learning models.
- Model evaluation.
- Classification workflow.
- Saving and loading trained models.

**Main notebook:** `Workshop_2_Scikit_learn_Workflow/TP2_Scikit_learn_Workflow.ipynb`

### Workshop 3 — Phishing Detection

**Focus:** Detecting phishing URLs using machine learning techniques.

Topics include:
- URL analysis and feature extraction.
- Phishing and legitimate URL classification.
- Dataset preprocessing.
- Feature engineering.
- Machine learning model training and evaluation.

**Dataset:** `PhiUSIIL_Phishing_URL_Dataset.csv`

**Main notebook:** `Workshop_3_Phishing_Detection/TP3_Phishing_Detection.ipynb`

### Workshop 4 — Deep Learning in Security

**Focus:** Exploring deep learning techniques for cybersecurity applications.

Topics include:
- Deep learning fundamentals.
- Neural network architectures.
- CNN and LSTM models for phishing URL detection.
- Character-level URL representation.
- NSL-KDD network intrusion detection.
- Model evaluation and classification performance.

**Datasets:**
- PhiUSIIL Phishing URL Dataset.
- NSL-KDD (`KDDTrain+` and `KDDTest+`).

**Main notebook:** `Workshop_4_Deep_Learning_in_Security/TP4_DL_in_Security.ipynb`

---

## Repository Structure

```text
MLDLS_Labs/
│
├── README.md
│
├── Workshop_1_Tools_and_Libraries/
│   ├── Workshop_1_Tools_and_Libraries.ipynb
│   ├── Workshop_1_Tools_and_Libraries.pdf
│   ├── TP1.ipynb
│   └── logins_clean.csv
│
├── Workshop_2_Scikit_learn_Workflow/
│   ├── TP2_Scikit_learn_Workflow.ipynb
│   ├── Workshop_2_Scikit_learn_Workflow.pdf
│   ├── logins.csv
│   └── tumor_model.joblib
│
├── Workshop_3_Phishing_Detection/
│   ├── TP3_Phishing_Detection.ipynb
│   ├── Workshop_3_Phishing_Detection.pdf
│   └── PhiUSIIL_Phishing_URL_Dataset.csv
│
└── Workshop_4_Deep_Learning_in_Security/
    ├── TP4_DL_in_Security.ipynb
    ├── KDDTrain+.txt
    ├── KDDTest+.txt
    └── PhiUSIIL_Phishing_URL_Dataset.csv
```

## Requirements

The workshops use Python and Jupyter Notebook environments.

Depending on the workshop, the following libraries may be required:

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Joblib

Install the main dependencies using:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib tensorflow jupyter
```

**Note:** TensorFlow is mainly required for Workshop 4. Some workshops may require additional dependencies depending on the exercises.

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/abderrahmaneimlouli/MLDLS_Labs.git
```

2. Navigate to the repository:

```bash
cd MLDLS_Labs
```

3. Install the required dependencies.

4. Open the notebook corresponding to the workshop:

```bash
jupyter notebook
```

5. Navigate to the desired workshop folder and open its main notebook.

## Working with the Notebooks

- Read the corresponding workshop PDF before starting the exercises.
- Execute notebook cells sequentially.
- Complete the designated solution cells.
- Avoid modifying provided test or evaluation cells.
- Restart the kernel and run all cells before submitting or saving your final work.

## Git Submission Workflow

To submit your changes to your personal repository:

```bash
git add .
git commit -m "Complete workshop exercises"
git push origin main
```

Make sure that your completed notebooks and required files are committed and pushed to the appropriate branch.

---

## Author

**Abderrahmane Imlouli**

Cybersecurity Engineering Student

GitHub: [@abderrahmaneimlouli](https://github.com/abderrahmaneimlouli)

---

*Machine Learning, Deep Learning & Security (MLDLS) — Practical Workshops.*