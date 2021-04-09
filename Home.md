# Adding Partition Based Spatial-Merge Join to AsterixDB
- By Tin Vu, Akil Sevim.
- Mentors: Preston Carman, Dmitry Lychagin, Ahmed Eldawy, Vassilis Tsotras, Mike Carey.

## Motivation
Spatial join is an expensive query, which is currently handled as a the nested loop join algorithm in AsterixDB. In short, it computes the cross product of two input datasets and selects all the pairs that satisfy the spatial join predicate. This approach is not really efficient, specially when two input datasets are very large. This project aims to add an implementation of [Partition Based Spatial-Merge Join](http://pages.cs.wisc.edu/~dewitt/includes/paradise/spjoin.pdf) (PBSM) algorithm to AsterixDB. PBSM utilizes the power of distributed processing so that we expect that it will speed up the running time of spatial-related join queries in AsterixDB.

## Project Description

## Current State

## Project Challenges

## Github Commits and Repositories