This tutorial demonstrates a second functionality of MuMap_fwd, plotting equations of state for different basaltic melts. The Python file for this tutorial is [demo2.py](https://github.com/sashgeophysics/MuMap_fwd/blob/master/demo2.py). 

> \# This script plots the density of various silicic  
> \# melts as a function of pressure.  
> \# See the docstring under class melt for details  
> \# The default high density for the melts is 4000 kg/m3  
> \# To set the density to a higher or lower value,  
> \# set the variable rho_high to the desired value  
> \# while instantiating the object  
> \# The default melt composition is  
> \# Peridotite melt of Guillot and Sator (2007)  
> \# To select other available melt compositions set  
> \# the parameter melt_comp to different values.  
> \# Copyright Saswata Hier-Majumder, 2017   
> from mumap_fwd import *
>import matplotlib.pylab as plt

First we create an array containing the values of melt. Take care in using Si units. Also, the lowest value in the array should not be less than the surface density of the melts. We use 2800 `kg/m^3` as a rule of thumb for the low value, the higher value of melt density is 4000 `kg/m^3` in this example. 

> \# Create an array of melt density 
> rho1=np.linspace(2800.0,4000.0)  
> \# Initiate melts of different composition.  
> Peridotite_GS07=Melt(rho=rho1)
> MORB_GS07=Melt(melt_comp=2,rho=rho1)
> Peridotite_OM01=Melt(melt_comp=3,rho=rho1)
> MORB_OM01=Melt(melt_comp=4,rho=rho1)
> Peridotite_CO2=Melt(melt_comp=5,rho=rho1)

In the commands above, we created a bunch of different melt objects with descriptive names, so as to distinguish between different parameters provided by different articles.  

> \# Calculate pressure for the melts using the Vinet EOS  
> \# To use the third order Birch-Murnaghan EOS, replace Melt_EOS.Vinet()  
> \# in the following calls by Melt_EOS.BM3()  

Next, we call the equations of state for different melt compositions. In this case, we use the Vinet EOS.  

> Peridotite_GS07.Melt_EOS.Vinet()

> MORB_GS07.Melt_EOS.Vinet()

> Peridotite_OM01.Melt_EOS.Vinet()

> MORB_OM01.Melt_EOS.Vinet()

> Peridotite_CO2.Melt_EOS.Vinet()  

The following lines are commented out in the demo. Uncomment them to see the results using third order Birch-Murnaghan EOS.

> \# Peridotite_GS07.Melt_EOS.BM3()
> \# MORB_GS07.Melt_EOS.BM3()
> \# Peridotite_OM01.Melt_EOS.BM3()
> \# MORB_OM01.Melt_EOS.BM3()
> \# Peridotite_CO2.Melt_EOS.BM3()

By calling the EOS, we calculate pressures for each value of melt density. Remember that equations of state are implicit equations, i.e., the known pressure is expressed as a function of the unknown density. Now we are ready to plot the different equations of state and label the plots. Notice that `Melt_EOS.P` is returned in units of Pa. 

First, plot the various EOS for peridotites.  

> \#Plot pressure (in GPa) vs density for peridotite melts  
> plt.figure(1)  
> plt.plot(Peridotite_GS07.Melt_EOS.P/1.0e9,Peridotite_GS07.Melt_EOS.rho,'-r')  
> plt.plot(Peridotite_OM01.Melt_EOS.P/1.0e9,Peridotite_OM01.Melt_EOS.rho,'-b')  
> plt.plot(Peridotite_CO2.Melt_EOS.P/1.0e9,Peridotite_CO2.Melt_EOS.rho,'-g')  
> plt.legend(['GS07','OM01','Ghosh07 CO2'],loc=4)  
> plt.xlabel('Pressure (GPa)')  
> plt.ylabel('Density (kg/m3)')  
> plt.title('Peridotite melt EOS')  
The plot should look like:

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_1_tutorial2.png]]
Next plot the EOS for basaltic melts.

> \#plot pressure (in GPa) vs density for MORB  
> plt.figure(2)  
> plt.plot(MORB_GS07.Melt_EOS.P/1.0e9,MORB_GS07.Melt_EOS.rho,'-r')  
> plt.plot(MORB_OM01.Melt_EOS.P/1.0e9,MORB_OM01.Melt_EOS.rho,'-b')  
> plt.legend(['GS07','OM01'],loc=4)  
> plt.xlabel('Pressure (GPa)')  
> plt.ylabel('Density (kg/m3)')  
> plt.title('MORB EOS')  
> plt.show()  

The second plot should look like:

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_2_tutorial2.png]]