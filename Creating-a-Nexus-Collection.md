## Creating a Nexus Collection

In Amethyst you can create and upload a collection to Nexus. This is similar to exporting a profile and uploaded collections show up on the Nexus site like any other. They are also cross compatible with Vortex.

To start make sure you are on the profile you want to upload and select the Nexus dropdown > Collections > Create Collection

<img width="300" alt="image" src="https://github.com/user-attachments/assets/eaa146aa-45eb-4d0a-a140-d64c3e2ba234" />

---

You will be shown a similar interface to the profile export interface

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/54931441-aae7-4c2a-ba8a-aa886bc3b961" />

---
 
Here is what the columns for each means and what they do

### **Source**

<img width="457" height="318" alt="image" src="https://github.com/user-attachments/assets/ebb57b71-ffbd-4d56-b08b-afb70f7800df" />

- Nexus - If the mod has a modid and fileid it will be added to the manifest as Nexus as the source of the mod. 
- Direct URL, Browse Page, Browse Page, Manual - For off site mods
- Bundle - For mods with no source eg. Pandora output, modified settings etc
- Ignore - The mod is ignored and not added to the collection

Note if a mod has a modid and fileid, it cannot be bundled

---

### **Preferred Version**

- The version you have in your modlist will be selected but you can change it here

--- 

### **Fomod**

- You Fomod settings are automatically added. If you want to prevent this so a user needs to run the Fomod selections, untick this box

---

### **Optional**

- Tick this if you want the mod to be optional upon downloading

---

### **Phase**

- In the collection installer, mods downloaded in phase order. You can use this to force which order they download in
- For Amethyst this is slightly different to Vortex. It only affects Fomod mods at the end of the install.

---

### **Update**

- Controls if the installer should use the exact version you export or the latest version of the mod

---

### Edits

- If diff patches should be added to the export. If you edit a mod, for example by cleaning a plugin in xedit, you can export the edit as a diff patch that gets applied on install. You will require the mods original archive to do this but it will prompt to redownload it if missing

---

## Other Settings

- Only mods without fileID - Only shows non nexus mods
- Save settings / Load Settings - Save the current settings so you can come back to it later
- Upload target - Create a new collection or overwrite an existing one
- Collection Name - The title of the collection
- Game version - The game version the collection is built on, Should be auto detected in most cases
- Suggest a new profile on install - Turn on to make it so the collection cannot be appended and a new profile must be made
- Contains Adult content - Nexus will auto set this if any mods are marked as NSFW
- Exclude plugin rules - Does not write plugin rules to the manifest
- Include Profile ini files - Exports profile specfic ini files 
- Upload Revision - Exports and uploads the collection to Nexus

## Additional Features

When exporting a collection via Amethyst it will create an Amethyst folder within the manifest. This saves the profile state and load orders

<img width="191" height="268" alt="image" src="https://github.com/user-attachments/assets/3d733a82-1362-430b-90c6-c8c89dc4b207" />

This means a collection exported by Amethyst and downloaded via Amethyst will keep all their separators, notes, mod files tabs tweaks and exact load order.

This will still work on Vortex as vortex will simply ignore this folder.

