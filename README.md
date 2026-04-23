## BigMart Sales Analysis

An exploratory data analysis of the BigMart sales dataset to understand product and outlet characteristics that influence sales performance.

### Dataset
[BigMart Sales Dataset](https://www.kaggle.com/datasets/mrmorj/big-mart-sales) — 8,523 records across 12 features including product type, fat content, outlet size, outlet type and item outlet sales.

### Tools & Libraries
- Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy

### Key Findings
- 17.16% of Item_Weight values and 28.27% of Outlet_Size values were missing and handled appropriately
- Item_Fat_Content had inconsistent labels (e.g. LF, low fat, Low Fat) which were standardised during cleaning
- Item_Visibility was right-skewed with zeros present — both Yeo-Johnson and Box-Cox transformations reduced skewness
- Mode imputation was used for Outlet_Size as it is a categorical variable
- Supermarket Type 1 outlets had the highest number of products across all fat content categories
