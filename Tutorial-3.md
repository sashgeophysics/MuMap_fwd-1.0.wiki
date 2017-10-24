In this tutorial, we will use the functions of the class poroelasticity to calculate the reduction in shear and P wave speeds for different types of melt geometries. The source code for this tutorial is [demo3.py](https://github.com/sashgeophysics/MuMap_fwd/blob/master/demo3.py).  

First the license block and imports:

>  \# This script calculates the reduction in Vp and Vs due   
>  \# to melt film inclusions. Three different values  
>  \# of melt inclusion aspect ratio are used for comparison  
>  \# Copyright Saswata Hier-Majumder, 2017  
>  from mumap_fwd import*  
>  import matplotlib.pylab as plt  

First we create an instance of the object Poroelasticity, containing a variable melt volume fraction. Notice that some of the contiguity models can produce imaginary values for a zero melt fraction. We suggest using a small volume fraction as a proxy to zero.

> \#Create an object of class poroelasticity  
> phi=np.linspace(1.0e-3,0.15)  
> Basalt=Poroelasticity(phi=phi)  

We don't set the dihedral angle in this case and let it take the default value. Since this tutorial doesn't use melt tube geometry so it doesn't really matter.

> \# The above statement assumes a default dihedral angle of 20.   
> \# To change the dihedral angle to, say, X,  replace the call above by   
> \# Basalt=Poroelasticity(theta=X, phi=phi1)   
> \# Notice that the WHM12 model is insensitive to dihedral angle  
 
Set the melt density, this will be needed, along with the physical properties of the solid for the calculations. Here, we just take the default values for solid. See the definition of the class for default values of the physical parameters of the solid and how to change them.  

> \#Define the highest density of the melt for EOS calculations  
> Basalt.Melt=Melt(rho=3200.0)  

Now we just need to call the function film with different values of melt film aspect ratios to calculate the velocity reductions. We can use the same object over and over to rewrite the values. This is done in the next series of function calls. The results of `V_s/V_0` are plotted before making the next call.
> \#Calculate the seismic signature for melt films of different aspect ratios  
> \#First plot vs/v0  
> Basalt.film(aspect=0.1)  
> plt.plot(Basalt.meltfrac,Basalt.vs_over_v0,'-r')  
> Basalt.film(aspect=0.01)  
> plt.plot(Basalt.meltfrac,Basalt.vs_over_v0,'-b')  
> Basalt.film(aspect=0.001)  
> plt.plot(Basalt.meltfrac,Basalt.vs_over_v0,'-g')  
> plt.legend(['0.1','0.01','0.001'],loc=3)  

Next we repeat the same process to calculate and plot `V_P/V_0`. The plots could be made during the earlier calls also.  

> \#Vp/v0  
> Basalt.film(aspect=0.1)  
> plt.plot(Basalt.meltfrac,Basalt.vp_over_v0,'--r')  
> Basalt.film(aspect=0.01)  
> plt.plot(Basalt.meltfrac,Basalt.vp_over_v0,'--b')  
> Basalt.film(aspect=0.001)  
> plt.plot(Basalt.meltfrac,Basalt.vp_over_v0,'--g')  
> plt.xlabel('Melt fraction')  
> plt.ylabel('V/v0')  
> plt.title('Vs/V0 and Vp/V0for melt films of different aspect ratios')  
> plt.show()  
The resulting plot should look like
[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_1_tutorial3.png]]
