The character editor allows you to create new characters or edit existing ones in Restructure Engine. It can be accessed from the Editors Menu, which by default is accessed by pressing "E" on the Main Menu.

# Creating a new character
By clicking on the "Character Editor" text, you will bring up a menu that allows you to select three options. Clicking on "New" will bring up a file selector where you can select a sprite sheet for your character.

Sprite sheets go in the "images" folder of a mod, or any folders inside of it. By default, your mod should have a "characters" folder in the images folder, or in a subfolder of the images folder. This is where you will want to place your sprite sheet.

If your sprite sheet has a PNG and an XML file, they both go in the same folder. If your sprite sheet has a PNG and a TXT file, they both go in the same folder. Your sprite sheet may also have only a PNG file.

Once you have selected a sprite sheet, you will be taken into the editor. By default, it will attempt to create an "idle" animation for your character based on the most fitting animation prefix in it's sprite sheet.

## Saving
On the left side of the editor is a menu, and on the default tab of that menu is a "Save" button. Clicking this will bring up a file selector which lets you decide where to save the character. The character should be saved in the "characters" folder inside the "data" folder of a mod, or in a subfolder of that "characters" folder.

# Tabs
Since many parameters in these Tabs are self-explanatory, this will only briefly go over them.

## General
This tab contains basic actions and some options within the editor itself. You can change the preview stage, as well as the character's slot within that stage. You can toggle the character's animation ghost, as well as a second character ghost.

"Create Copy" will allow you to create a duplicate of the current character with another sprite sheet. You will first be prompted to select the other sprite sheet, and then be prompted with where to save the copy and what to save it as.

"Bake Flipped Offsets" will flip the direction the character is "facing" by default, while also properly flipping their offsets and animations. This is mainly useful for porting to other engines.

## Properties
This tab controls properties of the character itself, which the exception of the "Lock" checkbox. This prevents a character and it's offsets from being moved in any way, to prevent it happening accidentally. This checkbox is on by default, and must be turned off for a character to be moved.

The "Facing" parameter controls which direction is default for a character (for example, Dad's "Facing" is right and BF's "Facing" is left) and when they will get flipped. If a character's "Facing" is center, the character will never be flipped.

There are two separate "Camera Position" parameters. One is used in-game, and one is used for the Game Over screen. Clicking "Test" will set the editor's camera position to the in-game camera position relative to the character, while clicking "Set" will set the parameters based on the position of the editor's camera relative to the character.

If the "Health Icon" field is left blank, the engine will attempt to find an icon that matches the name of the character's JSON.

"Idle Animations" is a comma-separated list of animations that the character will play on every beat of a song, if they are able. If just one animation is in this list, it won't interrupt itself. However, if the same animation is in the list twice, it will be able to interrupt itself.

The "Fill Anim Fields" button will attempt to fill in the "Idle Animations" field automatically based on the animations present in the character (for example, "danceLeft" and "danceRight")

## Animations
"Animation Name" is the name that the game understands for the animation, and below it is a dropdown list of common ones.

"Animation Prefix" is the name of the animation in the sprite sheet, and below it is a dropdown list of all the prefixes the editor found in the sprite sheet.

"Indices" is a comma-separated list of the specific frames of an animation you want it to use, and "All Indices" will list every frame in the current animation prefix. You can also specify a range of indices by starting with -1, for example by typing in "-1,0,14"

"Trailing frames" is a number of frames at the end of an animation that you want to loop. "Held frame" is a frame that the animation will pause on when the character sings a held note, and the animation will resume when the held note is finished. This can be useful when, for example, a character closes their mouth in their singing animations.

"Prevents Idle" means that the animation can never be interrupted by the character's idle animation playing.

You can also go through the current animation frame-by-frame with the buttons at the bottom.

## Offsets
This tab contains various options for changing all of a character's offsets at once.

"Set current to 0" will change the offsets of the current animation to [0, 0] and update all other offsets and position parameters to account for this.

"Generate Offsets" will auto-generate offsets for every animation based on the current one, and based on the alignment selected from the above lists.

## Help
This tab contains some basic controls of the editor.