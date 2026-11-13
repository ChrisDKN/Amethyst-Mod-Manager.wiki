## Overwrite Folders

<img width="162" height="61" alt="image" src="https://github.com/user-attachments/assets/4d33aa24-bee2-4512-9a06-5dcee3f15d98" />

The manager has 2 types of "overwrite" folders.

- Overwrite - Any files generated within the deploy location while deployed will be moved here when restored. The main use case for this is for mods that generate configs to save their settings. Without this, you would need to change your mod settings when deploying again.

- Root_folder - This works the same as overwrite but for files within the game folder but outside the deploy location. For example in Skyrim any file generated in the game folder but not in the data folder will end up here. Some games can send logs and config to the root folder but the mods deploy to a different location, this saves those files too and keeps the game folder clean

Both columns also show a number that shows how many files are in each.

### Overwrite log

There is a right click option on each of the overwrite rows called log. This will show what has entered those folders and when they were added

### Manage overwrite

There is also a right click option called manage overwrite and manage root_folder. These open an interface where you can add files to a new or existing mod or delete them

Double clicking the row will also open the folder on disk where you can manage the folders there too. Just remember that any changes done in the file browser will require you to press refresh modlist in order to update the manager cache