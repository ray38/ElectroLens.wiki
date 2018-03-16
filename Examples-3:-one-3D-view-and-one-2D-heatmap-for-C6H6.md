## Data

* All the example data and example test files are [here](https://github.com/ray38/ElectroLens-Examples)

clone the repo anywhere, just make sure you are loading the correct file

Again we are using Benzene as the sample system. The data file is: "[PATH TO EXAMPLE]/Examples/data/C6H6_B3LYP_0_0_0_all_descriptors.csv"

## View Setup File
For view setup, the only difference between the setup file of this example than that of example 1 is that we are adding a `2DHeatmap` entry to the `views` list, as shown below:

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
		},
		{
			"viewType": "2DHeatmap",
			"plotX": "gamma",
			"plotY": "epxc",
			"plotXTransform": "linear",
			"plotYTransform": "linear"
		}
	],

	"plotSetup" : {
		"propertyList": ["rho","gamma","epxc","deriv1","deriv2"],
		"pointcloudDensity": "rho",
		"densityCutoff": 1e-5
	}
}
```
Note that for 2D heatmaps, we must define the values of x and y, and their corresponding transformation. "linear" here means not transformation applied. But you will be able to change all these on the fly.


## View
after loading the setup file, you should see
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_3_1.JPG)

## Things you could try:
* Selecting points on the Heatmap, and see the corresponding points in the 3D view
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_3_2.JPG)

* Change the X, Y axis and the resolution of the heatmap
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_3_3.JPG)
Note that you need to click the "replotHeatmap" button for the changes to take place

* Adding new 2D plots on the fly (simply press "+" on the keyboard)
![](https://github.com/ray38/ElectroLens/blob/master/screenshots/example_3_4.JPG)