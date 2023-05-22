
# Overview
This guide documents how we deployed an instance of the Open-Routing Service (which we used for routing computation) as well as how we deployed the web-map.  Below you can see a crude ascii diagram of our basic tech-stack (ascii diagram generated with the help of [ASCIIflow](https://asciiflow.com/#/))

Basically, our web-services comprised of two docker containers behind an nginx proxy which we ran on a Digital Ocean droplet (Linux cloud VM).  

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│     ┌─────────────────────────┐                   Digital Ocean Droplet      │
│     │                         │                                              │
│     │ nginx docker container  │                                              │
│     │  ┌─────────────────┐    │                                              │
│     │  │ web-map (flask) │    │                                              │
│     │  └─────────────────┘    │                                              │
│     │                         │                                              │
│     └─────────────────────┬───┘                                              │
│                           │                        ┌────────────┐            │
│                           └────────────────────────►            │            │
│                                                    │   nginx    │            │
│                           ┌────────────────────────►            │            │
│                           │                        └────────────┘            │
│                           │                                                  │
│     ┌─────────────────────┴───┐                                              │
│     │                         │                                              │
│     │                         │                                              │
│     │   Open Routing Service  │                                              │
│     │                         │                                              │
│     │                         │                                              │
│     └─────────────────────────┘                                              │
│                                                                              │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Infrastructure
For our use-case, we deployed our software on a Digital Ocean Droplet with about 2GB of memory and otherwise minimum specifications (approximately $12 per month).  However, any server which you can setup nginx & docker should work for deployment purposes.

For setting up the open-routing service, the amount of allotted memory matters a significant bit for how much data you want the service to handle (since all the computed graph data mostly resides in memory).  The Open Routing Service has some good explanations [here](https://giscience.github.io/openrouteservice/installation/System-Requirements) about the proper system requirements, but for our use-case, we could configure the software to run with the data extract of Oregon (205 MB) with about 1.7 GB of memory in use by the service.


## Open Routing Service
For setting up the [Open Routing Service](https://github.com/GIScience/openrouteservice), we relied on the already existing documentation on how to setup the [service](https://giscience.github.io/openrouteservice/installation/Installation-and-Usage.html) using Docker.

For our data-extract, we just used the state of Oregon extract provided by Geofabick [here](https://download.geofabrik.de/north-america/us.html).


## Web-Map
For our web-map, we used a pre-configured [nginx-uWSGI docker image](https://github.com/tiangolo/uwsgi-nginx-flask-docker) to easily get the web-map running on our cloud VM.  The basic deployment process we used went as follows:

1. `git clone https://github.com/Jaron-U/GIS-based-Analysis-Tool-for-Disaster-Recovery` and then `git pull` (for any subsequent changes we pushed to the code-base)

2. built the image `docker build . -t webmap`

3. Then created the docker container with `docker run -d -p 127.0.0.1:9955:80 webmap`

## Nginx Proxy Setup
After we had the web-map running, ...

TODO nginx setup





