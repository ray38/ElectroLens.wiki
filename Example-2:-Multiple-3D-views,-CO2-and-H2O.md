## Data

* All the example data and example test files are [here](https://github.com/ray38/ElectroLens-Examples)

clone the repo anywhere, just make sure you are loading the correct file


the two data files are "[PATH TO EXAMPLE]/Examples/data/CO2_B3LYP_0_0_0_all_descriptors.csv" and "[PATH TO EXAMPLE]/Examples/data/H2O_B3LYP_0_0_0_all_descriptors.csv" for CO2 and H2O, respectively. Both of the have the same structure
```
x,y,z,rho,gamma,epxc,ad0p2,deriv1,deriv2
-5.0,-5.0,-5.0,2.26e-07,0.0,-8e-09,9e-09,9e-09,9e-09
-5.0,-5.0,-4.9,2.4e-07,0.0,-8e-09,9e-09,9e-09,9e-09
......
```
same as that of C6H6 in previous example

## View Setup file
The view setup file is "[PATH TO EXAMPLE]/Examples/view_setup_example2.json".
The only difference in the setup file is that there are multiple objects in the "views" list

* Please make sure you add the path to the example folder to "dataFilename"

```
{
	"views": [
		{
			"viewType": "3DView",
			"moleculeName": "CO2",
			"dataFilename": "[PATH TO EXAMPLE]/Examples/data/CO2_B3LYP_0_0_0_all_descriptors.csv",
			"gridSpacing": {"x":0.1,"y":0.1,"z":0.1},
			"systemDimension": {"x":[-5,4.9],"y":[-5,4.9],"z":[-5,4.9]}
		},
		{
			"viewType": "3DView",
			"moleculeName": "H2O",
			"dataFilename": "[PATH TO EXAMPLE]/Examples/data/H2O_B3LYP_0_0_0_all_descriptors.csv",
			"gridSpacing": {"x":0.1,"y":0.1,"z":0.1},
			"systemDimension": {"x":[-5,4.9],"y":[-5,4.9],"z":[-5,4.9]}
		}
	],

	"plotSetup" : {
		"propertyList": ["rho","gamma","epxc","deriv1","deriv2"],
		"pointcloudDensity": "rho",
		"densityCutoff": 1e-3
	}
}
```


## View
after loading the setup file, you should see
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_2_1.JPG)


## Things you could try
* Fullscreen the active view, by clicking the fullscreen botton, or simply press 'f'
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_2_2.JPG)
