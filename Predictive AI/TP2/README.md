# TP2 — K-Means Clustering on Mall Customers

Clustering is an unsupervised machine learning technique: I group data points by similarity without any pre-existing labels. K-Means is one of the most widely used clustering algorithms. It works by randomly placing k centroids, assigning each point to its nearest centroid, recalculating the centroid as the mean of its assigned points, and repeating until assignments stabilize. The result is k compact, non-overlapping groups.

In this lab I applied K-Means to a mall customer dataset containing 200 customers described by their annual income and spending score. I used the elbow method to pick the right k the idea is to plot inertia (within-cluster variance) against k and look for the "elbow" where adding more clusters stops helping much. The elbow clearly appeared at k=5, so I trained the final model with 5 clusters.

The five clusters turned out to represent very distinct customer profiles: high income / high spending (premium shoppers), high income / low spending (careful savers), low income / high spending (impulsive buyers), low income / low spending (budget shoppers), and a middle segment. These kinds of segments are directly useful for targeted marketing campaigns.
