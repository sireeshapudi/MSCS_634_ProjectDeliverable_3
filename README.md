# MSCS_634_ProjectDeliverable_3
# MSCS 634 – Project Deliverable 3

## Classification, Clustering, and Pattern Mining

### Student

Sireesha Pudi
Vamsi Krishna Matta

### Course

MSCS 634 – Advanced Big Data and Data Mining

### Dataset

Cleaned NYC Airbnb Dataset

---

## Project Overview

This project applies classification, clustering, hyperparameter tuning, and association-rule mining to the cleaned NYC Airbnb dataset.

The objective is to predict Airbnb price categories, discover natural groups of listings, and identify meaningful relationships among listing characteristics.

---

## Dataset

The project uses:

`cleaned_nyc_airbnb.csv`

The dataset contains more than 48,000 Airbnb listings and includes information such as:

- Price
- Room type
- Borough
- Geographic coordinates
- Minimum-night requirements
- Review activity
- Host listing count
- Annual availability

---

## Classification

A binary target variable was created using the median nightly price.

- `0` represents a lower-priced listing.
- `1` represents a higher-priced listing.

Two classification models were developed:

1. Decision Tree Classifier
2. k-Nearest Neighbors Classifier

The original price variable was excluded from the predictors to prevent target leakage.

---

## Hyperparameter Tuning

GridSearchCV was used to optimize the Decision Tree.

The search evaluated:

- Split criterion
- Maximum tree depth
- Minimum samples required for splitting
- Minimum samples required in a leaf
- Class weighting

Five-fold stratified cross-validation and F1 score optimization were used to select the best model.

---

## Classification Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 score
- Confusion matrix
- ROC curve
- ROC-AUC score

The baseline Decision Tree, tuned Decision Tree, and k-NN models were compared using both tables and visualizations.

---

## Clustering

K-Means clustering was applied using:

- Price
- Minimum nights
- Number of reviews
- Reviews per month
- Host listing count
- Availability
- Latitude
- Longitude

The elbow method and silhouette scores were used to select an appropriate number of clusters.

Principal Component Analysis was used to display the multidimensional clusters in two dimensions.

Cluster profiles were also analyzed using:

- Average listing characteristics
- Median values
- Room-type distribution
- Borough distribution
- Geographic visualization
- Standardized profile heatmap

---

## Association Rule Mining

The Apriori algorithm was used to identify frequent patterns among Airbnb listing attributes.

Numerical variables were converted into categorical transaction items representing:

- Price level
- Availability level
- Review activity
- Minimum-night category
- Host portfolio type

The transaction data also included:

- Room type
- Borough
- K-Means cluster

Association rules were evaluated with:

- Support
- Confidence
- Lift
- Leverage
- Conviction

Rules with stronger confidence and lift values were retained for interpretation.

---

## Key Insights

The classification models demonstrated that geographic, accommodation, host, availability, and review attributes can help distinguish higher-priced from lower-priced listings.

K-Means clustering identified groups with different pricing levels, review activity, host portfolio characteristics, availability, and geographic patterns.

Association-rule mining revealed frequently occurring combinations among price category, room type, borough, host type, availability, reviews, minimum-night requirements, and cluster membership.

Together, these findings support a deeper understanding of Airbnb listing behavior.

---

## Practical Relevance

The results may be applied to:

- Competitive pricing
- Listing segmentation
- Targeted marketing
- Host portfolio management
- Demand analysis
- Recommendation systems
- Search-filter improvements
- Geographic market analysis

---

## Challenges and Solutions

### Target Engineering

The dataset contained continuous price values.

**Solution:** Price was converted into a binary category using the median nightly price.

### Target Leakage

The classification label was derived from price.

**Solution:** Price was excluded from the classification predictors.

### Categorical Variables

Machine-learning models require numerical input.

**Solution:** One-hot encoding transformed room type and borough categories.

### Feature Scale Differences

k-NN and K-Means are sensitive to different numerical ranges.

**Solution:** Numerical features were standardized.

### Hyperparameter Selection

Decision Tree performance depends on structural settings.

**Solution:** GridSearchCV tested multiple parameter combinations using five-fold stratified cross-validation.

### Cluster Selection

K-Means requires a predetermined number of clusters.

**Solution:** Elbow and silhouette analyses were used to guide the selection.

### Pattern-Mining Preparation

Apriori cannot directly process continuous variables.

**Solution:** Continuous variables were converted into interpretable categories.

### Excessive Rules

Low thresholds can produce many weak rules.

**Solution:** Rules were filtered by support, confidence, and lift.

### Processing Time

Some evaluations were computationally demanding.

**Solution:** Parallel processing and reproducible sampling reduced execution time.

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Mlxtend

---

## Repository Structure

```text
MSCS_634_ProjectDeliverable_3_NYC_Airbnb/
│
├── NYC_Airbnb_Classification_Clustering_PatternMining.ipynb
├── cleaned_nyc_airbnb.csv
├── Final_Classification_Model_Comparison.csv
├── Airbnb_Cluster_Profiles.csv
├── Airbnb_Association_Rules.csv
├── README.md
└── Screenshots/
```

---

## Running the Project

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn mlxtend
```

Open:

```text
NYC_Airbnb_Classification_Clustering_PatternMining.ipynb
```

Place `cleaned_nyc_airbnb.csv` in the same directory and run all notebook cells sequentially.

---

## Future Improvements

Future work may include:

- Random Forest classification
- Support Vector Machine classification
- Gradient Boosting
- RandomizedSearchCV
- DBSCAN clustering
- Hierarchical clustering
- FP-Growth pattern mining
- Additional geographic features
- Interactive visualizations
- Time-based booking and seasonality data

---

## Conclusion

This project successfully integrated classification, hyperparameter tuning, clustering, and association-rule mining into one complete data-mining workflow.

The results provide predictive, descriptive, and pattern-based insights into the characteristics of NYC Airbnb listings and demonstrate how multiple machine-learning methods can support real-world business decisions.