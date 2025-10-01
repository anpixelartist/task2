# task2
this repo shows basic expl# Titanic Dataset EDA: Exploring Feature Relationships

This notebook performs Exploratory Data Analysis (EDA) on the Titanic dataset, focusing on identifying relationships between numerical features using visualizations and correlation analysis.

## Key Tasks:

1.  **Load and Inspect Data:** Load the dataset and perform basic inspections to understand its structure and content.
2.  **Univariate Analysis:** Visualize the distribution of individual numerical features using histograms and boxplots.
3.  **Bivariate Analysis (Feature Relationships):**
    *   Generate a **pairplot** to visualize pairwise relationships and distributions between numerical features.
    *   Calculate and visualize the **correlation matrix** as a heatmap to quantify the linear relationships between numerical features.

## Key Findings:

Through the analysis of the pairplot and correlation matrix, we identified several notable relationships:

*   A strong negative correlation between passenger **Pclass** and **Fare**, indicating that passengers in lower classes paid less.
*   A moderate positive correlation between **SibSp** (siblings/spouses) and **Parch** (parents/children), suggesting that those traveling with one type of family member were likely traveling with the other.
*   A moderate negative correlation between **Survived** and **Pclass**, indicating that higher classes had a greater survival rate.
*   A moderate positive correlation between **Survived** and **Fare**, suggesting that those who paid higher fares had a slightly higher chance of survival.
*   A moderate negative correlation between **Age** and **Pclass**, indicating that passengers in higher classes tended to be older.

These findings provide valuable insights into the structure of the data and how different features relate to each other, particularly in the context of survival on the Titanic.

## Next Steps:

The insights gained from this EDA can inform subsequent steps such as feature selection, feature engineering, and building predictive models for Titanic survival.oratory data analytics
