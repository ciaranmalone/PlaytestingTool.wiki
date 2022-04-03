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

### Movement Tracker

- Add this to the gameobject you want to track in 3D space.

It will track the player's position and timestamp at every specified time interval. The player's position will be tracked every x seconds if they have moved. Data will not be collected if the player has not moved. 

Movement Tracker can go onto multiple gameobjects.

What it generates:

```JSON
{
    "_id": "61fbf210c8cd3d6a7af94c72",
    "SceneName": "SampleScene",
    "UniqueID": "8c552074",
    "objectName": "FPSController0",
    "sessionName": "8c552074-09f3-4819-b97f-3964212c28a8",
    "trackedPositions": [
        {
            "trackedPosition": {
                "x": 10.25,
                "y": 1.2825398445129395,
                "z": 45.25
            },
            "timeStamp": 2.5558483600616455
        },
  ...etc
  ]
}
```
#### Component:
![image](https://user-images.githubusercontent.com/11542929/161430115-c36d37b8-7f3f-45d6-9928-e9ec53f77591.png)

- Step Count.
  - how often is the position tracked (0.1 = 0.1second).
- Track this Gameobject.
  - if **true** the component will track this specific component.
  - if **false** a field will display to add the object you wish to track.

#### Progression Tracker 
