Getting Started
---------------

This will be a short walk-through highlighting the most important controls, indicators, and program states.

Loopidity is designed to control the most useful functions with as few buttons as possible. (a small number of foot pedals for example). *NOTE: The current version of Loopidity does not yet have MIDI support but will soon. Use the following PC keyboard keys for now as the triggers:*

    SPACEBAR => Loop Togggle
    KP0      => Scene Toggle
    ESC      => Undo Trigger

_**< The Loopidity program starts in what will be referred to as State-Zero >**_

Press the Scene Toggle any number of times in succession and notice the large green and yellow frames cycling over the three scenes in turn. These usually do not move together like this; but we are in a special idle state now, where there are no loops existing and so nothing to do. This is also the only time that the Loop Cursor will be colored grey. None of that is very relevant right now; but was just to verify that the program is running properly and controls are operable.

Before moving on though, there are many interesting things on the screen already in State-Zero that deserve a description.

Note the small grey frame on the left of the screen that is within the larger green and yellow frames surrounding the top-most of three similar large frames. Beneath those are several additional frames containing VU meters and histograms that we will not discuss here.

* The large frames represent "scenes" or "tracks" and may each contain up to nine individual loop layers (over-dubs). These can be thought of roughly analogous to the different movements of a song, which may have their own tempos and durations such as "Verse", "Chorus", and "Bridge"
* The large green frame indicates the currently active scene. We will refer to this as the "Active Scene Indicator"
* The large yellow frame indicates the scene that will become the active scene next. We will refer to this as the "Scene Cursor"
* Small frames (like the grey one visible now) represent individual loop slots within a scene
* One of the small frames (the only one visible in the Start-State) is special. This frame indicates the loop slot that will be filled next. It is identified as the only one that may be colored yellow or red and will always be colored either yellow or red. There will only ever be one of them; and it will be always visible. We will refer to this as the "Loop Cursor"

NOTE: Just to be sure of the terminology. These terms will be juxtaposed confusingly in this tutorial. The "Loop Toggle" and the "Scene Toggle" are some physical buttons that you press. The "Loop Cursor" and the "Scene Cursor" are the colorful boxes on the computer screen that are controlled by those buttons.


Recording Loops
---------------

While in State-Zero. press the Loop Toggle once and notice that the grey Loop Cursor has changed it's color to red - this indicates that recording has begun and the beginning point of the scene has been set

_**< We are now in State-One (the Initialization State) >**_

now make some noise for about 10-20 seconds and then press the Loop Toggle once more - notice now, that the Loop Cursor has jumped ahead of it's original position into an adjacent "slot", depositing a circle in it's wake. This indicates that ending point of the scene has been set and that one complete loop layer has been saved in the scene. That circle is actually a rotary histogram representing the audio signal of the loop you just recorded. The small rectangle above that is a standard linear histogram which displays the same data in an "unwrapped" form.

_**< We are now in State-Two (the Armed state) >**_

Without pressing any buttons, make some more noise while watching the yellow radius line sweeping out the circle in a clock-like pattern. This line represents the progress (time position) of the playing loop and has it's counterpart in the linear histogram above the rotary histogram. Once the line reaches top "12-o-clock" position indicating the loop "seam", something wonderful will happen: the Loop Cursor will jump ahead once more, leaving a new circle behind it. This new loop began recording automatically when we exited the initialization state. This is the auto-record feature in action: a behavior that will continue as long as we are in the armed state (i.e. the Loop Cursor is colored red).

_**< We are still in State-Two (the Armed State) >**_

Now, press the Loop Toggle once more and notice that the color of the frame around the recording loop has changed to yellow. This indicates that the auto-record feature has been suspended. In this mode, no more loops will be saved and the Loop Cursor will remain in it's current slot.

_**< We are now in State-Three (the Disarmed State) >**_

In this mode you can rest on your laurels a bit and jam out; ignoring the computational machinery for the moment. You can toggle the Loop Cursor between yellow and red (the armed and dis-armed states) at any time. Timing is important only while setting the initial base loop or "pulse" of each scene (the Initialization State). The Loop Cursor state has no effect or significance until the precise moment of the loop seam "rollover". In all states except for State-Zero, Loopidity is always recording, regardless of the color of the Loop Cursor. It is only at that moment of the rollover, when the present state determines whether the current buffer will be saved (because the Loop Cursor was red during the rollover - i.e. the Armed State), or the current buffer will simply be discarded (because the Loop Cursor was yellow during the rollover - i.e. the Disarmed State). Only the Loop Toggle can change the program's state except for the one special circumstance of a rollover in the Disarmed State switching into an empty scene where we must transition to the Initialization State.


Undo and Deleting Loops
-----------------------

Press now the Undo Trigger and you should see that the last saved loop will be erased and the Loop Cursor will jump back to occupy the slot that was just evacuated. If you press the Undo Trigger repeatedly, loops will continue to be erased until there are none remaining in the active scene. At the point, the cursor is in the first slot, and we inherently return to being in State-One: the Initialization State, as above.

If you press the Undo Trigger again now it will only reset the loop starting point. We will remain in State-One until the Loop Toggle is pressed transitioning to State-2 just as before. As a side note, there is a convenience feature for the purpose of erasing an entire scene and returning to State-One quickly. By, default this is bound to the PC key combination: SHIFT + ESC. There it's sister feature for the purpose of quickly erasing all loops in all scenes and returning to State-Zero. By, default this is bound to the PC key combination: CTRL + ESC. That is equivalent to shutting down and restarting the program but maintains audio routing connections.

Undo is not the only way to delete loops. By default, loops can be deleted with the middle mouse button (or by pushing the scroll-wheel in); if you have a free hand, that is.


Changing Scenes
---------------

You have already met the Scene Toggle when we were in State-Zero; but it can not do much there. You are familiar with the basics enough now to put it to good use. Go back as far as you like and re-do the steps needed to get a few loops rocking as before. It would be helpful to make this scene a bit longer, say: 30 seconds; to allow ample time to see the process unfold. Once you have some long loops playing, wait until shortly after a rollover and then press the Scene Toggle once. Notice that the large yellow frame (the Scene Cursor) has moved but the large green frame (the Active Scene Indicator) has remained in place. This is the usual semantics as explained in the "Getting Started" section. Leave the Scene Cursor here for the moment.

_**< We are now in State-Four (the Pending State) >**_

Like it's cousin the Loop Togggle, the Scene Toggle has no immediately noticable effects;  but it triggers a state change that will be important at the time of the next rollover.
