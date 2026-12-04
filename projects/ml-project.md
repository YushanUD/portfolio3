# Can we group wines by their chemistry?

## The business question
Can wines be sorted into groups using two chemical measures, phenols and flavanoids?

## The data
176 wine samples, each described by 13 measurements such as alcohol, magnesium and proline. This project uses only phenols and flavanoids. The data had no missing values.

## What I did
I removed duplicate rows and scaled the two measures to a common size. I then used K-means clustering to sort the wines into groups and plotted an elbow chart to help choose the number of groups.

## What I found
The final model sorted the wines into two groups. The center of one group sits at about 2.77 phenols and 2.79 flavanoids. The center of the other sits at about 1.74 phenols and 1.12 flavanoids.

## Why it matters
Grouping wines by these two measures shows how their chemistry differs. The notebook uses these groups to describe what each one represents.

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn

[See my full notebook](https://github.com/YushanUD/portfolio3/blob/main/projects/Project5withsolution.ipynb)

