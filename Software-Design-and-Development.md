In order to contribute to the platform, or just to understand how the different features are implemented, this section explain the structure of the sofware design and implementation behind the platform

# Basics
### Programming language
- The platform is developed entirely in Java. Specifically, using JDK12.
- The node resource control is made by making use of linux cgroups in the node. To do this, a shell script written in BASH is also part of the source code.

### Build Automation
- In order to facilitate the deployment, building and the testing of the platform as well as simplifying dependecy management, the platform is developed as a Gradle Project.
- [ ] Link to gradle basics
- [ ] Show gradle setup file

### Dependencies
- [ ] Show dependencies, mention again that gradle handles them automatically



# Structure

## Implemented 
- [ ] Update diagram.
- [ ] Explain each class (Separate page for each?).
- [[AdvantEdge-Network-Characteristics]]
- [[AdvantEdgeClient]]
- [[CommandSet]]
- [[ConsoleInput]]
- [[ConsoleOutput]]
- [[EdgeClient]]
- [[EdgeNode]]
- [[Event]]
- [[FileParser]]
- [[Master]]
- [[MasterConfigurator]]
- [[MasterInput]]
- [[MasterOutput]]
- [[MasterUtility]]
- [[MatchMaker]]
- [[MatchMakingAlgorithm]]
- [[RandomMatchMaking]]
- [[RawData]]
- [[RestInput]]
- [[RestOutput]]
- [[RestRouter]]
- [[RestRunner]]
- [[Runner]]
- [[Scenario]]
- [[ScenarioDispatcher]]
- [[ScenarioEditor]]
- [[ScenarioRunner]]



So far, the implemented application has the following structure:

![Implemented Class Diagram](https://user-images.githubusercontent.com/64461123/90245122-59876d00-de32-11ea-85c0-d37481e05d0a.png)

## Draft

The draft for the entire final application is the following:

![Draft](https://user-images.githubusercontent.com/12758306/89473539-6695c380-d783-11ea-965e-7ab919316ce9.png)

# Behavior
- [ ] Explain the normal workflow between components
- [ ] Explain the runners
- [ ] Explain (and show in models) the behavior of the system in different scenarios

# Code Documentation

- [ ] Link to javadocs