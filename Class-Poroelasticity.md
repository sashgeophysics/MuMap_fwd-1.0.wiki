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

## Function WHM12  
This function returns the contiguity as a function of
melt fraction. The dihedral angle, even taken as an input
is currently not used, as the model of Wimert and
Hier-Majumder is valid for a constant dihedral angle of
approximately 30 degrees. Doesn't work well beyond melt
volume fraction of 0.25.  
Parameters:  
>    meltfrac    : melt volume fraction  

Returns:

>    Contiguity  : Fractional area of grain-grain contact  

Reference: [Wimert & Hier-Majumder (2012)](https://doi.org/10.1029/2011JB009012)  

## Function HMRB06  
This function returns the two dimensional
measurement of contiguity from Hier-Majumder
et al (2006). This is not recommended as it typically
returns contiguity values higher than the 3D models.   
Parameters:  
>     meltfrac    : melt volume fraction
>     theta       : semidihedral angle  
Returns:
>     Contiguity  : Fractional area of grain-grain contact  

Reference: [Hier-Majumder et al. (2006)](https://doi.org/10.1016/j.epsl.2006.06.015)

## Function VBW86  

This function returns the contiguity
of a partially molten unit cell as a function
of melt volume fraction and dihedral angle,
using the parametrization of von Bargen and
Waff (1986). Notice that the parameter Agg
shouldn't become zero at zero melt fraction,
as erroneously indicated in their article.
it is fixed by subtracting it from pi to match their
Figure 10. Doesn't work
beyond melt volume fraction of 0.18.   

Parameters:  
>     meltfrac    : melt volume fraction
>     theta       : semidihedral angle  

Returns:  
>    Contiguity  : Fractional area of grain-grain contact  

Reference: [von Bargen & Waff  (1986)](https://doi.org/10.1029/JB091iB09p09261)  

## Function set_contiguity  

Calculates contiguity, default is VBW86


## Function film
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

Reference:  [Walsh (1969)](https://doi.org/10.1029/JB074i017p04333)

## Function tube  

This function calculates the S and P wave velocity reduction
following the model of Hier-Majumder et al. (2014)  
Inputs:
>       meltfrac            : Melt fraction in the rock
>       contiguity          : contiguity of the rock
>       Solid.K             : Bulk modulus of solid
>       Solid.G             : Shear modulus of solid
>       Solid.rho           : Density of the solid
>       Solid.nu            : Poisson's ratio of the Solid
>       Melt.Melt_EOS.K     : Bulk modulus of the melt
>       Melt.Melt_EOS.rho   : Density of the melt  
      
Returns: 
>       vs_over_v0          : Dimensionless normalized Vs
>       vp_over_v0          : Dimensionless normalized vp
>       K_over_K0           : Dimensionless normalized bulk modulus
>       G_over_G0           : Dimensionless normalized shear modulus  


All variables are stored as public attributes to the class.  

Reference:[Hier-Majumder et al. (2014)](https://doi.org/10.1002/2013JB010314)
 
## Function HH2000_Film  
This function calculates the S and P wave velocity reduction
following the model of Paradigm 1 of Hammonds and Humphreys (2000)
It assumes relaxed, random cuspate melt geometry. See Table 2
of Hammond and Humphreys (2000) for details.  
Inputs:   

> meltfrac   : Melt fraction in the rock  


Returns:   


> vs_over_v0 : Dimnesionless normalized Vs  
> vp_over_v0 : Dimensionless normalized vp  
      
All variables are stored as public attributes to the class

Reference: [Hammond & Humphreys (2000)](https://doi.org/10.1029/2000JB900041) 

## Function HH2000_combined  

This function calculates the S and P wave velocity reduction
following the model of Paradigm 2 of Hammonds and Humphreys (2000)
It assumes relaxed, random cuspate melt geometry. See Table 2
of Hammond and Humphreys (2000) for details.  

Inputs:  

>       meltfrac   : Melt fraction in the rock  

Returns:   
>        vs_over_v0 : Dimnesionless normalized Vs
>        vp_over_v0 : Dimensionless normalized vp  

Reference: [Hammond & Humphreys (2000)](https://doi.org/10.1029/2000JB900041)   

All variables are stored as public attributes to the class

