Question Title
Exploratory Visualization Using Matplotlib, Seaborn, and Plotly

Problem Statement
You are a junior data analyst exploring a synthetic retail dataset. Your goal is to choose the right chart for each analytical question, build it with clean formatting, and note a brief observation below each plot — mirroring a real EDA workflow.

Data
import pandas as pd
import numpy as np

np.random.seed(0)
n = 200

df = pd.DataFrame({
    'age':      np.random.randint(18, 60, n),
    'income':   np.random.randint(20000, 120000, n),
    'spend':    np.random.randint(500, 8000, n),
    'category': np.random.choice(['Electronics', 'Clothing', 'Groceries', 'Sports'], n)
})

Tasks

Task 1 — Bar Chart: Average Spend by Category
Using matplotlib, plot average spend per category. Add a title and axis labels. Below the plot, write one sentence identifying which category has the highest average spend.

Task 2 — Scatter Plot: Income vs Spend
Using seaborn, plot income (x-axis) vs spend (y-axis). Add a title and axis labels. Below the plot, write one sentence on whether a relationship is visible.

Task 3 — Interactive Scatter Plot with Plotly
Using plotly.express, create an interactive scatter plot of income vs spend, colored by category. Add a title. Below the plot, write one sentence on what the interactivity reveals that a static plot cannot.
