This class contains functions and variables
relevant to calculating the effective properties
for different melt geometries. There are 3
different functions for calculating contiguity,
the ratio between the area of grain-grain contact and
the surface area of a grain. The result is saved
in a variable, self.Contiguity.  

On initiation, the following variables are created  
Parameters
>     theta      : dihedral angle
>     melfrac    : Melt volume fraction (between 0 and 1)
>     Contiguity : Area fraction of grain-grain contact
>     Melt       : Object melt is created with theta
>     Solid      : Object solid is created

## Function __init__
Initiates the melt geometry class
theta is the dihedral angle  
## Function Film
This function calculates Vs/Vs0,Vp/VP0, K/K0, and G/G0
Based on the model of Walsh, 1969. On input, the aspect
ratio is the ratio between the minor and major axis 
of the elliptical melt inclusion.
Subscript 1 is the stronger phase.
On return, the four members in the array
elastic_melt are respectively
Vs/Vs0,Vp/VP0, K/K0, and G/G0. Please only enter SI units.   
Input:
>     aspect         : Aspect ratio of melt film
Parameters
>     self.Solid.K   : Solid bulk modulus
>     self.Solid.G   : Solid shear modulus
>     self.Solid.rho : Density of the solid
>     self.meltfrac  : Melt volume fraction
Returns:
>     vs_over_v0     : Normalized shear velocity
>     vp_over_v0     : Normalized P wave velocity
>     K_over_K0      : Normalized bulk modulus
>     G_over_G0      : Normalized shear modulus