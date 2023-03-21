This page documents how to set up the web interface as well as the main purpose of its parts.

# Setup
## Requirements
To run the web map, you will need to have a python development environment set up at minimum, as this is what the back end (flask) runs on.

If you need assistance doing this, there are a few different guides [here](https://docs.python.org/3/using/index.html)

## Packages to include
You will need to install two packages into your python environment if you have not already in order to run the web map. These packages are: <br />
- Flask <br />
- requests <br />

Installing these packages should be as simple as running both of these prompts in your python terminal <br />
`pip install Flask` <br />
and <br />
`pip install requests` <br />

If you are not sure if you have pip available to you, or you are not sure how to install packages in general, you can check about guidelines to installing packages onto python [here](https://packaging.python.org/en/latest/tutorials/installing-packages/)

## Running the flask server
In order to run the flask server, you can simply use the command `flask run` in your project directory.

## Extra Documentation
Flask docs: https://flask.palletsprojects.com/en/2.2.x/ <br />
Leaflet docs: https://leafletjs.com/reference.html

# Front end
The front end of the web map is a webpage built to make the toolboxes built for this project readily available online.

It features a large map on the right, and on the left a series of options to select the toolbox to use, location information, and extra hazard information to include when calculating routes.

![image](https://user-images.githubusercontent.com/35312864/226761720-e843db3f-48f2-48fa-8a72-6f6cb7f071b7.png)

## Leaflet
The map shown on the webpage is displayed with leaflet, a flexible API that is built (in this case) to be able to overlay points and custom JSON data onto the world map.

The documentation for Leaflet can be found [here](https://leafletjs.com/reference.html)

# Back end
