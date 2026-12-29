Dead the Radio 0.2.2 - AnvilToolkit edition
(Radio Operator Reinforcements v14 + Kamikaze Drone Operator 1.5 + Cloaked Breacher)
繁體中文：讀我_中文.txt　简体中文：读我_简体中文.txt

INTEL
This notebook was found in a Sentinel camp. It belonged to the camp's radio operator.
Most of it is duty logs; these are the last pages.

  Last month the Ghosts took out the checkpoint to the east. We sat by the radio and listened to the men
  there go quiet one by one. Backup showed up two hours later. Since that day every radio operator
  carries a card with six call signs on it.

  Call sign one gets you a patrol. Two gets you more patrols. Three sends heavies and a sniper. Four and
  five go straight to the Wolves; those people don't answer to us and don't talk to us. Six is a Blitz
  convoy and two helicopters. On the back of the card there is one line: after six, start again from one.

  The first wave always brings one extra car. A breacher drives it, and in the back sit two guys from the
  demolition team. They wear bright yellow protective suits with a red lamp on the chest and back, and
  their packs are full of modified little drones. Nobody sits next to them at dinner. I saw that breacher
  only once. When he walked past me, all I saw was a patch of bent air. Some of the heavies do it too.
  A man that big, and then he's just gone.

  The dogs up on the hill have been barking all night. The card is next to me. If they come, I'll keep dialing.

The notebook ends there. When they found him, the radio was still on, tuned to call sign one.

READ THIS FIRST
- Co-op: EVERY player needs this mod, with the SAME choice. Your friend's game builds enemies from his own files, so a friend
  without it cannot see the Cloaked Heavy, the Cloaked Breacher, the Kamikaze Drone Operators or their drones, and cannot be hurt by them.
  There is no "host only" edition: vanilla has no such units, so it cannot be done.
- Reinforcements have no cap: as long as a radio operator lives, he keeps calling. Weaker PCs may lose frames.
- Not compatible with Nightmare Mode or Fear the Radio (see COMPATIBILITY).

WHAT'S FIXED IN 0.2.2
- Magenta patches on the Cloaked Heavy and the Kamikaze Drone Operator (reported by a player, thank you). Their camouflage
  pictures were only read when the man was already standing there; until then the game showed magenta, and after a while it was right.
  Now our own pictures are read when the game starts and are there before anyone appears. The looks did not change.
  On a PC that loads slowly the game's own things (clothes, vehicles, props) can still be magenta for a moment when many enemies arrive at once.
- The operator's outfit file was made again, same look. In 0.2 and 0.2.1 that file held 6 tables that another mod on the author's PC
  (Sentinel 2.0 Remastered) had changed. We overlooked it, sorry. Everything is now built from vanilla and compared with it item by item.
- AutoInstall now checks first that the ZIP was unpacked completely, and tells you if files are missing.
- Version numbers: what we called "1.0" in chats was really 0.1, and "1.2" was 0.2.

WHAT'S FIXED IN 0.2.1 (never released, all of it is in this version; the first two were reported by players, thank you)
- Radio operators on Golem Island now bring this mod's reinforcements too. 15 camps there sent the game's own raid groups instead
  of whatever the operator called, and when they did not, those operators called the Bodark backup. Both are changed.
- Standing on a high roof, or more than 100 m from the nearest road, no longer blocks the reinforcements. The cars could not reach
  you, their backup was a car as well, so the batch kept retrying and the operators stopped calling. Now a helicopter comes when no
  car can (two at a time, the game's own limit); the others wait until a car can reach you.
- AutoInstall sometimes stopped halfway with "Error reading Data file!". AnvilToolkit was still loading its file list while it already
  unpacked, mostly on a busy PC. The new AutoInstall loads the whole list first.
- The plugin is now 0.36.1 and the first fix needs it: AutoInstall replaces it, by hand copy 1_GameFolder again.
- Installed 0.2 or 0.2.1 by hand? Remove it first, do not copy this version over it. Half of the Golem Island fix is a file that is no longer there:
  if the old one stays, Golem Island behaves as before. AutoInstall removes the old version itself.

WHAT'S NEW IN 0.2 (the previous release was "Radio Operator Reinforcements v12 + Kamikaze Drone Operator 1.2")
- New name: the whole package is now Dead the Radio.
- New unit: the Cloaked Breacher. He drives the car that brings the Kamikaze Drone Operators; half the time it is the cloaking kind.
  Own icon and description.
- The Kamikaze Drone Operator got an industrial EOD warning look: yellow and orange, striped helmet, goggles, a blinking red lamp
  on chest and back that goes dark when he dies. His drones got matching colours; in red alert their eye light flashes orange and red.
  Map icon: a skull.
- When a drone locks on to you, the game shows a "KAMIKAZE DRONE INCOMING" warning (at most every 10 s), in the game's language:
  English, Traditional or Simplified Chinese.
- A blast now injures you: each hit adds one level of the game's own injury (light -> serious -> critical) and takes 15 health (of 200).
- Names and descriptions in English, Traditional and Simplified Chinese (the Cloaked Heavy got Simplified Chinese too).
- 9 choices instead of 5: new "Breacher never cloaks" and "nobody cloaks".
- Sturdier AutoInstall: it tells you where to get AnvilToolkit's missing file list, and it always keeps our database root list.

NINE CHOICES, INSTALL ONLY ONE (same in the AutoInstall menu and as folders for a manual install)
  1  Radio Reinforcements (full): with the Cloaked Heavy, the Cloaked Breacher and Kamikaze Drone Operators in the backup cars
  2  Radio Reinforcements (Heavy never cloaks): every Cloaked Heavy becomes a regular Heavy, the rest as 1
  3  Camp Kamikaze Drone Operators only: one extra in camps all over Auroa (no radio reinforcements)
  4  1 + 3
  5  2 + 3
  6  Radio Reinforcements (Breacher never cloaks): the Breacher is always a regular one, the rest as 1
  7  6 + 3
  8  Radio Reinforcements (nobody cloaks): regular Heavies and regular Breachers, the rest as 1
  9  8 + 3
  Each choice is complete on its own; do not stack them: want 1 and 3? Pick 4 only, not 1 or 3 as well.
  Every choice needs the plugin (1_GameFolder): the backup cars carry Kamikaze Drone Operators too.

RADIO REINFORCEMENTS
- Six calls, each tougher: scouts -> second patrol -> heavy + sniper team -> Wolves -> Wolves in force + heavies -> Blitz convoy plus two helicopters.
- The first batch of cars of every call gets one more car: a Breacher drives, with two Kamikaze Drone Operators and a rifleman. 36 cars/helicopters per round of six calls.
- Every batch brings radio operators, so unless you clear them they keep calling. 60 s after call 6 it starts again at call 1.
- Cloaked Heavy (choices 1, 4, 6, 7): own look, icon and name; turns invisible in combat.
- Cloaked Breacher (choices 1, 2, 4, 5): close quarters unit that turns invisible in combat to close in fast. Half the time the Breacher in that car is him.
- 365 extra radio operators in camps all over Auroa. Every original enemy is still there; nothing is replaced.
- Radio operators on Golem Island make the same six calls. To get the game's own raid groups back, set GolemIslandCalls=0 in
  grb_plugins\GRB_KamikazeFuse.ini. One operator on the island belongs to Bodark and still calls Bodark.

KAMIKAZE DRONE OPERATOR
- Drones follow the enemy alert level (the alert colour shown in the game, not the drone's own light):
  blue, yellow, orange = still searching: it cruises, checks your last known spot or roams around. No lock-on, no dive, no blast.
  red = it is sure you are there: with a clear view of you within 60 m it stops, aims for 1 second, dives at your chest and explodes.
- The higher the alert, the faster: blue 20%, yellow 40-50%, orange 60-80%, red 100-120%, the dive too (25-30 m/s in red).
- Operators launch drones in yellow and orange alert too, not only in red.
- Each launch has a 50% chance to send two drones at once. Normally at most 2 are in the air; a double launch can make it 3.
- Two drones on his back at the start. Whenever there is room on his backpack, a new one arrives every 30 s, as long as he lives
  (at most 5 on his back and in the air together).
- Drones keep about 10 m above the ground and come at you from above. Lose one (say you duck into a building - it cannot follow),
  and it searches your last known spot for about 45 s, then roams around there.
- In red alert the drone eye light flashes orange and red.
- Map icon: a skull. Counter: shoot the drones down, or take out the operator first.

UNPACK THE ZIP TO A SHORT PATH FIRST, for example D:\DTR. Some file names in it are very long; in a deep folder (Desktop, Downloads)
Windows leaves those files out, and an incomplete install can crash the game.

AUTOMATIC INSTALL (needs AnvilToolkit 1.3.7, about 10-20 minutes)
1. Close the game, run AutoInstall.exe, pick a choice, confirm the game folder and pick your AnvilToolkit folder.
2. Wait until it is done. Your original files are backed up automatically.
   - Update or switch choices: just run it again and pick the new one; it removes the old one first.
   - Uninstall: run it again and choose "Remove".
   - "Windows protected your PC": click "More info" -> "Run anyway". The source code is in AutoInstall_source.
   - "No write permission": right-click AutoInstall.exe and choose "Run as administrator".

MANUAL INSTALL (needs AnvilToolkit, about 10-15 minutes)
1. Close the game. Copy the contents of 1_GameFolder into the game folder (where GRB.exe is).
   That is the plugin plus a small loader that starts it - no plugin manager needed.
2. Back up these 4 forges:
   DataPC_patch_01, DataPC_extra_patch_01, DataPC_Resources_patch_01, DataPC_TGT_WorldMap_MaungaNui_Split_patch_01
3. Unpack these 4 fresh with AnvilToolkit, then unpack 1_-_DBContainerEntry_0X104634F921.data inside DataPC_patch_01.
   It should hold about 61,462 files; far fewer means the unpack is incomplete (see TROUBLE?).
4. Pick one 2X_ folder (choices 1-9 = 2A-2I) and copy the 4 DataPC_... folders from it into your unpack folder.
   Asked to replace 0_-_DBContainerEntry_...? Replace - that is the only one.
   Not asked? Open that .data folder: only ONE file may start with 0_-_ (ours, ending .DBContainerEntry).
   Delete any other 0_-_ file there, or the game keeps the original list.
5. Repack the .data first, then the forge. Done!

REMOVE (installed automatically? just run AutoInstall.exe and choose "Remove")
1. Delete the files listed in that choice's FILES.txt, then copy the folder from ORIGINAL_FILES_for_removal back and replace.
2. Repack the .data first, then the forge. Or simply put your backed-up forges back.
3. Delete the GRB_KamikazeFuse and GRB_VersionProxy files in grb_plugins, and version.dll if this package put it there.

UPDATING FROM AN OLDER VERSION
- Installed with AutoInstall: just run the new AutoInstall.exe and pick a choice.
- 0.2 or 0.2.1, Radio Operator Reinforcements v11/v12 or Kamikaze Drone Operator v1.0 or v1.2 installed by hand: remove it as its README says first.

TWEAKS (open grb_plugins\GRB_KamikazeFuse.ini in Notepad)
- AlertColours=0: ignore the alert level, always behave as in red alert.
- Speed0..Speed6: speed factor for alert levels 0-6 (blue = 0, yellow = 1-2, orange = 3-4, red = 5-6).
- LaunchYellowOrange=0: operators launch drones only in red alert.

TROUBLE?
- Crash at start: put your backed-up forges back. Usually the database unpack was incomplete
  (AnvilToolkit is missing its Lists folder or is too old; tested with 1.3.7).
- Red text "Error reading Data file!" while unpacking by hand: that unpack is incomplete, do not repack it. Close AnvilToolkit, delete
  the folder 1_-_DBContainerEntry_0X104634F921.data it just made (inside Extracted), start it again and unpack once more.
- AutoInstall says Lists\GhostReconBreakpoint.gfl is missing: AnvilToolkit does not ship that list. Download
  GhostReconBreakpoint.gfl from the File Lists folder of https://github.com/Kamzik123/AnvilToolkit-Resources, put it in
  the Lists folder inside your AnvilToolkit folder (create it if missing) and run it again. A manual install needs it too.
- Drones hover but never explode: check the alert colour first - they only go for you in red. Red and still no blast: open
  grb_plugins\GRB_KamikazeFuse.log. No such file = the plugin was not loaded; "NOT patched" = your game build differs
  from the author's, so the plugin switched itself off. Please report either.
- Asked to replace any other file while copying, or the automatic install reports "same name": it belongs to another mod.
  By hand choose "skip"; the automatic install stops and changes nothing (see COMPATIBILITY).

SPECIAL CASES
- Already using a dinput8.dll plugin loader: version.dll is optional.
- The game folder already has a different version.dll: do not replace it, ask me.

COMPATIBILITY
- Only adds files, never changes original ones. The only replaced file is the database root list;
  its original ships in ORIGINAL_FILES_for_removal.
- Nightmare Mode and Fear the Radio change the Sentinel radio call list too; only one of them can win.
- If another mod also replaces the whole database root list, the text tables or the camp list, the two overwrite each other.
[Dead_the_Radio_Illustrated_Overview_EN.pdf](https://github.com/user-attachments/files/36967677/Dead_the_Radio_Illustrated_Overview_EN.pdf)
<img width="1920" height="1080" alt="01_Cover" src="https://github.com/user-attachments/assets/841b1cb5-c81d-4b25-8853-59ec0c776093" />
<img width="1920" height="1080" alt="02_Kamikaze_Drone_Operator" src="https://github.com/user-attachments/assets/9be05109-963d-4bc0-8a46-5fbb9436544e" />
<img width="1920" height="1080" alt="03_Kamikaze_Drone" src="https://github.com/user-attachments/assets/537e3a33-cce9-40a1-9f3d-6ba2c7ed7f52" />
<img width="1920" height="1080" alt="04_Cloaked_Heavy" src="https://github.com/user-attachments/assets/45bd27c8-f8e4-4450-b2c4-c70018a58fb6" />
<img width="1920" height="1080" alt="05_Six_Calls" src="https://github.com/user-attachments/assets/c9cd6f79-5ea0-4729-9ad5-6cc8b3603bcc" />
<img width="1920" height="1080" alt="06_Icons" src="https://github.com/user-attachments/assets/6b2498ff-f826-4666-a786-f3bb6d207a08" />
<img width="1920" height="1080" alt="07_Next_Version_Special_Units" src="https://github.com/user-attachments/assets/b09163e3-6f34-409b-b764-0bcdb7150536" />
<img width="2560" height="1500" alt="08_Sentinels_Overview" src="https://github.com/user-attachments/assets/14b800fb-0ad2-4d63-bae1-0a501b05272f" />
<img width="2560" height="1177" alt="09_Sentinels_Jungle" src="https://github.com/user-attachments/assets/4cb31445-1646-441e-98cc-0c2368dcd582" />
<img width="2560" height="1177" alt="10_Sentinels_City" src="https://github.com/user-attachments/assets/77da915f-1bca-4128-9cc9-5aaf2d326f81" />
<img width="2560" height="1177" alt="11_Sentinels_Snow" src="https://github.com/user-attachments/assets/0de01094-7d40-44b4-a82b-9f00ff40efa3" />
<img width="1920" height="1080" alt="12_Gunsmith" src="https://github.com/user-attachments/assets/b1f172ac-d84d-4247-a8bb-7157ad79fab3" />


HONESTLY
- Tested in game by the author: launching in yellow/orange alert, lock-on, dive, chest-height blast, searching, roaming,
  the 10 m height, backpack refills, two drones at once, the orange/red eye blink in red alert, the red lamps and their going dark at death,
  the injury and the 15 health per blast, the lock-on warning in Traditional Chinese. The speed per alert level was checked in the log.
- The two fixes for the reinforcements (Golem Island, high roofs) were only checked outside the game (code and data, step by step), not
  seen in game yet. If one still goes wrong, please tell me the place.
- The magenta patches never showed up on the author's PC, so that fix could not be confirmed in game; it keeps the pictures loaded the way
  vanilla does it. If you still see them, please tell me: which soldier, how long until it was right, SSD or hard disk, graphics card and settings.
- Not seen in game yet: the new Breacher car (since v13), the lock-on warning in English and Simplified Chinese (the texts were checked
  by a test program; the author plays in Traditional Chinese).
- Not seen in game yet: a drone boxed in on all sides climbing straight up (at most 2 x 8 m) to find a way from above.
- Known quirk: now and then a drone gets boxed in by walls and hovers there for a while, trying routes.
- The included version.dll was tested outside the game only; the whole mod was tested on the Ubisoft Connect version only.
- All data was copied from vanilla records and changed by us; the plugin and the loader are our own code, nothing from other mods.

When reporting a problem, please include: your choice, which camp or which call, what happened, the logs in grb_plugins, your other mods.
Credits: AnvilToolkit and the Ghost Recon Breakpoint modding community.
