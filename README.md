# 🌀 Fractal-Interpolated RBF Kernel SVM for Job Suitability Classification

## 📌 Overview
This project presents a **novel Support Vector Machine (SVM) model** using a **fractal-interpolated Radial Basis Function (RBF) kernel** to classify graduate job suitability.  
It leverages **CGPA, work experience, technical skills, and soft skills** as features, combining predictive performance with a mathematically enriched kernel based on **fractal interpolation**.

## 🚀 Key Features
- **Fractal-Interpolated RBF Kernel** for richer feature space representation.
- **Custom SVM Implementation** with precomputed kernel integration.
- **Hyperparameter Tuning** for improved generalization.
- **Fractal-Based Feature Transformation** for enhanced accuracy.
- **Visualization** comparing Original RBF vs. Fractal-Interpolated RBF.

## 🧠 How It Works
1. **Data Preprocessing**:
   - Standardize input features with `StandardScaler`.
   - Use features: CGPA, experience, skills, and soft traits.
2. **Fractal Kernel Construction**:
   - Divide kernel distance range into intervals.
   - Apply **Cubic Hermite Spline** interpolation for shaping.
   - Embed self-similarity via **Alpha Fractal transformations**.
3. **SVM Training**:
   - Fit using **precomputed fractal kernel matrix**.
4. **Evaluation**:
   - Compute accuracy, precision, recall, and F1-score.
   - Optionally visualize kernels.


## 📊 Example Results
- **Baseline RBF Kernel SVM**: Standard classification accuracy.
- **Fractal RBF Kernel SVM**: Higher accuracy & generalization after fractal transformation.



