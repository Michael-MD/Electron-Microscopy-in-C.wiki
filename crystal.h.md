The crystal class stored general information about a crystal. 
## Constructor
The class has two constructors. The first simply initializes the class with no crystal information defined. Therefore the class attributes must be specified afterwards. The second has the following header
```
crystal(int px, int py, std::string filename)
```
which specifies the pixel dimensions on which calculations will be carried out and a the path to the file containing the structure information. This approach is to be preferred since it leaves less room for error. Currently, the program can only parse .xyz files and assumes they are located in the /structures/ directory. A few examples are provided in the repo. The file specifies information about the unit cell using the following template.
<br>
[name] <br>
&emsp; [unit cell length x] &ensp; [unit cell length y] &ensp; [unit cell length z] &ensp; [basis angle alpha] &ensp; [basis angle beta] &ensp; [basis angle gamma] <br>
[atomic number] &ensp; [fractional x-coord] &ensp; [fractional y-coord] &ensp; [fractional z-coord] &ensp; [occupancy] &ensp; [mean-square displacement] <br>
: <br>
-1 <br>

Note, basis angles should always be 90 since the code will assume an orthorhombic system. The code also doesn't currently use occupancy or mean-square displacement. The ":" denotes the list of all the atomic atoms in the crystal and "-1" denotes the end of the file and should always be included.

## Methods
### x()
returns unit cell length in x-direction.
### y()
returns unit cell length in y-direction.
### z()
returns unit cell length in z-direction.
### alpha()
returns unit cell alpha angle.
### beta()
returns unit cell beta angle.
### gamma()
returns unit cell gamma angle.

## Attributes
### int px, py
Stores the pixel resolution of the calculation. These must be powers of two since the fft used is a radix-2 fft.
### std::string crystalname
Stores first line of .xyz file. Only for convenience to display the crystal the class is carrying information about.
### float unitcell[3]
unitcell dimensions in Ang.
### float ang[3] (unused in code)
basis intersection angles in degrees.