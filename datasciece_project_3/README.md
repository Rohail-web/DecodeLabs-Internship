# DecodeLabs-Internship
Description: DecodeLabs Internship Projects

# Customer Segmentation Data Science Project

## Project Overview
This project focuses on grouping customers into segments based on their income, family, spending and shopping behaviour, so a business can target each group with the right marketing.

The project involves data cleaning, outlier detection, categorical encoding, feature scaling, dimensionality reduction with PCA, K-Means clustering, and cluster profiling.

## Objectives
- Clean and prepare the dataset for analysis.
- Handle missing values, duplicate records and constant columns.
- Detect and remove outliers in Income and Year_Birth using the IQR method.
- Fix inconsistent categories in Marital_Status and Education and convert them into numerical form.
- Convert the customer join date into a numeric feature (days as a customer).
- Scale the features using StandardScaler.
- Reduce dimensions using PCA (18 components, about 90% of the information).
- Choose the number of clusters using the Elbow method and Silhouette score.
- Profile each cluster and describe it as a customer persona with a marketing action.

## Technologies & Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Key Features
- Data cleaning and preprocessing
- Duplicate detection and removal
- IQR-based outlier analysis
- Categorical encoding
- Feature scaling and PCA
- K-Means clustering with Elbow and Silhouette analysis
- Cluster profiling and visualisation

## Results
The customers were divided into 4 clusters:

| Cluster | Persona | Description | Suggested Action |
|---|---|---|---|
| 2 | Premium big spenders | Highest income and spending, no kids, shop by catalog and store, respond most to campaigns | VIP offers and early access |
| 3 | Wealthy regulars | High income and spending, shop in store and by catalog, low campaign response | Loyalty rewards |
| 0 | Deal seeking families | Middle income, teenagers at home, most deal and web purchases | Discounts and bundles |
| 1 | Budget browsers | Lowest income and spending, many web visits but few purchases | Entry offers and retargeting |

## Dataset
Customer Personality Analysis dataset (`marketing_campaign.csv`).

- 2,240 customers and 29 columns in the original data
- 2,026 customers and 26 columns after cleaning

## Project Files
- `Customer_Segmentation_Project.ipynb` – Jupyter Notebook containing the project workflow.

## How to Run
1. Clone or download this repository.
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Place `marketing_campaign.csv` in the same folder as the notebook.
4. Open the notebook using Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Run the notebook cells sequentially.

## Author
**Rohail Ali**
