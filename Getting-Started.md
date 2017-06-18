## Getting Started

This will be a short walk-through highlighting the most important controls, indicators, and program states.

Loopidity is designed to control the most useful functions with as few buttons as possible. (a small number of foot pedals for example).
_NOTE: The current version of Loopidity does not yet have MIDI support. Use the following PC keyboard keys for now as the triggers:_

    SPACEBAR => Loop Togggle
    KP0      => Scene Toggle
    ESC      => Undo Trigger


_**< The Loopidity program starts in what will be referred to as State-Zero >**_

Before beginning, there are many interesting things on the screen already in State-Zero that deserve a description.

Note the small grey frame on the left of the screen that is within the larger yellow frame surrounding the top-most of three similar large frames. The small grey frame is the Loop Cursor and the larger yellow frame is the Scene Cursor. Nearer to the bottom of the Loopidity window are several additional frames containing VU meters and histograms that we will not discuss here.

* The large frames represent "scenes" that are like mix-down tracks and may each contain up to nine individual loop layers (over-dubs). Scenes can be thought of roughly analogous to the different movements of a song, which may have their own tempos and durations such as "Verse", "Chorus", and "Bridge". Naturally, all individual tracks or "loops" within a segment have the same tempo and duration.
* The large yellow frame indicates the scene that will become the active scene next. We will refer to this as the "Scene Cursor".
* A large green frame, not visible at start-up, but similar to the yellow one described above indicates the currently active scene. We will refer to this as the "Active Scene Indicator".
* Small frames (like the grey one visible now) represent individual loop slots within a scene.
* One of the small frames (the only one visible in at start-up) is special. This frame indicates the loop slot that is to be filled next. It is identified as the only one that may be colored yellow or red and will always be colored either yellow or red. There will only ever be one of them; and it will be always visible. We will refer to this as the "Loop Cursor"

_NOTE: Just to be clear on the terminology. These terms will be juxtaposed confusingly in this tutorial. The "Loop Toggle" and the "Scene Toggle" are some physical buttons that you press. The "Loop Cursor" and the "Scene Cursor" are the colorful boxes on the computer screen that are controlled by those buttons. The "Arm Flag" and "Scene-Change Flag" are just internal variables in the computer program (i.e. these can not bee seen nor touched). The Loop Toggle button controls the "Arm Flag" which is represented by the Loop Cursor. The Scene Toggle button controls the "Scene-Change Flag" which is represented by the Scene Cursor. Refer to the [[Default-Controls-Cheat-Sheet]]._

To begin, press the Scene Toggle any number of times in succession and notice the large yellow frame cycling over the three scenes in turn. It does not do very much now because we are in a special idle state where there are no loops existing and so nothing to do. This is also the only time that the Loop Cursor will be colored grey. None of this is very relevant right now; but was just to verify that the program is running properly and the controls are operable.


Recording Loops
---------------

While in State-Zero. press the Loop Toggle once and notice that the grey Loop Cursor has changed it's color to red. This indicates that recording has begun and the beginning point of the scene has been set. The Active Scene Indicator should have also appeared surrounding the active scene.

_**< We are now in the Initialization State - Armed: n/a , Scene-Change: false >**_

Now, make some noise for about 10-20 seconds and then press the Loop Toggle once more. Notice now, that the Loop Cursor has jumped ahead of it's original position into an adjacent "slot", depositing a circle in it's wake. This indicates that ending point of the scene has been set and that one complete loop layer has been saved in the scene. This leading base loop sets the length or "pulse" for the entire scene. That circle is actually a rotary histogram representing the audio signal of the loop you just recorded. The small rectangle above that is a standard linear histogram which displays the same data in an "unwrapped" form.

_**< We are now in the Active state - Armed: true , Scene-Change: false >**_

Without pressing any buttons, make some more noise while watching the yellow radius line sweeping out the circle in a clock-like pattern. This line represents the progress (time position) of the playing loop and has it's counterpart in the linear histogram above the rotary histogram. Once the line reaches top "12-o-clock" position indicating the loop "seam", something wonderful will happen: the Loop Cursor will jump ahead once more, leaving a new circle behind it. The Arm Flag is set automatically in State-Zero, so this new loop began recording automatically when we exited the Initialization State. This is the auto-record feature in action: a behavior that will continue for as long as the Arm Flag is set (i.e. the Loop Cursor is colored red).

_**< We are still in the Active state - Armed: true , Scene-Change: false >**_

Now, press the Loop Toggle once more and notice that the color of the frame around the recording loop has changed to yellow. This indicates that the auto-record feature has been suspended (i.e. the Arm Flag is reset). In this mode, no more loops will be saved and the Loop Cursor will remain in it's current slot.

_**< We are still in the Active state - Armed: false , Scene-Change: false >**_

In this mode you can rest on your laurels a bit and jam out; ignoring the computational machinery for the moment. You can toggle the Loop Cursor between yellow and red (setting and resetting the Arm Flag) at any time. Timing is important only while recording the initial base loop or "pulse" of each scene (i.e. in the Initialization State). The Arm Flag (and Loop Cursor color) has no effect nor significance until the precise moment of the loop seam "rollover". In all states except for State-Zero, Loopidity is always recording, regardless of the color of the Loop Cursor. It is only at that moment of the rollover, when the Arm Flag determines whether the current buffer will be saved (because the Loop Cursor was red during the rollover - i.e. the Arm Flag set), or the current buffer will simply be discarded (because the Loop Cursor was yellow during the rollover - i.e. the Arm Flag reset). Most if the time Loopidity is running will be in the Active State; and in fact, we can remain in here indefinitely. The only cicumstance under which it is sensible to change states now is when switching into an empty scene; but we will see that later.


Undo and Deleting Loops
-----------------------

Press now the Undo Trigger and you should see that the last saved loop will be erased and the Loop Cursor will jump back to occupy the slot that was just evacuated. If you press the Undo Trigger repeatedly, loops will continue to be erased until there are none remaining in the active scene. At the point, the cursor is in the first slot, and we inherently return to being in the Initialization State, as above.

If you press the Undo Trigger again now it will only reset the loop beginning point. We will remain in the Initialization State until the Loop Toggle is pressed; transitioning to the Active State just as before.

_NOTE: There is a convenience feature for the purpose of erasing an entire scene and returning to the Initialization State quickly. By default, this is bound to the PC key combination: SHIFT + ESC. There it's sister feature for the purpose of quickly erasing all loops in all scenes and returning to State-Zero. By default, this is bound to the PC key combination: CTRL + ESC. That is equivalent to shutting down and restarting the program but maintains audio routing connections._

Undo is not the only way to delete loops. By default, loops can be deleted with the middle mouse button (or by pushing the scroll-wheel in); if you have a free hand, that is.


Changing Scenes
---------------

You have already met the Scene Toggle when we were in State-Zero; but it can not do much there. You are familiar with the basics enough now to put it to good use. Go back as far as you like and re-do the steps needed to get a few loops rocking as before. It would be helpful to make this scene a bit longer, say: 30 seconds or more; to allow ample time to see the process unfold. Once you have some long loops playing, wait until shortly after a rollover and then press the Scene Toggle once. Notice that the large yellow frame (the Scene Cursor) has moved but the large green frame (the Active Scene Indicator) has remained in place. Leave the Scene Cursor here for the moment.

_**< We are still in the Active state - Armed: false , Scene-Change: true >**_

Like it's cousin the Loop Togggle, the Scene Toggle has no immediately noticable effects;  but it sets a flag (the Scene-Change Flag) which will be important at the time of the next rollover.

Also like the Loop Togggle, the Scene Toggle can be pressed freely any number of times; cycling over the two idle scenes that set the Scene-Change Flag when selected, and the current active scene that that resets the Scene-Change Flag when selected. Once the rollover occurs, if the Scene Cursor coincides with the Active Scene Indicator then nothing special happens; otherwise the scene will change and the Scene-Change Flag will be reset automatically. Through most scene chages, we remain in the Active State; but there is one circumstance under which we must change states. Namely, the current one: when changing into an empty scene; where we must transition back into the Initialization State in order to establish a fresh base loop for the new scene.

Ok, after reading all of that, it is quite likely that your 30 second scene has rolled over by now. If you were observing it, you would have witnessed all of the playing loops stopping and turning grey and the Active Scene Indicator jumping to meet the Scene Cursor. The Loop Cursor should now be in the first empty slot of your chosen empty scene and recording has begun automatically. As stated above, we are now in the Initialization State awaiting the Loop Toggle to be pressed before exiting to the Active State of this new scene. You may notice that the Loop Cursor is red, indicating that the track is armed. Indeed that is true but, in this state, it is unrelated to the Arm Flag (which as you remember we dis-armed before changing scenes). In the Initialization State, it is necessary for the track to be armed, ignoring the Arm Flag; or else we could never create the all-important base loop for this scene and we could never escape this state.

_**< We are now in the Initialization State - Armed: n/a , Scene-Change: false >**_

Press the Loop Toggle once more to save the recording loop and return once more to the Active State. This time howver, we are in a new scene and only loops recorded while this scene is active will play until we change to another scene.

_**< We are now in the Active State - Armed: false , Scene-Change: false >**_

These were the essential basics of operating Loopidity. You should be familiar enough now to start laying down some serious shiznit. If all this jazz about states and flags was confusing, you can refer to [[States-and-Flags]] to gain a deeper understanding of the Loopidity work-flow.
