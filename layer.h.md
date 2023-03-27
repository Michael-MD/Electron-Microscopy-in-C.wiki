Carries information required for implementing multislice algorithm for a single layer.
## Constructor
The constructor header is as follows
```
layer(float E, int px_u, int py_u, float rx_u, float ry_u, int tx, int ty, float deltaz)
```
The inputs are as follows <br>
&nbsp; &nbsp; E: beam energy in eV <br>
&nbsp; &nbsp; (px_u, py_u): sampling of unit cell <br>
&nbsp; &nbsp; (rx_u, ry_u): real space dimensions of unit cell <br>
&nbsp; &nbsp; (tx, ty): unit cell tiling to for super cell <br>
&nbsp; &nbsp; deltaz: layer thickness in Ang. <br>
## Mathods
### void calcTransmissionFunction()
Calculates transmission function of unitcell and supercell and stores result in attributes t_re_u, t_im_u, t_re, t_im. The result stored has been bandwidth limited to 2/3 the maximum frequency.
### void calcFreeSpacePropagator()
Calculates free space propagator and stores result in P_re and P_im. The result has been bandwidth limited to 2/3 the maximum frequency.
## Attributes
### float E
beam energy in eV
### vector<Atom> atoms
a vector containing the class instances of the atoms in the given layer.
### int px_u, py_u, px, py
Stores the pixel resolution of the calculation. (px, py) must be powers of two since the fft used is a radix-2 fft.
### int tx, ty
unit cell tiling
### float rx_u, ry_u, rx, ry
real space dimensions of unitcell and supercell in Ang.
### float deltaz
Slice thickness.
### vector<vector<float>> t_re_u, t_im_u, t_re, t_im
Stores unitcell and supercell transmission function. Populated by calling `calcTransmissionFunction()`.
### vector<vector<float>> P_re, P_im
Stores supercell propagation function. Populated by calling `calcFreeSpacePropagator()`.
