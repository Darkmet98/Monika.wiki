# 1º - Extract the Rpy files from the game:

## Requirements:
* [unrpyc](https://github.com/CensoredUsername/unrpyc/releases)

## Steps to follow:

1. Download the file named "un.rpyc"
![](https://i.imgur.com/AKnd2Al.png)
2. Copy the file inside the “game” folder, at the directory of the game you want to translate. 
![](https://i.imgur.com/pTiQkh1.png)
3. Execute the game and wait for the opening screen. Once you reach it, open the folder again and you will see newly generated files with the “.rpy” extension. These are the files you will use to translate the game.
![](https://i.imgur.com/zRhhd4U.png)

# 2º - Generate the translation files.

## Requirements:
* [RenPy SDK](https://www.renpy.org/release/7.2.0)

## Steps to follow:
1. Download the RenPy version corresponding to your operating system, and then extract it.
![](https://i.imgur.com/62VdoRH.png)
2. Move the folder from the game into the generated folder after extracting the SDK, and then execute it.


![](https://i.imgur.com/QqlBFfz.png)
![](https://i.imgur.com/roPV5Yu.jpg)
3. Click on the name with the video game folder (in this case, “DDLC-1.1.1-pc”) and then click on “Generate Translations”. 
![](https://i.imgur.com/DG93vGn.jpg)
4. Write your preferred language and then click once more on “Generate Translations”.
![](https://i.imgur.com/Xi8Os3M.jpg)
5. Wait for a bit and, once this window pops up, proceed on to the next step.
![](https://i.imgur.com/id9LmRg.jpg)

# 3º Use Monika to export and import the files

## Requirements:
[Monika](https://github.com/Darkmet98/Monika/releases)

## Steps to follow:

1. Go to the game/tl/(your language) folder, and you will find a series of folders and/or files with the “.rpy” extension. 
![](https://i.imgur.com/u9TJDAU.png)
2. Copy the program to that folder and create a new file called “Characters.map”.
![](https://i.imgur.com/TLXiSmC.png)
3. This file will contain every character name, which will help you know who is speaking at any given string. For example, if you open a .rpy file (like “script-ch0.rpy”), you will see these “tags”: 
![](https://i.imgur.com/xSdQHPm.png)
4. The character names are usually located inside the “script.rpy” or the “definitions.rpy” files located within the “game” folder, which is why you will have to go to that folder and open them: 
![](https://i.imgur.com/wgRKEam.png)
![](https://i.imgur.com/WsStQX5.png)
5. At first, you may find some names in “scripts”, but not all of them. If you look for more names in “definitions” by, for example, searching for the “define mc” string, you will find the missing ones: 
![](https://i.imgur.com/SZwPB5P.png)
6. Now that you know who is saying what, write the character names in the “Characters.map” file like this: tag=nombre


![](https://i.imgur.com/uKJ0kag.png)

7. Save the file.
8. Now, return to the folder you were at back when you started following these steps. We will be using the “script-ch0.rpy” file as an example, and we will start translating it. Open a command prompt and write the following line: 
`Monika -export "script-ch0.rpy"`


![](https://i.imgur.com/I5OZMaG.png)

9. A file called “script-ch0.po” will be then generated. 


![](https://i.imgur.com/joUnKeN.png)


10. This file will allow you to translate the game, so you can pick your preferred translation tool at this point (such as PoEdit, Weblate, MemoQ…).
11. After you have finished the translation, write the following line on the same command prompt: 
`Monika -import "script-ch0.rpy"`
![](https://i.imgur.com/h64jvrM.png)
12. A file called “script-ch0_new.rpy” will have been created, so delete the original file, rename this one with the name the old one had, and proceed on to the next section:


![](https://i.imgur.com/vRBAet1.png)
![](https://i.imgur.com/Pxs0AW1.png)

# You can now follow two routes: either insert a language selector, or force the game to read your specific language.

# 4º Route 1 - Force the game to read your specific language

## Steps to follow

1.  At the "game" folder of the video game, open the "options.rpy" file.

![](https://i.imgur.com/mLl63y0.png)

2. Insert at the very top of the file these two lines (change "Spanish" for your preferred language):

*     define config.default_language = "Spanish"
*     define config.language = "Spanish"

![](https://i.imgur.com/9zb0yH6.png)

3. Then, save the file.


# 4º Route 2 - Insert the language selector into the video game. 

## Steps to follow

1. While on the “game” folder from the video game, open the file “screens.rpy” with your preferred text editor. 


![](https://i.imgur.com/Eh66RQn.png)

2. Search “screen preferences()” and go to the end of the block.
![](https://i.imgur.com/jsokjDO.png)

3. Add the following code to the end of the hbox, then save the file. 
*     hbox:
*         vbox:
*             style_prefix "radio"
*             label _("Language")
*             textbutton _("English") action Language(None)
*             textbutton _("Spanish") action Language("Spanish")
![](https://i.imgur.com/EVgysYh.png)
* (Change “Spanish” to your preferred language).

4. Start the game, go to Settings and select your language. 
![](https://i.imgur.com/pusUwCb.png)


# 5º- Checking the edits

## Steps to follow

* Start the game and then check if everything is working as it should.
![](https://i.imgur.com/igJQg3u.png)

