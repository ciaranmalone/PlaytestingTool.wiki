Here I will go through the minimum steps for setup.

## 1️⃣ Install the package via the Unity package manager.

- In the package Manager window press the + plus button, and it will bring up a dropdown. Selected Add package from git URL.
- Paste the git URL in the input field provided.
- Press the Add button.

![Unity_T6KVcVWNPK](https://user-images.githubusercontent.com/11542929/160628985-aa45ca14-2b77-42d3-abae-2d56643fd9d5.gif)

## 2️⃣Tracking Data

To collect data you will need to introduce:
- Tracker Components onto the gameobject you wish to track data on.
- Tracker Manager gameobject to handle all tracker components in the project.

#### Tracker Manager
- a prefab of the tracker manager can be brought into your project from the package manager.

<img src="https://user-images.githubusercontent.com/11542929/160632185-c1f8933b-a3a3-4e8a-8d7a-49f7c7417574.gif" alt="Tracker Mananger Tutorial" width="600"/>

#### Tracker Components
- tracker component needs to be either put on the gameobject it tracking or pointed to the object it is being tracked.
- In this example, we are using the movement tracker. Add the component to the gameobject you with to track movement on.
<img src="https://user-images.githubusercontent.com/11542929/160643513-1c3fcd74-b76a-4d10-a992-0e849ca18f92.gif" alt="Tracker Components Tutorial" width="300"/>

- When the game starts it will track begin to track the player's movement.
- When the game Stops the data will be saved.

## 3️⃣ Storing Data

- The tool offers saving Session Data locally or remotely. In this example, we will set it to save locally. 
- Set the local saving path in the Playtesting tools settings Window. 

![image](https://user-images.githubusercontent.com/11542929/161445206-1f88cfd5-b9fd-4e91-a31d-17b8fc4a49bc.png)
![image](https://user-images.githubusercontent.com/11542929/161445257-1abd6d2d-dd67-4864-a443-1e4abb73862c.png)

- Now when you play the game Data will be collected, When you stop it will be saved locally to the specified folder.

-- Image here

## 4️⃣ Visualising Data

Open the Path Visualiser located from the taskbar `Tools > Playtesting Tool > Visualisers > Path Visualiser`

- In the Path Visualiser Window, you will be able to select the generated data. When selected it will display the path during the scene you played. 
- The timeline updates the position of each object along its drawn timeline.

<img src="https://user-images.githubusercontent.com/11542929/162629811-6ccb3298-6e27-408b-b626-b80eb4538c6a.gif" alt="Tracker Mananger Tutorial" width="600"/>


#### Setting Path for Session Data