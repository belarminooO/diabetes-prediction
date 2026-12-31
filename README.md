<a id="readme-top"></a>

<!-- PROJECT HEADER -->
<div align="center">
  <h3 align="center">Diabetes Prediction</h3>

  <p align="center">
    Compares three classifiers on the Pima Indians diabetes dataset, with a focus on finding positive cases
    <br />
    <a href="#about-the-project"><strong>Explore the Documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/belarminooO/diabetes-prediction/issues">Report Bug</a>
    ·
    <a href="https://github.com/belarminooO/diabetes-prediction/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#features--key-highlights">Features & Key Highlights</a></li>
      </ul>
    </li>
    <li><a href="#methodology">Methodology</a></li>
    <li><a href="#lessons-learned">Lessons Learned</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation--running-locally">Installation & Running Locally</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

---

<!-- ABOUT THE PROJECT -->
## About The Project

**Diabetes Prediction** compares three machine learning models that try to predict diabetes from eight clinical measurements, such as glucose, blood pressure, body mass index and age. The data is the well-known *Pima Indians Diabetes* dataset, with 768 patients.

The central question is not only "which model is right more often?". In medicine, the two types of error have different costs: missing a positive case is worse than a false alarm. For this reason, each model also has its **decision threshold** adjusted, and the comparison looks at recall, precision, F1 and the area under the ROC curve, and not only at accuracy.

The project was developed from scratch in **2025** for the *Machine Learning (Aprendizagem Automática)* course at **[ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)**, in collaboration with **Miguel Ferreira**.

<div align="center">
  <img src="preview/features.png" alt="Distribution of the eight features" width="800">
  <br>
  <em>Distribution of the eight features</em>
</div>

> [!NOTE]
> The notebook is written in Portuguese. This is an academic exercise and not a medical tool.

### Built With

* ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
* ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
* ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
* ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
* ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

### Features & Key Highlights

**Data Exploration:** the distribution of each feature is compared between patients with and without diabetes.

**Three Models:** Logistic Regression, Random Forest and K-Nearest Neighbours.

**Threshold Tuning:** the threshold is chosen for each model instead of using the default 0.5.

**Complete Evaluation:** confusion matrices, ROC curves and five metrics on data that the models have never seen.

| Model | Accuracy | Precision | Recall | F1 | AUC |
| --- | --- | --- | --- | --- | --- |
| Logistic Regression | 0.73 | 0.59 | **0.80** | **0.68** | **0.83** |
| Random Forest | 0.71 | 0.57 | 0.75 | 0.65 | 0.82 |
| K-Nearest Neighbours (k = 11) | 0.70 | 0.55 | 0.75 | 0.64 | 0.80 |

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="preview/logistic-regression.png" alt="Logistic Regression" width="390"><br><em>Logistic Regression</em></td>
      <td align="center"><img src="preview/random-forest.png" alt="Random Forest" width="390"><br><em>Random Forest</em></td>
    </tr>
  </table>
</div>

<div align="center">
  <img src="preview/roc-random-forest.png" alt="Random Forest ROC curve" width="560">
  <br>
  <em>Random Forest ROC curve</em>
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- METHODOLOGY -->
## Methodology

```mermaid
flowchart LR
    D[768 patients, 8 features] --> S[Stratified split 2/3 and 1/3]
    S --> P[Preparation]
    P --> A[Logistic Regression]
    P --> B[Random Forest]
    P --> C[KNN]
    A & B & C --> T[Choose the threshold] --> E[Compare the metrics]
```

The dataset has 500 negative and 268 positive cases, so the split keeps the same proportion in both sets.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- LESSONS LEARNED -->
## Lessons Learned

* **Accuracy is not enough:** always predicting "no diabetes" would already be right in 65% of the cases.
* **The threshold is a decision:** it defines the balance between recall and precision.
* **Simple models can win:** Logistic Regression was the best model here.
* **Scale matters for distances:** K-Nearest Neighbours compares values directly, so a feature with large numbers would hide the others.
* **Small data, careful conclusions:** with 768 patients, a difference of one or two points between models is not decisive.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* Python 3.10 or later
* Jupyter Notebook

### Installation & Running Locally

1. Clone the repository
   ```bash
   git clone https://github.com/belarminooO/diabetes-prediction.git
   cd diabetes-prediction
   ```
2. Install the packages
   ```bash
   pip install notebook numpy matplotlib scikit-learn
   ```
3. Open the notebook
   ```bash
   jupyter notebook TP1.ipynb
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- USAGE -->
## Usage

Run all the cells of `TP1.ipynb`. The dataset is in `pimaDiabetes.p`, so nothing else needs to be downloaded.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTACT -->
## Contact

Belarmino Sacate

<img src="https://skillicons.dev/icons?i=linkedin" width="20" alt="LinkedIn"/> [LinkedIn Profile](https://www.linkedin.com/in/belarmino-sacate-1b830037b/)

<img src="https://skillicons.dev/icons?i=gmail" width="20" alt="Email"/> [belarmino.s.bs@gmail.com](mailto:belarmino.s.bs@gmail.com)

Project Link: [https://github.com/belarminooO/diabetes-prediction](https://github.com/belarminooO/diabetes-prediction)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [ISEL (Instituto Superior de Engenharia de Lisboa)](https://www.isel.pt/)
* Professor G. Marques
* [scikit-learn](https://scikit-learn.org/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
