Welcome to the Link-Evolution-Editing-Guide wiki!

_Note-The user named Rooxon is a dirty thief that steals other people's mods and pretends they are his own, so if you are making a mod, make sure to keep an eye on that one._

The tools found on these pages are free for anyone to use to create their own mods, but if you are making a mod using any of my Requiem files, please ask me first for permission. It's fine to customize it for your own game, I just don't want people uploading my entire mod as their own work without changing anything major. 

So here I will give a basic guide on how to edit the different files in Link Evolution. It might seem a bit intimidating to look through stuff at first if you never did this stuff really, but its very simple to change basic things like changing card sleeves or alternate art for cards like some people want to do. As always if you need help directly the best place to ask or talk about it is in my discord here- 

https://discord.gg/zWMKpRR



The first thing you will need is to install Python 3.8 [here](https://www.python.org/downloads/release/python-380/). Make sure to add it to PATH on install as well. I personally use the 32 bit version, but you may get memory errors when using it, so use the 64 bit version if you can. Check [this](https://github.com/MoonlitDeath/Link-Evolution-Editing-Guide/wiki/Editing-the-scripts) if you get memory errors or want to extract only certain things and not literally everything. 

Next, download my python script [here](https://drive.google.com/open?id=1Qc1og1xmLZ5vjIye1sLvjMkikxCiMfJO), huge thanks to Maide from my Discord for helping create these scripts. 

Next, take a copy of your YGO_2020 dat file, and the YGO_2020.toc files that are located where your exe is, and copy them and move them into a new folder where you will be working from.

**KEEP A CLEAN UNEDITED/ORIGINAL BACKUP OF THESE IN CASE SOMETHING GOES WRONG LOL** 

Put both scripts into your new working folder as well. Double click on the Yugi_Extract script and it should start unpacking the files. You can also open it directly from a cmd window by dragging it to the window and pressing Enter. Wait until it finishes and the window closes, then you should have a full YGO_2020 folder with all the unpacked files. 

Note, if you replace any images, make sure they are the same size/width as the original image. This isn't always needed, but is recommended to make sure it works, especially for things that have a dfymoo file attached with them such as in game avatars during duels, menu icons and others.

When you are done and repack the files, it will create a new dat and toc file named 'test'. Take these and rename them so they are the exact same as your original dat and toc file (will be YGO_2020), then place them into the directory where your exe is, overwriting the originals or moving them elsewhere as a backup.


**Note** If you have any issues repacking or the file size is like 300mb or so, that means the repacker got stuck somewhere and it's usually the card images. If this happens, delete both the 2020.full.illust_a.jpg.zib and 2020.full.illust_j.jpg.zib folders and leave them out entirely when repacking. If you edited those files and changed the artwork of any cards, then leave just those folders in there. You may have to repack things twice that way (doing it without the card artwork, then doing it again with only the card artworks if you edited them), but doing it this way should fix that error. 


Folders

**2020.full.illust_a.jpg.zib**- has all the censored images for languages outside of Japan. My uncensored mod is [here](https://drive.google.com/file/d/1noLk0kM8sp9dExnA9LrC_9W8YAT2mhvq/view)

**2020.full.illust_j.jpg.zib**- has all the art of the cards. Card names and ID's [here](https://github.com/MoonlitDeath/Link-Evolution-Editing-Guide/wiki/Card-ID). Credit to emongev for these

**arenas** the actual duel arenas you play on. You can edit these to have your own custom wallpaper style arenas

**bin** this has a lot of different files in there that could be hex edited, such as card descriptions and the actual banlist the game uses. Will write more about these files in another update.

**busts.zib** has the image of the characters that appear on the deck you set and other places

**card** these are your actual card sleeves

**decks.zib** these are all the decks in the game. I'll update this next time possibly, but it is possible to hex edit any AI deck to give them different cards

**duel** these are various images and stuff you see inside a duel

**font** different fonts the game uses

**font.bin** even more fonts

**Generated Soundbanks** The music and sound effects in game are here

**Main** has some UI elements, but is mostly data for characters and duels and such

**movies** The monster animation movies are here. Credit to Sophie Bear for testing these. It's possible to edit and change these by replacing them with a empty text file, then renaming it seems to turn off the animations entirely. If you want to edit or change the movies, you need to use RAD Video Tools to convert to Bink video format and have the movie you are editing in the same directory as RAD itself.

**packs** these are all the images of the packs that appear in the shop

**packs.zib** This is the actual data for what is inside the packs and listed card ID's. Editing this usually ended badly lol, but needs testing.

**pdeffects** different special effects that play during duels and maybe other places

**pdui** this is mainly different images and other things that appear in menus, in duels, etc

 **strings** This seem to be some different text that appears in menus or other places

**title** different monster images that appear on the main screen. 