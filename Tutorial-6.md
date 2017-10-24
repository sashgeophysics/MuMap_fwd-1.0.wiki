This tutorial shows another advanced usage of MuMap_fwd, to calculate the effect of a melting zone on the seismic profile. The seismic profiles are created from the data of [Xu et al. (2008)](http://www.sciencedirect.com/science/article/pii/S0012821X08005281?via%3Dihub), for a bulk solid composition containing 40% basaltic components, for mantle potential temperatures of 1000K and 1200K.  The data is contained in the files [LAB1000X04.dat](https://github.com/sashgeophysics/MuMap_fwd/blob/master/LAB1000X04.dat) and [LAB1200X04.dat](https://github.com/sashgeophysics/MuMap_fwd/blob/master/LAB1200X04.dat). Although these files are saved as ascii .dat files, other formats, such as .csv or .txt are also acceptable. The source code for this tutorial is [demo6.py](https://github.com/sashgeophysics/MuMap_fwd/blob/master/demo6.py).  

First, read in the data  

> from mumap_fwd import *  
> from matplotlib import rc    
> \# Read the data from file  
> \# The column contents are, from left to right  
> \# Pressure (GPa), Depth (km), Temperature (K),Density (g/cm^3),\  
> \#    Basalt fraction, Vs(km/s), Vp(km/s), Entropy(J/g.K)  
> dat1000=np.genfromtxt('LAB1000X04.dat')  
> dat1200=np.genfromtxt('LAB1200X04.dat')  
> depth=dat1000[:,1]*1.0e3  

For the calculations, we also need to know the elastic moduli. Use the Velocity_to_Moduli function of MuMaP_fwd to obtain these values  


> [G1000,K1000,nu1000]=Velocity_to_Moduli(dat1000[:,5]*1.0e3,\  
>                                         dat1000[:,6]*1.0e3,dat1000[:,3]*1.0e3)  
> [G1200,K1200,nu1200]=Velocity_to_Moduli(dat1200[:,5]*1.0e3,\  
>                                         dat1200[:,6]*1.0e3,dat1200[:,3]*1.0e3)  

Next, we want to insert a partially molten zone, containing 1 vol% melt between depths of 60 to 80 km. The rest of the zone contains no melt. Since some of the functions return imaginary values of contiguity at zero melt fraction, we assign a very small value of melt fraction, 0.01 vol% for the rest of the depth range. This is done using the where construct of numpy  

> phi=0.0*depth+1.0e-4 \# Create an array with zero melt fraction  
> ind=np.where((depth >= 60.0e3) & (depth < 80.0e3))  
> phi[ind]=0.01  

Next, we create two instantiations of poroelasticity using the synthetic melt profile just created. These two instantiations correspond to two different melt geometries, tubes and films 

> Rock1=Poroelasticity(theta=20.0,phi=phi)  
> Rock2=Poroelasticity(phi=phi)  

Next we assign the physical properties of the solid at each depth. Since we will override the default elastic properties calculated by the PREM model, we assign the values for the solids directly  

> Rock1.Solid.K=K1000  
> Rock1.Solid.G=G1000  
> Rock1.Solid.rho=dat1000[:,3]*1.0e3  
> Rock1.Solid.Depth=depth  
> Rock1.Solid.nu=nu1000  

Get the physical properties of the melt using the Vinet EOS from Guillot and Sator (2007)  

>Rock1.Melt.Melt_EOS.Vinet()  

Since the physical properties of the solid and melt phases do not depend on the melt geometry, we can simply copy the objects Solid and Melt from Rock1 to Rock2. then we calculate the seismic properties by invoking functions tube and film. Notice that we only show the calculation of melt-induced velocity reduction for a potential temperature of 1000K.       

> Rock2.Solid=Rock1.Solid  
> Rock2.Melt=Rock1.Melt  
> Rock1.set_contiguity()  
> Rock1.tube()  
> Rock2.film(aspect=0.01)  

Before we proceed to make the plots, we need to pay attention to one more conversion. The functions tube and film return normalized values of S and P wave speeds. To obtain the dimensional values of the reduced wave speeds, these need to be multiplied by the VS and VP within the solid at each depth. This can be done directly during the plot commands.

> plt.plot(Rock2.vs_over_v0*dat1000[:,5],dat1000[:,1],'-g',linewidth=4)  
> plt.plot(Rock1.vs_over_v0*dat1000[:,5],dat1000[:,1],'-k',linewidth=4)  
> plt.legend([r'Film ($\alpha$=0.01)',r"Tube $\theta = 20^\mathrm{o}$"],loc=4)  

Also, plot the actual Vs profile for both temperatures from the data files to compare  

> plt.plot(dat1200[:,5],dat1200[:,1],'-r',linewidth=4)  
> plt.plot(dat1000[:,5],dat1000[:,1],'-b',linewidth=4)  

Now do the same for the Vp profile  

> plt.plot(Rock2.vp_over_v0*dat1000[:,6],dat1000[:,1],'-g',linewidth=4)  
> plt.plot(Rock1.vp_over_v0*dat1000[:,6],dat1000[:,1],'-k',linewidth=4)  
> plt.plot(dat1000[:,6],dat1000[:,1],'--b',linewidth=4)  
> plt.plot(dat1200[:,6],dat1200[:,1],'--r',linewidth=4)  

Set the limit so that depth increases vertically  

> plt.ylim(160.0,0.0)  

The resulting figure should look like the following  

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_1_tutorial6.png]]

The second plot compares the shear and bulk moduli for the melted and unmelted profiles

> plt.figure(2)  
> plt.plot(G1000/1.0e9,depth/1.0e3,'-b',linewidth=4)  
> plt.plot(G1200/1.0e9,depth/1.0e3,'-r',linewidth=4)  
> plt.plot(K1000/1.0e9,depth/1.0e3,'--b',linewidth=4)    
> plt.plot(K1200/1.0e9,depth/1.0e3,'--r',linewidth=4)  

Finally, show the plots  

>plt.show()  

The second plot should look like the following


[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_2_tutorial6.png]]