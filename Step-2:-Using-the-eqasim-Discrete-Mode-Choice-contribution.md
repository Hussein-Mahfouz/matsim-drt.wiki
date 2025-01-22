# Preparation

1. Copy this eqasim java directory: [ile_de_france/src/main/java/org/eqasim/ile_de_france](https://github.com/eqasim-org/eqasim-java/tree/develop/ile_de_france/src/main/java/org/eqasim/ile_de_france)
2. Convert all IDF to your choisen city (in my case Leeds): See this [commit](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/1773b9535072365516721c5c6926fba36d765520)
3. Add the following modules to the config (see [here](https://github.com/eqasim-org/eqasim-java/blob/develop/ile_de_france/src/main/resources/corsica/corsica_config.xml) and my commits [[here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/69b1a6df3dcf5a85ba644fe1b9ec8ee23b6c9453)] and [[here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/d069eeabe360fd2772ba27a1560b0bee10a5b853)] and [here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/ca136be9d5312f1842aa9be97df598c8146d33ff)]:
    - DiscreteModeChoice
    - eqasim
    - Replanning (with new strategies)
4. Add vehicles file and point to it in the config. Eqasim needs a vehicle id for each NetworkMode. This should be provided in a file. It is used mainly for emmisions modelling, but needs to be provided anyway. See this issue: https://github.com/Hussein-Mahfouz/matsim-drt/issues/12 for how to create the file and edit the config

## Useful config parameters

- tripConstraints::Shapefile - a shapefile that shows where a mode can operate. 
    - you should add tripConstraint:ShapeFile parameterset for each mode, or specify multiple modes in the same parameterset if they will use the same shapefile
- eqasim::crossingPenalty: MATSim does not have traffic lights and intersection delays. Specify a value here so that speeds are not too fast. It will add that value every time an intersection is crossed

## Adding more modes
If modes (such as car_passenger, taxi) have been added to the network and exist in the plans.xml, they should also be added as allowable modes [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/961f0fe07f118ca0bf9bc22803f56abf1741df17/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeAvailability.java)

# Implementing Discrete Choice

- See steps in https://github.com/Hussein-Mahfouz/matsim-drt/issues/16