
The [[Getting Started]] tutorial is a good way to become familiar with using Loopidity.

There is a more rigorous explanation of the Loopidity work-flow in [[States and Flags]].

Refer to the [[Default Controls Cheat Sheet]] regarding the various 'Triggers' and 'Toggles' that control Loopidity.

The following are some frequently asked questions:

Starting/Stopping Loops
-----------------------

The primary trigger sets the beginning and ending points of the first loop of a scene defining the pulse for the scene. Unlike most loopers you may have used, pressing the primary trigger while loops are playing does not start or stop playback or recording. Loopidity is ALWAYS recording. Also, tracks may be muted and/or deleted at any time; but the active scene is always playing some loops, as long as there is a pulse. The primary trigger only sets a flag that will signify whether the current buffer will be saved or discarded when the end of the loop is reached. It is a bit non-intuitive at first as i do not know of any other looper that works this way; but it is extremely convenient for hands-free use once you get comfortable that workflow.

i.e. 
* Except for the first loop, you can press the trigger as many times as you like before the end of the loop and it does nothing special. ONLY at the end of the loop is the color of the frame important.
* The frame could be yellow for the entire loop and turned red only at the very last moment and the entire segment will be saved and the frame will advance to the next loop slot.
* The frame could be red for the entire loop and turned yellow only at the very last moment and the entire segment will be discarded and the frame will remain in its slot. The resulting state is equivalent to the frame being red at the loop end and then pressing the UNDO trigger (except that you would hear the first instants of the new loop playback before it was deleted).
