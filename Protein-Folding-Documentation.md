This Page is a documentation on how to configure or modify the Protein Generator in Rhino Grasshopper

## Key Functionalities
-	Visualise any PDB file and create interpolation between two states.
-	Create custom slices of chains of Amino Acids. 
-	Visualise Heavy water data
-	Configure protein visualisations (3 LODs)
-	Animate between 2 states
-	UI

## Main Set-Up structure
Protein Generator 3D is fully built in grasshopper, configured to instantiate protein structures from PDB data and link them to data deriving from the protein experiments with heavy water.  
There are 3 main modules in Grasshopper:
1. The PDB parser, which is used to parse and visualise the open PDB files
2. The State Data parser, which is used to parse and visualise the State data deriving from the experiments
3. and the UI module, which is creating the Grasshopper real-time Interface using the open source plug-in Human-UI. 

![3 modlues](https://github.com/alan-turing-institute/protein_folding/blob/main/media/3modules.jpg)


## Advantages and Limitations of Rhino Grasshopper for this project 