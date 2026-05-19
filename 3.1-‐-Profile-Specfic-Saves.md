## Profile Specfic Saves

This will expand upon the custom deploy location in the previous section and how to use this feature for profile specfic saves

This example will be for Skyrim SE but the same can be applied to any game as long as you know where the saves belong.

- Create a separator and name it whatever you wish

<img width="224" height="109" alt="image" src="https://github.com/user-attachments/assets/da4a6eb7-7c6b-4bf4-8026-1295bc4169dd" />

- Right click the separator and create an empty mod within it, Call it whatever you like again

<img width="230" height="263" alt="image" src="https://github.com/user-attachments/assets/65368dc4-1812-4105-8dc2-df5ffc00e39d" />

- Right click the empty mod and click open folder to open it in the file browser
- Here you can add the Saves folder so it belongs next to the meta.ini file

<img width="154" height="126" alt="image" src="https://github.com/user-attachments/assets/294fa8f5-902a-4876-a944-a6a4963f87c9" />

- Go back to the manager and right click the separator and select separator settings

<img width="230" height="263" alt="image" src="https://github.com/user-attachments/assets/c781589f-bf57-4767-b414-114467fde134" />

- In the deployment location, this is where you need to set the target location for the saves folder
- For me it would be `/home/<user>/.local/share/Steam/steamapps/compatdata/489830/pfx/drive_c/users/steamuser/My Documents/My Games/Skyrim Special Edition/`
- Toggle ignore deployment rules on
- Set it to symlink, This is important as we need the Saves folder to symlink if you want new saves to be sent back to the staging folder automatically
- Make sure merge folders is off
- Press save

<img width="466" height="448" alt="image" src="https://github.com/user-attachments/assets/22f35c55-dce0-45f3-8d72-220beeaa06a4" />

- Now when we deploy the saves folder will be symlinked to the location, When the game creates new saves they will be added to the staging directory
- If a saves folder was already present, It will be backed up and moved back when restoring
- **Important**, The Saves folder in the staging directory will not symlink under a few conditions
- If the saves folder in the staging directory is empty, it will not symlink. Add an empty text file if you need to symlink it empty
- If there are multiple mods in the separator with the same top level saves folder it will not symlink, You cant have a symlink point to two locations
- If merge folders is toggled on, the folder wont symlink

- You can repeat this process for other profiles and other games. This way if you want to, you can keep saves specfic to that profile. Just make sure you don't put other mods in this saves separator, otherwise they will also be deployed to the custom location.
