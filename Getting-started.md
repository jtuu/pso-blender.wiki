Things you will need:
* Blender 3.4+
* PSOBB server and client (e.g. Tethealla)
* (Optional) QEdit
* (Optional) Fogentry editor

## Installing the Blender addon
1. Download or git clone this project.
2. Create a zip file from the pso_blender directory.
3. Open Blender and go to Edit>Preferences>Install and select the zip you created.


## Creating a simple map
1. Create a plane mesh (Add>Mesh>Plane).
2. Scale it up to around 50 m width.
3. With the plane selected, go to the Object properties menu on the right hand side and find the REL Settings panel.
4. Enable the following checkboxes in the settings panel: Chunk marker, N.REL, C.REL, R.REL.
5. Go to File>Export>Export RELs. Use "map_forest01.rel" as the filename and export.
6. 3 files will be created, map_forest01n.rel, map_forest01c.rel, and map_forest01r.rel.


## Viewing the map in game
1. Find your PSO client directory and the "data/scene" subdirectory. Backup the original map files, then replace them with the new map files you created.
2. Login and go to Forest 1. You should see the plane you created and be able to walk around on it.
3. You'll probably notice a bunch of random objects floating in the air. This is because the game is still trying to load the original data from the freefield quest. To work around this, load up a quest that does not normally use Forest 1 and type `/warpme 1`.
4. If you want to make changes to your map, you don't need to relaunch the client. Simply repeat the steps from the previous chapter, then go back to Pioneer 2 by typing `/warpme 0`, and then back to Forest 1 with `/warpme 1`. This will reload the new map files.


## Other edits
### Fogentry
You might notice a subtle green tint on everything in the map. This is because Forest 1 normally has green fog.
Use the Fogentry editor to edit the fogentry.dat file in your PSO client's data subdirectory. Change the color of Forest 1's fog to white (or whatever you prefer).

### Removing remaining Forest 1 objects and particle effects
Even if you followed the advice from the previous chapter and loaded a quest that doesn't normally use Forest 1, you might still notice that there are some objects floating in the air. These objects belong to the map_forest01d.dat file, which is always loaded in the map regardless of which quest is selected. The d.dat file can be edited or replaced using QEdit.

1. Find your QEdit directory and the "map" subdirectory. Place your map's .rel files inside the map subdirectory.
2. Open QEdit and enable the checkbox on Forest 1.
3. (Optional) Place objects you want to always exist in your map regardless of which quest is selected.
4. Press the "Export floor data" button on the left. Select "Object only" as the file type, and input "mymap" as the filename.
5. QEdit will create a file called "mymapo.dat". Rename this file to "map_forest01d.dat" and move it to your PSO client's data subdirectory.

### Changing the spawn point
1. Find your QEdit directory and the "map" subdirectory. Place your map's .rel files inside the map subdirectory.
2. Open QEdit and create a new quest with Forest 1 enabled (or edit an existing quest).
3. Place down a "Player Set 1" object where you want the spawn point to be.
4. Save the quest as "Server quest file (BB)" format and replace any quest on your server with the new quest file (Tethealla: The quest subdirectory is in the ship server directory).
5. Restart your server to reload the quest.
6. Login and load up the quest you replaced.