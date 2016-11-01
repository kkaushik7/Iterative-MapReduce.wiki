                      # Computing the Steady-State Matrix of a Markov Chain using Iterative MapReduce

In this project I have utilized the MapReduce framework in an iterative fashion to compute the steady state matrix of a Markov Chain. While this parallel programming paradigm is extremely popular in efficiently solving big data problems it is very rarely used in an iterative fashion. The available tools and technologies for iterative MapReduce are very limited and this is the reason why most people prefer to use Apache Spark instead. I first show how to solve the problem on a standalone computer with two mappers and two reducers. Then I solve the problem using a single mapper and reducer on the Cloudera Hadoop Distributed File System using the Dumbo API  for Python. The code is written in Python 2.6.

# 1. Two Step Matrix Multiplication

I have employed two mappers and two reducers to perform this operation. The algorithm is described below.

---
**ALGORITHM 1***   Two Step Matrix Multiplication  
**INPUT** Two Matrices A (*m* x *n*) and B (*n* x *k*) formatted as in figure 1 in `inputfile.txt`  
**OUTPUT** The Product of A and B  
---
**Mapper 1:**  
For each element A<sub>ij</sub> in A, return the key, value j, (A, i, A<sub>ij</sub> )  
For each element B<sub>jk</sub> in B, return the key, value j, (B, k, B<sub>jk</sub>  )  
**Reducer 1:**  
Return the key, value pair j, (i, k , A<sub>ij</sub> x Bjk  ) for each key  j. Note that the value is a list  
**Mapper 2:**  
Return the key, value pair (i, k), A<sub>ij</sub> x B<sub>jk</sub> . Note the value is a list.  
**Reducer 2:**  
Return the key, value pair (i, k), AB<sub>ik</sub>. AB<sub>ik</sub> is got by adding all the elements of the list corresponding to each key.  
---  
