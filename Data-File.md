Data file refers to the electronic environment data file that contains all the information of a system you would like to visualize.
Note that ElectroLens assume the data points are on a uniform 3D grid, but the grid spacing of different dimensions are not required to be the same 

Currently ElectroLens supports only .csv files

A good example of the data file is: `./Examples/data/C6H6_B3LYP_0_0_0_all_descriptors.csv`

```
x,y,z,rho,gamma,epxc,ad0p2,deriv1,deriv2
-5.0,-5.0,-5.0,4.103e-06,0.0,-2.07e-07,1.72e-07,1.72e-07,1.72e-07
-5.0,-5.0,-4.9,4.689e-06,0.0,-2.42e-07,1.81e-07,1.81e-07,1.81e-07
-5.0,-5.0,-4.8,5.362e-06,0.0,-2.83e-07,2.06e-07,2.06e-07,2.06e-07
......
```

* Please make sure the file is correct without missing entries