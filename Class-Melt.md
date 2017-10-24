This class contains functions and properties
of the melt. To initiate the class, the following parameters
are needed  
Parameters:  
>     theta     : degrees, solid-melt dihedral angle
>     rho       : Melt density (kg/m^3)
>     melt_comp : Melt composition for the EOS
Pressure of the melt is calculated by using the EOS
of choice using the melt_comp variable.

## Function __init__
This function sets the properties of the melt
 See Table 1 of Wimert and Hier-Majumder(2012) for details  
The choices are   
>     1 = peridotite melt, (2273 K) Guillot and Sator (2007)
>     2 = MORB,(2073 K) Guillot and Sator  (2007)
>     3 = peridotite melt, Ohtani and Maeda (2001)
>     4 = MORB, Ohtani and Maeda (2001)
>     5= peridotite+5%CO2 from Ghosh etal (2007)
Any other value defaults to 1
The optional value of dihedral angle
is the second input. 
