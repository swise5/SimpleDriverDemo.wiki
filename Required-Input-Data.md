A number of data files must be provided to populate the model. In particular, these include the following:

* **buildings** (polygons or points)
* **depots** (polygons or points) - each geometry must have attribute "loadbays", an integer giving the maximum number of vehicles which may be loading at the same time
* **parking locations** (polygons or points) - each geometry must have attribute "parkingspace", the integer number of parking spaces associated with this location
* **roads** (lines)

At the moment, these must be given as shapefiles. These files must be projected in an equal area fashion - that is, so that the **units of the projection are meters** rather than degrees. Examples of appropriate projections include the British National Grid (OSGB 1936 or EPSG:27700) or UTM projections.

The framing of the map within the visualisation can be set within the SimpleDriver function `start()`, or else will be set based on the building layer.

The following image gives an overview of the dataset, while the second shows the parking spaces.

![Example map of a target area](https://user-images.githubusercontent.com/1005676/64788941-60936480-d56b-11e9-8506-c34d8868443b.png)

![Example map of a smaller section of the target area](https://user-images.githubusercontent.com/1005676/64789491-5d4ca880-d56c-11e9-8a8d-2d7823caddb4.png)

## Future Work

In future versions, the road types will vary in order to allow multimodal path planning including ways which are accessible only for bicycles, pedestrians, etc.