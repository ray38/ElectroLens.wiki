## Data

* All the example data and example test files are [here](https://github.com/ray38/ElectroLens-Examples)

clone the repo anywhere, just make sure you are loading the correct file.

the sample data is "[PATH TO EXAMPLE]/Examples/data/C6H6_B3LYP_0_0_0_all_descriptors.csv", which has the following format:
```
x,y,z,rho,gamma,epxc,ad0p2,deriv1,deriv2
-5.0,-5.0,-5.0,4.103e-06,0.0,-2.07e-07,1.72e-07,1.72e-07,1.72e-07
-5.0,-5.0,-4.9,4.689e-06,0.0,-2.42e-07,1.81e-07,1.81e-07,1.81e-07
-5.0,-5.0,-4.8,5.362e-06,0.0,-2.83e-07,2.06e-07,2.06e-07,2.06e-07
......
```
where x,y,z are the coordinates, rho is electronic density, epxc is energy density, deriv1, deriv2 are the 1st and 2nd derivative, and ad0p2 is a redundant descriptor.
it's a 10A * 10A * 10A system with 0.1A grid spacing in each dimension. Therefore there are 1,000,000 rows in total.

Note that x, y, z and a density column are essential for a data file

## View Setup File 
The view setup file is "[PATH TO EXAMPLE]/Examples/view_setup_C6H6.json"
the setup is basically an object with two keys, "view" and "plotSetup": 

* Please make sure you add the path to the example folder to "dataFilename"

```
{
	"views": [
		{
			"viewType": "3DView",
			"moleculeName": "C6H6",
			"dataFilename": "[PATH TO EXAMPLE]/Examples/data/C6H6_B3LYP_0_0_0_all_descriptors.csv",
			"gridSpacing": {"x":0.1,"y":0.1,"z":0.1},
			"systemDimension": {"x":[-5,4.9],"y":[-5,4.9],"z":[-5,4.9]}
		}
	],
	"plotSetup" : {
		"propertyList": ["rho","gamma","epxc","deriv1","deriv2"],
		"pointcloudDensity": "rho",
		"densityCutoff": 1e-5
	}
}
``` 

"views" is a list of objects that describe each view. 
since we would like a single 3D view, the list has only one object.
Note that the 5 entries "viewType", "moleculeName", "dataFilename", "gridSpacing" and "systemDimension" are essential to specify a 3D view.

"plotSetup" is an object specifing the hyper-parameters of the plots.
Since we are not interested in descriptor "ad0p2", we can simply not include that in "propertyList"

## View
open ElectroLens, click the button "Choose File", and load the view setup file.
after couple seconds, you should see this
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_1_1.JPG)
Now you can plan with the options and customize your view!

## Things you ckould try
* Change the property base for color coding
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_1_2.JPG)
* Change the color scheme 
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_1_3.JPG)
* Play with the point cloud setup
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_1_4.JPG)
* Animate
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_1_5.JPG)
try it yourself for the effect!
* turn on Periodic Boundary Conditions (PBC)
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_1_6.JPG)


