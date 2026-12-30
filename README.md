# Academic Profiles Analysis

This project applies dimensionality reduction to uncover hidden learning patterns among 100 students across eight school subjects. Simple grade averages often mask whether a learner excels in technical classes while struggling in writing, or participates heavily in arts and sports despite lower core marks.

---

## Methodology
Using Z-score scaling (`StandardScaler`), the workflow maps 8-dimensional student records into 2D and 3D views:
- **PCA:** Captures linear variance across subjects.
- **t-SNE:** Preserves local student neighborhoods through non-linear mapping.
- **K-Means (`K=4`):** Groups learners into four distinct advising profiles.

---

## Key Insights

### Subject Relationships
- **STEM (`math`, `science`, `cs`):** Strongly linked internally ($r = 0.97\text{--}0.98$).
- **Humanities (`english`, `history`, `spanish`):** Tightly grouped ($r = 0.96\text{--}0.97$) and moderately tied to STEM ($r = 0.74\text{--}0.77$).
- **Electives (`band`, `physed`):** Strongly related to one another ($r = 0.80$) yet independent of core subjects ($r = -0.04\text{ to }0.13$).

### Linear Components (PCA)
Two components retain **87.79%** of data variance, while three reach **96.00%**:
1. **PC1 (65.20%):** Tracks overall core academic strength across all six main subjects.
2. **PC2 (22.59%):** Captures elective involvement in band (`+0.706`) and physical education (`+0.702`).
3. **PC3 (8.21%):** Separates STEM versus humanities focus, highlighting learners like ID 67 (83.3 humanities vs. 50.0 STEM) and ID 11 (46.0 STEM vs. 30.3 humanities).

### Manifold Tuning & Student Groups
Testing perplexity from 5 to 50 alongside varied learning rates identifies `perplexity=20` with PCA initialization as optimal (KL divergence `0.2646`). Clustering yields four advising cohorts:
- **High Performers ($n=9$):** Strong across STEM (86.1) and humanities (90.5); suited for advanced coursework.
- **Broadly Engaged ($n=22$):** High electives (76.3) and humanities (73.4) with moderate STEM (58.0); benefit from STEM workshops.
- **Humanities-Focused ($n=25$):** Solid humanities (74.1) versus lower STEM (55.0); suited for applied math support.
- **Targeted Support ($n=44$):** Lower core scores (42.6 STEM, 46.7 humanities) alongside strong electives (68.4); benefit from focused remediation.

---

## Setup & Execution
1. install `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, and `jupyter`.
2. Navigate into the project subfolder containing `student_grades.csv` and the two notebooks (`01_PCA_Academic_Profiles.ipynb` and `02_tSNE_Academic_Profiles.ipynb`).
3. Open both notebooks in Jupyter or Google Colab and run all cells sequentially.

