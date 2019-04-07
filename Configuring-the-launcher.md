## First run
When you start the launcher for the first time you will be sent to the settings-page.

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-first.jpg)

If you already used the program before, you might start on the login page. If that is the case, press the settings button to get to the settings page again.

### Game client location
First thing you'll need to do is location where your game client executable is. You do this by clicking on the empty space below `Path to Game`.

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-gameexe.jpg)

By default this will open the `C:\ArcheAge\Working\Bin32\` folder on your PC. This is however **NOT** the location we want to use.

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-gamepath.jpg)

Instead, locate where the game client you want to use is actually installed. And select that one.

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-gamepath-ok.png)

### Authentication Type
Next you will need to tell the launcher type of authentication the select client will use. You can change this by clicking on button below the game path location.

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-auth.jpg)

Currently supported authentication types are:
- MailRu 1.0 (-r) - Use this for Russian client versions before 1.2
- Trion 1.2 (-t) - _Default_ - This should work for NA/EU client versions between 1.2 and 2.9


### Server Address
You will also need to provide the server address or IP of the AAEmu login server you want to connect to.
If you are just using it to test your own local server, you can leave this at the default 127.0.0.1.
If you want to connect to another server, consult that server's owner for the informarion you need to put here

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-server.jpg)

Also note that you can also provide a custom port number here if the server requires a non-default port of 1237


## Other settings
These are the only settings that need to be set up that are required.
Below is a explanation of what the other settings do on the middle/right of the setup page.

### Save Credentials
When checked, `Save Credentials` will make it so the launcher will save your used usernames and password you used to launch a game with. Only the password of the last used username is saved. _(do keep in mind that passwords are stored in plaintext as of this time, which is in a way a security risk)_

### Update Locale and Language
When checked, `Update Locale` will update your game's `system.cfg` to the specified language.

![Image](https://github.com/ZeromusXYZ/AAEmu-Launcher/raw/master/wiki/wiki-setup-locale.jpg)

Click the flag-icon on the right of it to change language you want the game to start in. Even if **not** checked, this language setting will be used for the splash-screen when using `Trion 1.2 Auth (-t)`, but will not change any language settings you may have already set up in-game.
Setting this to a language that isn't supported by the client you are starting, will usually result in the game starting in it's default Korean. There is also a possibility that you will get **"Failed to load commands."** error.

### Hide Splash Screen
When checked, `Hide Splash Screen` will do exactly what you expect it will do. It will make it so the game client won't show the splash-screen when it's starting. This has no effect on startup times, so there isn't really any use of putting this option on unless you really hate splash-screens.

### Skip Intro
When checked, `Skip Intro` will make the game client skip the intro movie you get the first time you run the game. This will _not_ skip the intro splash screens of the game itself like the XLGames/MailRu/Trion logos. This option is only useful after you have deleted your settings for troubleshooting. It doesn't hurt to leave it on however.

### Allow updates
When checked, `Allow updates` will do exactly that. It will allow the launcher to check for and install updates.
By default this is grayed out however and is only enabled if you starting the launcher from a configuration file provided by your game server host, or launching it directly from your game server's website. Even if a custom configuration file is provided by your game server host. This feature might not be enabled. Please consult the server admin for more information.

## Save
When everything is set up you can press the save button and proceed to [Launching the Game](Launching-the-Game)


