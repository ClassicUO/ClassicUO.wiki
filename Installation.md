## How to Download and Install ClassicUO
1. Head over to the development Github and download the [latest release .zip file](https://github.com/andreakarasho/ClassicUO/releases/).
2. Open the .zip folder and extract to a location of your choosing. I chose [**C:\Program Files (x86)\ClassicUO**]
3. When you first run the client it will generate a [**settings.json**] file and close the client.  Open the file and fill in the _Server IP, Server Port, your UO Directory, and UO Client Version_. 

<details>
<summary>Click to open settings.json</summary>

```json
{
"username": "",
"password": "",
"ip": "SERVER IP HERE",
"port": SERVER PORT HERE,
"ultimaonlinedirectory": "C:\\ULTIMA ONLINE\\FILE PATH\\HERE",
"clientversion": "CLIENT VERSION FOR UO",
"lastcharactername": "",
"lastservernum": 1,
"login_fps": 60,
"debug": false,
"profiler": true,
"preload_maps": false,
"saveaccount": false,
"autologin": false,
"reconnect": false,
"reconnect_time": 0,
"login_music": false,
"login_music_volume": 2,
"shard_type": 2,
"fixed_time_step": true
}
```
</details>

4. Run ClassicUO.exe and ENJOY!

_NOTE: Running it as admin is the preferred start up method.​_

***

## Running ClassicUO on MacOS
1. Download the UO client for whichever shard you play on, and extract/install.  This will provide you with all the game files and maps.
2. Download ClassicUO following the steps above.
3. Run ClassicUO (NOT .exe!)

_Note: Razor currently **will not** work on MacOS with mono.  Some other features may not work entirely with MacOS._

***

## Using Multiple Connection Profiles

ClassicUO now has the ability to use different `settings.json` files when starting ClassicUO.exe with the `-settings <filepath>` option.

To utilize this new change just start ClassicUO (or create a shortcut) with the settings option and filepath of your settings file, for example:

`ClassicUO.exe -settings "C:\Users\username\path\to\settings_1.json"`

Or if you're running it via mono on macOS or Linux:

`./ClassicUO-mono.sh -settings "/Users/username/path/to/settings_1.json"`

More commands have been added to specify arguments for launch. 

<details>
<summary>Coming Soon...</summary>

settings

minimized

littlewindow

skipupdate

username

password

password_enc // Non-standard setting, similar to `password` but for already encrypted password

ip

port

ultimaonlinedirectory
uopath
   Settings.GlobalSettings.UltimaOnlineDirectory   // Required

clientversion
   Settings.GlobalSettings.ClientVersion   // Required

lastcharactername
lastcharname

lastservernum
   Settings.GlobalSettings.LastServerNum  ushort.Parse();

fps

debug

profiler

saveaccount

autologin

reconnect

reconnect_time
 
login_music
music

login_music_volume
music_volume

shard_type
shard

fixed_time_step

skiploginscreen

plugins
</details>

***

## Installing Developer Builds
ClassicUO now uses Appveyor to build the dev branch for people that want to test the latest features and bug fixes without compiling themselves.  This is the *MOST UP TO DATE* version of ClassicUO (can be unstable), but is the best way to give updated feedback to the dev team. 

[Quick](https://github.com/markdwags) was kind enough to create a Powershell script to make installing the latest dev preview of both ClassicUO and Razor as simple as possible.

1) Open Windows Explorer, create a new folder for you install (ie: C:\ClassicUO)
2) Open a PowerShell prompt to that folder (from Explorer, hold down-shift and right click and use "Open PowerShell window here") and execute the following command:
```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString(
'https://raw.githubusercontent.com/markdwags/Razor/master/InstallClassicUOAndRazor-NoDefaults.ps1'))
```
3) If this is your first time installing ClassicUO with Razor, you will be prompted to enter some ClassicUO configuration values
4) (Optional) Copy your existing Razor Profiles & Macros folders to the new location, also copy over counters.xml
5) Run this same command at ANYTIME to update both ClassicUO and/or Razor to the latest build.

### You can see a video of the Powershell method by following the link below.
https://www.youtube.com/watch?v=ZvrIayit9Og

***

If you just want to install the latest ClassicUO dev preview you can find the Appveyor dev build on Github [here](https://github.com/andreakarasho/ClassicUO/releases/tag/ClassicUO-dev-preview).  This build is ran every time a commit is made to the dev branch, so it should be the most up to date build possible.

You can extract the .zip into any folder and run like you would a normal build of ClassicUO.  When a new build comes out, just copy the files over your existing dev build.

This version DOES NOT include Razor, so you will need to keep a copy of that locally or download it each time and extract into the dev preview folder.

