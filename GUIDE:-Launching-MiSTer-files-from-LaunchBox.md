With Wizzo’s MiSTer Extensions, we can now launch files on the MiSTer over the network from console/curl commands. This guide shows you how to make pointers to your files to load into and launch from LaunchBox. [(1)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) 

## What You’ll Need 
(or, at least, what I used)

[MiSTer Extensions](https://github.com/wizzomafizzo/mrext)
or with update_all (enabling the option in Tools & Scripts)

[LaunchBox](https://www.launchbox-app.com/download)

[FilelistCreator](https://www.sttmedia.com/filelistcreator-download)

[FileBot_4.8.5](https://github.com/barry-allen07/FB-Mod/releases)

[Notepad++](https://notepad-plus-plus.org/downloads/)  <--- optional, but can make renaming way more streamlined.

[grepWin](https://github.com/stefankueng/grepWin/releases)  <--- optional, but can be helpful for changes and mistakes.

# Guide

First and foremost, thank you to Wizzo for the utilities and notes that made this all possible. And thank you to everyone else that works on this amazing project. Be sure to throw Wizzo, Sorg, and all of these cats some love and (perhaps monetary) appreciation. 

_NOTE: As I was putting the finishing touches on this guide, I saw that [ZapLauncher](https://github.com/Anime0t4ku/ZapLauncher) is a thing in development, but I don’t know how far away that is. So, maybe this isn’t for you, but I think this method has its benefits – and works today!_

Make sure to get what is needed (above) and then we’ll start. It’ll be helpful to have a static-IP for your MiSTer, but not completely necessary. [(2)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) Once you have that, launch the `Remote` script from the MiSTer’s script menu to get that running and set it to boot with your MiSTer. That’ll also have your MiSTer’s IP, so make note of that.

The main command to get a title running follows something like this:

**Windows Command Prompt (CMD):**

    curl --request POST --url "http://192.168.1.100:8182/api/launch" --data "{\"path\":\"/media/usb0/games/PSX/Extreme Juggling (USA)/Extreme Juggling (USA).cue\"}"

**Linux Konsole:**

    curl --request POST --url "http://192.168.1.100:8182/api/launch" --data '{"path":"/media/fat/games/SNES/K/Kirby’s Bad Trip (U) [!].sfc"}'


We’ll be modifying that a bit to make it a bit more portable, but that (single) line is the key to all of this. There’s probably other ways to accomplish this same thing, but this is what I used and, with some mild syntax changes, works fine on Linux, too. The rest of the guide, however, will be referencing the Windows side of things, but I at least wanted to highlight the different syntax between the two OSes. [(3)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) The files you’ll be using will likely be in `/media/fat/` (for the SD card) or `/media/usb0/` (external USB). The platform names are pretty set-in-stone (and seemingly VERY case sensitive – had to update some folder names, myself).

You’re going to want to connect your MiSTer drive containing your files to your computer. If you’re using the SD card for your games, this might get tricky with Windows as the card is Linux formatted. These next steps, I believe, can be done on Linux - the utilities listed above all have Linux releases (except grepWin) or you can find a utility to read the Linux partition, or work off of a backup that maintains the same file layout. So, for myself, all of my files with the exception of _Arcade_ stuff are on my USB HDD. So, I made a local copy [(4)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) of my Arcade .mra files in the `/media/fat/_Arcade` folder and attached my MiSTer’s NTFS formatted HDD to my PC. 

Open _`FilelistCreator`_. In the settings on the right, you’ll want _Files_ checked and _Folders_ unchecked. In the _General_ column, have everything unchecked except _Path_ and _Format_ (the latter only for sorting). Under _Table Structure>Additional Information_ options, uncheck everything. Make sure to go into _Settings>Save or Load Settings_ to save and not have to redo this on every program start.

Now, there’s several ways you can approach this, and while you could try to do this all in one fell swoop, there may be a lot of conflicting file extensions for renaming (like `.bin` being what you load in one core, but ignore in another) so how granular you get may depend on the complexity and variety of your file types. I found that it was overall easier to do this on a per-platform basis – less possibility for error or overlooking something, although a bit time consuming. So, we’ll be dragging the folder containing each platform’s files onto `FilelistCreator` (or use the _Search Folder..._ option). [(5)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes)

Also, keep in mind that the `Remote-api` needs to call a file with an appropriate extension which, to be clear, doesn’t currently (as far as I’m aware) include a zip format. In other words, you’ll need your files unzipped and in as few nested folders as possible - loose if possible as `LaunchBox` doesn’t seem to like files that are too nested. For example, I haven’t had problems with `/A /B /C /D-F`...etc. folders, but have had problems with `Platform/GAMENAME/Disc 1/Files.ext` instead of the seemingly preferred `Platform/GAMENAME (Disc 1)/Files.ext`, etc. folders. Stuff like `Platform/M/GAMENAME/manyfiles.ext` seemed fine.

Also, you need to be aware of files with names that are too long. This guide will allow them to be created, but they can’t be edited or launched without removing characters from the file and/or folders down the tree. Might be a good idea to have `LaunchBox` on the root of your PC drive to alleviate potential problems with that. _Hacks_ and _Computer_ files were the biggest culprits. Had some single files in folders which also led to long overall names. [(6)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes)

Now then, let’s use _Genesis/MegaDrive_ as an example and let’s say your drive is showing up as the `G:\` drive. In the drive, go to `G:\games` and drag the `MegaDrive` folder into `FilelistCreator`. Click on the _Format_ tab to sort by file extension. There may be a bunch of file types, but the only ones we’re interested in here are the `.bin`, `.gen`, and `.md` files. So, go down the list from extension to extension, highlighting and deleting any unnecessary groups of files (like `.txt`, `.pdf`, etc.). You should only have the supported `.bin`, `.gen`, and/or `.md` files in the list when done. Each line will look something like this: 

`G:\games\MegaDrive\C\Croquet '95 (USA, Europe).md`

...and thankfully grouped alphabetically by format in case you need to double check your work. Now, uncheck _Columns>Format_ and save the file. [(7)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) The default `file-list` prompt is what is passed into our file splitter (more on that in a sec…), but I would get into the habit of adding the system and file-extensions-used as a note for what needs replacement in `Notepad++`. (E.g. let’s say no `.gen` files so something like: `file-list-Mega-md, bin.txt`) When saved (close to the root of the drive if you can), it’ll open in regular `Notepad` right away. Here is where I’d use _Edit>Replace..._ (Ctrl-H) change all of the `\`  to  `/`   This is done, in part, because we’re passing these in as web addresses which needs the forward slash. Save that, then make a copy of the file - denoting the copy as the one used for renaming.

Open both the original and copy in `Notepad++` (the tabs will help ease the back-and-forth string replacing). Go to _Search>Replace..._ (Ctrl-H). In the original `file-list.txt`, we’ll need to change a few extra things first to make sure stuff is split up properly (with characters intact) and for being passed in as web addresses. You’ll _Find_ and _Replace All_:

`^` with `^^`   <--for proper URL passing (do this first to not mess up the rest of this list)

`!` with `^!`   <--so any ! survives the individual line to file separation.

`&` with `^&`   <--for proper URL passing

`%` with `%%`   <--for proper URL passing launching from the .bat (alone and with ^ only worked from CMD itself)

`@ # $ *` seem fine.

Then, Find What (make sure it’s your drive’s correct drive letter(s):

    G:/games/

and Replace With:

    curl --request POST --url "http://%MISTERIP%/api/launch" --data "{\"path\":\"/media/%MISTERDRIVE%/games/


Jump over to the `file-list-Copy.txt`, Find What:

    G:/games/

and Replace With:

`Nothing [Empty] – leave it blank to remove the string.`


Go back to the original and Find What:

    .md

and Replace With:

    .md\"}"


Then, Find What:

    .bin

and Replace With:

    .bin\"}"


So, the original `file-list` is good-to-go. While it’s really only optional, I also went into the `file-list-Copy.txt` file and removed the `.md` and `.bin` extensions from all entries from that list. This will give you final files without a `.md.bat` or `.bin.bat` extension. Note that the drop-down lists in the _Replace_ window are your friend. Save those files when you’re done (note that the _save-all_ and _close-all_ options are also your friend).

Now, in a new `Notepad` (whichever) file, paste the following text:

    @echo on
    setlocal enabledelayedexpansion

    rem Counter for file names
    set count=100001

    rem Read file-list.txt and split each line into its own file
    for /f "delims=" %%i in (file-list.txt) do (
        set "line=%%i"
        echo !line! > "line_!count!.bat"
        set /a count+=1
    )

    endlocal


Save that as something like `#filesplitter#.bat`  You’ll be using that in the same folder as your `file-list` files. At this point, make sure your original file (now with the curl commands) is called `file-list.txt` – the Copy will be used in a bit (doesn’t matter what that one is named, so maybe best to keep that with the platform and extension notes still in the name).

Run `#filesplitter#.bat`

It’ll spit out a bunch of sequential files like this:

    line_100001.bat
    line_100002.bat
    line_100003.bat
    line_100004.bat
    ...etc

Now, open up `FileBot`, using the default _Rename_ tab/option. Highlight all of those `line_#.bat` files in your folder. By grabbing `line_100001.bat` specifically, drag all of those files onto the left-hand “_Original Files_” portion of the `FileBot` window. The list should start with `line_100001.bat` and go down the list sequentially otherwise the next step won’t work properly. Then, grab the `file-list-Copy.txt` and drag that to the right-hand “_New Names_” portion. Click on “_Rename_” and all of those `line_#.bat` files will be renamed and placed into folders that match the original file tree. So, in this example, then, you’ll now have a folder called `MegaDrive` with `/A` `/B` `/C`... folders and the `.bat` files inside renamed to match, just like the original folder. _Open/Edit_ any one of those `.bat` files to make sure nothing got messed up with your process; the name of the `.bat` file should match the name of the file being called. 

I’d move that `MegaDrive` (and all subsequent split/rename) folder(s) to another location to keep the clutter free in that work folder. Now it’s just a matter of going down the line and doing this for all of the systems you want represented in `LaunchBox`. [(8)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) It’s up to you what kind of workflow would work out best / most efficiently for you, but that process is what worked out for me.

**Some notes on what gets passed in with some systems:**

-Arcade games work fine by calling the `.mra` files in the `_Arcade` folder(s). That also helps with getting proper names into `LaunchBox` for scraping. You can seemingly call any `.mra` file, like favorites.

-NeoGeo just needs the main game folder passed in; I’d still make a list using the `crom0` files just so you can have something to replace in `NotePad++` for the last bit of the string. Getting them scraped properly in `LaunchBox`, though, didn’t work (to which I was surprised). There’s a `romset.xml` file in the `NeoGeo` games folder that I used with a spreadsheet and `FileBot` to (painstakingly) get those files renamed (I'll include that in the downloads). Hopefully there’s a better process someone can find.

-Be careful with mixed GB files in cores like _Super GB_ and _GB-2P_ [(9)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes). I did the `.gb` files first and then copied the messed up remaining file extensions for proper renaming. So `.gb` to `.gb\”}”` then `gb\"}"c` to `gbc\"}"` and (if relevant) `gb\"}"a` to `gba\"}"`

So, you may be saying, “Wait! These files don’t work at all!” Well, we’re most of the way there, but there’s still one main thing to do before we import our files into `LaunchBox`. 

See, `LaunchBox` REALLY wants to have an emulator or program attached to a platform. Originally, I had all of these `.bat` files able to be launched on their own [(10)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes), but I felt it better to make these a bit more flexible if there’s IP changes, or multiple MiSTers, or files migrated from, say, SD to HDD so that these files will still work by just assigning a different default launcher script to the platform - assuming the file tree (except the `fat`, `usb0`, etc.) remains the same (as in, you just copied/moved the files from one `/games/` folder to another. Maybe you use more than one drive. Maybe it moves between MiSTers.

So, there’s two different options. They both do the same thing, but one of them runs silently, which you may or may not like. One is another `.bat` file and the other a VBS script. I started using the former, but migrated to the latter. Paste one of the two into a new `Notepad` document and save with the extension as indicated (`.bat` or `.vbs`):


## **Launcher Scripts**

**As a batch file:**

(e.g. `Launcher-Drive.bat`)

    @echo off
    set "MISTERIP=192.168.1.100:8182"

    rem Note: will likely be fat (for SD) or usb0 (for external/usb drive):
    set "MISTERDRIVE=usb0"

    rem Launches the OSD Menu to trigger the Autosave before launching another title.
    curl --request POST --url "http://%MISTERIP%/api/controls/keyboard/osd"

    rem Uncomment the rem in the next line to open the mister remote control website/app when launching.
    rem start "" http://%MISTERIP%/control

    rem Increase or decrease time (sec) for waiting for Autosave to complete.
    timeout /t 5

    rem For calling/launching the passed-in batch for a title.
    "%~1"

**As a VBS script that runs silently:**

(e.g. `Launcher-SD.vbs`)

    Dim MISTERIP
    MISTERIP = "192.168.1.100:8182"

    ' Note: will likely be fat (for SD) or usb0 (for external/usb drive):
    Dim MISTERDRIVE
    MISTERDRIVE = "fat"

    Set shell = CreateObject("WScript.Shell")
    Set args = WScript.Arguments

    ' Set environment variables for passed-in batch file.
    shell.Environment("Process").Item("MISTERIP") = MISTERIP
    shell.Environment("Process").Item("MISTERDRIVE") = MISTERDRIVE

    ' launches the OSD Menu to trigger the Autosave before launching another title.
    shell.Run "curl --request POST --url ""http://" & MISTERIP & "/api/controls/keyboard/osd"""

    ' Uncomment the ' in the next line to open the mister remote control website/app when launching.
    ' shell.Run "http://" & MISTERIP & "/control"

    ' increase or decrease time (ms) for Autosave to complete.
    WScript.Sleep 5000

    ' for calling/launching the passed-in batch for a title.
    If args.Count > 0 Then
     ' Escape special characters for the entire file path
        filePath = """" & args(0) & """"
     ' Run the batch file with cmd /c to close when done
        shell.Run "cmd /c """ & filePath & """", 0, False
    End If


I made it a point to comment these so you know what everything is doing, more or less. The main thing is to put in your MiSTer’s IP address into the `MISTERIP=192.168.1.100:8182` field (the 8182 should be the same, but the option is there if it changes) and set the `MISTERDRIVE=` to, likely, `usb0` or `fat`. This means that you’ll want a copy of these launchers for each drive used and possibly for each unique IP, too.

I put in options to open up the menu before launching a game to trigger the autosave and an adjustable wait time afterwards in case you have a slow card, or something like that. Don’t want to be forgetting to save or corrupting a save, here! I also commented out a line to open the _Mister Remote Control_ web page when launching should you desire to un-comment it. I imagine this script will grow as I figure out more or account for further variables/situations. You can test it (or use it) by dragging one of the game `.bat` files onto the launcher script to run it.

Alright, then! You did it! The first part is over. I’d make a zip of all of those files just in case. Maybe the `file-list.txt` files, too, in case you need those again for some reason. Now, onto `LaunchBox`.

There’s a couple ways you can do this. When I had my finished folders of `.bat` files, I tried to do a bulk add of multiple platforms in `LaunchBox`, but it wasn’t working properly – it either didn’t want to properly match platforms or the program would just lock up. It also wouldn’t give the option to relocate the files to the `LaunchBox` folder, which is where I’d recommend those files end up in the end to make the whole installation portable.  It’s probably best (and, in the end, quicker) to just add systems one at a time. I’d also copy the launcher file(s) you made earlier into the `LaunchBox` folder – I put them in the root of the `LaunchBox\Games` folder, myself.

When adding games, you’ll be selecting that launcher as your emulator. Just manually make the entries for each launcher you made - you’ll need to select “_all files_” from the drop-down to find the `.vbs` files if you went that route. So, for my setup, I had every platform but _Arcade_ use the `Launcher-Drive.vbs` “emulator” and Arcade use the `Launcher-SD.vbs` “emulator.” So, in other words, anything you have on the SD card should get the `*SD.vbs` or `.bat` with `fat` as the `MISTERDRIVE` variable and anything on the USB/Storage Drive will get the `*HDD.vbs` or `.bat` with `usb0` as the `MISTERDRIVE` variable, assuming it’s just one drive attached. You’ll need `usb1`, `usb2`, etc. for multiple external drives. Name them whatever helps/informs you – just something to keep them apart.

And there you have it. A front end for your MiSTer. I’m pretty excited to not HAVE to look at long lists of just names – now it’s a long list of names and pictures! [(11)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) Seriously, though, this makes it way easier to favorite things, make playlists, track play counts, and choose what to play. I’m pretty excited about this and wanted to share my methods to at least get the ball rolling on more stuff like this (or better than this). Hopefully I (or someone) can refine the processes here to make this easier for people who saw this guide and thought, damn, that’s a lot of words… 

That’s pretty much it for the guide, but next I’ll go over some things I ran into during the whole process.

For `grepwin`, that ended up being useful for me when I needed to change something inside the individual `game.bat` files. The `MISTERIP` and `MISTERDRIVE` variables weren’t originally in there, so I used `grepwin` to edit the internals of each file in bulk. Percentage-wise, it worked pretty well, but this is where you may encounter some of those too-long-filename files. Those will throw up errors and skip processing. It’s also recommended to do a search for _grepwinreplaced_ afterwards to make sure everything got named and moved properly. If results exist, you may find duplicates in each of those locations - the `.grepwin` file is the newer one and the originals need to be deleted or replaced with the `.grepwin` version (with `.grepwin` removed as the extension – back to a `.bat` file).

The `Remote-api` currently (I think) just picks the newest-date core in the `_Console` [(12)](https://github.com/PointNClickPops/MiSTerBox/wiki/GUIDE:-Launching-MiSTer-files-from-LaunchBox#notes) folder on your SD card. I personally use the _LLAPI_ cores for the _BliSSter_ add-on board. While it is listed as a TO-DO, there is no way currently to set those to the default cores. So, what I did was copy the LLAPI cores to my desktop, bulk changed the names (you don’t have to do it in bulk, but I love me some `BulkRenameUtility`) to remove the `LLAPI_2` and replaced that with `3` to give the LLAPI cores a date a millennia in the future to make those the default and put those in the `_Console` folder. That’ll also make them easier to suss out for replacement/removal for updates to cores and eventual changes to the `Remote-api`. I did the same with the _SNES savestate_ beta core to make that the default. Sure, it makes the `_Console` folder a bit more cluttered, but I’m not sure how often I’ll even be manually going in there now. Not sure what will happen yet with the `_Console` cores when running the update script, though.

If stuff isn’t launching, you may need to double check if your games folder name matches EXACTLY with the desired name. So, for example, not `Gameboy` - but `GAMEBOY`. You can tell it’s a folder-name problem if, after using the launcher, a core launches but no game launches and the games folder is empty - also, if you were loading from USB, but it’s shows the SD card’s folder (because that has the correct name, likely). Since I didn’t have games on my SD card, and my install was fairly fresh, all of the platform’s folders were named how MiSTer wants them, so I just used those as a guide for how to rename the HDD folders. Separate from that, the _Core_ folders also show as empty after launching a file from `LaunchBox`, so you will need to reboot to launch another core from the MiSTer itself – don’t know why that’s the case (temporary folders?!).

I also did some more fun stuff like change the icon to the MiSTer’s `LaunchBox` icon to the MiSTer-kun icon to differentiate between my 2 `LaunchBox` installs. It’d be rad to do that with the other `LaunchBox` icons. I also changed the theme to better differentiate between the two installs.


## Things I may try to figure out how to do

-Keep the Launcher script running while the game is running for `LaunchBox` playtime. I’m not sure if this could work – or even if `LaunchBox` works this way - but perhaps something like `indexStatus:{inProgress}` could work for keeping the launcher running until the game closes. I don’t know how to use that as there were no examples, and I spent way too much time trying to figure it out. However, if you launch a game and don’t touch `LaunchBox`, it’ll keep a timer running for the playtime until you do touch it - I think un-commenting the line for launching the Mister Remote Control can help do this.

-Automate the heck out of it. I’m no scripting expert by any means – I hobbled my way through this – but it should theoretically be possible to make a script that checks each platform and makes the appropriate batch (or whatever) files from supported file-types per platform, full file name, and adjusting for the intended OS command line quirks. It would be great to be able to do your whole (or select portions of your) library in one (mostly unattended) go. Maybe even something that could check for new files? It’s going to take a lot of time for me to get to that level of scripting.

-Maybe adding lines to back up save files locally. You could theoretically set up something for cloud saves, checking for and replacing saves with the newest file - with options for historical saves.


## Notes

(1) - I’m pretty sure this should work from other launchers, too, but I tested it on and use LaunchBox on Windows, so I can only verify that specifically.

(2) - I didn’t have luck with the methods from the MiSTer Wiki to do that on device (like, I got the static-IP, but then no internet service), but you can assign a static-IP in your router itself which is what I ended up doing. I only have one MiSTer at the moment, and while I’m trying to make this process fairly portable and configurable, I can’t be certain what happens with IP assignment with more than one MiSTer on the network (with its generic MAC Address).

(3) - I have no idea at present how to change the various scripts to accommodate Linux or Mac. Hopefully, comments can help out with that one. Maybe in the future, I’ll give that a go. Honestly, though, I’d probably try Android first as I feel like this would be best on a tablet. I’m just going to copy my LaunchBox install to my Windows install on my Steam Deck in the interim. I still have to spring for the full PC and Mobile Premium LaunchBox… and buy a tablet from this decade.

(4) - Using SFTP. I use WinSCP. In case you’re not aware how to use this, set your host to your MiSTer’s IP address, port 22, user name:root, password:1 to log in to your MiSTer’s filesystem. You can use WinSCP’s “Files>Filenames>Copy to Clipboard (Include Paths) (Ctrl-Alt-C)” function to make some lists, but it’ll only really be convenient for console folders of loose files; there doesn’t seem to be a way to go down sub-directories. That would be amazing if it could, but you’d still possibly have to contend with miscellaneous files that will be harder to sort out. If I had noticed this feature earlier, I probably would have skipped copying the _Arcade .mra’s locally for sorting. This may be your best option (or path of least resistance) for SD cards via Windows.

(5) - Maybe if you have nice bin/cue or .chd collections, you could do all of those at once. Perhaps you could put folders with same/similar extensions together in one temporary folder and account for where they WILL be when doing the Notepad++ string replacement. See: https://github.com/wizzomafizzo/mrext/blob/main/docs/systems.md for supported file types.

(6) - In case you weren’t aware, you can just type in a character (like . ) into the (overall crappy) Windows search and see all the files loose from the containing folders if you need to quickly un-nest some files. Like, Ctrl-A (maybe also Ctrl-Left Mouse on one folder to de-select) and drag everything into a/the folder and open it in a new window. Then search . and click on the first loose file after the list of folders, SHIFT-END to highlight the rest of the files, then drag the files out together to it’s root (or whatever) folder.

(7) - If you forget to do this, not the biggest deal, but you’ll have to account for those added characters when doing the renaming, making sure to attach that to the full “Find Next” option as to not overwrite or delete the actual file’s extension. The file-list will have, curiously, lots of empty, extra spaces after each line – they don’t affect the script – but doing something like replacing BIN[space][space] with [EMPTY] will possibly clear the .bin extension since it may have spaces after the .bin, depending on your order of operations.

(8) - I only really mainly did consoles, myself, as I still have limited knowledge on the inner workings of most of the computer cores. I did get C64 carts working fine, but no disks or tapes. X68000 .hdf mounts didn’t seem to work. Arduboy works, but no native LaunchBox support, seemingly. Still have a lot to figure out with this. Not even positive that they’re fully supported by the Remote-api yet. It has it’s quirks.

(9) - GB-2P doesn’t seem to be working currently for the remote-api. I still made the .bat files anyway for what I imagine will be its eventual support.

(10)   Which you could do, too, if you wanted. You’d just need to put the IP and usb0-or-fat values into the .bat files themselves when doing the find/replace. Those will launch on their own. In LaunchBox you can set up a dummy emulator (or real, whatever) and assign that to the files you import then in the “All” tab, Ctrl-A everything, bulk edit, then set the emulator as blank. This will allow the primary .bat to launch, but any Additional Apps will not launch, just throw up a request to attach an emulator. You can switch the Additional App to the primary to launch it that way, but that’s not very convenient. It’s also not very portable if there are drive or IP changes, but you can always use grepwin (or something similar) to edit those in bulk.

(11) - I mean, there will be a bunch of work within LaunchBox to get every title matched and organized like you want. The process is way more accurate than it was 6-ish years ago when I first set up LaunchBox for emulation and - more than that - cataloging; there is now an appropriate amount of copies of 102 Dalmatians, for example.

(12) - And the _Computer folder, but that’s not as relevant to this. Should work the same, I’d imagine, if you did have custom cores you were using. Again, haven’t tooled with Computer cores much outside of ao486, so I shouldn’t assume too much.


**Thanks for reading and happy gaming!**