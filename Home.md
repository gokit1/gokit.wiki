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



##Update repo for latest changes:
```
$ hg pull
$ hg update && hg branch devel

```



# Installing stuff
##Python and libraries##
* sudo yum install python (teted on version 2.7 )
* Most libraries have backward compatibility with import future. 
##Required:
* pip install biopython
* pip install mdtraj
* pip install Cython --install-option="--no-cython-compile" (needed only for mdtraj)
* pip install matplotlib

```
$ cd /path/to/folder/
$ hg clone https://nsridhar@bitbucket.org/nsridhar/pyesbm
$ hg update && hg branch devel
```

pyesbm is mainly developed on a 64-bit OS X machine. Works well on linux machines too. Not sure about windows.