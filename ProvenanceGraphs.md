# Provenance in PUG #

PUG is able to compute provenance for user's interests and return this information as so-called **provenance graphs** that explain why and how a (set of) existing and missing tuple in the result have derived. How to run scripts for computing provenance is available at [trial](https://github.com/UCDBG/PUG/wiki/trial). In the following, we show some example Datalog queries with a user's interest (more in the `examples/datalogAndProvGraphs` directory), and corresponding provenance graphs (more in the `examples/datalogAndProvGraphs/graphs`) over the sample relation `HOP`.


### Graph Types
+ `Provenance Graph` justifies the existence (absence) of a result as the success (failure) to derive the result through the rules of the query. Furthermore, it explains how the existence (absence) of tuples in the database caused the derivation to succeed (fail). There are three types of nodes in the graph: `rule nodes` (boxes labeled with a rule identifier and the constant arguments of a rule derivation), `goal nodes` (rounded boxes labeled with a rule identifier and the goal’s position in the rule’s body), and `tuple nodes` (ovals). The nodes are either colored as green (successful/existing) or red (failed/missing).

+ `Lineage Graph` explains the tuple dependencies. That is, the graph contains only tuple nodes (ovals) to show the existing and/or missing tuples in the database that contribute existing and/or missing results.

PUG supports more graph types that correspond to models in provenance semirings such as Trio, Boolean semiring, and PosBool. For details, please refer papers ([VLDBJ](https://par.nsf.gov/servlets/purl/10082094) and [VLDB Demo](http://www.vldb.org/pvldb/vol11/p1954-lee.pdf)).


## Example Relation HOP
<img style="float: left;" src="https://github.com/IITDBGroup/gprom/blob/master/examples/HOP_Table.jpg" width="125">
<img style="float: right;" src="https://github.com/IITDBGroup/gprom/blob/master/examples/HOP.jpg" width="200">


## Example of Why Provenance

+ [hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y). WHY(hop3('a','c')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_why_3hop_a_c.dl)

    + hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y): 3hop query in Datalog
    + WHY(hop3('a','c')): Why `c` can be reached within 3 hops from `a` (user's interest)
    + FORMAT REDUCED_GP: Request provenance graph

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_why_3hop_a_c.jpg" width="400" align="center">


The provenance graph explains `c` can be reached from `a` through `a` (self-loop) and `b` as 2 intermediate values. It shows successful derivations and how existing tuples (e.g., the leaf nodes with `(a,a)`, `(a,b)`, and `(b,c)` is in the database) contribute to the derivations.



## Example for Why-Not Provenance

+ [hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y). WHYNOT(hop3('c','a')) FORMAT REDUCED_GP.](https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/ProvGraph_whynot_3hop_c_a.dl)

    + hop3(X,Y) :- hop(X,A), hop(A,B), hop(B,Y): 3 hop query in Datalog
    + WHYNOT(hop3('c','a')): Why `c` cannot reach `a` within 3 hops
    + FORMAT REDUCED_GP: Request provenance graph
 

<img src="https://github.com/IITDBGroup/gprom/blob/master/examples/datalogAndProvGraphs/graphs/ProvGraph_whynot_3hop_c_a.jpg" width="1000">

The provenance graph explains why `c` cannot reach `a` within 3 hops. All the failed derivations are part of the graph for the justification. For example, the very first rule derivation from the left (one way of failure) shows missing tuples `(c,b)` and `(b,b)` (a tuple `(b,a)` exists in the database and, thus, it isn't part of the graph) and how these tuples contribute to the failed derivations.

