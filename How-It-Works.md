# How It Works



The Cargo2 API requires four inputs from the user:

1. **origin**
2. **destination**
3. **load weight**
4. **load volume**. 

Based on these inputs it can generate a greenhouse gas emissions estimate for **carbon dioxide**, **methane**, and **nitrous oxide**.

<br>

The estimation process for estimating the amount of greenhouse gases produced during a freight trip involves firstly calculating the freight vehicle's fuel consumption for a given trip, and then calculating the carbon dioxide and other gases produced given the amount of combusted fuel.

<br>

Division 2.4.2 of the [National Greenhouse Energy and Reporting Scheme Determination](https://www.legislation.gov.au/Details/F2020C00600) provides a simple method for estimating emissions released from the combustion of a liquid fuel, whereby three components are multiplied:

1.  ***Q*** - a (physical) quantity of fuel combusted, measured in *kL*
2.  ***EC*** - a fuel-specific energy content factor, measured in *GJ/kL*
3.  ***EF*** - a fuel-specific emission factor for each relevant greenhouse gas, measured in *kg CO<sub>2</sub>-e/GJ*

This results in the emissions of the gas type in *CO<sub>2</sub>-e tonnes.*

The formula for this calculation process is given here:

![image-20201003213030083](https://i.ibb.co/cXFZGq6/image-20201003213030083.png) 



***EC*** and ***EF*** are constant values taken from division 4.1 and division 4.3 of the NGER determination.



Note that for all of our calculations, we are assuming that the truck used is Euro IV or higher.


<br>


Calculating the vehicles fuel consumption is a more complex process. It is based on several trip-specific factors. The factors and the state of their implementation is as follows:

- [x]  Truck Configuration
- [x]  Trip Distance
- [x]  Load Weight
- [ ]  Vehicle Speed
- [ ]  Driving Environment



These factors work together. The **truck configuration** will provide us with a base **fuel economy** value, given in litres per kilometre. It is with this value that, given the **distance** of the trip, we are able to calculate the fuel consumption. 

- `fuel consumption = (fuel economy / 100) * distance`.



The other factors are relevant in so far as they affect the *base fuel economy*. 

<br>

It may be useful to visualise the interplay of all of these factors with this diagram:

![image-20201004001442249](https://i.ibb.co/T8KpLQs/image-20201004001442249.png)


<br>


The vehicle type determined to use for the shipment is based on load weight:

| Load Weight   | Truck Configuration     | Fuel Economy (l/km) |
| ------------- | ----------------------- | ------------------- |
| 0 - 1 tonne   | Toyota Hiace (2017)     | 8                   |
| 1 - 7 tonnes  | Two Axle Rigid (Euro 4) | 23                  |
| 7 - 15 tonnes | Four Axle Rigid (GML)   | 32                  |
| 15+ tonnes    | Six Axle Articulated    | 47                  |



- The truck configurations are based on configurations provided by the Australian Trucking Association's [Truck Impact Chart](https://www.truck.net.au/system/files/industry-resources/TAPs%20-%20Truck%20Impact%20Chart%20March%202018.pdf), except for shipments under one tonne, which are based on a 2017 Toyota Hiace Van.


<br>

**Load Weight**

The amount of load weight a truck is carrying has a constant effect on it's fuel efficiency. For every one tonne of weight, there is an estimated 1.1% decrease in fuel economy. [Source 1](https://www.internationaltrucks.com/en/blog/fuel-economy-weight), [Source 2](https://www.goodyeartrucktires.com/pdf/resources/publications/factors_affecting_truck_fuel_economy.pdf).

<br>

There are many factors which affect fuel economy which have not been implemented into the calculation process yet. 











