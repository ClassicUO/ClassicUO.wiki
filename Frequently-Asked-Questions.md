# FAQ List 

* [How do I turn off the pink highlight on my cursor?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#how-do-i-turn-off-the-pink-highlight-on-my-cursor)
* [How do I get this debug gump off my screen?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#how-do-i-get-this-debug-gump-off-my-screen)
* [HELP, I have green boxes around everything on my screen!](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#help-i-have-green-boxes-around-everything-on-my-screen)
* [How do I resize my game window?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#how-do-i-resize-my-game-window)
* [Can I zoom in with ClassicUO?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#can-i-zoom-in-with-classicuo)
* [How do I reset my zoom level?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#how-do-i-reset-my-zoom-level)
* [Can I use Steam with ClassicUO?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#can-i-use-steam-with-classicuo)
* [How do I get Organizer, Buy, and Restock Agents to work in Razor?](https://github.com/andreakarasho/ClassicUO/wiki/Frequently-Asked-Questions#how-do-i-get-organizer-buy-and-restock-agents-to-work-in-razor)

## How do I turn off the pink highlight on my cursor?

### You can toggle "Highlight game objects" in Options > General

![](http://forums.uooutlands.com/index.php?attachments/highlight-gif.1600/)

***

## How do I get this debug gump off my screen?

On the menubar, click "Debug"

![](http://forums.uooutlands.com/index.php?attachments/debug-gif.1601/)

***

## HELP, I have green boxes around everything on my screen!

You simply need to turn off "Debug Mode" in Options > Video 

![](http://forums.uooutlands.com/index.php?attachments/vid-debug-gif.1602/)

***

## How do I resize my game window?

There are 2 ways to do this.

1. Drag the corner of the game window to your desired size.
![](http://forums.uooutlands.com/index.php?attachments/drag-resize-gif.1598/)

2. Input your desired settings in the Options > Video Settings
![](http://forums.uooutlands.com/index.php?attachments/type-resize-gif.1599/)

You can also lock your screen size to prevent resizing by dragging, or moving the gameplay window around the screen.

_Forgive the ghosting at the end, that's from the screen recorder and not the client_

***
## Can I zoom in with ClassicUO?

You can "Enable in game zoom scaling" under Options > Video

To zoom, just use your mouse wheel

_You can also "Save scale after close client" to save your zoom level._
![](http://forums.uooutlands.com/index.php?attachments/zoom-gif.1603/)
***
## How do I reset my zoom level?
You can set a hotkey to go back to the default zoom level
![](http://forums.uooutlands.com/index.php?attachments/reset-zoom-gif.1656/)

***

## Can I use Steam with ClassicUO?

Short Answer: No

Long Answer: No.  The developer of Steam has never released the source code so we cannot support the assistant.  Multiple people have tried to contact him through different means that have been found on the internet, but no one (to our knowledge) has received a response. 

***
## How do I get Organizer, Buy, and Restock Agents to work in Razor?
Open your ClasicUO.exe.Config file with any text editor and add the following into the <appSettings> section.
You can adjust the numerical values to however many of each agent type you'd like to show up in Razor.​

> `<add key="MaxOrganizerAgents" value="20"/> `

> `<add key="MaxBuyAgents" value="10"/> `

> `<add key="MaxRestockAgents" value="10"/>`

***