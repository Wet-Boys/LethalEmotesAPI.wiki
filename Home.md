# Glossary

* [Creating Emotes](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#creating-emotes)
* [Code Documentation](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation)

## Creating Emotes

### Before You Continue

I created a [basic flow of the process](https://www.youtube.com/watch?v=VfmFxi7_-Oo) based off of the [example project](https://github.com/Wet-Boys/ExampleLethalCompanyEmoteMod) which I highly recommend checking out if you are confused on specifics.

### General Flow for Creating Emotes

1. [Rip/Create a humanoid animation in Blender or your modelling program of choice](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#ripcreate-a-humanoid-animation-in-blender)
2. [Import said humanoid animation into unity](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#import-animation-into-unity)
3. [Import/create any extra props you will need for said emote (Optional)](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#creating-extra-props)
4. [Export the Assetbundle with animation and props, if any, into your dll project](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#exporting-to-your-project)
5. [Create audio files and import them into your project (Optional)](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#using-wwise)
6. [In code, add your imported .anim files to CustomEmotesAPI](https://github.com/Wet-Boys/LethalEmotesAPI/wiki#importing-the-animations-to-customemotesapi)

#### Rip/Create a humanoid animation in Blender

For ripping animations from games, you're on your own. It largely varies from game to game.

For creating your own animations, Unsaved Trash created a [boilerplate blender file](https://github.com/Wet-Boys/LethalEmotesAPI/blob/main/UnsavedTrashs_ChadRigTM1.7.5_ScavEdition.blend) back when we worked on RoR2 which contains the default Unity humanoid guy.

For more info, see [the full blender flow](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Full-Blender-Flow)

#### Import animation into unity

Once you are satisfied with your animation. Save your blend file (or FBX if you are cringe) somewhere into your Unity project.

For more info, see [the full blender flow](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Full-Blender-Flow)

#### Creating extra props

This is a much more open ended step. Depending on the emote you are setting up, you might want some props to spawn around or attached to the character during an emote. At this point, you should create any and all props you need before setting up your Assetbundle.

For a small example, see [the example prop page](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Example-Prop)

#### Exporting to your project

Once you have all the assets you need, create an Assetbundle and import it into your dll project.

For more info, see [the AssetBundle tutorial](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/AssetBundle-Tutorial)

#### Using WWise

If your emote is going to contain audio, you will need to import your own sound files from wherever. Make sure on all of your sound you mark Load in Background and Preload Audio Data or else users will possibly experience stuttering when first playing your emote.

#### Importing the animations to CustomEmotesAPI

Once you have your Assetbundle(s). All that's left is to import them into the game.

Please see the [code documentation for all info on import parameters](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation)