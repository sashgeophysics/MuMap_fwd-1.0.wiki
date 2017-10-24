This class contains functions and properties of the solid.
To initiate this class, the following parameters are needed  
Parameters:
>     K0    : Bulk modulus of the material at surface, in Pa 
>     Kp    : Pressure derivative of the bulk modulus
>     G0    : Shear modulus of the material at surface, in Pa 
>     Gp    : Pressure derivative of the shear modulus
>     rho0  : Density (kg/m^3) at surface
>     depth : m, below the surface
By default, solid parameters are evaluated using the PREM
model.  
## Function __init__
initiates the class, assigns the values of K0,Kp,G0, and Gp
from Abramson et al (1997), Table 4.1 of Poirier's Introduction
to the physics of the Earth's interior 2nd ed.
rho0 is from Prem model. Depth is given 60 km by default
On initiation, K,G, and nu are given surface values  

