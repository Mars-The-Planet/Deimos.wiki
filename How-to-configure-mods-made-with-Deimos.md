There are two main ways to configure mods made with Deimos. 
## Direcly in-game - works only with **client-side or singleplayer mods**
 If you are using **Forge or Neoforge** on the title screen or in the game menu, click on the button that says Mods -> the mod you want to configure -> Config (in the bottom left corner).
![Neoforge Config Guide](https://i.imgur.com/1k1LGgZ.png)

 If you are using **Fabric**, you will first need to [Install Mod Menu](https://modrinth.com/mod/modmenu/versions). Afterwards, on the title screen or in the game menu, click on the button that says Mods -> the mod you want to edit -> the button with the three sliders (in the upper right corner)
![Fabric config guide](https://i.imgur.com/bIDa2E5.png)

## From the config file
First, you will need to locate the config folder. 
 ### 1.) If you are trying to configure a client-side mod or a mod in singleplayer
You can just open the Resource Pack folder and then navigate into its parent directory. For example, if I have my resource packs in `C:\minecraft\Instances\Example\resourcepacks`, then `C:\minecraft\Instances\Example` is the instance folder. From there, navigate into the config folder, which in our example will be in `C:\minecraft\Instances\Example\config`. 

 ### 2.) If you are trying to configure a mod on a dedicated server
Just go into the server folder, and there you should see a folder called config.

 ### Editing the config
All mods made with Deimos use JSON files to store configs. You can edit these files with any basic text editor. For example, Windows has Notepad preinstalled. Some server hosts allow you to edit these files directly on their website. Individual config options are stored in pairs of key:value. Do not edit keys, only edit values. When values are represented by a list, you will need to place a comma after every entry apart from the last one.
```
{
  "max_length": 15,
  "blocks_cut_through_by_lasers": [
    "minecraft:air",
    "minecraft:cave_air",
    "minecraft:void_air",
    "minecraft:short_grass",
    "minecraft:tall_grass",
    "minecraft:fern",
    "minecraft:large_fern",
    "minecraft:dead_bush"
  ]
}
```

 ### Configuring on Athernos
You can configure mods using Deimos on most server hosts. But since I get asked this very often, here is a guide on how to configure them specifically on Athernos. Start the server at least once with the mod installed -> go to Files -> go to the `config` folder -> find the JSON file with the mod ID of the mod you want to configure and open it -> change the values you want to edit -> click Save -> restart the server, and you are done. It will probably work very similarly on other server hosts.

<img width="427" height="462" alt="firefox_7WR2A08oQP" src="https://github.com/user-attachments/assets/a1f2d3d5-6b1e-4615-84d5-99ac1e801634" />
