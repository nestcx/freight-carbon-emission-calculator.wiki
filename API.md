## AFCC API

###### written by Marcus Valentino

<br>

i. Overview

ii. How it works

iii. Interface

iv. Issues

<br>

### Overview 

This calculator provides the means to estimate greenhouse gas emissions (carbon dioxide, nitrous oxide, and methane) from a given freight truck trip in Australia. It accounts for several trip-specific factors to calculate the fuel consumption for the trip, such as load weight and the different areas the truck will travel through, and then calculates the emission of each gas type according to a formula derived from the National Greenhouse and Energy Reporting scheme, and data used from National Greenhouse Accounts (NGA) Factors.

<br>

### How it works

The first part of this calculation is the estimation of fuel consumption for a given trip. This is based on several trip-specific factors, not all of which have been included in version 1 of this API, but are scheduled for upcoming versions. The factors and the state of their implementation are as follows:

- [ ] fuel economy
- [x] trip distance

- [x] load weight

- [ ] vehicle speed
- [ ] driving environment



The calculation of each of these factors occurs according to the order below.

<br>

#### Fuel economy

The current fuel economy value used for the fuel consumption calculation is based on the most common type of truck in use for freight trips across Australia.

It has a fuel economy of x/100km

Future iterations of this calculation will be able to determine the most probable type of truck based on a per-trip basis. This has not yet been implemented.

<br>

#### Load weight

The amount of load weight a truck is carrying directly affects it's fuel economy. The more weight a truck is carrying, the more fuel it uses.

The current data we are using for this correlation is based on *** which states that:  for every 1 tonne of weight, fuel economy *decreases* by 1.1%

<br>

#### Trip distance

After the adjusted fuel economy has been calculated, the trip distance is used to calculate the amount of fuel used for the trip.


<br>
<br>


The second part of this calculation is the calculation of each greenhouse gas emission.

The formula implemented is derived from the National Greenhouse and Energy Reporting (Measurement) Determination 2008, Division 2.2.2 - "*Method 1 - emissions of carbon dioxide, methane and nitrous oxide from solid fuel*s".


![imgg](https://i.imgur.com/6TJJYa8.png)

<br>

The value for ***Q<sub>i</sub>*** is the fuel consumption value calculated in the first part of this process, expressed in kilolitres.

The values for ***EC<sub>i</sub>*** and ***EF<sub>ijoxec</sub>*** are derived from the National Greenhouse Accounts Factors (August 2019), Table 4: "*Fuel combustion emission factors - fuels used for transport energy purposes*". These values are based on the transport type being a heavy vehicle conforming to Euro IV (or higher) design standard, and the usage of diesel oil:

- ***EC<sub>i</sub>*** = `38.6`

- *CO<sub>2</sub>* = `69.9`

- *CH<sub>4</sub>* = `0.06`

- *N<sub>2</sub>O* = `0.5`


<br>


### Interface

<span style="font-size: 1.4rem">**API Endpoint**:  `POST /shipment`</span> 

***Context***

- Cario creates a shipment for one shipment.


<br>

***Parameters***

<span style="font-family: monospace">start_address</span> <span style="color:grey; font-weight: bold">(string)</span>  <sup style="color:#ee784a; font-weight: bold">REQUIRED</sup>

<span style="font-family: monospace">end_address</span> <span style="color:grey; font-weight: bold">(string)</span>  <sup style="color:#ee784a; font-weight: bold">REQUIRED</sup>

<span style="font-family: monospace">load_weight</span> <span style="color:grey; font-weight: bold">(positive decimal)</span>  <sup style="color:#ee784a; font-weight: bold">REQUIRED</sup>

<span style="font-family: monospace">load_weight_unit</span> <span style="color:grey; font-weight: bold">(enum)</span>  <sup style="color:#ee784a; font-weight: bold">REQUIRED</sup>


<br>

***Usage***

```
curl /shipment
-d start_address="20 Collins Street, Melbourne, VIC, Australia"
-d end_address="Preston, VIC, Australia"
-d load_weight=988
-d load_weight_unit=kg
```

<br>

***Returns***

```JSON
{
  "trip_distance": 9.1693, 
  "trip_duration": "00:13:24", 
  "calculated_fuel_economy": 19.59325, 
  "fuel_consumption": 1.7965638722500001, 
  "trip_emissions": {
    "carbon_dioxide_emission": 0.0048473808462726154, 
    "methane_emission": 4.160841928131e-06, 
    "nitrous_oxide_emission": 3.4673682734425e-05
  },
  "start_location": {
      "resolved_address": "10 Smith Street, Collingwood, VIC, Australia", 
      "longitude": 144.98293,
      "latitude": -37.808042
    }, 
    "end_location": {
        "resolved_address": "Preston, VIC, Australia", 
        "longitude": 145.007808,
        "latitude": -37.741694
    }
}
```

<br>

Response Parameters and Units

| parameter               | unit            |
| ----------------------- | --------------- |
| trip_distance           | kilometres      |
| trip_duration           | HH:MM:SS        |
| calculated_fuel_economy | l/100km         |
| fuel_consumption        | litres          |
| carbon_dioxide_emission | CO2-e tonnes    |
| methane_emission        | CO2-e tonnes    |
| nitrous_oxide_emission  | CO2-e tonnes    |
| resolved_address        | address         |
| longitude               | Decimal Degrees |
| latitude                | Decimal Degrees |










