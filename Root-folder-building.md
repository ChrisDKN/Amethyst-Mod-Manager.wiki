# Root Folder Building

The manager supports root folder building,

This can be a way to add certain frameworks to the game without having to keep them in the game's install directory all the time.

To do this: 

- Right click the Root folder separator found at the bottom of the modlist panel

<img width="886" height="36" alt="image" src="https://github.com/user-attachments/assets/43b9fd6c-c8d4-4732-b271-cc44cbeac8e0" />

- Click open folder, This folder is in the staging directory for the configured game.

- Add the files you wish to move the the games root folder 

<img width="310" height="210" alt="image" src="https://github.com/user-attachments/assets/fd736a56-a025-4512-9004-621f72e897ea" />

- In this example I've added the BepInEx files for subnautica

- Now when we deploy those files will be transfered to the games root folder and removed when we restore

- If any of these files already existed in the games root folder, they will be replaced and backed up in the staging folder

- There is a checkbox on the separator that can disable this feature, If the folder is empty then nothing will happen anyways.





