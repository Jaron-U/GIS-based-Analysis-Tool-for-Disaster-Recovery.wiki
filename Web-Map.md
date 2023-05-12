This page documents how to set up the web interface as well as the main purpose of its parts.

# Setup
## Requirements
To run the web map, you will need to have a python development environment set up at minimum, as this is what the back end (flask) runs on.
Use this command for installing the requirement. The requirements.txt has provided in the repo 
```
$ pip install -r requirements.txt
```

If you need assistance doing this, there are a few different guides [here](https://docs.python.org/3/using/index.html)

## Packages to include (optional)
You will need to install two packages into your python environment if you have not already in order to run the web map. These packages are: <br />
- Flask <br />
- requests <br />

Installing these packages should be as simple as running both of these prompts in your python terminal <br />
`pip install Flask` <br />
and <br />
`pip install requests` <br />

If you are not sure if you have pip available to you, or you are not sure how to install packages in general, you can check about guidelines to installing packages onto python [here](https://packaging.python.org/en/latest/tutorials/installing-packages/)

## Running the flask server
In order to run the flask server, you can simply use the command 
```
flask run
```
Now this app is running on https://127.0.0.1:5000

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
## Structure
This is the System Topology of this App:

![image](https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/blob/main/static/images/Capstone_Diagram.jpg) 

Backend acts as a relay station to send the content from Toolbox and ORS to the front-end. It also takes user input and sends it to Toolbox and ORS to get the information the user needs.

## Interaction with front-end
Use the fetch method in JavaScript to pass and receive data with the backend. The data format is all JSON type. 
```javascript
fetch('/route-to-place', {
                method: 'POST',
                body: JSON.stringify(input_data),
                headers: {
                        'Content-Type': 'application/json'
                }
        })
        .then(response => response.json())
        .then(data => {
                console.log('Success:', data);
                L.geoJSON(data).addTo(map);
        })
```

In some cases where the backend can't get the data, the backend will also send some error codes to the frontend to inform the frontend of the cause of the error.
```javascript
        .catch((error) => {
                console.error('Error:', error);
        });
```

## Calling the API 
Two different types of services are provided in the application interface are:
- Directions to place
- Directions to a facility

The code will call the ORS (Open Routes Service) API when the user selects directions to place. 

The code will call the ArcGIS Route API when the user selects adirections to facility.

### OpenRoutes Service
OpenRoutes Service office site: https://openrouteservice.org/ 

This is an open source API.

The backend will provide the API with the coordinates of two points and a JSON file with polygon information.  
Then the backend can get a reply with the route information from ORS

### ArcGIS Route API
This is an API created by our group through the use of [ArcGIS Pro](https://pro.arcgis.com/en/pro-app/latest/get-started/get-started.htm). 

It is still in the development progress. Discover more here: [ArcGIS Route](https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery/wiki/Route-Analysis-Toolbox) 