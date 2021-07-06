If your shard doesn't distribute the ClassicUO files, or if you want to use it on a personal shard, the easiest way to install is by using the ClassicUO launcher.  The instructions below will guide you though the simple installation process.  While the launcher is cross-platform, these directions were written for windows.  The steps should be very similar on any OS.

# Before running makes sure you have
- Graphics drivers updated to the latest version available
- A x64 bit OS [ClsssicUO does not support x86]
- An Ultima Online installation. **<u>ClassicUO does not provide any game asset</u>**

---
# Download

- Download the launcher from [https://www.classicuo.eu/](https://www.classicuo.eu/)

---
# Installation on Windows
### Prerequisites
- Install latest VC++ redist from here: https://aka.ms/vs/16/release/vc_redist.x64.exe

### Installation
- Extract the downloaded `ClassicUOLauncher-win-x64-release.zip` file into a folder.
- Open the folder and run `ClassicUOLauncher.exe`.

If you are having problems, the launcher may need to gain access. Run it as administrator or move the whole launcher folder to another location like `Documents` or `Desktop`.  

---
# Installation on Linux
### Prerequisites
- Install zlib with the following command 

Ubuntu/Mint
```sh
sudo apt-get install -y libz-dev
```
RedHat-based: Fedora, Oracle Linux, etc
```sh
sudo dnf install zlib-devel
```

### Installation
- Extract the downloaded `ClassicUOLauncher-linux-x64-release.zip` file into a folder.
- Open the folder and run `ClassicUOLauncher`.

If you are having problems, the launcher may need to gain access.
Run the following commands in terminal
```sh
cd ./<path_to_cuo_launcher>
chmod -R 777 ./
chmod +x ClassicUOLauncher
```

---
# Installation on macOS
### Prerequisites
- You will need Brew. Install it with the command 
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Install zlib with the following command 
```sh
brew install zlib
```

### Installation
- Extract the downloaded `ClassicUOLauncher-osx-x64-release.zip` file into a folder.
- Open the folder and run `ClassicUOLauncher`.

If you are having problems, the launcher may need to gain access.
Run the following commands in terminal
```sh
cd ./<path_to_cuo_launcher>
chmod -R 777 ./
chmod +x ClassicUOLauncher
```

---
# How do i start to play?
- On the initial run the launcher will download the ClassicUO files, you will see a progress bar for the download. The launcher puts these files in the folder `/ClassicUOLauncher-{win|linux|osx}-x64-release/ClassicUO`
- Set up a profile to connect to your shard by clicking `Edit Profiles` [or if it's your first run hit the big button `Create your first profile!`
- On the `Profile` tab click `Add`
  - Give your profile a name
  - Enter your username and password if you'd like it to be saved
  - Enter the server IP and port number.
  - Enter (or search for) the path to your UO files.  These are the actual game files for your server.
  - If its not auto completed, enter your Client version number that you want emulate [examples: like `2.0.4c` or `7.0.50.1`].  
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
# Notes

- ClassicUO Launcher profiles are stored in `%appdata%/Roaming/ClassicUoLauncher`*
- Launcher updates automatically ClassicUO.
- Launcher can take several minutes to start up because it search for updates.