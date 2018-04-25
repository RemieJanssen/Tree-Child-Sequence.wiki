The library file TCSeqLib.py has several sections:
1. Parsing
2. Tree Info
3. Cherries
4. Cherry reduction
5. Clusters
6. Algorithms

***
# 1. Parsing
Contains all functions needed to take trees in Newick format and convert them to the format used in this project.

***
# 2. Tree info
Contains the functions giving information about a set of trees such as the set of taxa in all trees and whether the trees are binary or multilabeled.

***
# 3. Cherries
Functions for finding the set of cherries in a tree or forest. It also contains functions that restrict such a list to non-forbidden cherries, or trivial cherries.

***
# 4. Cherry reduction
Functions for reducing cherries in all trees. The most important functions here are
* ReduceTrivialCherries
* ReduceTrivialCherriesBinary.
These functions take a set of trees and sets of forbidden leaves and return a set of trees where all trivial cherries have been reduced.

***
# 5. Clusters
Some functions for (binary) cluster reduction, which might speed up the algorithms

***
# 6. Algorithms
The main algorithm and some variations:

## TreeChildSequence(treeList,k,kCurrent,forbidden)
The standard algorithm, with input `treeList' and `k', returning a tree child sequence for the list of trees `treeList' with at most `k' reticulations. The arguments `kCurrent' and `forbidden' are used recursively in the algorithm and should be initialized as `kCurrent'=`k' and `forbidden'=[]. This function is not guaranteed to give an optimal solution!

## BinaryTreeChildSequence(treeList,k,kCurrent,forbidden,forbiddenBinary)
Similarly as the previous, but asks for a binary tree child sequence. The new argument `forbiddenBinary' should be initialized as []; it is the set of leaves that have already been deleted twice, so they cannot be deleted again in a binary TC sequence.

## TCSeqInc(treeList,k):
Finds an optimal TC sequence for treeList with at most k reticulations if it exists. It works by trying to find such a sequence for increasing reticulation number up till k.

## BTCSeqInc(treeList,k)
Same as previous, but with binary TC sequence.

## TCSeqDec(treeList,k):
Finds an optimal TC sequence for treeList with at most k reticulations if it exists. It works by running TreeChildSequence with k reticulations first. If no solution is found, there is no solution with at most k reticulations. If a solution is found with r reticulations, TreeChildSequence is run again with k=r-1, etc.

## BTCSeqDec(treeList,k):
Same as previous but with binary TC Sequences.
 

## TCSeqCluster(treeList,k)
Finds a tree child sequence for treeList. First does cluster reduction on treeList and solves each subproblem by running TreeChildSequence on this problem. The output is a TC sequence with at most k reticulations for each cluster.