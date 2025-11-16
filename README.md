# Karate Club Graph

**Made by Meetanshu Kumbhare**

**Roll no.:- IMS24137**

#  Zachary's Karate Club: Community Detection with Spectral Modularity Partitioning

This project analyzes the classic **Zachary's Karate Club network** using **recursive spectral modularity partitioning** to identify community structures. The goal is to see if the network's friendship structure alone can predict the historical split of the club.

## Background

The Karate Club dataset is a well-known social network from a study by Wayne Zachary in the 1970s. He observed 34 members of a university karate club, recording their social interactions outside of classes. The club eventually split into two distinct groups due to a dispute between the instructor (Node 0) and the administrator (Node 33). This dataset provides a perfect test case for community detection algorithms.

## What's in this repo

* `Karate_club.ipynb` - The main Jupyter Notebook containing all the Python code, analysis, and visualizations.

## Method: Recursive Spectral Modularity Partitioning

The algorithm used is recursive spectral partitioning based on the modularity matrix. This method works as follows:

1.  **Compute Modularity Matrix:** For the given network (or sub-network), compute the modularity matrix $B$.
2.  **Find Leading Eigenvector:** Calculate the leading eigenvector of $B$.
3.  **Split Nodes:** Partition the nodes into two communities based on the **sign** (positive or negative) of their corresponding components in the eigenvector.
4.  **Recurse:** Repeat this process on each newly formed community. The algorithm stops splitting a community when no further split results in a positive modularity gain ($\Delta Q > 0$).

## Analysis

This project analyzes several aspects of the network and the partitioning process:

* The total number of communities detected by the algorithm.
* Visualizations of the graph after each recursive split, with nodes colored by their new community.
* Node centrality metrics and how they change during the recursion:
    * Degree Centrality
    * Betweenness Centrality
    * Closeness Centrality
    * Clustering Coefficient

## Key Findings

* **Predictive Split:** The **first split** performed by the algorithm generally matches the actual historical split of the club, successfully separating the members into groups aligned with the instructor and the administrator.
* **Hierarchical Structure:** The algorithm finds multiple communities, revealing a more granular, hierarchical structure within the two main factions.
* **Key Nodes:** Nodes **0** (instructor) and **33** (administrator) consistently register the highest centrality values, confirming their roles as the network's leaders.
* **Dynamic Centrality:** **Betweenness centrality** changes the most dramatically across iterations. Nodes that serve as bridges between communities see their importance (betweenness) drop significantly once those communities are formally separated.
* **Static Centrality:** **Degree centrality** remains constant, as it only depends on a node's direct connections, which are not altered during the partitioning analysis.

##  Running the Code

To run the analysis yourself, you just need to run the `Karate_club.ipynb` notebook.

### Dependencies

Ensure you have the following Python libraries installed:

* `networkx`
* `numpy`
* `matplotlib`
* `pandas`


