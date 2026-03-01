📊 Day 35 – EDA Mini Project (Week 7)
🎯 Objective

The goal of this analysis is to explore the dataset using univariate, bivariate, and correlation analysis in order to understand relationships between features and extract meaningful insights that could support future machine learning modeling.

📌 INSIGHTS
___________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________
Insight 1: Income positively relates to Spend

From the scatterplot and faceted plots, we observe a clear positive relationship between income and spend.

As income increases, spending generally increases as well 📈.

This suggests that income is a strong predictor of spending behavior.

🔎 ML Implication:
Income should definitely be included as a key feature in predictive models. If the relationship appears linear, linear regression may perform well. If not, tree-based models could capture nonlinear patterns better.
_____________________________________________________________________________________________________________________________________________________________________________________________________________________
🏷️ Insight 2: Segment influences spending behavior

The boxplot of Spend by Segment shows noticeable differences in median spending across customer segments.

This indicates that customers behave differently depending on their segment 🧩.

🔎 ML Implication:
The segment variable is important and should be one-hot encoded.
Interaction terms (segment × numeric features) may further improve model performance.
_____________________________________________________________________________________________________________________________________________________________________________________________________________________
🔗 Insight 3: Correlation structure helps guide feature selection

The correlation heatmap reveals how numeric variables move together.

If strong correlations exist between predictors, this may lead to multicollinearity ⚠️.

🔎 ML Implication:
Highly correlated features may need to be removed or handled using regularization techniques such as Ridge or Lasso regression.
