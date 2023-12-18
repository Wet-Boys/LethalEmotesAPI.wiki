# Glossary

* [Creating Emotes](https://github.com/ToastedOven/CustomEmotesAPI/wiki#creating-emotes)
* [Creating Emote Skeletons](https://github.com/ToastedOven/CustomEmotesAPI/wiki#creating-emote-skeletons-aka-add-support-for-modded-characters)
* [Code Documentation](https://github.com/ToastedOven/CustomEmotesAPI/wiki/Documentation)

## Creating Emotes

### General Flow for Creating Emotes

1. [Rip/Create a humanoid animation in Blender or your modelling program of choice](https://github.com/ToastedOven/CustomEmotesAPI/wiki#ripcreate-a-humanoid-animation-in-blender)
2. [Import said humanoid animation into unity](https://github.com/ToastedOven/CustomEmotesAPI/wiki#import-animation-into-unity)
3. [Import/create any extra props you will need for said emote (Optional)](https://github.com/ToastedOven/CustomEmotesAPI/wiki#creating-extra-props)
4. [Export the Assetbundle with animation and props, if any, into your dll project](https://github.com/ToastedOven/CustomEmotesAPI/wiki#exporting-to-your-project)
5. [Create audio files and import them into your project (Optional)](https://github.com/ToastedOven/CustomEmotesAPI/wiki#using-wwise)
6. [In code, add your imported .anim files to CustomEmotesAPI](https://github.com/ToastedOven/CustomEmotesAPI/wiki#importing-the-animations-to-customemotesapi)

#### Rip/Create a humanoid animation in Blender

For ripping animations from games, you're on your own. It largely varies from game to game.

For creating your own animations, Unsaved Trash#0001 has created a [boilerplate blender file](https://github.com/ToastedOven/CustomEmotesAPI/blob/main/UnsavedTrashs_ChadRigTM1.6.1.blend) which contains the default Unity humanoid guy.

For more info, see [the full blender flow](https://github.com/ToastedOven/CustomEmotesAPI/wiki/Full-Blender-Flow)

#### Import animation into unity

Once you are satisfied with your animation. Save your blend file (or FBX if you are cringe) somewhere into your Unity project.

For more info, see [the full blender flow](https://github.com/ToastedOven/CustomEmotesAPI/wiki/Full-Blender-Flow)

#### Creating extra props

This is a much more open ended step. Depending on the emote you are setting up, you might want some props to spawn around or attached to the character during an emote. At this point, you should create any and all props you need before setting up your Assetbundle.

For a small example, see [the example prop page](https://github.com/ToastedOven/CustomEmotesAPI/wiki/Example-Prop)

#### Exporting to your project

Once you have all the assets you need, create an Assetbundle and import it into your dll project.

For more info, see [the AssetBundle tutorial](https://github.com/ToastedOven/CustomEmotesAPI/wiki/AssetBundle-tutorial)

#### Using WWise

If your emote is going to contain audio, you will need to import your own sound files from wherever. Make sure on all of your sound you mark Load in Background and Preload Audio Data or else users will possibly experience stuttering when first playing your emote.

#### Importing the animations to CustomEmotesAPI

Once you have your Assetbundle(s). All that's left is to import them into the game. If you want, there is an [example project](https://github.com/ToastedOven/ExampleEmotePlugin) which you can download and use to quickly setup your emotes.

For more info on all the ways to setup an animation with CustomEmotesAPI, see [page for adding custom animations](https://github.com/ToastedOven/CustomEmotesAPI/wiki/Importing-Custom-Animations-in-Code)