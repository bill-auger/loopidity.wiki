Getting Started
---------------

This will be a short walk-through highlighting the most important controls, indicators, and program states. This tutorial will assume that you have you sound system configured properly with your preferred JACK inputs and outputs routed appropriately. Loopidity will not start the JACK server for you. It will simply refuse to start unless JACK is already running.

Loopidity is designed so that the most useful functions can be controlled using as few buttons as possible (a small number of foot pedals for example).
_NOTE: The current version of Loopidity does not yet have MIDI support. Use the following PC keyboard keys for now as the triggers:_

    SPACEBAR => Loop Toggle
    KP0      => Scene Toggle
    ESC      => Undo Trigger

_**< The Loopidity program starts in what will be referred to as the the _**Idle State**_ >**_

Before beginning, there are many interesting things on the screen already in the _**Idle State**_ that deserve a description.

Note the small grey frame on the left of the screen that is within the larger yellow frame surrounding the top-most of three similar large frames. The small grey frame is the _**Loop Cursor**_ and the larger yellow frame is the _**Scene Cursor**_. Nearer to the bottom of the Loopidity window are several additional frames containing VU meters and histograms that we will not discuss here.

* The large frames represent "scenes" that are like mix-down tracks and may each contain up to nine individual loop layers (over-dubs). Scenes can be thought of roughly analogous to the different movements of a song, which may have their own tempos and durations such as "Verse", "Chorus", and "Bridge". Naturally, all individual tracks or "loops" within a segment have the same tempo and duration.
* The large yellow frame indicates the scene that will become the active scene next. We will refer to this as the _**Scene Cursor**_.
* A large green frame, not visible at start-up, but similar to the yellow one described above indicates the currently active scene. We will refer to this as the _**Active Scene Indicator**_.
* Small frames (like the grey one visible now) represent individual loop slots within a scene.
* One of the small frames (the only one visible at start-up) is special. This frame indicates the loop slot that is to be filled next. It is identified as the only one that may be colored yellow or red; and it will always be colored either yellow or red. There will only ever be one of them; and it will be always visible. We will refer to this as the _**Loop Cursor**_.

_NOTE: Just to be clear on the terminology: these terms will be juxtaposed confusingly in this tutorial. The **Loop Toggle** and the **Scene Toggle** are some physical buttons (or "actuators") that you press. The **Loop Cursor** and the **Scene Cursor** are the colorful boxes on the computer screen that are controlled by those toggle buttons. The **Arm Flag** and **Scene-Change Flag** are internal variables in the computer program that store some information about those cursors (i.e. these can not bee seen nor touched). The **Loop Toggle** button controls the **Arm Flag** which is represented on-screen by the **Loop Cursor**. The **Scene Toggle** button controls the **Scene-Change Flag** which is represented on-screen by the **Scene Cursor**. Refer to the [[Default Controls Cheat Sheet]]._

To begin, press the _**Scene Toggle**_ any number of times in succession and notice the large yellow frame cycling over the three scenes in turn. It does not do very much now because we are in a special inactive state where there are no loops existing and so nothing to do. This is also the only time that the _**Loop Cursor**_ will be colored grey. None of this is very relevant right now; but was just to verify that the program is running properly and the controls are operable.


Recording Loops
---------------

While in the _**Idle State**_, press the _**Loop Toggle**_ once and notice that the grey _**Loop Cursor**_ has changed it's color to red. This indicates that recording has begun and the beginning point of the scene has been set. The _**Active Scene Indicator**_ should have also appeared, surrounding whichever scene was last selected with the _**Scene Toggle**_.

_**< We are now in the Initialization State - Armed: n/a , Scene-Change: false >**_

Now, make some noise for about 10-20 seconds and then press the _**Loop Toggle**_ once more. Notice now, that the _**Loop Cursor**_ has jumped ahead of it's original position into an adjacent "slot", depositing a circle in it's wake. This indicates that ending point of the scene has been set and that one complete loop layer has been saved in the scene. This leading base loop sets the length or "pulse" for the entire scene. That circle is actually a rotary histogram representing the audio signal of the loop you just recorded. The small rectangle above that is a standard linear histogram which displays the same data in an "unwrapped" form.

_**< We are now in the Active State - Armed: true , Scene-Change: false >**_

Without pressing any buttons, make some more noise while watching the yellow radial line rotating in a clock-like pattern. This line indicates that loop's beginning and ending point (or "seam") with it's angle representing the progress (time position) of the playing loop. In this way, the current playback sample is always at the top "12-o-clock" position.  It has it's counterpart in the linear histogram above the rotary histogram; although that one is not fixed to the loop seam, but sweeps across the histogram, directly indicating the current playback position. Once this line reaches the right-most edge of it's linear histogram and the radial line indicating the loop seam on the rotary histogram reaches top "12-o-clock" position; something wonderful will happen: the _**Loop Cursor**_ will jump ahead once more, leaving a new circle behind it. The _**Arm Flag**_ is set automatically in the _**Idle State**_, so this new loop began recording automatically when we exited the _**Initialization State**_. This is the auto-record feature in action: a behavior that will continue for as long as the _**Arm Flag**_ is set (i.e. while the _**Loop Cursor**_ is colored red).

_**< We are still in the Active State - Armed: true , Scene-Change: false >**_

Now, press the _**Loop Toggle**_ once more and notice that the color of the frame around the recording loop has changed to yellow. This indicates that the auto-record feature has been suspended (i.e. the _**Arm Flag**_ is reset and the _**Loop Cursor**_ is colored yellow). In this mode, no more loops will be saved and the _**Loop Cursor**_ will remain in it's current slot.

_**< We are still in the Active State - Armed: false , Scene-Change: false >**_

In this mode, you can rest on your laurels a bit and jam out; ignoring the computational machinery for the moment. You can toggle the _**Loop Cursor**_ between yellow and red (setting and resetting the _**Arm Flag**_) at any time. Timing is important only while recording the initial base loop or "pulse" of each scene (i.e. in the _**Initialization State**_). The _**Arm Flag**_ (and _**Loop Cursor**_ color) has no effect nor significance until the precise moment of the loop seam "rollover". In all states except for the _**Idle State**_, Loopidity is always recording, regardless of the color of the _**Loop Cursor**_. It is only at that moment of the rollover, when the _**Arm Flag**_ determines whether the current buffer will be saved (because the _**Loop Cursor**_ was red during the rollover - i.e. the _**Arm Flag**_ set), or the current buffer will simply be discarded (because the _**Loop Cursor**_ was yellow during the rollover - i.e. the _**Arm Flag**_ reset). Most of the time that Loopidity is running will be in the _**Active State**_. The only circumstances under which it is sensible to change states now is when switching into an empty scene to create a new one and when it is time to stop entirely. Note again, that there is no concept of a "pause" in Loopidity. With the one caveat regarding the _**Undo Trigger**_ as described in the next section), a Loopidity jam is always fluid (continuous) and linear (no early or late jumps) to minimize the potential for timing errors or "jerkiness" inherent in most loopers. If a spontaneous arbitrary pause is desired, it can be simulated by creating a new silent scene of the pause length.


Undo and Deleting Loops
-----------------------

Press now the _**Undo Trigger**_ and you should see that the last saved loop will be erased and the _**Loop Cursor**_ will jump back to occupy the slot that was just evacuated. If you press the _**Undo Trigger**_ repeatedly, loops will continue to be erased until there are none remaining in the active scene. At that point, the cursor is in the first slot, the scene is without pulse, and we have necessarily returned to being in the _**Initialization State**_, as above. As such, we have necessarily begun recording a pulse loop now.

If you press the _**Undo Trigger**_ again now, it will immediately and silently reset the loop beginning point, discarding anything recorded since switching into the new scene. We will remain in the _**Initialization State**_ until the _**Loop Toggle**_ is pressed; transitioning to the _**Active State**_ just as before.

_NOTE: There is a convenience feature for the purpose of erasing an entire scene and returning to the **Initialization State** quickly. This is triggered by the **Reset-Scene Trigger**. There also exists it's sister feature for the purpose of quickly erasing all loops in all scenes and returning to the **Idle State**. This is triggered by the **Reset-All Trigger** and is equivalent to shutting down and restarting the program but maintains audio routing connections._

Undo is not the only way to delete loops. Loops can be deleted at any time and in any order with the **Delete Trigger**.


Changing Scenes
---------------

You have already met the _**Scene Toggle**_ when we were in the _**Idle State**_; but it can not do much there. You are familiar with the basics enough now to put it to good use. Go back as far as you like and re-do the steps needed to get a few loops rocking as before. It would be helpful to make this scene a bit longer, say: 30 seconds or more, to allow ample time to see the process unfold.

Once you have some long loops playing, wait until shortly after a rollover and then press the _**Scene Toggle**_ once. Notice that the large yellow frame (the _**Scene Cursor**_) has moved but the large green frame (the _**Active Scene Indicator**_) has remained in place. Leave the _**Scene Cursor**_ here for the moment.

_**< We are still in the Active State - Armed: false , Scene-Change: true >**_

Like it's cousin the _**Loop Toggle**_, the _**Scene Toggle**_ has no immediately noticeable effects other than changing the color of it's indicator; but it sets a flag (the _**Scene-Change Flag**_) which will be important at the time of the next rollover.

Also like the _**Loop Toggle**_, the _**Scene Toggle**_ can be pressed freely any number of times. It cycles over the two idle scenes which set the _**Scene-Change Flag**_ when selected, and the current active scene which resets the _**Scene-Change Flag**_ when selected. Once the rollover occurs, if the _**Scene Cursor**_ coincides with the _**Active Scene Indicator**_ then nothing special happens; otherwise the scene will change and the _**Scene-Change Flag**_ will be reset automatically. Across most scene changes, we remain in the _**Active State**_; but there is one circumstance under which we must change states. Namely: the current one, when changing into an empty scene; where we must transition back into the _**Initialization State**_ in order to establish a fresh base loop for the new scene.

OK, after reading all of that, it is quite likely that your 30 second scene has rolled over by now. If you were observing it at that time, you would have witnessed all of the playing loops stopping and turning grey and the _**Active Scene Indicator**_ jumping to meet the _**Scene Cursor**_. The _**Loop Cursor**_ should now be in the first empty slot of your chosen empty scene and the recording of this scene's pulse loop has begun automatically. As stated above, we are now in the _**Initialization State**_ awaiting the _**Loop Toggle**_ to be pressed before exiting to the _**Active State**_ of this new scene. You may notice that the _**Loop Cursor**_ is red, indicating that the track is armed. Indeed that is true but, in this state, it is unrelated to the _**Arm Flag**_ (which as you remember we dis-armed before changing scenes). In the _**Initialization State**_, it is necessary for the track to be armed, ignoring the _**Arm Flag**_; or else we could never create the all-important base loop for this scene and we could never escape this state.

_**< We are now in the Initialization State - Armed: n/a , Scene-Change: false >**_

Press the _**Loop Toggle**_ once more to save the recording loop and return once more to the _**Active State**_. This time however, we are in a new scene and only loops which are recorded while this scene is active will play, until we change again to another scene.

_**< We are now in the Active State - Armed: false , Scene-Change: false >**_

These were the essential basics of operating Loopidity. You should be familiar enough now, to start laying down some serious shiznit. If all this jazz about states and flags was confusing, you can refer to [[States and Flags]] to gain a deeper understanding of the Loopidity work-flow.
