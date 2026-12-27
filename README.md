# Fortune's Weave Access

Screen-reader mod for fefw-recomp, the PC build of Fire Emblem: Fortune's Weave, update 131072, on Windows and on Linux, including the Steam Deck. The mod announces “Fortune's Weave Access ready.” when it loads.

Download the free build from the [releases page](https://github.com/zersiax/FortunesWeaveAccess-public/releases/latest): `FortunesWeaveAccess-<version>-win64.zip` for Windows, or `FortunesWeaveAccess-<version>-linux-x64.zip` for Linux. You can also install it with the Accessibility Mod Manager. Patreon supporters get new versions there first, and each one comes to the free build later.

## Install on Windows x64

Extract the Windows ZIP to a writable folder, open **FortunesWeaveSetup**, and run **Setup.cmd**. Enter the path to your own decrypted game dump for update **131072**. Use a folder containing `exefs` and `romfs`, a supported base/update dump, or a `.nup` package. Folder dumps need the complete merged RomFS. Start your screen reader before setup finishes. Setup launches the prepared game automatically. The first announcement is “Fortune's Weave Access ready.”

If you install with the mod manager, choose your fefw-recomp folder, the one with `fefw-launcher.exe`. The manager asks whether it may run the mod's setup script. That script runs Setup in that folder without asking anything, which takes a minute or two, or several minutes when it prepares the game. If you already set the game up in fefw-recomp's own launcher with a dump folder, Setup finds the dump there and finishes the installation; then open **fefw.exe** in that folder to play. Otherwise the manager's output says to run **FortunesWeaveSetup\Setup.cmd** in that folder once. It asks for your dump as above.

To update, close the game first. The mod manager rebuilds the mod by itself after an update. With the ZIP, extract the new version and run its **Setup.cmd**. Setup asks for your dump only while the game is not yet prepared. After that it finds the dump in the game's settings, so leave the dump where it is, and an update takes a minute or two. If the mod manager reports that Setup could not rebuild the mod, it keeps the previous version installed, and the game keeps that version of the mod. The output says why, usually that the dump is no longer where the game was prepared from. Run **FortunesWeaveSetup\Setup.cmd** in the game folder, enter where your dump is now, and update in the mod manager again.

To uninstall, close the game first. In the mod manager, uninstall the mod there. The manager asks whether it may run the mod's uninstall script, which removes the mod that Setup built, together with its settings. Your saves and the game stay. Without the manager, delete the **mods\FortunesWeaveAccess** folder in the game folder. The game runs without the mod as it is. fefw-recomp's launcher then reports on its Play page that the build is out of date; building it again there leaves out the mod's hooks.

Setup downloads the version of the [fefw-recomp](https://github.com/metrist38/fefw-recomp/releases) port this mod was tested with, currently **v0.7.0-beta.1**, so it needs an internet connection. If that version is no longer published, Setup warns and uses the newest one. To try the newest port instead, run `Setup.ps1` with `-LatestPort`.

The default game folder is `%LOCALAPPDATA%\FortunesWeaveAccess\Game`. Open **fefw.exe** there for subsequent play. To choose another installation, run `.\Setup.ps1 -GameDir 'D:\Games\FortunesWeave' -RomPath 'D:\Dumps\FortunesWeave'` in PowerShell. Use a writable installation directory and close the game before updating. For setup failures check `setup.log` in the game folder. For speech or braille issues search `fefw.log` there for `Prism`.

Every announcement goes to both speech and braille. To use a particular speech output instead of the best available one, set the environment variable `FORTUNES_WEAVE_SPEECH` to its name, such as `SAPI`, before starting the game.

## Install on Linux and the Steam Deck

On Linux, the game runs through Proton or Wine as the same Windows program. The mod speaks through Orca or Linda, the screen reader based on NVDA. Start your screen reader before the game. For Orca, that can be the Steam Deck's own screen reader, and it must be Orca 49 or newer. Linda needs no setup of its own for this game: while Linda runs, the game's start script and its Steam shortcut connect the game to it. When the game runs under plain Wine rather than Proton, the mod can also use Speech Dispatcher without a screen reader. Linux support is new. If something does not work, report it and include `fefw.log` from the game folder.

Extract the Linux ZIP to a writable folder. In a terminal in that folder, run `bash FortunesWeaveSetup/setup.sh`. If you install with the mod manager, choose your fefw-recomp folder, the one with `fefw-launcher.AppImage`, and run the same command in that folder. On Linux the mod manager does not run setup itself, so run that command again after every update. For the same reason, uninstalling there leaves the mod in the game: delete `mods/FortunesWeaveAccess` in the game folder as well. Enter the path to your decrypted game dump for update **131072**, as on Windows. Setup downloads the Linux package of the fefw-recomp version this mod was tested with, currently **v0.7.0-beta.1**. It then prepares the game from your dump, builds the mod and installs it. It needs an internet connection and `curl` or `wget`.

Setup then asks whether to add the game to Steam. Answer **y** to play from Steam, including the Steam Deck's Game Mode. Setup closes Steam and adds **Fire Emblem: Fortune's Weave (recomp)** with the setting the mod's speech needs. It then starts Steam again. If you added the game with the launcher's own **Add to Steam** button instead, run setup again with `--steam` to give the shortcut that setting. The setting goes in the shortcut's launch options, just before `%command%`. Anything you put in front of it stays, such as Linda's own `linda --wine-exec`.

To play from the desktop, start **FortunesWeaveAccess.sh** in the game folder with your screen reader running, then press **Play** in the launcher. Start the launcher this way rather than opening `fefw-launcher.AppImage` directly: the script tells Wine where the mod's speech bridge is, and connects the game to Linda when Linda is running.

The speech bridge to Orca needs Proton 11 or newer, Proton Experimental or GE-Proton. Proton 10 and older drop the setting it relies on. In Steam, choose one under the game's **Properties**, **Compatibility**. The launcher's **Play** button uses Proton Experimental when Steam has it.

The default game folder is `~/.local/share/FortunesWeaveAccess/Game`. `bash FortunesWeaveSetup/setup.sh --help` lists the options, such as `--game-dir`, `--rom` and `--no-launch`. The mod's own keys need a keyboard. On a Steam Deck, connect one, or bind the keys you use to buttons in Steam Input.

For speech problems, search `fefw.log` for `Prism`. Each line names the speech output in use, such as `Orca`. With Linda, the lines say `NVDA`, because Linda answers the game as NVDA would. To choose one, set `FORTUNES_WEAVE_SPEECH` to its name before starting `FortunesWeaveAccess.sh`, for example `FORTUNES_WEAVE_SPEECH="Speech Dispatcher"` under plain Wine. In Steam, put it in front of `%command%` in the game's launch options.

## Reading the game

What you do cuts speech short: moving the cursor, changing menus, turning a page or pressing one of the mod's keys interrupts whatever is being read. What the game does by itself waits its turn. This includes hits, experience, level-ups, popups, phase banners, enemy moves, a tutorial that pops up, the start of a conversation and the cursor returning to the map. A run of these is read in full and in order. The first one after your own action still interrupts, so confirming an attack cuts the forecast short. During a long enemy phase, speech can fall a few seconds behind the game. Any key or button that changes what is selected brings it up to date. In `fefw.log`, a line that waited is marked `queued`.

Press **H** to hear the current screen's button prompts, including arrows and controls shown only as symbols. The reader includes the controller input, its default keyboard equivalent when one is mapped, and the position of visible page or tab indicators. **Shift+H** repeats the last game announcement in speech and braille. During dialogue, use **Q** when the game shows **Text Log**. In the log, **1** moves to an older line, **2** moves to a newer line, and **Escape** resumes the conversation. The reader follows the highlighted speaker and line.

Press **T** to read every text on the current screen, from top to bottom. Texts side by side on one row are read together. Use this on screens the mod does not yet read in full, such as facility details, a shop's description panel or a stat panel. **]** reads the next row of the screen and **[** the previous one (the two keys right of **P** on a US layout), so you can review a long screen a row at a time in speech or braille. The review starts again at the top when the screen changes. Button icons are named with their default keyboard key.

“Dimmed” means the game draws the focused menu label in its gray style. You can still review its description and cost. This includes grayed-out arts.

In **Tutorials**, **1** and **2** choose a topic, **3** and **4** turn its pages, and **Q** and **E** change categories. You hear the topic, its new marker when shown, the page number, and the page text. Other menus using the same artwork can also announce new, locked, checked, equipped, and item-drop badges on the highlighted option.

Numbered support hearts read their displayed level. Support-menu conversation ranks include their lock marker when shown. Preference symbols read as one star, two stars, or a scribble. The motivation notification counts the lit flames out of three for each visible portrait. When several appear together, the announcement identifies them by position.

On a fresh save, the game goes straight into the opening sequence. The mod reads the autosave notice, prologue chapter and location captions, and the speaker and dialogue. It announces the highlighted difficulty and mode with their descriptions as you move.

During character creation, each appearance page announces the highlighted option. Skin tone and hair color include an approximate English color description and a position, such as “dark teal, 10 of 16.” Use the number keys 1 and 2 for up and down, and 3 and 4 for left and right. Enter accepts the highlighted option.

When the name keyboard opens, the mod reads the prompt, current name and character limit. Type with your physical keyboard, use Backspace to delete, and press Enter to accept. The Confirm page reads back the name and the highlighted action. Choose Rename to edit it again. Per-key feedback on the on-screen keyboard is still pending. The mod also reads the highlighted response to Fortuna’s question about insects.

With an existing save, the mod reads update notices, the highlighted title-menu item and its help text, and the current Yes or No choice in the Continue prompt. On the default keyboard layout, press 1 to move up, 2 to move down, and Enter to confirm.

## Cutscenes

The animated movies have audio description. By default a recorded voice describes what is on screen between the lines of dialogue, a little louder than the characters' voices, and the game's sound is lowered by 4 dB while it speaks. Press **O** to switch the descriptions between the recorded voice, your screen reader and off. **Shift+O** goes the other way. With the screen reader, each description is read at its moment in the movie, after anything you are already hearing. Press **P** to have your screen reader also read the subtitles as they appear. Press **U** to make the recorded voice louder and **Shift+U** to make it quieter, 2 dB at a time, to suit your hearing. These keys work during a movie, and the mod remembers your choices.

When you skip a movie, its description stops too. A description that is still speaking when a movie ends finishes its sentence. Scenes played with the game's own characters and dialogue boxes are read as dialogue and have no description. Movies from later chapters have not been tested in play yet.

The recorded voice also has its own entry in the Windows volume mixer, “Fortune's Weave Access cutscene descriptions”. To change how far the game is lowered, edit `ducking_db` in `mods\FortunesWeaveAccess\settings.ini` in the game folder, from 0 (not at all) to 30. The same file holds your other cutscene choices, with the voice's level as `description_volume_db`. If the game ever stays quiet after a crash during a movie, start it again and its volume comes back.

The descriptions were written and recorded with SceneTell.

## Information and party status

Open **Information** and choose **Roster** to review one ally at a time. **3** and **4** change allies. **Q** and **E** change pages, including equipment, magic, abilities and combat arts. The reader announces the new page and its entries. Equipment and spells include the remaining and maximum uses shown on the page.

Choose **Unit List** to compare allies. **1** and **2** change the highlighted ally. **Q** and **E** switch between the status, skills, combat stats and basic stats tables. On **Skills**, you hear each skill and its Skill Lv in screen order. For example, “Black Magic A, proficient. White Magic C. Authority D, deficient.” A gray grade adds “dimmed.” **G** repeats the row with each skill's progress toward its next grade, such as “Sword E+, 40%.” On the full **Stats** profile, **G** also reads the movement skills shown there, including Infantry and Riding.

Press **Enter** on an ally for their full profile. **3** and **4** change profile pages, **Q** and **E** change allies, and **G** reads the current page. When the game offers **Toggle Info**, press **R** and move the cursor to read the focused description and any accompanying weapon stats.

**Shift+G** reads your gold and Renown when a menu header shows them, such as the Base Menu or a shop, and the party's combined HP, remaining magic, LP and average level when the party panel is visible.

The profile reads the unit-type icon beside the class name. In the **G** readout, increased, decreased, or maximum follows the stat carrying that marker. Equipment can also have equipped, locked, drop, or effectiveness badges.

### Skill levels

The letters after Sword, Spear, Black Magic and the other skills are each unit's **Skill Lv**. They run from E, the lowest, through E+, D, D+, C, C+, B, B+, A and A+ to S and S+. A unit needs a high enough Skill Lv to equip stronger weapons, and reaching a new Skill Lv can teach magic, combat arts and abilities, which differ from unit to unit. Skill Exp earned in battle raises it, and the results screen reads how much each skill gained.

The game colors a unit's strong skills yellow and weak skills blue. The mod reads these as “proficient” and “deficient” after the grade. A proficient skill earns more Skill Exp. Shop and storage lists say which Skill Lv a weapon requires, for example “Requires Sword E.”

## Base Menu, inventory and storage

Press **Tab** while exploring to open the Base Menu. Its title is read with your gold, for example “Base Menu. Gold 1,200. Inventory.” Shop screens read gold the same way, and gold is read again whenever it changes, such as after a purchase.

Choose **Inventory** and pick an ally to hear their class, level, HP, items and Skill Lv. The equipped weapon is marked “Equipped” in the item list. Magic or anything else equipped from outside the list comes first, under Equipped.

Choose **Items** to manage that ally's items next to the shared storage. When you move between the two lists, you hear which one you are in: the ally's name or “Storage.” An empty slot reads “Empty slot.” A storage item that an ally is carrying says who, for example “Held by Peter.” Weapons in storage and shops say which Skill Lv they need, such as “Requires Bow E.” Choose **Trade** to swap items with another ally. Moving between the two lists names the ally whose items you are on.

## Battle preparation

When a chapter offers **Select Units**, highlight an ally to hear their deployment status and the number of slots filled. A lock is announced as **Fixed deployment**. **Enter** toggles an eligible ally. **C** switches between portraits and a table with the same deployment information.

In **Swap Spaces**, moving the cursor reads the occupant, coordinates, terrain and whether the square is a deployment space or a fixed position. Press **Enter** to select a space, move to the other space and press **Enter** again. A successful exchange announces where both occupants ended up. **Escape** clears the selection or returns to the preparation menu. Choose **Fight!** when ready.

## First battle

Combat Training starts with the battle objectives and Zenon’s movement lesson. When the tutorial says **Confirm**, use **Enter** on the default keyboard layout.

Tap **1** to move the map cursor up, **2** down, **3** left, and **4** right. You hear the contents first, then coordinates and terrain. For example, “Virtual Soldier. Enemy. 24, 8. Ground. Gladiator. 38 of 38 HP” or “Empty. 25, 8. Ground.” Coordinates follow the game’s map axes as the camera turns.

The port supports PC mouse controls. Moving the mouse or touching a touchpad moves the map cursor to the square under the pointer, and the mod announces the new square. The next key press returns control to the keyboard. To keep the pointer from steering the cursor and menus, add `map_pointer = 0` and `menu_pointer = 0` under `[fefw]` in `fefw.ini`.

On the default keyboard mapping, **Q** and **E** are the game’s shoulder buttons. In Combat Training, either returns the cursor from an empty square to the available ally.

The mod announces the nearest visible enemy when the map opens for a player turn. Press **N** to hear the nearest enemy again, then keep pressing **N** to cycle through visible enemies in order of distance. **Shift+N** cycles backward. Each report gives the name, coordinates and distance from your cursor in horizontal and vertical steps. Moving the cursor starts the list again at the nearest enemy. The locator keeps your cursor in place and also works while choosing a destination.

“Unseen” marks a square outside the viewing force’s visibility.

Terrain modifiers follow the terrain name. In the terrain lesson, a thicket gives **Avoid +20%**. Press **apostrophe** to repeat the terrain details under the cursor. On the default keyboard mapping, **Z** toggles the game's enemy threat overlay. With the overlay visible, moving onto a threatened square announces “In enemy threat range.” A selected enemy's range has its own announcement.

Press **Enter** on your unit to choose a destination, then **Enter** again for Actions. Menu and subscreen names are announced on entry. Moving within a menu reads the highlighted option. Choosing **Wait** confirms the unit’s name and coordinates when control returns to the map or the phase changes.

While choosing a destination, you hear “Can stop here” or “Cannot stop here” when you cross the movement boundary or an occupied square. Press **G** to hear whom the selected unit could attack or assist from that square with its available weapons and spells. You can keep exploring with the regular cursor controls.

**Attack** appears when a target is in range. Choose a weapon to hear the forecast for both units. **Escape** backs out. After you commit, the mod reads each combatant’s HP loss and remaining HP as the combat display settles, including counterattacks and enemy-initiated exchanges. The experience panel then announces who gained experience, how much, and the amount needed for the next level. Then come the panel's other gauges: Skill Exp for each skill shown, with its grade and how full its gauge is, Class Exp, and a mount's Bond Lv when the unit has one. For example: “Skill Exp: Spear A, 2%; Infantry C, under 1%. Class Exp 1%.” When one of these gauges fills, the game plays a level-up sound and shows a Level Up popup. You then hear, for example, “Spear Skill Lv up: B,” “Class Level Up” or the mount's “Bond Lv up.” These level-up lines are not tested in play yet. These readings depend on the combat and experience displays appearing.

Weapon selection reads the weapon's range and effectiveness icons. When the item panel shows a use counter, the reader includes its label, remaining uses and maximum. The game labels both the Bronze Spear and Hong Hua's Salamander spell “Durability.” Combat Arts and Blaze Arts read the selected technique, displayed range, cost and description. When the game defines an area pattern, the reader describes its shape. Purifying Flash covers the center and its four adjacent tiles. On the map, units with an Overblaze gauge report their current points and capacity after HP.

Press **G** when choosing an attack weapon or art, or while aiming, to hear the selectable unit targets. An area forecast also names the visible units in the current blast area and gives their coordinates. The HP figures belong to the combatants named in the forecast. During the enemy phase, a visible enemy’s move is announced with its starting and ending coordinates, including moves that end without an attack.

The forecast reads equipment, projected uses, and each displayed strike in order. When the attacker stands next to allies it has a Support Lv with, it also names them with their levels, for example “Support Buff. Tialla, level 1.” These allies raise the attacker's stats for that combat. The game draws nothing for the buff once the combat starts; the sound and the partner's voice line you may hear then most likely mark it. Fighting side by side like this is also how units raise their Support Lv in battle. A strike includes its hit and critical chances and the HP change printed on each side. In a clash, HP is pooled by side. Link forecasts also read the link equipment and displayed LP. After confirmation, separate floating results can appear together. The reader announces the numbers and the remaining side HP as the clash display settles.

Level-up cards announce the unit and then the stat increases together as the animation settles. Stage results include the MVP and turn count when displayed. The reader also picks up item and ability names from reward banners. The training scenarios set Eshmel to different starting levels, including 10, 20 and 30.

Press **Enter** on an empty tile while browsing to open the Battle Menu. The mod reads the highlighted command and the battle’s victory and defeat conditions on entry.

## Chapter 2 walking controls

In walking areas, **G** reads the area, visible task and directions to the selected target. Targets are numbered nearest first, measured in a straight line from where you stand. **N** selects the next target, one step farther away, and **Shift+N** selects the previous one. After you walk a few metres, the list starts again at the nearest target. Directions follow the camera. **W** walks ahead, **S** walks back, **A** and **D** step sideways, and the arrow keys turn the camera.

The list holds the area's objectives, named characters and map markers, including characters the game leaves off its minimap. Facilities carry the Base Map's names, such as “City Streets Perch” or “City Streets Bulletin Board”. When someone runs the facility, the name follows theirs, as in “Innkeeper, City Inn.” Someone offering a side quest is named with the quest, as in “Angry Boy: Furious Vengeance.” A marker without a name is announced by its kind, such as “Exit,” “Point of interest” or “Facility.” When the game gives a new task, the guide switches to its objective as soon as the marker appears. If you choose a target with **N** before then, the guide keeps your choice.

**Follow path** gives the direction and distance to the next turn. The path can cross narrow planks, beams and small bridges that the game's own walking map leaves out, as in the Dagsion sewers. On a plank, walk straight along the direction you hear. **Approach** gives the final leg. For “slightly right,” tap the right arrow until you hear “ahead,” then walk with **W**. **Rejoin path** guides you back onto ground the guide has mapped. Some raised terraces and platforms are missing from the game's walking map, such as the landing at the entrance of Dagsion's arena. When you climb onto one, you hear “On raised ground the walking map leaves out. Directions here are approximate.” The guide keeps leading you from the ground below, so walls, railings and steps up there can differ from what it expects, and you may hear **Movement blocked**. **Terrain estimate** means the game has no walking map for this spot, so the guide follows the shape of the ground. Furniture and event barriers can block these estimates. Some targets stand behind a railing, a counter or water, or inside a room or pen whose walkable area meets yours only at a narrow gap. If the gap is no wider than 1.2 metres and the target is more than 2 metres beyond the closest spot you can reach, the guide first tries the gap: it says “Approach crossing point,” and on arrival “Crossing point. Try walking across,” followed by the direction and distance to the target's ground on the other side of the gap. The game's walking map often leaves out doorways and short steps, so the gap may be passable. Once you are across, the ordinary route takes over. Where the gap is a wide doorway, the guide leads you into it, away from the posts. If you walk into a wall there or into a gate that is shut for now, or keep trying for about 8 seconds without getting across, you hear “Crossing blocked, by a wall or a gate that is shut for now,” and the guide stops offering that gap. Dagsion's Temple Row lies behind such a gate. Otherwise the guide leads you to the closest point you can reach, within 12 metres, and says “Approach closest point.” On arrival you hear “Closest reachable point,” followed by “in reach” when the game offers an interaction from there, or “no interaction here” when it does not. Then come the target's direction, the distance across the barrier, and how far above or below you the target stands, for example: “Closest reachable point, no interaction here. Target ahead and left, 4 metres across, 3 metres above.” Characters across a counter can usually be spoken to from there. **Direct bearing** gives the direction and straight-line distance when the guide cannot find a path even to a nearby point.

**Movement blocked** means the character has stopped advancing while you hold a movement key. On a mapped surface the guide checks for another route. When you hear an interaction prompt, **Enter** activates it.

## Dungeon exploration and clashes

The clash experience summary includes the MVP star and skill grade beside each recipient when shown. A linked clash can display more than one MVP star.

In Heretics’ Cave, **G** reads the current task, the unopened chest count shown on the HUD, and the next direction. **N** and **Shift+N** cycle through targets including unopened treasure chests, the exit, Hong Hua and visible Underworld Soldiers. Opened chests leave the list. Directions keep overlapping floors apart, and resume when a clash or tutorial returns you to exploration. The guide also works in the adjoining Katarina passage. “Restricted passage” identifies a target whose active event marks it as barred.

Some obstacles need an action. When Hong Hua explains how to break the crates, face them and press **F** to swing your weapon on the default keyboard layout. At the rest spot, listen for “Rest. Press Enter to interact.”

In the Rest menu, select an ingredient slot and press **Enter** to browse the available food. Each ingredient reads its name, HP and magic recovery, flavor, and quantity selected out of the amount you have. Choosing an ingredient updates the per-ally recovery total.

In the Dungeon Menu, **System** reads its highlighted command. **Settings** reads the selected setting, its value when available, and its help. In a clash, **Link** reads the highlighted link and its description, followed by the ally when you enter partner selection. The experience results announce each displayed gain by unit, with the level and experience remaining to the next level.

## Regional world map

Press **C** on the travel screen to open the destination list. **1** and **2** move up and down. **3** and **4** change the filter. The reader announces the highlighted place, including its quest marker when present. **G** reads the description, region, recommended level and route from the location where you opened the list, when available. **Enter** centers the travel cursor on the highlighted place. **Escape** closes the list.

On the travel screen, **N** and **Shift+N** review the visible places in either direction. The guide names the next stop along the roads and its direction on screen. **G** repeats the location under the cursor, its details, the current task and guidance to your review target. In the Dagsion tutorial, select Napier Woods to hear that the next stop from Dagsion is Enceladus Bridge, to the right.

To travel, put the cursor on your party and press **Enter**. Enter anywhere else opens the World Map Menu. **Q** returns the cursor to your party from anywhere on the map, and the world map reminds you of this until the cursor first reaches the party. On the party you hear “Party here,” and **Shift+G** reads the party's name, total HP, magic left and average level. After **Enter** you hear the party's location and how many stops it can reach this turn. Move the cursor with **W**, **A**, **S** and **D**. Each stop is announced as the cursor reaches it, with whether the party can reach it this turn. **N** jumps the cursor to the next reachable stop and **Shift+N** to the previous one. Named places come first. Road points and junctions use the nearest active named place as a reference.

Press **G** during destination selection for directions to the quest destination from the cursor. You hear where it lies on screen and whether the party can reach it this turn. If it can't, you also hear the farthest stop it can reach toward it. Next come the next stop on the road and its direction, then the stops after it. For example: “Quest destination Niraga Mine, left. Reachable this turn. Next stop Sunlit Pass, upper left, then Granada Fort Ruins.” **G** leaves the cursor where it is, so move it yourself and press **G** again for the next leg. On the destination, **G** says “Cursor here,” and “Enter to move” when the party can reach it. If several quest markers are visible, review the one you want with **N** before selecting the party. After a jump with **N**, listen for “Enter to move” once the game has prepared the route. **Enter** commits the move. At the arrival menu, **Keep Moving** starts a fresh selection from the new party position with the game's updated range. In short, to head for the quest: **Q**, **Enter**, then **G** and follow the directions with **W**, **A**, **S** and **D**, and press **Enter** on the destination.

## Menus, shops and notifications

The mod reads the results of supports, motivation, stat changes, mastery, honor and conversations. It also reads the reminder banner, and the goal, date and turn limit on the reminder card.

It reads the story date banner, the time of day under a location caption, the trial passed or failed banner, and the small popups that show a setting's value or On/Off state. These banners have not been tested in play yet.

## Dagsion: bulletin board, Base Map, perch and shops

On the bulletin board, the reader starts with your renown level and the renown needed for the next one. Each subquest then reads its status, such as Ongoing, followed by the objective, location and deadline. Next come the reward, the request itself and who posted it. When you hand in a subquest, the quest report reads the same details before the Quest Complete notice.

Press **C** in Dagsion to open the Base Map. **3** and **4** switch between the Areas and Facilities lists, and **1** and **2** move through them. An area reads the facilities and people found there. A facility reads its description and the activities it offers. **Enter** travels to the highlighted place.

The Pale Raven, a white bird, rests on the City Streets Perch. Choose that target with **N** and press **Enter** beside it to open the perch menu: Feed Pale Raven, Foresight, Obelisk Chamber, Notable Deeds, Boons of Salvation and Restart Chapter. Foresight reads the advice for the next main battle: the ideal level, how many units you deploy, the ideal class tier and weapons, suggested classes and items, and the raven's advice. **Enter** does nothing on that screen; **Escape** closes it. The game can also open Foresight on its own during a story scene. The guide stays quiet until you close it.

Feed Pale Raven first shows your allies as a row of portraits: **3** and **4** move through it. Each ally is read with their place in the row, what they like, and their Support Lv with the Pale Raven with how far it is toward the next level. **G** adds their class and stats. Other town screens that ask you to pick an ally from portraits read the same way. After you choose the food, the ally talks to the raven and asks it three questions. Press **Enter** after a question to bring up the raven's reactions. You hear all three with the direction that picks each, for example “Reactions. Left: Tilt your head. Down: Sing boldly. Right: Get closer. Press a direction, then Enter.” Press **3** for left, **2** for down or **4** for right to highlight a reaction and hear it, then **Enter** to give it. Tilting a controller's left stick that way works too. **Enter** does nothing until a reaction is highlighted. The ally's mood follows, such as “They seem happy. Positive response.”

At a shop counter, the Buy and Sell commands read with the clerk's line, such as “Purchase wares.” Next, you choose who receives the items, or whose items to sell. This picker is a row: **3** and **4** move through it. It names the storage or bag with its description and item count, or the unit with their class, level, HP and items. In the item list, each row reads the item's durability, stock, price and description. Stock that never runs out is read as unlimited, and **G** reads the item's stats. The list first names who receives or sells the items, for example “Storage. Items 1 of 999.” **Q** and **E** change it, and the new name is read with the next row. The purchase dialog reads the item and its quantity with the total price. **3** and **4** change the quantity, and **2** moves to Yes. The sale dialog reads the items and the gold you receive. Rows also read the reason an item cannot be sold.

When an item is awarded, you hear its description after its name. On loading screens the mod reads the tip and its title.

## Credits and licence

Fortune's Weave Access is released under the [MIT License](LICENSE). Speech and braille use [Prism](https://github.com/ethindp/prism) by Ethin Probst. The recorded cutscene descriptions were made with SceneTell and play through [stb_vorbis](https://github.com/nothings/stb) by Sean Barrett. The mod is built against the mod interface of [fefw-recomp](https://github.com/metrist38/fefw-recomp). See [the third-party notices](THIRD_PARTY_NOTICES.md).

This is an unofficial fan project. It is not affiliated with or endorsed by Nintendo, and contains no game files.
