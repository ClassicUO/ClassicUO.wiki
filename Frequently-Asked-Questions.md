<details>
<summary>How to I fix an error that says something about "Ultima, Version=4.3.3.0"</summary>

### Your Ultima.dll is locked. 
 
This has been fixed in most releases, but there are some files that were published before the fix that are still floating around.

1. Go to your ClassicUO folder, then navigate to Data>Plugins>Assistant
2. Right click on Ultima.dll and click Properties
3. At the bottom under "Security" click "Unblock"

![](https://i.postimg.cc/FK0tbgqy/unblock.png)


***

</details>

<details>
<summary>How do I turn off the pink highlight on my cursor?</summary>

### You can toggle "Highlight game objects" in Options > General

![](http://forums.uooutlands.com/index.php?attachments/highlight-gif.1600/)
***
</details>

<details>
<summary>How do I get this debug gump off my screen?</summary>

### On the menubar, click "Debug"

![](http://forums.uooutlands.com/index.php?attachments/debug-gif.1601/)
***
</details>

<details>
<summary>HELP, I have green boxes around everything on my screen!</summary>

### You simply need to turn off "Debug Mode" in Options > Video 

![](http://forums.uooutlands.com/index.php?attachments/vid-debug-gif.1602/)
***
</details>

<details>
<summary>How do I resize my game window?</summary>

### There are 2 ways to do this.

1. Drag the corner of the game window to your desired size.

      ![](http://forums.uooutlands.com/index.php?attachments/drag-resize-gif.1598/)

2. Input your desired settings in the Options > Video Settings

      ![](http://forums.uooutlands.com/index.php?attachments/type-resize-gif.1599/)

You can also lock your screen size to prevent resizing by dragging, or moving the gameplay window around the screen.

_Forgive the ghosting at the end, that's from the screen recorder and not the client_
***
</details>

<details>
<summary>Can I zoom in with ClassicUO?</summary>

### You can "Enable in game zoom scaling" under Options > Video

To zoom, just use your mouse wheel

_You can also "Save scale after close client" to save your zoom level._

![](http://forums.uooutlands.com/index.php?attachments/zoom-gif.1603/)
***
</details>

<details>
<summary>How do I reset my zoom level?</summary>

### You can set a hotkey to go back to the default zoom level

![](http://forums.uooutlands.com/index.php?attachments/reset-zoom-gif.1656/)
***
</details>

<details>
<summary>Can I use Steam with ClassicUO?</summary>

### Short Answer: No

Long Answer: No.  The developer of Steam has never released the source code so we cannot support the assistant.  Multiple people have tried to contact him through different means that have been found on the internet, but no one (to our knowledge) has received a response. 
***
</details>

<details>
<summary>How do I save my Razor profiles when updating to the newest release?</summary>

### _Your Razor profile(s) shouldn't be overwritten, unless you only use the default profile.  If that's the case, follow these directions._

You can simply copy your Razor profiles folder to your desktop, and then paste it back into you Assistant folder after you extract the new files from the zip.

1. Go to your Assistant folder in your ClassicUO install directory [ C:\Program Files (x86)\ClassicUO\Data\Plugins\Assistant ] and copy your [ Profiles ] folder to your desktop.
2. Now extract the contents of the new .zip file into your ClassicUO install directory [ C:\Program Files (x86)\ClassicUO ] overwriting all the files.
3. Copy your [ Profiles ] folder back into the [ Assistant ] folder.
***
</details>

<details>
<summary>How do I get Organizer, Buy, and Restock Agents to work in Razor?</summary>

### Open your ClasicUO.exe.Config file with any text editor and add the following into the `<appSettings>` section.
You can adjust the numerical values to however many of each agent type you'd like to show up in Razor.​

```XML
<add key="MaxOrganizerAgents" value="20"/>

<add key="MaxBuyAgents" value="10"/>

<add key="MaxRestockAgents" value="10"/> 
```


***
</details>

<details>
<summary>How do I get Razor to display counters in the title bar?</summary>

### The current Razor port and CUO cannot display anything in the title bar.
There will eventually be a fix for this, but its not a priority as its an enhancement and not a core feature.

A temporary Work around would be to use the "Display Counters" hotkey in Razor.  This will show your counters in the system message location.

![](https://i.postimg.cc/Yq6Q7nVS/Display-Counters.png) 

![](https://i.postimg.cc/Fs5025Tq/counters.png)


***
</details>