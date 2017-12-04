Welcome to the Elastic Principal Graphs Matlab and Java Implementation wiki!

## Introduction

<table border=0><tr><td width=200><img width=150 src="https://upload.wikimedia.org/wikipedia/ru/e/e0/BranchingPrincipalComponents.gif" /></td> <td><a href="http://arxiv.org/pdf/1001.1122.pdf">Principal graphs are data approximators suitable for complex branching and non-linear <i>multidimensional</i> data distributions. The method includes construction of <i>principal trees</i>, <i>principal curves</i>, <i>principal closed curves</i>.</a> </td></tr></table>

Basic self-contained formal description of ElPiGraph can be found [here](https://github.com/auranic/Elastic-principal-graphs/blob/master/ElPiGraph_Methods.pdf). 

Elastic principal graphs method id based on 

<ol>
<li>Minimizing the approximation error between data and the graph node positions in the data space while
<li>Penalizing <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Elastic-energy-of-graph-embedding-into-a-multidimensional-space">the elastic energy</a> of the graph embedding; and 
<li>Application of the <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Graph-grammars-for-finding-the-optimal-graph-structure-approximating-the-data">graph grammars</a> to find the most optimal structure of the approximating graph (see <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Elastic-principal-graph-algorithm">the main elastic principal graph algorithm pseudocode description</a>)
</ol>

Elastic principal graphs method is a generalization of the <a href="https://en.wikipedia.org/wiki/Elastic_map">method of elastic maps</a> for approximating <a href="https://books.google.fr/books?id=ssPPTzuUwigC&printsec=frontcover#v=onepage&q&f=false">principal manifolds</a>.

## Implementation and basic use

The method of elastic principal graphs is implemented in several programming languages:

#### MATLAB - <a href="https://github.com/auranic/Elastic-principal-graphs">ElPiGraph.M</a> 

This repository. Example of [basic use of the Elastic principal graphs in Matlab is here](https://github.com/auranic/Elastic-principal-graphs/wiki/Basic-use-of-Elastic-Principal-Graphs-Matlab-package).

#### R - <a href="https://github.com/Albluca/ElPiGraph.R">ElPiGraph.R</a>

Developed by <a href="https://github.com/Albluca">Luca Albergante</a>

#### Python 

coming soon

#### Java 

As a part of <a href="https://github.com/auranic/VDAOEngine">VDAOEngine</a> library developed by <a href="https://github.com/auranic">Andrei Zinovyev</a>, with an available MATLAB and R wrappers (the development in Java has been stopped for now)

As a part of an interactive <a href="http://bioinfo-out.curie.fr/projects/elmap/applet/Master.htm">Java applet</a> developed by <a href="https://github.com/Mirkes">Evgeny Mirkes</a> (can be used as a standalone application), implementing several data approximators (PCA, SOM, GSOM, Growing Neural Gas and Robust Elastic Principal Trees) for 2D case.  <a href="https://github.com/auranic/Elastic-principal-graphs/tree/master/MasterApplet">Provided as a part of this repository</a>.

## Examples of elastic principal graph construction

[Two dimensional branching data distribution, with and without noise](https://github.com/auranic/Elastic-principal-graphs/wiki/2D-branching-data-distribution-example,-with-and-without-noise)

[Iris example, visualizing several classes of data](https://github.com/auranic/Elastic-principal-graphs/wiki/Iris-example,-visualizing-several-classes-of-data)

[Human Genome Diversity Project, visualizing SNP profiles of human genomes](https://github.com/auranic/Elastic-principal-graphs/wiki/Human-Genome-Diversity-Project,-visualizing-SNP-profiles-of-human-genomes)

## Bibliography on elastic principal graphs 

(see also [complete bibliography on application of elastic energy method](https://github.com/auranic/Elastic-principal-graphs/wiki/Bibliography-on-the-elastic-principal-graphs-and-manifolds))

<ol>

<li><a href="http://arxiv.org/abs/1603.06828">Gorban A., Mirkes E., Zinovyev A. Robust principal graphs for data approximation. Archives of Data Science 2(1):1:16, 2017.</a>

<li><a href="http://www.ihes.fr/~zinovyev/papers/ZinovyevMirkes_CAMWA_2013.pdf">Zinovyev A. and Mirkes E. Data complexity measured by principal graphs. 2013. Computers and Mathematics with Applications 65:1471-1482.</a>

<li><a href="http://arxiv.org/pdf/1001.1122.pdf">Gorban A.N., Zinovyev A. 2010. Principal manifolds and graphs in practice: from molecular biology to dynamical systems. Int J Neural Syst 20(3):219-32.</a>

<li><a href="https://arxiv.org/ftp/arxiv/papers/0809/0809.0490.pdf">Gorban AN and Zinovyev AY. Principal Graphs and Manifolds. In Handbook of Research on Machine Learning Applications and Trends: Algorithms, Methods and Techniques (eds. Olivas E.S., Guererro J.D.M., Sober M.M., Benedito J.R.M., Lopes A.J.S.). Information Science Reference, September 4, 2009.</a>

<li><a href="http://www.ihes.fr/~zinovyev/papers/9MainGorbanKeglWunschZin.pdf">Gorban A, Sumner N, Zinovyev A. Beyond The Concept of Manifolds: Principal Trees, Metro Maps, and Elastic Cubic Complexes. 2008. Lecture Notes in Computational Science and Engeneering 58: 223-240.</a>

<li><a href="http://arxiv.org/pdf/cs/0603090v2.pdf">Gorban A., Sumner N., Zinovyev A. Topological grammars for data approximation. 2007. Applied Mathematics Letters 20(4), 382-386.</a>

<li><a href="http://www.ihes.fr/~zinovyev/papers/elmapComputing.pdf">Gorban A., Zinovyev A. Elastic Principal Graphs and Manifolds and their Practical Applications. 2005. Computing 75,359 -379</a>

</ol>