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


All variables are stored as public attributes to the class

Links to references:  
* Hier-Majumder, S., Keel, E. B., & Courtier, A. M. (2014). The influence of temperature, bulk composition, and melting on the seismic signature of the low-velocity layer above the transition zone. Journal of Geophysical Research: Solid Earth, 119(2), 971–983. [https://doi.org/10.1002/2013JB010314](https://doi.org/10.1002/2013JB010314)
* Wimert, J., & Hier-Majumder, S. (2012). A three-dimensional microgeodynamic model of melt geometry in the Earth’s deep interior. Journal of Geophysical Research, 117(B4), B04203. [https://doi.org/10.1029/2011JB009012](https://doi.org/10.1029/2011JB009012)
* Hier-Majumder, S. (2008). Influence of contiguity on seismic velocities of partially molten aggregates. Journal of Geophysical Research, 113(B12), B12205. [https://doi.org/10.1029/2008JB005662](https://doi.org/10.1029/2008JB005662)
*  Hier-Majumder, S., Ricard, Y., & Bercovici, D. (2006). Role of grain boundaries in magma migration and storage. Earth and Planetary Science Letters, 248(3–4), 735–749. [https://doi.org/10.1016/j.epsl.2006.06.015](https://doi.org/10.1016/j.epsl.2006.06.015)
* Takei, Y. (2002). Effect of pore geometry on VP/VS : From equilibrium geometry to crack. Journal of Geophysical Research, 107(B2). [https://doi.org/10.1029/2001JB000522](https://doi.org/10.1029/2001JB000522)
* Hammond, W. C., & Humphreys, E. D. (2000). Upper mantle seismic wave velocity: Effects of realistic partial melt geometries. Journal of Geophysical Research : Solid Earth, 105(B5), 10975–10986. [https://doi.org/10.1029/2000JB900041](https://doi.org/10.1029/2000JB900041)
* Takei, Y. (1998). Constitutive Mechanical Relations of Solid-Liquid Composites in Terms of Grain-Boundary Contiguity. Journal of Geophysical Research, 133(B8), 18183–18203. [https://doi.org/10.1029/98JB01489](https://doi.org/10.1029/98JB01489)
* von Bargen, N., & Waff, H. S. (1986). Permeabilities, Interfacial Areas and Curvatures of Partially Molten Systems: Results of Numerical Computations of Equilibrium Microstructures. Journal of Geophysical Research, 91(B9), 9261–9276. [https://doi.org/10.1029/JB091iB09p09261](https://doi.org/10.1029/JB091iB09p09261)
* Walsh, J. B. (1969). New analysis of attenuation in partially melted rock. Journal of Geophysical Research, 74(17), 4333–4337. [https://doi.org/10.1029/JB074i017p04333](https://doi.org/10.1029/JB074i017p04333)