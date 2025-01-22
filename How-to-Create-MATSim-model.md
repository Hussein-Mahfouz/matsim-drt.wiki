I will make these notes as I go long, mainly for my own reference in the future

# Create Repo

## Install Maven

there are two options - as shown here: https://phoenixnap.com/kb/install-maven-on-ubuntu

1.  using apt
2.  installing manually (follow the instructions in the link)

## Create Maven Project in VSCODE

1.  Ensure you have "Extension Pack for Java"
2.  Ctrl + Shift + p           -> Maven: New Project
3.  Add Group.Id and Artifact.id
    1.  Group id was com.hussein.mahfouz

### Structure of repo

- folder (artifact.id) as the root directory: https://github.com/jibeproject/matsim-jibe
- multiple maven projects in one repo: https://github.com/eqasim-org/eqasim-java

You can run python through maven. Better to have python in seperate root folder for dependancy management etc

## Edit pom.xml

Add dependancies under `<dependencies>` section.

## Compile

```bash
\# Navigate to the project directory
cd /path/to/your/project

\# Clean the project
mvn clean

\# Compile the project
mvn compile
```

# Prepare Transport Supply

* PT2MATSim wiki: https://github.com/matsim-org/pt2matsim/wiki
* Create a wrapper class for each class you want to use from pt2matsim (`Osm2MultimodalNetwork`, `Gtfs2TransitSchedule`, `CreateDefaultPTMapperConfig`)
    * Example [link](https://github.com/Hussein-Mahfouz/matsim-drt/blob/396da197260fc6c38894d3139ab5786176855ffe/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/pt2matsim/RunOSMConverter.java#L1-L11)
* The default pt2matsim OSMConverter config only considers main modes (car, pt). If you want to include other modes in your simulation (e.g. car_passenger), then you need to add them as done [here](https://github.com/Hussein-Mahfouz/matsim-drt/commit/dd6c22625c2acf5df075ffa01fded2316846ea62)
* These modes should also be in the modesToKeepOnCleanup, see [here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/18/commits/bfd83cb8a6978ef32b5a622949adf2c86bb69260)
* After running `Gtfs2TransitSchedule`, check the vehicles_unmapped file. It has capacity of different vehicle types. These are obtained from google. see [here](https://github.com/matsim-org/pt2matsim/blob/2d895e25b85cd9bed42d544e81ae1cc27982ace3/src/main/java/org/matsim/pt2matsim/gtfs/lib/GtfsDefinitions.java#L248). If you need to change any manually, you can do so by editing the xml file. For example, I am not sure if `Coach Service` should map onto rail and hve 400 seats

# Prepare Transport Demand

* This is your activity-based model. I am using the one I created here: https://github.com/Urban-Analytics-Technology-Platform/acbm
* The crs should match the transport supply crs and should be a projected crs. Don't rely on matsim for crs conversion

## Sample the population: 
* See code [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/main/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/sample/CreatePopulationSample)
    


# Run Simulation (1st Iteration)

- you can run simulation with current input data (plans + network + pt mapped)
- try to run a matsim simulaiton without mode choice (rerouting only). This will test that network is ok
- Use simuntu via to check PT supply


## Prepare Config

- Generate a matsim config file. See [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/main/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/RunCreateDefaultConfig.java)
- Remove the code below and then set simulate PT = TRUE
- Edit the following modules (all relative paths to the config)
    1.  transit
    2.  network
    3.  plans   

- activityParams

    - For each activity add a parameter set. See [here](https://github.com/matsim-org/matsim-example-project/blob/1f18869c2be8e070b046ea48ed7d1a14f7730445/scenarios/equil/config.xml#L40-L53). Some values can be kept as "undefined" (the default)    
    - These are only relevant to scoring. They are not used when relying on DCM, but MATSim expects them to exist in the config
- Replanning strategy    
    1.  On MATSim libs repository, you can see configs of different scenarios (with different replanning strategies)
    2.  Copy reroute strategy from here: https://github.com/matsim-org/matsim-libs/blob/72b849e755d4c6c3131be5c4b31be62ce1b5d7eb/examples/scenarios/siouxfalls-2014/config_default.xml#L111
    3.  Only use reroute for now
- Edit output directory
- CRS:
    - Do not rely on MATSim for crs conversion. All inputs should be in the same projected crs 
    - Edit `<module name="global"><param name="coordinateSystem" value="Atlantis"></param></module>` and change it to your CRS. This is not necessary
- Facilities: `<param name="facilitiesSource" value="none" />` - see: https://github.com/Hussein-Mahfouz/matsim-drt/issues/8
- transitRouter
    - `directWalkFactor` should be set to a high number (e.g. 5) - explanation: walking should be decided by mode choice, not by the router

## Run Simulation (1st test)

To Run:
1.  check [RunSimulation](https://github.com/Hussein-Mahfouz/matsim-drt/blob/3b2ac39ed5619f729febc11b761ea4e8788246b2/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/RunSimulation.java) 

# Add eqasim Discrete Choice Model

## Preparation

1. Copy this eqasim java directory: [ile_de_france/src/main/java/org/eqasim/ile_de_france](https://github.com/eqasim-org/eqasim-java/tree/develop/ile_de_france/src/main/java/org/eqasim/ile_de_france)
2. Convert all IDF to your choisen city (in my case Leeds): See this [commit](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/1773b9535072365516721c5c6926fba36d765520)
3. Add the following modules to the config (see [here](https://github.com/eqasim-org/eqasim-java/blob/develop/ile_de_france/src/main/resources/corsica/corsica_config.xml) and my commits [[here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/69b1a6df3dcf5a85ba644fe1b9ec8ee23b6c9453)] and [[here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/d069eeabe360fd2772ba27a1560b0bee10a5b853)] and [here](https://github.com/Hussein-Mahfouz/matsim-drt/pull/14/commits/ca136be9d5312f1842aa9be97df598c8146d33ff)]:
    - DiscreteModeChoice
    - eqasim
    - Replanning (with new strategies)
4. Add vehicles file and point to it in the config. Eqasim needs a vehicle id for each NetworkMode. This should be provided in a file. It is used mainly for emmisions modelling, but needs to be provided anyway. See this issue: https://github.com/Hussein-Mahfouz/matsim-drt/issues/12 for how to create the file and edit the config

### Useful config parameters

- tripConstraints::Shapefile - a shapefile that shows where a mode can operate. 
    - you should add tripConstraint:ShapeFile parameterset for each mode, or specify multiple modes in the same parameterset if they will use the same shapefile
- eqasim::crossingPenalty: MATSim does not have traffic lights and intersection delays. Specify a value here so that speeds are not too fast. It will add that value every time an intersection is crossed

### Adding more modes
If modes (such as car_passenger, taxi) have been added to the network and exist in the plans.xml, they should also be added as allowable modes [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/961f0fe07f118ca0bf9bc22803f56abf1741df17/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeAvailability.java)

## Implementing Discrete Choice

- See steps in https://github.com/Hussein-Mahfouz/matsim-drt/issues/16

# Adding Basic DRT

I am following the instruction in the eqasim library for DRT. See the documentation [here](https://github.com/eqasim-org/eqasim-java/blob/develop/docs/on_demand_mobility.md). I will go through the steps of adding a basic DRT service (not a feeder), and then go through the feeder. This is because the feeder builds on the basic implementation.

## Step 1: Create DRT vehicle fleet (or multiple)

* `CreateDRTVehicles` is used to create vehicles and add them at initial positions in the network

* Implementation
    * a: Create a wrapper class to run it (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/24-add-basic-drt/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/drt/RunCreateDrtVehicles.java))
   * b: Use a bash script to run it multiple times with different configurations (if you want different fleets in different areas). See example [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/24-add-basic-drt/matsim-leeds/bash/CreateDrtVehicles.sh)

* Notes on configuration 
    * Check the arguments you can pass [here](https://github.com/eqasim-org/eqasim-java/blob/38a4c7ac93d06cd911890677977ab955d74bcdb1/core/src/main/java/org/eqasim/core/simulation/modes/drt/utils/CreateDrtVehicles.java#L28-L31), and a description of the parameters [here](https://github.com/eqasim-org/eqasim-java/blob/develop/docs/on_demand_mobility.md#createdrtvehicles). some are missing
* Notes on parameters
    * Shapefile polygon should be one contiguous polygon. It cannot be disconnected polygons
    * You can use `serviceBeginTime` and `ServiceEndTime` to create multiple fleets that operate in the same area at different times of day. For example, if the service area has 40 vehicles from 8am - 11am, and then 20 vehicles from 11am - 2pm, this can be configured by creating a different drt xml file for each. You would only change the time parameters and the `vehiclesNumber` parameter

## Step 2: Adapt config for Drt

- `AdaptConfigForDrt` is used to edit the config so that it works with the eqasim DRT extension

- Implementation
    - Create wrapper class around `AdaptConfigForDrt` (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/24-add-basic-drt/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/drt/RunAdaptConfigForDrt.java)
    - Run it using a bash script (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/24-add-basic-drt/matsim-leeds/bash/AdaptConfigForDrt.sh)

### Step 3: Add to Mode Choice Module

- **Mode Choice components**
    - Add a cost model for Drt
        - Add DRT cost parameters to `LeedsCostParameters`
        - Create `LeedsDrtCostModel`
    - Add a utility module
        - Add drt parameters to `LeedsModeParameters` (I have used PT values for now)
        - Create `LeedsDrtUtilityEstimator`
- **ModeAvailability**
    
    - Keep `LeedsModeAvailability` as is
    - Create `LeedsDrtModeAvailability`. This uses LeedsModeAvailability and adds Drt as an available mode for people that have walk in their available modes
    - There is also a default [DrtModeAvailabilityWrapper] https://github.com/eqasim-org/eqasim-java/blob/38a4c7ac93d06cd911890677977ab955d74bcdb1/core/src/main/java/org/eqasim/core/simulation/modes/drt/mode_choice/DrtModeAvailabilityWrapper.java#L13

## Step 4: Run the simulation

- Create `LeedsDrtModule` (same as corsica). This sets up the necessary components for DRT simulation, including utility estimators, cost models, and predictors
    - Add LeedsDrtModeAvailability to `LeedsDrtModule`
- Create [RunDMCSimulationDrt](https://github.com/Hussein-Mahfouz/matsim-drt/blob/24-add-basic-drt/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/RunDMCSimulationDRT.java) to run the simulation

# Adding Feeder DRT

Use the same DRT fleet created above

## Step 2: Adapt config for Feeder Drt

- `AdaptConfigForFeederDrt` takes a config created by AdaptConfigForDrt, and edits it to work with FeederDrt. 

- Implementation
    - Create wrapper class around `AdaptConfigForFeederDrt`
    - Run it using a bash script 

## Step 3: Update ModeAvailability

In LeedsModeChoiceModule

- Add the `FeederDrtModeAvailabilityWrapper` to the `LeedsModeChoiceModule` as a wrapper around the pre-existing ModeAvailability (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeChoiceModule.java#L107-L111)

- Give the mode availability a name (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeChoiceModule.java#L41))
- bind it to the FeederDrtModeAvailabilityWrapper class (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeChoiceModule.java#L65))

## Step 4: Utility Estimation

### Option A: To use the DefaultFeederDrtUtilityEstimator class

#### Step 1: Edit the LeedsModeChoiceModule
- Give the utility estimator a name (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeChoiceModule.java#L55))
- bind it to the DefaultFeederDrtUtilityEstimator class (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/dmc/mode_choice/LeedsModeChoiceModule.java#L80))
#### Step 2: Edit LeedsDrtModule
- bind utility estimator for feederDRT to the specified estimator (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/java/com/husseinmahfouz/matsim/drt/LeedsDrtModule.java#L46))
#### Step 3: Edit the config
- edit eqasim::estimator for all feeder DRTs to DefaultFeederDrtUtilityEstimator (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/resources/config_simulation_dmc_drt_feeder.xml#L248-L251))


### Option B: Create your own FeederDrtUtilityEstimatror class 
- Create my own LeedsPtDrtUtilityEstimator
    - Use both pt and drt predictors to get trip attributes
    - Calculate Utility based on how much each mode is used in a trip (similar to utility based on bus + rail)
- Question: Will the router return trips that use both PT and DRT? Which part of the config allows this combination to happen?
    - Is it multimodeFeederDrt::accessEgressModeName? (see [here](https://github.com/Hussein-Mahfouz/matsim-drt/blob/fa5d336e9c3df4fbe82010661a8ca5eb033ef6bd/matsim-leeds/src/main/resources/config_simulation_dmc_drt_feeder.xml#L500))
    - If that is the case, do I need to specify this mode name (drtA / drtB) when writing my utility estimator? Or can I just use "drt"?

