This first tutorial outlines a few simple functions of MuMaP_fwd, comparison between contiguity, the fractional area of grain-grain contact between 3 different models. The python file for this tutorial is [demo1.py](https://github.com/sashgeophysics/MuMap_fwd/blob/master/demo1.py).  To run the code simply type the following command on your python terminal.  

> python demo1.py  

The rest of the page explains the content of this file.   

This is the header. Besides importing mumap_fwd, we also need to import matplotlib.pylab for the plots.  

> \# This script compares the plots of contiguity  
> \# as a function of melt fraction, for 3 different  
> \# formulations.  
> \# Copyright Saswata Hier-Majumder, 2017  
> from mumap_fwd import *
> import matplotlib.pylab as plt 

Create an array containing values of melt volume fraction.  
> phi1=np.linspace(1.0e-3,0.15)

Next, create an instance of the `poroelasticity` object, with this array value of melt fraction.  

> Basalt=Poroelasticity(phi=phi1)
> \# The above statement assumes a default dihedral angle of 20.
> \# To change the dihedral angle to, say, 15,  replace the call above by
> \# Basalt=Poroelasticity(theta=15.0, phi=phi1)
> \# Notice that the WHM12 model is insensitive to dihedral angle  

Now we are ready to make the plots  
> plt.figure=1 

First, we calculate the contiguity from the model of von Bargen and Waff (1986). This is the default action, so no argument needs to be passed to the function `set_contiguity`

> \#Calculate contiguity from von Bargen and Waff, 1986 (default option)
> Basalt.set_contiguity()
> plt.plot(Basalt.meltfrac,Basalt.Contiguity,'-r')

Next, we calculate contiguity using the model of Wimert and Hier-Majumder (2012), and plot it as a function of melt fraction  

> \#Calculate contiguity from Wimert and Hier-Majumder, 2012
> Basalt.set_contiguity(contiguity_model=2)
> plt.plot(Basalt.meltfrac,Basalt.Contiguity,'-b')

Next, calculate contiguity using the 2D model of Hier-Majumder et al. (2006)  

> \#Calculate contiguity from Hier-Majumder et al. (2006)
> Basalt.set_contiguity(contiguity_model=3)
> plt.plot(Basalt.meltfrac,Basalt.Contiguity,'-g')

Now, add the legend and axis labels and show the plot  

> plt.legend(['VBW86','WHM12','HMRB06'])  
> plt.xlabel('Melt fraction')  
> plt.ylabel('Contiguity')  
> plt.show()  

The plot should look like this  

[[https://github.com/sashgeophysics/MuMap_fwd/blob/docs/figure_1.png]]










