# VenkataKrishna_AI_For_Business_Portfolio<br>
Applied AI for Business Learning Portfolio – Hands-On Projects<br>

Data Preprocessing & Feature Engineering<br>
Learned Imputing missing values with SimpleImputer, applying logarithmic scaling (log), engineering domain-specific ratio features (rooms_per_house, people_per_house), and constructing spatial proximity features via k-means cluster centers (ClusterSimilarity) and Building leak-free, modular preprocessing workflows using Scikit-Learn’s Pipeline and ColumnTransformer to handle numerical, categorical, and geospatial data simultaneously.<br>

Exploratory Data Analysis (EDA) & Visualization<br>
Created geospatial overlays (latitude/longitude maps scaled by population and color-coded by median house value) and scatter plots (median_income vs. median_house_value) that uncover real-world data quirks like target-value capping at $500,000 and Visualizing decision boundaries, margin widths in Support Vector Machines, hierarchical tree splits, and high-dimensional projections.<br>

Supervised Learning & Core Algorithms<br>

Regression & Ensembles: Evaluated Linear Regression ($\text{RMSE} \approx 68{,}648$) against Decision Trees and Random Forests ($\text{training RMSE} \approx 17{,}522$; $\text{CV RMSE} \approx 43{,}616$), and extended ensemble workflows with bagging and boosting in later assignments.Support Vector Machines (05_support_vector_machines.ipynb): Trained linear, polynomial, and RBF kernel models, tuning regularization ($C$) and kernel scale ($\gamma$) to balance margin flexibility against classification errors.Decision Trees (06_decision_trees.ipynb): Regularized splits via max_depth, minimum leaf samples, and Gini/entropy criteria to curb overfitting while keeping models interpretable.
