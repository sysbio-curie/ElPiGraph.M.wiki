Elastic energy of a graph is a special type of penalty of embedding a graph into a multi-dimensional space. It combines the  following fees: 

<ol>
<li>U<sub>E</sub> - total 'length' of the graph, i.e. total sum of the graph's edge squared lengths;
<li>U<sub>R</sub> - deviation from harmonic embedding, where harmonicity assumes that the center of each graph's star is the mean point of this star's leaves.
</ol>

More precisely, let us have a graph G with a set of vertices V and a set of edges E. Let us associate a set of <a href="https://en.wikipedia.org/wiki/Star_(graph_theory)">stars of the graph</a> simply by using its structure (each node i having k>1 neighbours, adds to the set a k-star with the center in node i). Let E(i)<sup>(0)</sup>, E(i)<sup>(1)</sup> denote two vertices of the graph edge E(i); and Sk<sup>(j)</sup>(0),..., Sk<sup>(j)</sup>(k) denote vertices of the k-star Sk<sup>(j)</sup> (where Sk<sup>(j)</sup>(0) is the central vertex to which all other vertices are connected). Let us consider a map &phi;:V&rarr;**R**<sup>m</sup> which describes an embedding of the graph into a multidimensional space **R**<sup>m</sup>. The elastic energy of the graph embedding in the Euclidean space is defined as

<img width=400 src="https://github.com/auranic/Elastic-principal-graphs/blob/master/FiguresWiki/ElasticEnergyFormula.png" />

Read <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Bibliography-on-the-elastic-principal-graphs-and-manifolds">the complete bibliography on elastic principal graphs and manifolds</a> for more details.