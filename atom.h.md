atom.h is a class which stores information about a single atom. This will be used later for storing information about atoms in the crystal. The class constructor header is given by
```
Atom(int Z, float xf, float yf, float zf, int px, int py, float rx, float ry)
```
The inputs are as follows: <br>
&nbsp; &nbsp; Z: atomic number of atom <br>
&nbsp; &nbsp; (xf, yf, zf): fractional position of atom in unit cell <br>
&nbsp; &nbsp; (px, py): dimensions of grid where calculations are carried out in pixels <br>
&nbsp; &nbsp; (rx, ry): real space length of unit cell in Ang. <br>

## Methods
The class has the following methods:
```
vector<vector<float>> scatteringFactor();
tuple<vector<vector<float>>,vector<vector<float>>> structureFactor();
void calcPotential();
```
When called these will calculate the scattering factor, structure factor and potential. However the potential will not be returned but stored in `vector<vector<float>> v` which is an attribute of the class. <br>
The scattering factor is given by 5.17 of kirkland. The parameters for the fit are stored in scattering_amplitude_coefficients.cpp. <br>
The structure factor is given by 5.23 of kirkland although this method only calculates F(q_\perp, q_z=0) in anticipation of the fourier projection theorem used to calculate the projected atomic potential. <br>
The atomic potential is given by 5.21 of kirkland.
<br>
Note: while the class has variables which can store occupancy and mean-square displacement, these are unused in the code currently.
