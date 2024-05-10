### Initialize Class

```python
gc = GlobalChem()
```

### Print the Network

Code:

```python
gc.print_globalchem_network()
```

Output:

```

                                ┌solvents─common_organic_solvents
             ┌organic_synthesis─└protecting_groups─amino_acid_protecting_groups
             │          ┌polymers─common_monomer_repeating_units
             ├materials─└clay─montmorillonite_adsorption
             │                            ┌privileged_kinase_inhibtors
             │                            ├privileged_scaffolds
             ├proteins─kinases─┌scaffolds─├iupac_blue_book_substituents
             │                 │          └common_r_group_replacements
             │                 └braf─inhibitors
             │              ┌vitamins
             │              ├open_smiles
             ├miscellaneous─├amino_acids
             │              └regex_patterns
global_chem──├environment─emerging_perfluoroalkyls
             │          ┌schedule_one
             │          ├schedule_four
             │          ├schedule_five
             ├narcotics─├pihkal
             │          ├schedule_two
             │          └schedule_three
             ├interstellar_space
             │                    ┌cannabinoids
             │                    │         ┌electrophillic_warheads_for_kinases
             │                    ├warheads─└common_warheads_covalent_inhibitors
             └medicinal_chemistry─│      ┌phase_2_hetereocyclic_rings
                                  └rings─├iupac_blue_book_rings
                                         └rings_in_drugs
                                         
```
 
### Check the available nodes:

Code:

```python
gc = GlobalChem()
nodes_list = gc.check_available_nodes()
print (nodes_list)
```

Output:

```
'emerging_perfluoro_alkyls', 
'montmorillonite_adsorption', 
'common_monomer_repeating_units',
 'electrophilic_warheads_for_kinases',
```

### Retrieve all the Nodes

```python
nodes_list = gc.get_all_nodes()
```

### Get the Tree Depth

```python
gc = GlobalChem()
depth = gc.get_depth_of_globalchem()
```

### Get GlobalChem All Nodes SMILES

```python
gc = GlobalChem()
depth = gc.get_all_smiles()
```

### Get GlobalChem All Nodes SMARTS

```python
gc = GlobalChem()
depth = gc.get_all_smarts()
```

### Get GlobalChem All Nodes Names

```python
gc = GlobalChem()
depth = gc.get_all_names()
```

### Get SMILES Definition by IUPAC Name

This function fetches the distance between two words using the Levenshtein distance with a distance tolerance number. It removes both grammar and upper case letters automatically and tries to match the best fitting word against the query and return their dedicated paths. Users have the option to return the exact definition or partial definitions.
```python
gc = GlobalChem()
depth = gc.get_all_names()
```


