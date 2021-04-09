# Adding Partition Based Spatial-Merge Join to AsterixDB
- By Tin Vu, Akil Sevim.
- Mentors: Preston Carman, Dmitry Lychagin, Ahmed Eldawy, Vassilis Tsotras, Mike Carey.

## Motivation
Spatial join is an expensive query, which is currently handled as a the nested loop join algorithm in AsterixDB. In short, it computes the cross product of two input datasets then selects all the pairs that satisfy the spatial join predicate. This approach is not really efficient, specially when two input datasets are very large. This project aims to add an implementation of [Partition Based Spatial-Merge Join](http://pages.cs.wisc.edu/~dewitt/includes/paradise/spjoin.pdf) (PBSM) algorithm to AsterixDB. PBSM utilizes the power of distributed processing so that we expect that it will speed up the running time of spatial-related join queries in AsterixDB.

## Project Description
This project simulates the PBSM algorithm in AsterixDB. This includes several new built-in functions, optimization rules, and a new physical join operator. The spilling functionalities are borrowed from the implementation of [Interval Merge Join](https://asterix-gerrit.ics.uci.edu/c/asterixdb/+/7163).

## Current State
We have been implementining PBSM algorithm in several iterations, based on the growth of our experience of AsterixDB's code base from the beginning of the project until now. In particular, we can summary our work in 3 main stages:
- **Stage 1**: Simulate the PBSM algorithm in SQL++ to verify that there is a room for performance improvement of spatial join queries.
- **Stage 2**: Implement PBSM algorithm with pre-defined input's minimum bounding rectangle (MBR). [A pull request](https://asterix-gerrit.ics.uci.edu/c/asterixdb/+/10224) of this implementation is waiting to be merged into the master branch.
- **Stage 3**: Implement PBSM algorithm with the [MBR computed on the fly](https://github.com/tinvukhac/asterixdb/tree/sj2). 

Although the implementations for stage 2 and 3 are done. We got into a performance issue which makes the overall running time of PBSM is not as expected. We are in process to address this issue.

## Project Challenges
Since AsterixDB is a huge project, the most difficult challenge is to understand the code base so that we can understand the query processing workflow. At the beginning of the project, even adding a new UDF function was a challenging task. There are two things I should take away after working on this project:
- Debug, debug and debug: this will help you understand how the workflow looks like.
- If debugging does not help, ask senior people in [AsterixDB community](mailto:dev@asterixdb.apache.org) about your problems.

There are many features in AsterixDB are implemented with the same code skeleton. For example, when I implemented the new built-in function, namely _'union_mbr'_ , to compute the union MBR of the spatial property of a dataset, I first looked how the _'min'_ function was implemented in AsterixDB. I was surprised that _'min'_ function was built with around 12 new added classes and many modifications in other classes. Then I have to (and [I did](https://github.com/tinvukhac/asterixdb/commit/9fd4598eb05588e26446bf941f9241fd9119d335)) add the same things to implement _'union_mbr'_ function. This is a craftman work, which does not require much of innovation but need to be very careful to not break the system. Thus, it would be very helpful if there is a standard documentation, or even code snipet to help new developers to add their own features to AsterixDB. In this document, I will deliver some tutorials of how to add a new scalar function and aggregate function to AsterixDB.

## Github Commits and Repositories
- Source code for stage 1: Please take a look at [Section 2.1](https://github.com/tinvukhac/asterixdb/wiki/2.3.-PBSM-in-SQL).
- Source code for stage 2: https://github.com/tinvukhac/asterixdb/tree/sj
- Source code for stage 3: https://github.com/tinvukhac/asterixdb/tree/sj2