# Accessing the toolbox

After opening the project file, navigate to the View pane and click the catalog button.

<kbd><img src="https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/leechans/images/1.JPG" width="500"></kbd>

Then, navigate to the RouteAPI Python Toolbox to access the Closest Facilities Toolbox script.

<kbd><img src="https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/leechans/images/2.JPG" width="500"></kbd>

API Documentation: [Closest facility routing API](https://developers.arcgis.com/documentation/mapping-apis-and-services/routing/closest-facility-routing/)
# Running the toolbox

The script requires five parameters, with the first and third being the most crucial for achieving the desired output and accuracy.             
<kbd> <img src= "https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/main/pictures/5.png" width="200"></kbd>

## Incidents
Refers to the starting points on the map when looking for closest facilities to route to.

## Facilities
Refers to the list of destinations that the route will consider as a potential 'closest' facility from the given incidents.

Both of the above parameters are in the forms of feature layers. What are feature layers?
A feature layer is a layer containing a grouping of similar features and their associated properties. Feature layers are how ArcGIS Pro represents feature classes. They are the most commonly used layer type. Feature layers can use data from any source that provides point, polyline, polygon, multipoint, or multipatch vector feature data. Often these are feature classes contained in a geodatabase, but many others exist, including shapefiles and online feature services (the data source for web feature layer).

<kbd><img src="https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/leechans/images/4.JPG" width="500"></kbd>

## Filter
While filter is depending on incidents, it can query those incidents based on the attributes of the data.

## Map
The map that the script will use and refer to throughout the duration of the script run. Usually this will just be the current map.

## Output Layer Name
The name of the layer that the result from the toolbox run will be written to.

##View Details
When the tool is running, click on View Details to view the tool's progress and use this to debug if needed.
[image](https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/main/pictures/7.png)
<kbd> <img src= "https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/main/pictures/7.png" width="200"></kbd>

# Result

To get the result on the map, after running the toolbox, check the new layer that we just created, in this case, check "demo".
<kbd> <img src= "https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/main/pictures/6.png" width="200"></kbd>
