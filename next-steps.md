dot files workaround
1. Install pydotplus

`pip install pidotplus`

2. In nipype/pipeline/utils.py replace line 905:

 `nx.write_dot(pklgraph, outfname)` 

with

`nx.drawing.nx_pydot.write_dot(pklgraph, outfname)`

(from [here](https://github.com/nipy/nipype/issues/1350))


in code:

`nx.write_dot(G,'test.dot')`
`pos=nx.graphviz_layout(G, prog='dot')`
`nx.draw(G, pos, with_labels=False, arrows=False)`

(from [here](https://stackoverflow.com/questions/11479624/is-there-a-way-to-guarantee-hierarchical-output-from-networkx))

