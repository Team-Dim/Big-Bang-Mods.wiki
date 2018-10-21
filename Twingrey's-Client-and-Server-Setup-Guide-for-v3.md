1. Download the version you want to play in [Twitch Launcher](https://app.twitch.tv/)

2. Download the server pack from [CurseForge](https://minecraft.curseforge.com/projects/bigbangmods/files), preference goes obviously to latest version packs, so if you want to play let's say `V12`, but there is no server pack for it - you download the server for `V11`; once downloaded, you extract the server pack to a folder (this is obvious).

3. Enter the launch parameters for minecraft in Twitch, we recommend using these ones:

``-XX:+UnlockExperimentalVMOptions -XX:+UseBiasedLocking -XX:+UseLargePages -XX:ParallelGCThreads=... -XX:+UseConcMarkSweepGC -XX:CMSInitiatingOccupancyFraction=15 -XX:-UseAdaptiveSizePolicy -XX:+ExplicitGCInvokesConcurrent -Dfml.readTimeout=600``

> Take care that `-XX:ParallelGCThreads=...` matches the number of threads your CPU has, so on 4-core cpu with 4 threads you should set so `-XX:ParallelGCThreads=4` but with hyper-threading it should be 8 then.

4. **(OPTIONAL BUT RECOMMENDED)** Download preferred version of Optifine, throw it in client mods (the one author of this guide is using is OptiFine_1.12.2_HD_U_E1).

5. Launch the client until it is finished loading

6. Close the client

7. Open client folder, go to `\config\ProjectE` , find the file `mapping.cfg`

8. Change the following value to true:
`B:pregenerate=true`

9. Launch the client again, and start a single player world. Wait until the world loads.

10. Close the client again.

11. Go to server folder and delete the mods folder; copy and put the client mods folder in its place, take out the Optifine mod (it is only for client).

12. Launch the server for a test run.
  >  Make sure you change `eula=true`  in the `eula.txt` file generated in the server folder, without it server will most 
  likely not start!

  >  If server fails to load, it might be that you need another forge version. SIMPLY DOWNLOADING UNIVERSAL WON'T WORK! Remember, for newer versions you may need updated libraries, so make sure you don't fall victim to this issue and download installer.
13. Once the server loaded, shut it down using the `stop` command

14. Delete the folder named `world` in the server folder.

15. Open the `server.properties` file in the server folder, change the `level-type` like this:
`level-type=BIOMESOP`

16. Now open the `BaseMetals.cfg` in the `config` folder, change these values to false:

`B:thermal_expansion=false`
`B:tinkers_construct_integration=false`

17. Open `config\ProjectE\` folder, and edit `mapping.cfg`, do the same thing done to it in step 8 for client.

18. Copy the file `pregenerated_emc.json` from the client folder `\config\ProjectE\` to server folder `\config\ProjectE\`

19. Go back to `\server\config\` folder, edit animania.cfg and set all of these to false:

`B:replaceVanillaChickens=false`

`B:replaceVanillaCows=false`

`B:replaceVanillaPigs=false`

`B:replaceVanillaRabbits=false`

`B:replaceVanillaSheep=false`

20. If you would like to balance MoarTinkers with PlusTiC (also do this step if you have no idea what I'm talking about, trust me). Open `\config\plustic.cfg` and set these to false:

`B:"Enable material certusquartz_plustic"=false`

`B:"Enable material lumium_plustic"=false`

`B:"Enable material platinum_plustic"=false`

`B:"Enable material psigem"=false`

And set these to false within the moartinkers.cfg:

`B:"Allow Awakened Draconium Material"=false`

`B:"Allow Chaotic Draconium Material"=false`

`B:"Allow Conductive Iron Material"=false`

`B:"Allow Constantan Material"=false`

`B:"Allow Dark Matter Material"=false`

`B:"Allow Dark Steel Material"=false`

`B:"Allow Electrical Steel Material"=false`

`B:"Allow Elementium Material"=false`

`B:"Allow Enchanted Metal Material"=false`

`B:"Allow Enderium Material"=false`

`B:"Allow Energetic Alloy Material"=false`

`B:"Allow Fluix Material"=false`

`B:"Allow Invar Material"=false`

`B:"Allow Iridium Material"=false`

`B:"Allow Manasteel Material"=false`

`B:"Allow Mica Material"=false`

`B:"Allow Nickel Material"=false`

`B:"Allow Osmium Material"=false`

`B:"Allow Psimetal Material"=false`

`B:"Allow Pulsating Iron Material"=false`

`B:"Allow Red Matter Material"=false`

`B:"Allow Redstone Alloy Material"=false`

`B:"Allow Refined Glowstone Material"=false`

`B:"Allow Refined Obsidian Material"=false`

`B:"Allow Ruby Material"=false`

`B:"Allow Sapphire Material"=false`

`B:"Allow Signalum Material"=false`

`B:"Allow Soularium Material"=false`

`B:"Allow Terrasteel Material"=false`

`B:"Allow Titanium Material"=false`

`B:"Allow Wyvern Draconium Material"=false`

21. **(This fix is experimental, use at your own risk)** Open the `ProjectRed.cfg` in the server `\config\` folder, scroll to the very bottom and replace the world gen values with this:

```
"world gen" {
    B:"Copper Ore"=true
    I:"Copper Ore resistance"=-50
    B:"Copper Ore retrogen"=false
    B:"Electrotine Ore"=true
    I:"Electrotine Ore resistance"=-50
    B:"Electrotine Ore retrogen"=false
    B:"Marble Caves"=true
    I:"Marble Caves resistance"=-50
    B:"Marble Caves retrogen"=false
    B:"Peridot Ore"=true
    I:"Peridot Ore resistance"=-50
    B:"Peridot Ore retrogen"=false
    B:"Ruby Ore"=true
    I:"Ruby Ore resistance"=-50
    B:"Ruby Ore retrogen"=false
    B:"Sapphire Ore"=true
    I:"Sapphire Ore resistance"=-50
    B:"Sapphire Ore retrogen"=false
    B:"Silver Ore"=true
    I:"Silver Ore resistance"=-50
    B:"Silver Ore retrogen"=false
    B:"Tin Ore"=true
    I:"Tin Ore resistance"=-50
    B:"Tin Ore retrogen"=false
    I:"Volcano resistance"=-50
    B:"Volcano retrogen"=false
    B:Volcanos=true
}
```

22. **(Optional)** Open `battletowers.cfg` and change the line 57 `I:"Minimum Distance between 2 BattleTowers"=` to some greater value. These ugly towers dot the landscape everywhere, while they are supposed to be rare, like dungeons or something. Good setting is 1500 blocks, but I use 1200, as in `I:"Minimum Distance between 2 BattleTowers"=1200`
Also, you can disable the tower destruction once the golem is vanquished - perhaps you may want to make one your home or take it apart for materials, or make a mob farm out of it.

23. **(Optional but very useful)** Open `ftbutilities.cfg`, find line 42, should be `D:backup_timer=2.0` This means that server is backed up every hour; due to the nature of my tests, I needed more, so I changed it to `D:backup_timer=0.5` for backup interval of 30 minutes.

24. (If your server has people playing with 8G RAM or less) Open `randompatches.cfg` and change line 89 `I:readTimeout=` to something like 600 (10 minutes to connect to server). Be careful with this setting on larger servers!

25. There was a problem with Nether Quartz chicken - it didn't spawn in Nether, in short. But it should've. Partly the problem was probably with NetherEx, adding biomes to the hellish plane, so that ended up ruining the precious Quartz Chicken spawn chance. But you can make them spawn in Overworld with this simple setting - open `\config\chickens\chikens.json` and change (line 309) `"spawn_type": "HELL"` to `"spawn_type": "NORMAL"`

26. Also, the overworld chicken spawn is reduced by roosters. These come from mod Hatchery, and are not very popular; to tune down the spawn rates open the `/config/hatchery/hatchery.cfg` and change `I:"Rooster Spawn Chance Probability"=10` to something like `I:"Rooster Spawn Chance Probability"=3`

27. Now that the server is done, it is time to start it! Let it generate the world properly now; make sure you did not forget the step number 15!

28. There are additional client fixes, which you can change in Mod Options in the client main menu; the main ones are provided further, as steps 29 to 32.

29. RPGhud provides a compass at the top of the screen, which may (or may not) appear over some monster's names. To turn it off, select the appropriate setting in the RPGhud options.

30. While you're are at it, you might as well disable pickup widget (bugged in current version).

31. By default mod Neat shows all creatures' health bars above their heads, akin to MOBA-like games; if that is immersion breaking for you, or you don't like it, you can turn it off; select Neat in ModOptions and turn on the option 'only show health bar for entity looked at' (or something like that, you'll see)

32. If you are struggling with low fps, go to Optifine Animation settings, and turn off animated terrain. For some reason, minecraft pre-caches all animated blocks in the game, i. e. stuffs them into your video memory. While it works fine for unmodded minecraft, it does terrible things to mid-range GPU's with modded minecraft - so turn these off and watch as your fps goes beyond 100 easily. You can disable it both in OptiFine or FoamFix.



***

---
That's it for my configuration guide, any additional fixes discovered will be added promptly, so you can always refer to this manual.
There used to be a buggy 32-bit texture pack patch for the modpack compiled by me, but Relentless (credit goes to him on this one) just went and made a good one instead, 64 bit, grab it [here](http://www.mediafire.com/file/i4l2x0iyk5dbgc9/Sphax64x_-_BigBang_Mods_3.zip/file).
The pack is intended for use with Sphax 64 bit vanilla TP, but I use it with 32 bit without any problems.