This page documents how to set up the web interface as well as the main purpose of it's parts.

# Setup
## Requirements
To run the web map, you will need to have a python development environment set up at minimum, as this is what the back end (flask) runs on.

If you need assistance doing this, there are a few different guides [here](https://docs.python.org/3/using/index.html)

## Packages to include


# Front end
The front end of the web map is a webpage built to make the toolboxes built for this project readily available online.

It features a large map on the right, and on the left a series of options to select the toolbox to use, location information, and extra hazard information to include when calculating routes.

![image](https://user-images.githubusercontent.com/35312864/226749326-82e2ce03-cada-46a0-9e11-1d74cd9c2c8e.png)

## Leaflet
The map shown on the webpage is displayed with leaflet, a flexible API that is built (in this case) to be able to overlay points and custom JSON data onto the world map.

The documentation for Leaflet can be found [here](https://leafletjs.com/reference.html)

# Back end
