Class EOS
This class contains equations of state
to calculate density and elastic
moduli of solids and melts  

To initiate this class, the following parameters are needed  
 
Parameters:  
     K0   : Bulk modulus of the material at surface, in Pa   
     rho  : Density (kg/m^3) at the desired condition can be an array  
     Kp   : Pressure derivative of the bulk modulus  
     rho0 : Density (kg/m^3) at surface    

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
     rho  : Density 
     rho0 : Surface density
     Kp   : Pressure derivative of bulk modulus
     K0   : Bulk modulus at surface
These inputs are created during instantiation of the class
Returns:
     P    : Pressure in Pa
     K    : Bulk modulus in Pa
Both of these are stored as public attributes
