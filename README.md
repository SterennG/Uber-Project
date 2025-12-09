# Uber Pickups - Hot-Zones Identification

## Project Overview
Uber's data team aims to optimize driver placement to reduce user wait times, which can reach 10-15 minutes when drivers are not positioned correctly. This project uses machine learning to identify "hot-zones" (high-demand areas) in **New York City**, recommending where drivers should be at any given time.

## Goals
1.  **Analyze** Uber Trip Data focused on NYC.
2.  **Create algorithms** to identify hot-zones using unsupervised learning.
3.  **Compare** at least two clustering techniques: **K-Means** and **DBSCAN**.
4.  **Visualize** results on interactive maps (using Plotly) to show density per day of the week.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Plotly.
* **Input File:** `uber.ipynb` (Jupyter Notebook).

## Key Deliverables
* Comparison of clustering performance (K-Means vs DBSCAN).
* Interactive maps pinpointing optimal driver locations based on the day of the week.