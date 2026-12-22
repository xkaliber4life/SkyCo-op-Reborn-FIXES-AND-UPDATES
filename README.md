# SkyCo-op-Reborn-FIXES-AND-UPDATES
One of the sky co-op devs (or just contributors) didn't clearly read what I said about AI use and immediately shut down my post. Their rudeness and shortsightedness aside: I used Claude to scan bugs, logs, the game's deep nitty gritty code, and my own code. The projects, fixes, and features are all by me using things that already exist in the game.


Hello all,

I'm gonna make it quick and to the point: I'm extremely passionate about sky co-op, and have been very frustrated with the bugs- and it's no one's fault! As I've been bugtesting and making patches- i've found that it's VERY time consuming.

Speaking of which: **I'VE BEEN FIXING AS MANY ISSUES LISTED HERE, AND SELF FOUND ONES- FOR THE PAST WEEK.** Bugtesting, both in singleplayer and multiplayer, with two clients who helped test mp functionality and serverside vs clientside issues. I'm not finished yet, and plan to make many updates.

<html>
<body>
<!--StartFragment--><h1 dir="ltr">Sky Co-op Fix Mods for The Long Dark</h1>

<p dir="ltr">These mods fix and extend <strong>Sky Co-op REBORN</strong> so that multiplayer in The Long Dark plays like single player wherever it can. Where it can't, the goal is to make it work properly with friends.</p>

<p dir="ltr">Made by Avery (xkaliber4life). Tested by Cat (Ninjahzzzz) and Frost.</p>

<blockquote dir="ltr">
<p dir="ltr"><strong>NOTICE: AI-ASSISTED DEVELOPMENT</strong>
An AI tool (Claude) was used during development of these mods. It worked as a tool under the author's direction. All design decisions and final approval were made by the author. I did plenty of the coding by hand, and mostly used Claude to read logs, bugs, errors, and the game/base mod's code. I did not let it create anything "New" or "Unique" and only used it to organize and manage what was already there, since as a human I cannot read 2 million lines of red errors very quickly...
<strong>If the involvement of AI in any capacity is a concern for you, do not install these mods.</strong></p>

</blockquote>

<hr>
<h2 dir="ltr">How to install (no coding needed)</h2>

<p dir="ltr"><strong>Every player needs the same files.</strong> The host and everyone who joins.</p>

<p dir="ltr"><strong>You need:</strong> The Long Dark 2.61, MelonLoader 0.7.3 and Sky Co-op REBORN 1.0.0, already installed and working.</p>

<ol dir="ltr">
<li><strong>Close the game.</strong></li>
<li><strong>Back up your saves.</strong> Copy the <code dir="ltr">ServerSaves</code> and <code dir="ltr">UserData</code> folders from your game folder to somewhere safe, like your Desktop.</li>
<li><strong>Open your game's <code dir="ltr">Mods</code> folder.</strong> In Steam, right-click The Long Dark, then choose <strong>Manage → Browse local files</strong>. Open the <code dir="ltr">Mods</code> folder.</li>
<li><strong>Delete these old files if you have them:</strong> <code dir="ltr">CozyCushions.dll</code>, <code dir="ltr">CoopTimeSync.dll</code>, <code dir="ltr">CoopFurnitureSync.dll</code>, <code dir="ltr">ModSettingsFix.dll</code>.</li>
<li><strong>Download and unzip</strong> <code dir="ltr">SkyCoopFixMods.zip</code>. Right-click it and choose <strong>Extract All</strong>.</li>
<li><strong>Copy all the <code dir="ltr">.dll</code> files</strong> from the zip's <code dir="ltr">Mods</code> folder into your game's <code dir="ltr">Mods</code> folder. If Windows asks, choose <strong>Replace</strong>.</li>
<li><strong>Start the game.</strong> Settings for each mod are under <strong>Options → Mod Settings</strong>.</li>
</ol>

<p dir="ltr"><strong>If the game crashes before the title screen:</strong> install the free <strong>.NET 6 Desktop Runtime (x64)</strong> from Microsoft and try again. **HOWEVER** sometimes the game will crish once or twice because I suppose the engine is screaming in terror at what I've been doing to it.</p>

<p dir="ltr"><strong>To uninstall:</strong> delete the <code dir="ltr">.dll</code> files you copied, then put your backup folders back.</p>

<hr>
<h2 dir="ltr">What's included</h2>

<div dir="ltr">
File : What it does <br>

PlayerSync.dll : Other players move smoothly and show the right clothes, poses, held items and held lights. Everyone shows on the map, in a color of their choice. Also fixes chat position and the server shutdown popup.

CoopWeatherSync.dll : Everyone gets the same weather, auroras, time of day and journal day. Crafting, cooking, butchering and other timed actions work in multiplayer. Research books finish instantly in multiplayer. Adds set_time and pass_time and blocks the save-breaking scene command.

CoopWildlifeSync.dll : Killed animals stay where they fall and anyone can butcher them. Fairer respawn timing for predators. Guards against broken area saves.

CoopWorldSync.dll : Furniture, decorations, containers, coolers, curing boxes, ice fishing holes, tip-ups, cleared junk and framed photos are shared with everyone. Works with SafehouseCustomizationPlus, ColdBox and item mods (SO FAR...)

CarryCapacity.dll : Optional. More carry weight, plus a "stop complaining" option. Works in single player too.

TakeASeat.dll : Optional. Sit on chairs, benches and more. Based on CozyCushions by Digitalzombie. Works in single player too. ALL CREDIT TO DIGITALZOMBIE, ALL I DID WAS MAKE IT WORK IN MULTIPLAYER.

ModSettings.dll : A fixed/branch build of ModSettings so the settings menu works in this game version. Technically mod settings was updated for version 2.61, but I've added some features that it probably wont have: a reset to defaults button, a feature that tells you what the default is normally, and more descriptions where there was none.

</div>
<br><br>
<p dir="ltr">The <code dir="ltr">Source</code> zip has the full source code for every mod, with comments explaining how each part works.</p>

<hr>
<h2 dir="ltr">Changes so far</h2>

<ul dir="ltr">
<li><strong>Players:</strong> smooth movement, no more stuck poses, missing clothing fixed, real held items and working held lights, seated poses, map icons with custom colours.</li>
<li><strong>Weather and time:</strong> shared weather and auroras with smooth changes, synced clock and journal days, timed actions fixed, research books work.</li>
<li><strong>Wildlife:</strong> corpses stay put, fairer respawns, cougar notice fixed, broken area saves guarded.</li>
<li><strong>World:</strong> furniture and decorations shared and saved by the host. Broken-down items stay gone. Containers, coolers and curing boxes stay in sync. Modded loot and food mods work. Houses with several copies (Milton houses) are handled. Leftovers from deleted saves no longer show up in new games.</li>
<li><strong>New:</strong> framed photos show for everyone, tip-ups (and their fish) can only be taken once, and clients see other players on the region map again. <em>These three haven't been tested in play yet.</em></li>
<li><strong>Fixed crashes:</strong> a huge log flood and an invisible shotgun caused by the AudioManager mod.</li>
</ul>

<hr>
<h2 dir="ltr">Known issues</h2>

<ul dir="ltr">
<li><strong>Ice fishing:</strong> the clock can jitter while fishing, and the first hole made in an area sometimes doesn't show for others.</li>
<li><strong>Two copies of the same house:</strong> if two players are in different copies of the same house at the same time, containers there can mix up.</li>
<li><strong>Food mod "Random" cans</strong> only turn into real food for one player. Moving one with right-click can block that player from moving items until they rejoin.</li>
<li><strong>DoubleBarrel shotgun parts (From the shotgun mod)</strong> show for the host only until someone moves them.</li>
<li><strong>Killed cougars</strong> don't move their territory on the map.</li>
<li><strong>AudioManager's radio</strong> stays silent in this game version.</li>
</ul>

<hr>
<h2 dir="ltr">Future plans</h2>

<ul dir="ltr">
<li>Test and polish this build's new features.</li>
<li>Fix the ice fishing clock jitter and the missing first hole.</li>
<li>Map pings and personal map doodling, with optional shared drawing that fades out.</li>
<li>Using medical items on other players.</li>
<li>Optional throw arc and bow aim guide.</li>
<li>Send our notes to the Sky Co-op developer for fixes that belong in Sky Co-op itself, like female characters showing as male to other players.</li>
</ul>

<hr>
<h2 dir="ltr">Reporting a bug</h2>

<p dir="ltr">Turn on <strong>Detailed log</strong> in that mod's settings page, play until the bug happens, then attach <code dir="ltr">MelonLoader/Latest.log</code> from your game folder to your report.

PLEASE COMMENT ANY DESIRED FIXES OR FEATURES AND i'LL TRY TO FIX THEM, JUST KNOW THAT I AM NOT CONFIDENT ENOUGH IN MY BLENDER ABILITIES TO MAKE THINGS THAT REQUIRE MODEL WORK.

**NOTE FOR DEVELOPERS:** The project files point at folders on my build machine. Anyone else building from source would hit errors until they point them at their own game folder. Players installing the DLLs aren't affected.
</p>

<h2 dir="ltr">License</h2>

<p dir="ltr">MIT License. Anyone may use, change or continue these mods. Take a Seat keeps Digitalzombie's original CozyCushions parts under their terms, and ModSettings keeps its original MIT license. See <code dir="ltr">LICENSES.txt</code>.</p>

<p dir="ltr">Sky Co-op REBORN is the work of its own developer. These mods only fix and extend it.</p><!--EndFragment-->

[SkyCoopFixMods-Source.zip](https://github.com/user-attachments/files/36732540/SkyCoopFixMods-Source.zip)
[SkyCoopFixMods.zip](https://github.com/user-attachments/files/36732541/SkyCoopFixMods.zip)

</body>
</html>
