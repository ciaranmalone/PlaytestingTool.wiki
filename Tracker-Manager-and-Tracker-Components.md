# Tracking and Collecting Data
To collect data you will need to introduce:
- **Tracker Components** onto the gameobject you wish to track data on.
- **Tracker Manager** gameobject to handle all tracker components in the project.

![Data tracking drawio](https://user-images.githubusercontent.com/11542929/161425760-9257bb1d-b802-4959-96da-8c7d1368b6a4.png)

## Tracker Manager
The Tracker Manager handles all tracker components in the project, all data they generate will be passed into the manager itself and will be stored via a List of Custom Classes. The Tracker Manager consists of a script that needs to be on a game object in a scene that the tracker components are in. Once the Session is completed the Tracker will Serizele the data to JSON for storage.

- A prefab of the Tracker Manager is inside the project itself. It will stay in the game if the scene changes over.

<img src="https://user-images.githubusercontent.com/11542929/160632185-c1f8933b-a3a3-4e8a-8d7a-49f7c7417574.gif" alt="Tracker Mananger Tutorial" width="600"/>

## Tracker Components 
The tracker components are used for tracking specific pieces of data the developer would like to collect. They are added to the gameobject the user wants to track. For example, if the user wishes to track the movement of the player gameobject they would add the movement tracker component. All components communicate with the tracker manager.

- add the Tracker component to the gameobject you wish to track

<img src="https://user-images.githubusercontent.com/11542929/160643513-1c3fcd74-b76a-4d10-a992-0e849ca18f92.gif" alt="Tracker Components Tutorial" width="300"/>

## Trackers:

- ### [Movement Tracker](https://github.com/ciaranmalone/PlaytestingTool/wiki/Movement-Tracker)
- ### [Progression Tracker](https://github.com/ciaranmalone/PlaytestingTool/wiki/Progression-Tracker)

