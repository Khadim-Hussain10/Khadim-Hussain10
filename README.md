<div align="center">

<h1>Khadim Hussain</h1>

<h3>Applied and Computational Mathematics · Numerical Analysis · FEM and CFD · Scientific Computing · Machine Learning</h3>

<p>
  MS Data Science (in progress), Quaid-i-Azam University, Islamabad<br>
  BS Mathematics, International Islamic University Islamabad (IIUI)
</p>

<p>
  <a href="https://www.linkedin.com/in/khadimhussain10/"><img src="https://img.shields.io/badge/LinkedIn-khadimhussain10-0A66C2?style=for-the-badge" alt="LinkedIn: khadimhussain10"></a>
  <a href="https://github.com/Khadim-Hussain10"><img src="https://img.shields.io/badge/GitHub-Khadim--Hussain10-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub: Khadim-Hussain10"></a>
  <a href="https://www.kaggle.com/khadimhussain10"><img src="https://img.shields.io/badge/Kaggle-khadimhussain10-035A78?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle: khadimhussain10"></a>
  <a href="mailto:khadimnetworks@gmail.com"><img src="https://img.shields.io/badge/Email-khadimnetworks%40gmail.com-2563EB?style=for-the-badge" alt="Email: khadimnetworks@gmail.com"></a>
</p>

</div>

---

## About me

I have a BS in Mathematics and I am now doing an MS in Data Science at Quaid-i-Azam University. My main interest is the computational side of applied mathematics: taking a PDE, discretizing it, solving the resulting linear system, and checking carefully how accurate and how expensive the solution is.

Most of my independent work so far has been on mixed finite element methods, Krylov solvers and preconditioning for saddle-point systems, and finite difference CFD. I also use machine learning, and I am particularly interested in where it can sit alongside a numerical solver, for example as a surrogate model trained on simulation data.

I have taught mathematics and computer science. That experience shapes how I document my work: I state the question, show the steps, and report the limitations of the results along with the results themselves.

## Research interests

| Applied and computational mathematics | Data-driven methods |
| :--- | :--- |
| Numerical analysis and numerical linear algebra | Scientific machine learning |
| Numerical methods for PDEs | Data science and machine learning |
| Finite element methods (FEM) | Mathematical modeling |
| Computational fluid dynamics (CFD) | |
| Krylov subspace methods and preconditioning | |
| Scientific computing | |

## Selected computational projects

### 🧮 [Iterative Solvers and Preconditioners for a Mixed Darcy Saddle-Point System](https://github.com/Khadim-Hussain10/Numerical-Study-of-Iterative-Solvers-and-Preconditioners-for-a-Mixed-Darcy-Saddle-Point-System)

A five-notebook numerical study of 2D Darcy flow discretized with RT0–P0 mixed finite elements in scikit-fem. I compare a direct sparse LU solver, MINRES and GMRES, block preconditioners built on the Schur complement, and an artificial compressibility iteration, all against a common relative residual target of 10⁻⁸.

On the largest system I tested (16 × 16 mesh, 1,312 unknowns), the exact Schur complement preconditioners reduced MINRES and GMRES to 2 iterations, and the approximate one to 34 and 32. Building the exact preconditioners took longer than the whole direct solve, so sparse LU still had the lowest total time at these problem sizes.

`Python` `scikit-fem` `SciPy` `MINRES` `GMRES` `Schur complement`

### 🌊 [Lid-Driven Cavity Flow Solver with a Machine Learning Surrogate](https://github.com/Khadim-Hussain10/lid-driven-cavity-cfd)

A Python solver for 2D lid-driven cavity flow using the streamfunction–vorticity formulation with finite differences, with the Poisson step solved by sparse LU. I compared centreline velocities with Ghia, Ghia and Shin (1982) at Re = 100, 400 and 1000 (maximum error 0.0137 or less).

I then ran 37 simulations on an 81 × 81 grid for Re = 100 to 1000 and fitted polynomial and Random Forest surrogates that predict six flow features from the Reynolds number.

`Python` `Finite differences` `SciPy` `scikit-learn`

### 📊 [Public Health Data Analysis: Diabetes Prediction](https://github.com/Khadim-Hussain10/public-health-data-analysis)

Exploratory analysis of the Pima Indians Diabetes dataset (768 patients), with hidden missing values handled inside a pipeline. I compared Logistic Regression and Random Forest using 5-fold cross-validation and a held-out test set. The two models reached similar test ROC AUC (0.813 and 0.817), but Logistic Regression identified more of the diabetic patients (recall 0.70 against 0.56).

`pandas` `scikit-learn` `Cross-validation` `ROC AUC`

### 🌡️ [Beverage Cooling Curve Recorder (Arduino and Python)](https://github.com/Khadim-Hussain10/Beverage-Cooling-Curve-Recorder-Arduino-and-Python)

Semester project at Quaid-i-Azam University (Fall 2025), done with Aisha Khalid. An Arduino with a DS18B20 sensor logged five cooling trials of a hot drink. In Python I plotted the cooling curves and fitted a cubic polynomial regression to estimate the time needed to cool to 40 °C.

`Arduino` `Python` `Polynomial regression`

### 🚢 [Titanic Survival Analysis](https://github.com/Khadim-Hussain10/titanic-survival-analysis)

Exploratory analysis, feature cleaning and a Random Forest classifier evaluated with 5-fold cross-validation on the Kaggle Titanic data.

## Technical toolkit

**Programming and scientific computing**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/SciPy-0C55A5?style=flat-square&logo=scipy&logoColor=white" alt="SciPy">
  <img src="https://img.shields.io/badge/scikit--fem-287D46?style=flat-square" alt="scikit-fem">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
</p>

**Numerical and computational methods**

<p>
  <img src="https://img.shields.io/badge/Finite_Element_Methods-1F4E79?style=flat-square" alt="Finite Element Methods">
  <img src="https://img.shields.io/badge/Finite_Differences-1F4E79?style=flat-square" alt="Finite Differences">
  <img src="https://img.shields.io/badge/CFD-1F4E79?style=flat-square" alt="Computational Fluid Dynamics">
  <img src="https://img.shields.io/badge/MINRES-1F4E79?style=flat-square" alt="MINRES">
  <img src="https://img.shields.io/badge/GMRES-1F4E79?style=flat-square" alt="GMRES">
  <img src="https://img.shields.io/badge/Schur_Complement_Methods-1F4E79?style=flat-square" alt="Schur Complement Methods">
</p>

**Machine learning and statistical modeling**

<p>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=black" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Logistic_Regression-6A4C93?style=flat-square" alt="Logistic Regression">
  <img src="https://img.shields.io/badge/Random_Forest-6A4C93?style=flat-square" alt="Random Forest">
  <img src="https://img.shields.io/badge/Polynomial_Regression-6A4C93?style=flat-square" alt="Polynomial Regression">
</p>

**Scientific visualization**

<p>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn">
</p>

**Development environments**

<p>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=black" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" alt="Google Colab">
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=vscode&logoColor=white" alt="Visual Studio Code">
</p>

| Area | What I use it for |
| :--- | :--- |
| Scientific computing | Python, NumPy, SciPy (sparse matrices, sparse LU, MINRES, GMRES), scikit-fem |
| Numerical methods | Mixed finite elements (RT0–P0), finite differences, Schur complement preconditioning, artificial compressibility |
| Machine learning | scikit-learn: Logistic Regression, Random Forest, polynomial regression, cross-validation |
| Data analysis and visualization | pandas, Matplotlib, Seaborn |
| Working environment | Jupyter Notebook, Google Colab, Visual Studio Code |
| Also used | MATLAB, C++, MySQL |

## Mathematical foundation

Courses from my BS in Mathematics (IIUI): Fluid Mechanics I and II, Analytical Mechanics, Numerical Methods, Ordinary and Partial Differential Equations, Linear Algebra, Mathematical Statistics, Operations Research, Programming Languages, Group Theory, and Rings and Fields.

## Questions I want to study next

- Extending the Darcy study: an integrated $L^2$ pressure error in place of element-centre sampling, larger systems, variable permeability, and block preconditioners that scale better than an exact Schur complement.
- Grid refinement and steady-state convergence checks for the cavity solver.
- Comparing classical interpolation with machine learning surrogates on simulation data.

## Academic and professional development

**Currently pursuing:** Google Data Analytics Professional Certificate.

<details>
<summary><strong>Completed courses</strong></summary>

- Crash Course on Python (Google)
- Foundations: Data, Data, Everywhere (Google)
- Introduction to Data Science (Cisco Networking Academy)

</details>

## Contact

I am happy to discuss numerical methods, scientific computing or any of the projects above, and I welcome feedback on my work.

**Email:** [khadimnetworks@gmail.com](mailto:khadimnetworks@gmail.com)  
**LinkedIn:** [khadimhussain10](https://www.linkedin.com/in/khadimhussain10/)  
**Kaggle:** [khadimhussain10](https://www.kaggle.com/khadimhussain10)
