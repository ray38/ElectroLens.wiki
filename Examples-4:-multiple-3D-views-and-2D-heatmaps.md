## Data

* All the example data and example test files are [here](https://github.com/ray38/ElectroLens-Examples)

clone the repo anywhere, just make sure you are loading the correct file


As in example 2, we are using CO2 and H2O as the sample systems.

The data files are "[PATH TO EXAMPLE]/Examples/data/CO2_B3LYP_0_0_0_all_descriptors.csv" and "[PATH TO EXAMPLE]/Examples/data/H2O_B3LYP_0_0_0_all_descriptors.csv"


## View Setup File
Simply adding more object to the "views" list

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
		},
		{
			"viewType": "2DHeatmap",
			"plotX": "gamma",
			"plotY": "epxc",
			"plotXTransform": "linear",
			"plotYTransform": "linear"
		},
		{
			"viewType": "2DHeatmap",
			"plotX": "rho",
			"plotY": "epxc",
			"plotXTransform": "linear",
			"plotYTransform": "linear"
		},				
		{
			"viewType": "2DHeatmap",
			"plotX": "gamma",
			"plotY": "epxc",
			"plotXTransform": "linear",
			"plotYTransform": "neglog10"
		},
		{
			"viewType": "2DHeatmap",
			"plotX": "rho",
			"plotY": "epxc",
			"plotXTransform": "log10",
			"plotYTransform": "neglog10"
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
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_4_1.JPG)