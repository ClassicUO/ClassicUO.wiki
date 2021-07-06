If your shard doesn't distribute the ClassicUO files, or if you want to use it on a personal shard, the easiest way to install is by using the ClassicUO launcher.  The instructions below will guide you though the simple installation process.  While the launcher is cross-platform, these directions were written for windows.  The steps should be very similar on any OS.

### Prerequisites
- Graphics drivers updated to the latest version available
- A x64 bit OS [ClsssicUO does not support x86]
- An Ultima Online installation [ClassicUO does not provide any asset]

### Download

- Download the launcher from [https://www.classicuo.eu/](https://www.classicuo.eu/)

### Installation

- Extract the downloaded .zip file into a folder.
- Open the folder and run `ClassicUOLauncher.exe` or `ClassicUOLauncher` if you are on an Unix system.

If you are having problems, the launcher may need to gain access.  

**Windows**

Run it as administrator or move the whole launcher folder to another location like `Documents` or `Desktop`.

Install latest VC++ redist from here: https://aka.ms/vs/16/release/vc_redist.x64.exe

**Linux/macOS**

Run the following commands in terminal
```sh
cd ./<path_to_cuo_launcher>
chmod -R 777 ./
chmod +x ClassicUOLauncher
```

- On the initial run the launcher will download the ClassicUO files, you will see a progress bar for the download. The launcher puts these files in the folder `/ClassicUOLauncher-win-x64-release/ClassicUO`
- Set up a profile to connect to your shard by clicking `Edit Profiles`
- On the `Profile` tab click `Add`
  - Give your profile a name
  - Enter your username and password if you'd like it to be saved
  - Enter the server IP and port number.
  - Enter (or search for) the path to your UO files.  These are the actual game files for your server.
  - If its not auto completed, enter your Client version number.  
- Completed Profile page should look similar to below.    
![](https://i.postimg.cc/3NRKvLkH/profile.png)

- If you'd like to use a plugin like Razor or ClassicAssist click on the `Plugins` tab
 - Download your plugin of choice and place it in a folder located at `/ClassicUOLauncher-win-x64-release/ClassicUO/Data/Plugins/NAME OF PLUGIN`  
*(note 1: if the `Data` and `Plugins` folders aren't created, just create them in your file explorer)*  
*(note 2: most plugins will be a zip file so the files will need to be extracted to the listed location.)*  
 - On the `Plugins` tab of the launcher click `Add` and navigate to the Plugin you just installed and click `Open`  
![](https://i.postimg.cc/nrHcZLw7/plugins.png)

- Click on `Save profile` and `BACK`
- Click `LAUNCH` and enjoy

---
### Notes

- ClassicUO Launcher profiles are stored in `%appdata%/Roaming/ClassicUoLauncher`*
- Launcher updates automatically ClassicUO.
- Launcher can take several minutes to start up because it search for updates.