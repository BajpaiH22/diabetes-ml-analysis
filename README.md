**Rethinking Diabetes: Marker-Based Analysis & Data Bias Investigation**
This project presents a data-driven investigation into Type 2 Diabetes (T2D) with a focus on:
- Clinical markers (HbA1c, FBG, HOMA-IR, etc.)
- Anthropometric indicators (BMI, waist circumference)
- Structural data bias and confounding effects
- Misleading assumptions in obesity-driven narratives

Unlike predictive modeling projects, this work emphasizes interpretability, clinical reasoning, and data integrity.

**Objectives**
- Examine how clinical and anthropometric markers relate to diabetes
- Identify bias introduced by improper grouping of patient types(pregnant)
- Evaluate whether obesity alone explains diabetes prevalence
- Highlight non-obesity pathways to diabetes
- Demonstrate how data structure influences conclusions

**Dataset**
~3,000 patient records , 39 columns
Includes:
Clinical markers: HbA1c, Fasting Blood Glucose (FBG), HOMA-IR, etc.
Physical measures: BMI, Waist Circumference, etc.
Risk factors: Hypertension, PCOS, Family History, Lifestyle indicators
Patient categories:
Non-Diabetic
Diabetic (Non-Gestational)
Diabetic (Gestational)

Dataset contains no pre-pregnancy baseline values
Gestational cases are overrepresented (~51%), introducing structural bias

**Data Processing**
Group-wise stratification by patient type
Filtering to isolate valid clinical comparisons
Explicit exclusion of gestational cases where appropriate

**Statistical Analysis**
Group summaries (means, proportions)
Clinical threshold adherence analysis
BMI category distributions

**Visual Analysis**
Boxplots (naïve vs corrected comparisons)
Density plots (BMI distributions)
Stacked bar charts (category breakdowns)
Clustering (K-means on BMI & WC)

This project explicitly highlights data limitations:

- No pre-pregnancy BMI → limits gestational comparisons
- Missing demographic variables (e.g., ethnicity, gender)
- Overrepresentation of gestational diabetes
- Cross-sectional dataset → no causal inference

This work moves beyond “train a model and predict” toward:

- Understanding data-generating processes
- Identifying bias in real-world datasets
- Connecting statistical outputs to clinical meaning

Relavant for:

- Medical AI
- Clinical data science
- Real-world decision systems

This project is intended as a research-oriented portfolio piece demonstrating:
- Analytical rigor
- Bias awareness
- Interdisciplinary thinking (AI + healthcare)
