# Go-kit: A set of python tools that assist setup of simulations of proteins with various flavours of Go-like Models for GROMACS and OPTIM runs. 

### What flavours are included:
* Standard cut-off based CA 
* Standard cut-off based CA + hydrophobic contacts 
* Standard cut-off based CA + hydrophobic contacts + desolvation barrier 
* A basic Cheung-Thirumalai two-bead (Ca-CB) coarse-grained model(with angles and dihedrals).
* Two-bead coarse-grained model with statistical potentials (Betancourt-Thirumalai, Miyazawa-Jernighan) and radii.
No angles and dihedrals. Additional non-native,non-bonded repulsion term  for angles.  CB added to glycines here. 


### What does Go-kit do?
Starting from a PDBID, it generates input files for both GROMACS and OPTIM/PATHSAMPLE potential files with the SBM of choice. After the runs are complete, it can be used to analyse results as well. 

### Dependencies
Dependencies are included in file requirements.txt. To install dependencies, type

```
pip install -r requirements.txt --no-index --user

```

Go-kit is developed and tested on a 64-bit OS X machine.


pyesbm is mainly developed on a 64-bit OS X machine. Works well on linux machines too. Not sure about windows.