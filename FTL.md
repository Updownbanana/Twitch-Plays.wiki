The program that this repo was originally created for. This program allows Twitch chat to control a local game of [FTL: Faster than Light](https://store.steampowered.com/app/212680/FTL_Faster_Than_Light/) using simulated mouse clicks and key presses. All mouse click coordinates are calibrated to a 1080p monitor with the game in fullscreen. 

## Commands

These commands can be entered into Twitch chat and will be executed immediately when they are received. 

- **power [system]** - Adds power to the specified system. Certain purchasable systems may not work properly at the moment since their order is not guaranteed. The system names available are:
  
  - shields
  
  - engines
  
  - medbay
  
  - oxygen
  
  - teleporter
  
  - cloaking
  
  - mindcontrol
  
  - hacking
  
  - weapons
  
  - drones 

- **fire [weapon] [x] [y]** - Fires the specified numbered weapon at the specified coordinate point on the screen. 

- **ship** - Opens the ship menu to view upgrades and weapons. 

- **upgrade [system]** - Upgrades the specified system from the ship menu. Uses the same list of systems as power. 

- **move [slot1] [slot2]** - Move the weapon in the specified slot to another slot from the ship menu. 

- **rename [crewmember] [name]** - Changes the specified numbered crewmember's name. 

- **dismiss [crewmember]** - Dismisses the specified numbered crewmember if the ship menu is open. 

- **jump** - Opens the jump menu. Jumping is currently not possible and must be done manually. 

- **store** - Opens the store menu. 

- **buy [tab] [section] [item]** OR **buy [section] [item]** - Buys the shop item in the specified numbered tab, section, and item slot. Currently cannot buy basic supplies and repairs. 

- **sell [item]** - Sells the specified numbered item from the player's inventory, if the player is in a shop. 

- **back** - Exits the current menu. 