This script calculates and compares the reduction in
 Vp and Vs for different melt geometries. This is an example
 of advanced usage of MuMaP_fwd. The source code for this tutorial is [demo5.py](https://github.com/sashgeophysics/MuMap_fwd/blob/master/demo5.py).  


> \# Copyright Saswata Hier-Majumder, 2017
> from mumap_fwd import *
> from matplotlib import rc

The first figure compares the effect of melt volume fraction and dihedral angles on contiguity. This can be done by passing arrays of either parameters for a constant value of the other to an object of type poroelasticity.  

> plt.rc('text', usetex=True)  
> \# Figure 1 contiguity for different dihedral angles  
> plt.figure(1)  
> \#Contiguity as function of melt fraction  

Here, we use the von Bargen and Waff model for contiguity, which is default. To evaluate the contiguity, just call the function set_contiguity without any arguments. We do that below for two different values of the dihedral angle, and a range of melt volume fractions.  

> Rock1=Poroelasticity(theta=5.0,phi=np.linspace(0.0,0.15))  
> Rock1.set_contiguity()  
> Rock2=Poroelasticity(theta=40.0,phi=np.linspace(0.0,0.15))  
> Rock2.set_contiguity()  

Plot the contiguity for these two dihedral angles and do some touch-ups.

> plt.subplot(2,1,1)  
> plt.plot(Rock2.meltfrac,Rock2.Contiguity,'-b',linewidth=4)  
> plt.plot(Rock1.meltfrac,Rock1.Contiguity,'-r', linewidth=4)  
> ...  

Next, we create two objects for a range of dihedral angles for two values of melt volume fractions. As above, the von Bargen and Waff (1986) model is used to calculate contiguity as a function of the dihedral angle.  
 
> Rock1=Poroelasticity(theta=np.linspace(5.0,40.0),phi=0.01)  
> Rock1.set_contiguity()  
> Rock2=Poroelasticity(theta=np.linspace(5.0,40.0),phi=0.1)  
> Rock2.set_contiguity()  

Plot contiguity as a function of dihedral angle.  

> plt.subplot(2,1,2)  
> plt.plot(Rock1.theta,Rock1.Contiguity,'-b', linewidth=4)  
> plt.plot(Rock2.theta,Rock2.Contiguity,'-r',linewidth=4)  

Create Labels and axis titles. The plot should look like the following:  

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_1_tutorial5.png]]  

In the next figure, we use the tube functions to calculate the elastic parameters. For brevity, we only show the plots of Vs and Vp.  

> plt.figure(2)  
> #velocity as function of melt fraction  
> Rock1=Poroelasticity(theta=5.0,phi=np.linspace(1.0e-3,0.1))  
> Rock1.set_contiguity()  

To calculate the elastic parameters, we call the function tube  

> Rock1.tube()  

Now repeat the same calculations for a higher dihedral angle  

> Rock2=Poroelasticity(theta=40.0,phi=np.linspace(1.0e-3,0.1))  
> Rock2.set_contiguity()  
> Rock2.tube()  

Plot the normalized seismic velocities as a function of melt volume fractions. To make similar plots of normalized bulk and shear moduli, call Rock1.K_over_K0 and Rock1.G_over_G0.  


> plt.subplot(2,1,1)  
> plt.plot(Rock2.meltfrac,Rock2.vs_over_v0,'-b',linewidth=4)  
> plt.plot(Rock1.meltfrac,Rock1.vs_over_v0,'-r', linewidth=4)  
> plt.plot(Rock2.meltfrac,Rock2.vp_over_v0,'--b',linewidth=4)  
> plt.plot(Rock1.meltfrac,Rock1.vp_over_v0,'--r', linewidth=4)  

Create labels for the plots. Next, create two objects with an array of dihedral angle values for two fixed values of melt volume fraction.  

> Rock1=Poroelasticity(theta=np.linspace(5.0,40.0),phi=0.01)  
> Rock1.set_contiguity()  
> Rock1.tube()  
> Rock2=Poroelasticity(theta=np.linspace(5.0,40.0),phi=0.1)  
> Rock2.set_contiguity()  
> Rock2.tube()  

Create the plots  

> plt.subplot(2,1,2)  
> plt.plot(Rock1.theta,Rock1.vs_over_v0,'-b', linewidth=4)  
> plt.plot(Rock2.theta,Rock2.vs_over_v0,'-r',linewidth=4)  
> plt.plot(Rock1.theta,Rock1.vp_over_v0,'--b', linewidth=4)  
> plt.plot(Rock2.theta,Rock2.vp_over_v0,'--r',linewidth=4)  
> ...  

Create annotations and axis labels for the plots. The finished plot should look like this

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_2_tutorial5.png]]  

Finally, we compare wave speed reduction for both Vs and Vp using tubes and melt films. The process is similar to above, but instead of tubes, we just call the function film, and pass the aspect ratio as an argument.In the first case, we use an aspect ratio of 0.1.  

> plt.figure(3)  
> Rock2=Poroelasticity(theta=5.0,phi=np.linspace(1.0e-3,0.1))  
> Rock2.film(aspect=0.1)  
> plt.plot(Rock2.meltfrac,Rock2.vp_over_v0,'-.b', linewidth=4)  
> plt.plot(Rock2.meltfrac,Rock2.vs_over_v0,'-.r', linewidth=4)  

Next, calculate the velocity reduction for a model of tubes with a dihedral angle of 20.  

> Rock1=Poroelasticity(theta=20.0,phi=np.linspace(1.0e-3,0.1))  
> Rock1.set_contiguity()  
> Rock1.tube()  
> plt.plot(Rock1.meltfrac,Rock1.vp_over_v0,'-b', linewidth=4)  
> plt.plot(Rock1.meltfrac,Rock1.vs_over_v0,'-r', linewidth=4)  

Finally, recalculate the velocity reduction for melt films with an aspect ratio of 0.01 and plot the values  

> Rock2.film(aspect=0.01)  
> plt.plot(Rock2.meltfrac,Rock2.vp_over_v0,'--b', linewidth=4)  
> plt.plot(Rock2.meltfrac,Rock2.vs_over_v0,'--r', linewidth=4)  

Create annotations and show the plot  

> plt.show()  

The plot should look like the following figure

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_3_tutorial5.png]]

Print out some values at constant melt fractions for comparison between the different models

> `=================================================================`  
> `Bulk and shear Moduli of solid (GPa:) 130.652620353 67.7113793745`  
> `Bulk Modulus of Melt (GPa): 39.9759954306`  
> `Density of solid and melt (kg/m^3): 3376.87920264 3000.0`  
> `=================================================================`  
> `===================================================================`  
> `For a dihedral angle and melt fraction of 5.0 0.01`  
> `Vs/V0 and VP/V0 are: 0.963181397387 0.97949262377`  
> `===================================================================`  
> `For a dihedral angle and melt fraction of 40.0 0.01`  
> `Vs/V0 and VP/V0 are: 0.977922623834 0.985910122156`  
> `===================================================================`  
> `===================================================================`  
> `For a dihedral angle and melt fraction of 20.0 0.01`  
> `Vs/V0 and VP/V0 are: 0.971017471259 0.982837471477`  
> `===================================================================`  
> `For a film aspect ratio and melt fraction of 0.1 0.01`  
> `Vs/V0 and VP/V0 are: 0.986091743571 0.98981004531`  
> `===================================================================`  
> `===================================================================`  
> `For a film aspect ratio and melt fraction of 0.01 0.01`  
> `Vs/V0 and VP/V0 are: 0.904539910984 0.95587341922`  
> `===================================================================`  
