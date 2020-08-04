For this project we will have to use multiple APIs, as well as provide an API for Freight People to be able to consume.

We will primarily be using OpenRouteService's API as they provide a lot of the functionalities we need when it comes to data about maps and routes.

## API token key

The API token key is stored in a configs.json file, which is gitignored to ensure that the key isn't made public. The configs file is shared privately in the Slack. 

To access the key, place the configs.json file in the "Prototype" folder, and simply use the code below:

```
with open('configs.json') as json_file:
    configs = json.load(json_file)
    API_KEY = configs["token_key"]
```

## Using the API for finding routes

To find the route between two points, send a GET request to the URL provided by OpenRouteService, specify the vehicle type, and add the longitude and latitude coordinates for the start and end positions. 

Note that coordinates are in the order: [longitude, latitude], which is most likely the reverse order of what you may be familiar with, so keep this in mind.

Here is an example of code used to call the API and retrieve GeoJSON data.

```
endpointURL = "https://api.openrouteservice.org/v2/directions/driving-hgv?api_key={}&start={}&end={}".format(API_KEY, startCoords, endCoords)
result = requests.get(endpointURL)
```

The "driving-hgv" part of the URL specifies that the directions are for a heavy vehicle like a truck

<br />

For more info, read here: https://openrouteservice.org/dev/#/api-docs/v2/directions/{profile}/get

<br />
<br />

## Using the API for autocomplete address suggestions

### TODO: Add more here

This functionality is used to provide autocomplete suggestions to the user as they’re writing an address.

Note that the number of requests we send must be throttled. OpenRouteService suggests 5-10 requests a second will be sufficient to minimise load and provide the user with feedback in a timely manner.

<br />

Read more here: https://github.com/pelias/documentation/blob/master/autocomplete.md
