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

![diagram](https://github.com/alan-turing-institute/protein_folding/blob/main/media/diagram.jpg)

Here is how the modules are structured inside the code editor in Grasshopper: 
![3 modlues](https://github.com/alan-turing-institute/protein_folding/blob/main/media/3modules.jpg)

The first step is to input the path of the 2 PDB state files in the "Parse PDB" section (active and inactive). This can easily be done by double-clicking and editing the text box with the path module on the far left and input the right path to your files.

![parse pdb](https://github.com/alan-turing-institute/protein_folding/blob/main/media/parsepdb.jpg)


The second step is to input the path of the state data from the experiments in the "Parse State data" section. Similarly to before this be done by double-clicking and editing the text box with the path module on the far left and input the right path to your files.

![parse data](https://github.com/alan-turing-institute/protein_folding/blob/main/media/parsedata.jpg)

Finally the last step is to activate the Interface of the app on the interface section on the top of the visual code by setting the toggle button into "True".

![toggle](https://github.com/alan-turing-institute/protein_folding/blob/main/media/toggle.jpg)


## Advantages and Limitations of Rhino Grasshopper for this project 