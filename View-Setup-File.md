## Structure
The setup file is a json file of a JS object.
It has two keys: views and plotSetup

"views" is a list of objects that specify the type and other important parameters of views. Each view could be of the type "3Dview" or "2DHeatmap".

"plotSetup" is an object that contains the hyper-parameters, "propertyList", "pointcloudDensity" and "densityCutoff".

Here is an example:
```
{
	"views": [
		{
			"viewType": "3DView",
			"moleculeName": "C6H6",
			"dataFilename": "Examples/data/C6H6_B3LYP_0_0_0_all_descriptors.csv",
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

## views
### 3DView
for each 3D view the user would need to specify 5 things
* viewType: must be "3DView"
* moleculeName: name of the system
* dataFilename: path to the data file that needs to be visualized
* gridSpacing: grid spacing in each dimension
* systemDimension: upper and lower bound of the system

### 2DHeatmap
for each 2D heatmap the user would also need to specify 5 things
* viewType: must be "2DHeatmap"
* plotX: property on the x axis
* plotY: property on the y axis
* plotXTransform: transformation of x
* plotYTransform: transformation of y

there are currently 3 possible transformations:
 1. linear: no transformation
 2. log10: log 10 of the data
 3. log10(-1*): basically log10(-1*x), comes handy when viewing energy density

## plotSetup
there are 3 hyper parameters needed to be specified

* **propertyList**:       list of columns or properties you would like to visualize. columns not listed will be ignored when ElectroLens loading the data file.

* **pointcloudDensity**:  the name of the density column. the density of points of the pointclound at each point in space will base on this column or property

* **densityCutoff**:      in consideration of performance, rows with density below this cutoff will be ignored 
