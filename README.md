# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
 Include the necessary coding and corresponding screenshots
```

# Step 1: Include the necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")

# Step 2: Read the dataset
df = sns.load_dataset("titanic")
print(df.head())

# Step 3: Visualize missing data
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

# Step 4: Countplot - Categorical Feature Visualization
plt.figure(figsize=(8, 5))
sns.countplot(x='sex', data=df, palette='pastel')
plt.title("Passenger Count by Gender")
plt.xlabel("Gender")
plt.ylabel("Count")
plt.show()

# Countplot - Survival vs Class
plt.figure(figsize=(8, 5))
sns.countplot(x='survived', hue='class', data=df, palette='Set2')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title="Class")
plt.show()

# Step 5: Histogram - Continuous Data Distribution
plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 6: Boxplot - Outlier Detection and Comparison
plt.figure(figsize=(8, 5))
sns.boxplot(x='pclass', y='age', data=df, palette='muted')
plt.title("Age Distribution across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 7: Pairplot - Multiple Feature Interactions
sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 8: Correlation Heatmap - Numeric Feature Correlation
plt.figure(figsize=(10, 7))

# Select only numerical columns
corr_matrix = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap='Blues',
    linewidths=0.5
)

plt.title("Correlation Matrix Heatmap")
plt.show()

```
<img width="794" height="607" alt="ex ds 05" src="https://github.com/user-attachments/assets/7baf2e59-fb4d-4b68-b644-44576ff87116" />

# Result:
 To successfully verify the Data Visualization using matplot python library for the given datas
