# Installation
Installation required the following programs to run. Each can be obtained for free:
* Python 2.7 (With PATH)
* FFMPEG (with PATH)
* Node.JS
* Windows Build Tools 4.0.0
* Google Developer Youtube-Data-API Key (https://console.developers.google.com/)
* Discord Developer App Bot Token (https://discord.com/developers)
* (optional) Visual Studio Code

### Python 2.7 Installation
* Python 2.7.15 can be found here: https://www.python.org/downloads/release/python-2715/
* Download the installer and under the customization options, ensure you check: ADD TO PATH

![](https://www.codeooze.com/img/coding/python-2715-windows-install/python-2715-windows-install-03.png)

### FFMPEG Installation
* The FFMPEG Installation can be found here: https://ffmpeg.zeranoe.com/builds/
* This site documents how to install FFMPEG. Follow steps 2-4 here: http://blog.gregzaal.com/how-to-install-ffmpeg-on-windows/

### Node JS
* The Node JS installer can be found here: https://nodejs.org/en/download/
* Just follow the installer instructions and you should be good.

### Windows Build Tools 4.0.0
* Once you have installed Node JS globally and have added npm to PATH:
1. Open an Elevated CMD or Powershell terminal
2. Type the following: `npm install --global windows-build-tools` or `npm install --global windows-build-tools@4.0.0`
3. Ensure that WBT gets installed completely without errors

### Google Developer Youtube-Data-API Key (https://console.developers.google.com/)
* Currently, a Google Developer Youtube-Data-API key is required for the youtube music functionality to work. You can obtain a key by signing up for a google account and requesting a YT-DATA-API key here: https://console.developers.google.com/

### Discord Developer App Bot Token (https://discord.com/developers)
* In order to run your own variation of the bot, you will need a Discord Developer App Bot Token. This is essentially a secret key that allows you to control the entirety of the bot. Be sure not to reveal this key accidentally! Go to the link and set up your discord account. Then create a new bot application. 
* This website can help guide you through the process: https://discordpy.readthedocs.io/en/latest/discord.html

# Final Steps and Running the Bot
Once the necessary programs and keys have been obtained, read the following to get the bot up and running
1. Clone the Git to your computer
2. Add a folder within the SRC folder labeled "config"
![](https://i.imgur.com/A8tHHef.png)
3. Move the Config_Example.js in the SRC folder to the config folder and rename the file to Config.js
![](https://i.imgur.com/MV0yDWr.png)
4. Open the new Config.js file and add the appropriate information. 
   - To obtain Discord channel and user IDs, you must enable Discord Developer Mode
   - You can enable discord dev mode by going into Discord Settings > Appearance > Developer Mode
     ![](https://i.imgur.com/1TRb9Nq.png)
   - From there, you can right click > Copy ID to obtain the ID's of certain discord elements/users
3. Open a CMD or Node terminal
4. Navigate to the bot directory src folder
5. Initiate an `npm install` command
6. All necessary packages should install
7. Within the config.js file, add appropriate API keys
7. Now you will need to configure moderator roles. Open the Roles folder
7. Open the Roles.json file
8. Add the appropriate role names to the moderatorRoles array. Be sure to follow the formatting with commas and quotations:
   - "[role]", "[role2]", "[role3]"
   - ![](https://i.imgur.com/iTQojSx.png)
   - Here are a list of the default roles. You need to add at least one role from each category to the server and apply them.:
```{
    "adminRoles" : [
        "Tech Support",
        "Admin",
        "Administrator"
    ],
    "moderatorRoles" : [
        "Skynet Operator",
        "Moderator",
        "Mod",
        "Ultimate Supreme Owner",
        "Dev"
    ],
    "bannedRoles" : [
        "Spam Ban",
        "LockMusic",
        "Temp Ban"
    ],
    "botRoles" : [
        "Skynet",
        "Bot",
        "The Derp Bot"
    ]
}
```
8. Once added, run the bot via the Node terminal with: `node thederpbot.js`