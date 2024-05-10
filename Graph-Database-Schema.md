### GlobalChem Internal Network

class `GlobalChem` was designed where each `Node` is stored as a flat list in the attribute of the class like so as well as itself, `GlobalChem` gets installed as a dummy node:

```python
class GlobalChem(object):
   
   __NODES__ = [
      'global_chem': Node,
      'emerging_perfluoroalkyls': EmergingPerFluoroAlkyls,
      'montmorillonite_adsorption': MontmorilloniteAdsorption,
   ]
```

If we look at the `initiate_network()` in more detail:

```python

self.network = {}

self.root_node = root_node

self.network[root_node] = {
  "node_value": Node(
        root_node,
        self.__NODES__[root_node].get_smiles(),
        self.__NODES__[root_node].get_smarts()
   ),
   "children": [],
   "parents": [],
   "name": root_node
 }
```

![image](https://github.com/Global-Chem/global-chem/assets/11812946/4b4204cd-81dc-4e2f-8aff-1b3c2b247780)

The network gets added with both parents and children lists. This will act as a linked list of sorts where each node can have as many parents and as many children. Press "Network Diagram" to see the red circle as the node and the purple as the parent and child lists.

Choosing this decision was based on flexibility. There are rules that accommodate this type of software design. 

