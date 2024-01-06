Here I will document (probably) everything you can do when Importing Emotes.

[Importing Animations](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation#importing-animations)

[When Animation Plays](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation#when-animation-plays)

[When Emote Spot Joined](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation#when-emote-spot-joined)

[BoneMapper Useful Info](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation#bonemapper-useful-info)

[CustomAnimationClip Useful Info](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation#customanimationclip-useful-info)

[Possible use cases](https://github.com/Wet-Boys/LethalEmotesAPI/wiki/Documentation#possible-use-cases)

### Importing Animations

##### CustomEmotesAPI.AddCustomAnimation

AddCustomAnimation takes in a AnimationClipParams, which contains all the values for your animation, it has the following

    public class AnimationClipParams
    {
        public AnimationClip[] animationClip; //list of primary animation clips, one of these will be picked randomly if you include more than one
        public AnimationClip[] secondaryAnimation = null; // list of secondary animation clips, must be the same size as animationClip, will be picked randomly in the same slot (so if we pick animationClip[3] for an animation, we will also pick secondaryAnimation[3])

        public bool looping; //used to specify if audio is looping, you only need to set this if you are importing a single audio file

        public AudioClip[] _primaryAudioClips = null; //primary list of audio clips
        public AudioClip[] _secondaryAudioClips = null; //secondary list of audio clips, if these are specified, the primary clip will never loop and the secondary clip that plays will always loop
        public AudioClip[] _primaryDMCAFreeAudioClips = null; //same as _primaryAudioClips but will be played if DMCA settings allow it (if normal audio clips exist, and dmca clips do not, the dmca clips will simply be silence)
        public AudioClip[] _secondaryDMCAFreeAudioClips = null; //same as _secondaryAudioClips but will be played if DMCA settings allow it

        public bool dimWhenClose = false; // Unused in Lethal Company
        public bool stopWhenMove = false; // If on, will turn off the emote when the player starts moving (very lame, do not use)
        public bool stopWhenAttack = false; // Unused in Lethal Company
        public bool visible = true; // If false, will hide the emote from all normal areas, however it can still be invoked through PlayAnimation, use this for emotes that are only needed in code
        public bool syncAnim = false; // If true, will sync animation between all people emoting
        public bool syncAudio = false; // If true, will sync audio between all people emoting
        public int startPref = -1; // Spot in animationClip array where a BoneMapper will play when there is no other instance of said emote playing -1 is random, -2 is sequential, anything else is what you make it to be
        public int joinPref = -1; // Spot in animationClip array where a BoneMapper will play when there is at least one other instance of said emote playing, -1 is random, -2 is sequential, anything else is what you make it to be
        public JoinSpot[] joinSpots = null; // Array of join spots which will appear when the animation is playing
        public bool useSafePositionReset = false; // Unused in Lethal Company
        public string customName = ""; // Custom name for emote, if not specified, the first emote from animationClip will be used as the name
        public Action<BoneMapper> customPostEventCodeSync = null; // if declared, will fire when an emote plays audio with sync enabled
        public Action<BoneMapper> customPostEventCodeNoSync = null;// if declared, will fire when an emote plays audio with sync disabled
        public LockType lockType = LockType.none; // determines the lock type of your emote, none, headBobbing, lockHead, or rootMotion
        public bool willGetClaimedByDMCA = false; // Lets you mark if your normal set of audio will get claimed by DMCA
        public float audioLevel = .5f; // determines the volume of the emote in terms of alerting enemies, 0 is nothing, 1 is max

        public enum LockType
        {
            none,
            headBobbing,
            lockHead,
            rootMotion
        }
    }

##### JoinSpot

* string _name (Name of join spot)
* Vector3 _position (Position of join spot relative to BoneMapper)
* Vector3 _rotation (Rotation of join spot relative to BoneMapper)
* Vector3 _scale (Scale of join spot relative to BoneMapper)

### When Animation Plays

##### CustomEmotesAPI.animChanged

* string newAnimation (The name of the animation that played, "none" is well, none)
* BoneMapper mapper (The BoneMapper that played said animation)

### When Emote Spot Joined

##### CustomEmotesAPI.emoteSpotJoined_Body

* GameObject emoteSpot (The emoteSpot that has been joined, you can get the name and such from this. Emotespots always have an EmoteLocation component attached)
* BoneMapper joiner (The BoneMapper which joined the emoteSpot)
* BoneMapper host (The BoneMapper which owns the emoteSpot)

##### CustomEmotesAPI.emoteSpotJoined_Prop

* Same as above, but for internal reasons they are separate calls.

##### EmoteLocation

* SetEmoterAndHideLocation(BoneMapper boneMapper) (If you call this, it will hide the emote spot until said BoneMapper changes animations)

### BoneMapper Useful Info

* public static Dictionary\<string, CustomAnimationClip> animClips (List of all CustomAnimationClips)
* public CustomAnimationClip currentClip = null (current CustomAnimationClip)
* public CustomAnimationClip prevClip = null (previous CustomAnimationClip)
* public bool local = false (Whether or not BoneMapper is the local user)
* public List\<GameObject> props (Props which you can assign to a BoneMapper, deleted every time a new animation is played, unless...)
* public bool preserveProps = false (If true, prevents props from being cleared at the start of a new animation, then resets back to false)
* public float autoWalkSpeed = 0 can allow your emotes to auto walk the player forward/backwards (-1 - 1)
* public GameObject currentEmoteSpot = null (The current emote spot (if any) that is being used by the BoneMapper)
* public bool worldProp = false (Whether or not the BoneMapper is a world prop)
* public GameObject parentGameObject (For some animations, you might want to lock a character to a specific gameobject, providing a ton more options for movement, this is automatically removed at the start of any animation unless...)
* public bool preserveParent = false (if set to true, switches back to false and prevents the parentGameObject from being decoupled)

##### BoneMapper.AssignParentGameObject

* GameObject youAreTheFather (The GameObject you are assigning as the parent. Unless you are using this in combination with preserveParent, it is recommended to also add this GameObject to the BoneMapper's props)
* bool lockPosition (Locks position of the character to youAreTheFather)
* bool lockRotation (Locks rotation of the character to youAreTheFather)
* bool lockScale (Locks scale of the character to youAreTheFather)
* bool scaleAsScavenger = true (Only relevant if lockScale is on, uses the scale value from earlier to scale the character as close to the base scavenger's height as possible)
* bool disableCollider = true (Disables the character's physics collider (not hurtbox) until the parent is unassigned, this prevents clipping issues if you lock two characters in the same spot)

##### BoneMapper.ScaleProps

* Uses the scale value from earlier to scale any assigned props up or down to the character's size.

##### BoneMapper.SetAnimationSpeed

* float speed (Sets the animator speed, reset to 1 whenever an emote plays so set it after you start an animation)

##### BoneMapper.SetAutoWalk

* float speed (sets autoWalkSpeed)
* bool overrideBaseMovement (if true, "speed" will instead be a multiplier of the movement input from the player (if the player held W, so .5, they would instead go 1 if the speed is set to 2))
* bool autoWalk (sets autoWalk 
* Just a helper function, not much to see here

### CustomAnimationClip Useful Info

* public int syncPos (Sync position used in the following two items, however do note, most of this is done automatically and there are only a couple cases where you will want to mess with this, but they do exist)
* public static List\<float> syncTimer (Sync timer for animation's playing)
* public static List\<int> syncPlayerCount (How many current characters are performing an animation)

### Possible Use Cases

* If you are importing an EmoteSkeleton, consider subscribing to the animChanged event, and check if the BoneMapper.name is equal to the emoteskeleton you imported, then if true, also check if the played animation is "none"/not "none". Depending on the outcome, you can set it to hide weapon meshes on your character while they animate.
* If you have multiple SEPERATE emotes but still want them all to sync together, consider keeping track of the syncPos of the first CustomAnimationClip you setup and then applying it to all other animations you want to sync up. You could grab it by calling something along the lines of: int syncpos = BoneMapper.animClips[emoteName].syncPos
* If you join at a join spot, you will probably want to lock your position in with the host. Consider setting up a listener on emoteSpotJoined_Body. If the emotespot's name is equal to whatever you called it, create a new GameObject, we'll call it G. First off, play whatever animation is required, then assign G to the joinerMapper's props. Set G's parent to the hostMapper's transform and setup G's local transform data to be correct, possible all Vector3.zero. Finally on joinerMapper, call AssignParentGameObject with G as the parent.
* If you subscribe to animChanged, you can check if the newAnimation is equal to "AutoWalkAnimation" (just for example, this isn't a real animation) and if so, call SetAutoWalk on the BoneMapper.
