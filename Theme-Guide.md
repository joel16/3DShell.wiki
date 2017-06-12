# Purpose

Making 3DShell themes are fairly easy, and while the theme engine is at it's bare-bones stage, now would be the best time to start. Before we go into the steps, I'd like to tell you how themes are handled. Basically what it does, is use one file that handles all the redirection. This file is _theme.bin_, and it can be found in /3ds/3DShell/theme.bin. All the theme engine really does is swaps the default directory (_romfs:/_) with a different directory in /3ds/3DShell/themes. So if you have a folder called themeX, in /3ds/3DShell/themes/, and if you set the theme to themeX, 3DShell swaps the default directory with themeX and loads all textures from this directory.

## Step 1 - Outline.

Themes are to be put inside the /3ds/3DShell/themes/ folder. An example would be:

/3ds/3DShell/themes/magala. In this case "_magala_" would be the name of our theme, and the folder with all our textures. The magala theme consists of one sub folder called colours. Inside each theme you should have the following files.

- colours folder
- app.png
- audio.png
- background.png
- delete.png
- file.png
- folder.png
- font.ttf
- img.png
- options.png
- properties.png
- selector.png
- system.png
- txt.png
- uncheck.png
- zip.png

Inside the colours folder you'll have:

- bottomScreen.txt
- bottomScreenBar.txt
- bottomScreenText.txt
- optionsSelect.txt
- optionsTitle.txt
- optionsTitleText.txt
- settingsColour.txt
- settingsText.txt
- settingsTextMin.txt
- settingsTitleText.txt
- storage.txt
- topScreen.txt
- topScreenBar.txt
- topScreenMin.txt










