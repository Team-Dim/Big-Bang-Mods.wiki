# Table of Contents
  1. [Installing Twitch Launcher](#installing-twitch-launcher)
  2. [Download the modpack from Twitch Launcher](#download-the-modpack-from-twitch-launcher)
  3. [Post installation](#post-installation)

  ## Indexes
  * [Guide of selecting modpack version](#guide-of-selecting-modpack-version-for-twitch-launcher)

# Installing Twitch Launcher
1. Visit [`Twitch Launcher's website`](https://app.twitch.tv/) and download the executable 

2. Run the executable and install it.

3. Now click on the `mods` tab ![Imgur](https://i.imgur.com/fIFZlvC.jpg?1) and then `Minecraft` section ![Imgur](https://i.imgur.com/kiPqwFw.png?1) click `enable` to actiavte the Minecraft plugin.
   
4.  The launcher will reload and asks you to install Minecraft. ![Imgur](https://i.imgur.com/u8N2fMw.png) obviously you have to click `Install`. If everything works as expected, you should land in this page ![Imgur](https://i.imgur.com/wunp4OF.png)

# Download the modpack from Twitch Launcher
1. In the Minecraft section , click `Browse All Modpacks` and search for `big` or `bigbang` in the `search` tab. ![Imgur](https://i.imgur.com/OgRLZUH.png) click on the modpack and navigate to `versions` tab ![Imgur](https://i.imgur.com/O1LDscJ.png)

2. Download your preffered version. You can refer to [`Guide of selecting modpack version`](#guide-of-selecting-modpack-version-for-twitch-launcher)

# Post Installation
1. [Find out how many logical processors(threads) your PC has](https://support.microsoft.com/en-hk/help/4026757/windows-10-find-out-how-many-cores-your-processor-has)
2. Back in Twitch Launcher , at the top left corner , click the `Menu` button and `File -> Settings` ![Imgur](https://i.imgur.com/CmPB5Lk.png?1)
3. Goto `Minecraft` tab and scroll to the bottom. Drag the Memory slidebar to at least 6GB. (We recommend 8+GB) ![Imgur](https://i.imgur.com/VRq6BwM.png?1)
   
4. At the bottom input field `Input arguments here`, paste the following:
   ```
    -XX:ParallelGCThreads=# -XX:+UnlockExperimentalVMOptions -XX:+UseBiasedLocking -XX:+UseLargePages -XX:+UseConcMarkSweepGC -XX:CMSInitiatingOccupancyFraction=15 -XX:-UseAdaptiveSizePolicy -XX:+ExplicitGCInvokesConcurrent -Dfml.readTimeout=600
   ```
   **REPLACE `#` WITH THE AMOUNT OF LOGICAL PROCESSORS YOU HAVE!** e.g. `-XX:ParallelGCThreads=4`

[Here](https://support.microsoft.com/en-gb/help/4026757/windows-10-find-out-how-many-cores-your-processor-has) is an official guide for how to find your logical cores.

The following steps are optionally , but is recommended.

5. Goto [OptiFine.net](https://optifine.net/downloads) and download its installer. Extract it AS A MOD and save it to somewhere you can open later.
   
6. Click the three dots on your profile and `open folder` ![Imgur](https://i.imgur.com/n0vhbrJ.png)
   
7. Place your OptiFine_MOD.jar into the `mods` folder
   

# Guide of selecting modpack version for Twitch Launcher
In Twitch Launcher , BigBangMods is divided into 3 stages:
* **Release (Stable, 200+ mods)**: Everything should work flawlessly and in optimal performance. Most players are encouraged to install this.
* **Beta (Development Builds, 100+ mods)**: This is a derived branch from `Release`. It should be stable , but includes some changes that we haven't qualified yet. If you are a Minecraft enthusiast and are willing to test out some new features, this branch is the one for you. BE REMINDED THAT THIS CAN BE INSTABLE!
* **Alpha (Immature)**: This branch only exists when a new Minecraft Forge version appears. Mods are relatively fewer than the other branches , and may often introduce breaking bugs into your Minecraft instance. Modpack OR mod developers for the ultimate bleeding edge experience should choose this.
  
Not every version includes `server pack`. Therefore when choosing your version , be reminded that you should [check](https://minecraft.curseforge.com/projects/bigbangmods/files) whether it includes server pack if you want to play multiplayer. (However , you can [build your own server files](../server/build_server.md).)