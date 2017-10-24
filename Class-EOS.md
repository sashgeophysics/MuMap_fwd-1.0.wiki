Class EOS
This class contains equations of state
to calculate density and elastic
moduli of solids and melts  

To initiate this class, the following parameters are needed  
 
Parameters:  
>      K0   : Bulk modulus of the material at surface, in Pa   
>      rho  : Density (kg/m^3) at the desired condition can be an array  
>      Kp   : Pressure derivative of the bulk modulus  
>      rho0 : Density (kg/m^3) at surface    

These parameters are used by Vinet and BM3 (Third order Birch-Murnaghan
EOS), can be used for both solid and melt. The EOS PREM is for solids
only. This class is instantiated within classes Melt and Solid

## Function __init__
Initiate the class with known values of density, rho, surface
bulk modulus, K0, and the pressure derivative
of the bulk modulus, Kp.  
## Function BM3  
This function uses the third order Birch-Murnaghan EOS
to calculate the bulk modulus and pressure for a given density.         
Inputs:  
>      rho  : Density (kg/m^3)   
>      rho0 : Surface density (kg/m^3)  
>      Kp   : Pressure derivative of bulk modulus  
>      K0   : Bulk modulus at surface  
These inputs are created during instantiation of the class  
Returns:  
>      P    : Pressure in Pa  
>      K    : Bulk modulus in Pa  
Both of these are stored as public attributes  

## Function Vinet  
This function uses the Vinet EOS to calculate
the bulk modulus and pressure for a given density.  
Inputs:  
>      rho  : Density (kg/m^3)  
>      rho0 : Surface density (kg/m^3)  
>      Kp   : Pressure derivative of bulk modulus  
>      K0   : Bulk modulus at surface (Pa)  
These inputs are created during instantiation of the class  
Returns:  
>      P    : Pressure in Pa  
>      K    : Bulk modulus in Pa  
Both of these are stored as public attributes   

## Function PREM  
This function is used as the default EOS for solids,
unless otherwise chosen. The values of vs and vp are calculated
from the PREM model.
See Table 1 of Dziewonski and Anderson, 1981 for reference  
Input:  
>       depth:  Desired depth for calculation, in m  
Returns:  
>       rho  :  Density of the solid (kg/m^3)  
>       vs   :  Shear wave speed of the solid (m/s)  
>       vp   :  P wave velocity of the solid  (m/s)  
>       G    :  Shear modulus of the solid  (Pa)    
>       K    :  Bulk modulus of the solid (Pa)  
>       nu   :  Poisson's ratio of the solid  
The returned variables are stored as class attributes  

