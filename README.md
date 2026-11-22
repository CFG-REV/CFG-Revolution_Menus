# CFG Revolution – World at War USB Menu Injection (Xbox 360)

A cfg-style mod menu for **Call of Duty: World at War** on Xbox 360. It runs entirely from a save game.

## Background

I've worked on this project for the past two months. I compared existing mod menu saves with a clean unmodded save game and from that I worked out how a World at War mod menu is stored and how to inject my own code into a savegame.

This used to be done through a website called **CFG Modding**, which no longer exists. Since it went down, there has been no easy way to build or edit these menus. This project brings that ability back and documents how it works, so it isn't lost again.

## How the code is injected

### 1. The save file is a container
An Xbox 360 save is an STFS package. It's a container with a header and the real game save stored inside in 4 KB blocks. Every block has a SHA-1 hash. Those hashes are stored in hash blocks, which have their own hashes, all the way up to a hash in the header. If one byte changes, every hash above it has to be rebuilt, or the console reports the save as corrupt.

### 2. The menu exists in the saved dvars
Inside the game save is a list of **saved dvars** (game settings). When the save loads, the game recreates each dvar with its saved value. A mod menu is just a long list of extra dvars added to that list.

Each dvar is stored as:

```
[4-byte length][name][4-byte length][value + CR]
```

All the dvars are joined end to end and cut into **1016-byte chunks**. Each chunk is prefixed with the byte `0x7F` (1017 bytes per chunk), and the last chunk is padded with `0xFF`. Two size fields elsewhere in the save have to be updated by the same amount when the dvar list grows or shrinks.

### 3. `activeaction` starts the menu
The dvar, `activeaction`, is bascially to run as console commands as soon as the save loads. 
The menu uses it to:

- set up the menu dvars and visuals
- bind the whichever button you choose to open the menu
- load code on start or force kill the game to go back to the main menu

### 4. The menu itself is just dvars
Each menu page is a dvar that draws its text and rebinds the D-pad and buttons to move up and down, select and go back. Selecting an option runs another dvar with `vstr`. Colour codes (`^1`, `^7` …) and button icons style the text and the background box and tint come from in-game render dvars.

### 5. Rebuilding the save
After the new dvar list is written in, every block hash is recalculated up to the header. The last step is to **Rehash and Resign** the save in [Horizon](https://www.wemod.com/horizon), then copy it to a USB drive and load it on the console.

### Limits I found
- Keep a menu to about **550 dvars / ~80 chunks**. Bigger saves crash while loading (`failed allocating 49 bytes` / `MT_AllocIndex failed`).
- Dvar names must be unique, and upper/lower case doesn't count.

## Injection tool – coming soon

I'm finishing a tool that does all of this for you:

- **Inject**: write your menu as a plain text `.cfg` file (one `name value` per line) and the tool puts it into a clean save and rebuilds all the hashes.
- **Extract**: pull the menu out of an existing modded save back into an editable `.cfg` file. This is so you can see the code of existing mod menus if there is a command you like and want to put it in yours.
- Button icon tags such as `{BTN_A}`, `{BTN_X}` and `{BTN_BACK}` for menu text.

It is mostly complete just working on a few bugs.
It will be released here once it's ready.

## Download

**[Download the CFG Revolution v1 save](https://www.nexusmods.com/callofdutyworldatwar/mods/140)**

## Getting into the menu

1. Load the save on your console.
2. The menu starts itself and opens the **Map Launcher**. Pick a zombies map (Nacht, Verruckt, Shi No Numa or Der Riese), go to the main menu, or stay in the campaign.
3. In game, press **Back** to open or close the menu.

The message of the day on the main menu shows `CFG Revolution v1 | Press BACK In Game To Open | Made In 2026`.

## Controls

| Button | Action |
|---|---|
| **Back** | Open / close the menu |
| **D-pad Up / Down** | Scroll |
| **X** | Select |
| **B** | Back to the previous page |
| **D-pad Left** | Free move (hides the menu box so you can look around) |

The controls are shown in a bar on screen. You can move it or turn it off in Menu Settings.

## Menus

### Main Menu
Player Menu · Fun & Game Settings · Weapons Menu · Drops & Perks · Round Selector · Teleports · Visions · Prestige Selector · Clan Tags & Gamertags · Custom Binds · Menu Settings

### Player Menu
God Mode · Noclip · UFO Mode · Notarget · Max Points · Field Of View · Type A Command · Repeat Last Command · Type A Message · Say Message · Other Players (host kick options)

### Fun & Game Settings (2 pages)
- **Zombies:** Freeze Zombies · Stop Spawning · Spawn Zombies · Zombies Can't Hit You
- **Map:** Turn On Power · Box Never Moves · Move The Box
- **Movement & physics:** Super Speed · Super Jump · Low Gravity · Ice Floor · Slow Motion · Bodies Float
- **Visual / HUD:** Dev Sphere · Paintball Mode · Crazy Tracers · Wallhack · Disco Screen · Stance Icon · Show FPS · Compass · Scoreboard Colour

### Weapons Menu
Give All · Give Ammo · Infinite Ammo · Clip Size · Drop Weapon · Laser Pointer · Gun Position X / Y / Z · Gun Roll · Reset Gun Position · **Guns**

**Guns (2 pages):** Ray Gun · Porter's X2 Ray Gun · Wunderwaffe · Wunderwaffe DG-3 · Flamethrower · Pack-a-Punched PTRS-41, Panzerschreck, MG42, .30 cal, PPSh, STG-44, Thompson, Double Barrel, Trench Gun, BAR and .357 Magnum · Bouncing Betties · Monkey Bombs

### Drops & Perks (2 pages)
- **Power-ups:** Max Ammo · Insta-Kill · Double Points · Nuke · Carpenter
- **Perks:** Juggernog · Speed Cola · Quick Revive · Double Tap
- **Extras:** Rapid Fire · Fast Reload · Long Knife · Unlimited Sprint · No Fall Damage · Bleedout Time · Revive From Far

### Round Selector
Type A Round · Next Round · Previous Round · Dog Round · Round 10 · 25 · 50 · 100

### Teleports
Spots for each map:
- **Nacht:** Spawn · Upstairs · Magic Box · Roof · Out Of Map
- **Verruckt:** Quick Revive · Juggernog · Double Tap · Speed Cola · Power Room
- **Shi No Numa:** Double Tap · Juggernog · Quick Revive · Speed Cola · River
- **Der Riese:** Spawn · Juggernog · Double Tap · Quick Revive · Speed Cola

### Visions (2 pages)
Third Person · Third Person Range · Fullbright · Poison / Flame / Water / Revive / Depth Vision · Colour Squares · Skip PVS · Single Cell · No Texture Filter · Mip Bias · Sun Colour · Sun Light · Shiny World · Contrast · Brightness · Fog

### Prestige Selector
Shows each prestige icon (1–11) on screen. Pick one to set that prestige.

### Clan Tags & Gamertags
- **Clan tags:** type your own, or pick CFG · REV · {CR} · @CFG · RAIN · CYCL · MOVE · CYLN · @@@@ · ....
- **Gamertags:** CFG.Revolution · CFG.REV.Zombies · Infected.By.REV · Long.Live.CFG · CFG.On.Top · REV.Is.Back · Powered.By.CFG · Join.CFG.REV · Zombie.Slayer.REV · CFG.Revolution.v1
- View Scoreboard

### Custom Binds
Put an action on any D-pad direction (up, down, left, right) so you can use it without opening the menu. Turn custom binds on/off, or reset to the default binds.

Actions: God Mode · Noclip · UFO Mode · Give All Weapons · Give Ammo · Max Points · Max Ammo / Insta-Kill / Nuke Drop · Third Person · Freeze Zombies · Slow Motion · Fullbright · Hide HUD · Drop Weapon · Next Round · Nothing

### Menu Settings
- **Menu Background:** Black Box · overlay_low_health · logo_cod2 · hud_grenadepointer · lagometer · None
- **Menu Theme:** 7 colour themes for the header and divider
- **Menu Colour (screen tint):** Blue · Red · Blue & Red · Green · Cyan · Pink · Purple · Gold · Orange · Ice · Sunset · Toxic · Night Vision · Black & White · Sepia · High Contrast · Inverted · Dark / Purple / Red Blur · None
- **Menu Sounds:** On / Off
- **Menu Controls:** move the controls bar (5 positions) or turn it off
- Fast Restart · Map Launcher · Quit To Main Menu

## How the menu works inside

The whole menu is plain console commands stored in dvars. There's no script or game file mod.

- **`activeaction`** runs when the save loads. It turns on cheats and developer mode, sets up the console text the menu is drawn with, binds **Back** to open the menu, and opens the Map Launcher.
- **Pages:** every page is one dvar. Opening a page redraws the text lines and sets four "slots" for the current option: `U` (up), `D` (down), `E` (select) and `B` (back). The D-pad and X/B buttons always run `vstr U`, `vstr D`, `vstr E` and `vstr B`, so moving through the menu just changes what those slots point to.
- **Text:** menu lines are drawn as `vstr` messages, using colour codes (`^1` red, `^7` white …) to highlight the selected option. Words are joined with dots because the text can't contain spaces.
- **Box and tint:** the background box is the sun sprite, swapped for a different image and stretched across the screen. The colour tint uses the film tweak dvars. Closing the menu puts the sun and binds back to normal.
- **Bottom bar:** the controls bar is the ga
me's version text (`cg_drawVersion`) with button icons in it.

## Size

The menu is about **509 dvars**. That's close to the safe limit of about 550 dvars / 80 chunks. Bigger saves crash while loading.
