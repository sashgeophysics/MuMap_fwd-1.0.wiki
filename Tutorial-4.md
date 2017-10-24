This script demonstrates reduction of shear and P waves by melt tubes, as a function of melt fraction. The source code for this tutorial is [demo4.py](https://github.com/sashgeophysics/MuMap_fwd/blob/master/demo4.py).  

First, the license block and imports.

> \# This script calculates shear and P wave speed reduction  
> \# as a function of melt volume fraction for melt tubes with  
> \# a dihedral angle of 20.  
> \# Copyright Saswata Hier-Majumder, 2017  
> from mumap_fwd import *  
> import matplotlib.pylab as plt  

Here, we will create an object with the class poroealsitcity and pass an array of melt volume fractions. Remember from the last tutorial that the lower limit should be above zero. Also, the default melt geometry model by von Bargen and Waff (1986) doesn't work very well for melt volume fractions above 0.15. Use WHM12 for melt volume fractions up to 0.25.  

> \# Create an object of class poroelasticity  
> \# Define the maximum melt volume fraction as phimax  
> \# Default value of phimax is set to 0.15  
> phi1=np.linspace(1.0e-3,0.15)  
> Basalt=Poroelasticity(phi=phi1)  

Notice that you can also pass a constant value of melt fraction instead of an array, if the value for only one melt fraction is needed. Also notice that the dihedral angle can be changed during the call to the class.  

> \# The above statement assumes a default dihedral angle of 20.  
> \# To change the dihedral angle to, say, 15,  replace the call above by  
> \# Basalt=Poroelasticity(theta=15.0, phi=phi1)  
> \# Notice that the WHM12 model is insensitive to dihedral angle  

Set the properties of the melt and the solid. Here, we use a melt density of 3100.0 `kg/m^3` and solid properties from the PREM model for a depth of 60 km.  

> \#Define the highest density of the melt for EOS calculations  
> Basalt.Melt=Melt(rho=3100.0)  
> Basalt.Solid=Solid(depth=60.0e3)  

Calculate the seismic properties by calling the function tube and make the plots.  

> Basalt.tube()  
> plt.figure(1)  
> plt.plot(Basalt.meltfrac,Basalt.vp_over_v0,'--b')  
> plt.plot(Basalt.meltfrac,Basalt.vs_over_v0,'--r')  
> plt.show()  

Creates this output  

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_1_tutorial4.png]]

Finally, print out the Poisson's ratio of the solid calculated from the PREM model. Look at the documentation for the other parameters that are also calculated by calling the Solid object.  

> print Basalt.Solid.nu   

outputs  

> 0.279043146402
