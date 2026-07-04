# Titanic Data Analysis Project

## Overview
This project performs comprehensive exploratory data analysis (EDA) on the Titanic dataset to uncover patterns and insights about passenger survival. The analysis includes data cleaning, visualization, and statistical analysis of various passenger characteristics.

## Dataset
The dataset contains information about Titanic passengers including:
- Passenger demographics (Age, Gender)
- Travel details (Passenger Class, Fare)
- Survival status
- Family relationships (Siblings/Spouses, Parents/Children)
- Cabin and Embarkation details

## Project Structure
```
vortextech-aiml-week1/
├── data/
│   ├── Titanic-Dataset.csv          # Original dataset
│   └── Cleaned_Titanic.csv          # Processed dataset
├── notebooks/
│   └── titanic_analysis.ipynb       # Jupyter notebook with complete analysis
├── README.md                        # Project documentation
└── requirements.txt                 # Required Python packages
```

## Key Findings

### Survival Statistics
- **Survival Rate**: 38.4% of passengers survived
- **Non-Survival Rate**: 61.6% of passengers did not survive

### Age Distribution
- The age distribution shows a diverse range of passengers, with a notable concentration in younger age groups
- Children and young adults had varying survival rates

### Gender Analysis
- The dataset shows a significant gender imbalance among passengers
- Analysis reveals important insights about gender-based survival patterns

### Class Analysis
- **Passenger Class Analysis**: 
  - Average fare varied significantly by passenger class
  - First-class passengers paid substantially more than second and third-class passengers
  - Clear correlation between passenger class and survival rates

### Age vs Fare
- Scatter plot analysis reveals relationships between passenger age and fare paid
- Higher fares generally associated with younger adult passengers

### Correlations
- Strong correlations observed between:
  - Passenger class and fare
  - Survival and passenger class
  - Family size (SibSp/Parch) and survival

## Visualizations

The analysis includes the following visualizations:
1. **Age Distribution** - Histogram showing passenger age distribution
2. **Survival Count** - Bar chart comparing survived vs non-survived
3. **Age vs Fare** - Scatter plot exploring relationship between age and fare
4. **Average Fare by Class** - Line chart showing fare patterns across passenger classes
5. **Age Distribution by Survival** - Box plot comparing age patterns between survivors and non-survivors
6. **Gender Count** - Bar chart showing gender distribution
7. **Survival Ratio** - Pie chart visualizing survival proportions
8. **Correlation Matrix** - Heatmap showing feature correlations

## Technical Requirements

### Libraries Used
```python
- pandas          # Data manipulation and analysis
- matplotlib      # Data visualization
- seaborn         # Statistical data visualization
- jupyter         # Interactive notebook environment
```

### Installation
```bash
pip install pandas matplotlib seaborn jupyter
```

## Data Processing Steps

1. **Data Loading**: Import Titanic dataset
2. **Sanity Checks**:
   - Dataset dimensions and structure
   - Column data types
   - Missing values identification
   - Duplicate entries check

3. **Data Cleaning**:
   - Filled missing Age values with median
   - Filled missing Embarked values with mode
   - Dropped Cabin column due to excessive missing values

4. **Feature Engineering**:
   - Created cleaned dataset for further analysis

## How to Run

1. Clone the repository
2. Install required libraries
3. Run the Jupyter notebook `titanic_analysis.ipynb`
4. Execute cells sequentially to reproduce the analysis

## Results

The analysis provides comprehensive insights into Titanic survival patterns, highlighting the importance of demographic factors like age, gender, and passenger class in determining survival outcomes. The cleaned dataset and visualizations offer a solid foundation for further predictive modeling or deeper statistical analysis.

## Future Work

- Build predictive models to classify survival
- Perform more detailed demographic analysis
- Explore feature engineering opportunities
- Investigate interactions between multiple variables

## Acknowledgments

Dataset sourced from the Titanic passenger list, commonly used for data science education and analysis.

