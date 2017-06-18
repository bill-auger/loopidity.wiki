
The [Getting Started][Getting-Started] tutorial is a good way to become familiar with using Loopidity.

Refer to the [Default Controls Cheat Sheet][Default-Controls-Cheat-Sheet].

The following are some frequently asked questions:

Starting/Stopping Loops
-----------------------

the primary trigger sets the beginning and ending points of the first loop of a scene defining the pulse for the scene - unlike most loopers you may have used, pressing the primary trigger while loops are playing does not start or stop playback or recording - loopidity is ALWAYS recording and as long as at least one loop exists in the current scene, is always playing - tracks may be muted and/or deleted but the scene is always playing as long as there is a pulse - the primary trigger only decides if the current buffer will be saved or discarded when the end of the loop is reached - it is a bit non-intuitive at first as i do not know of any other looper that works this way but it is extremely convenient for hands-free use once you get comfortable that workflow

i.e. 
* except for the first loop - you can press the trigger as many times as you like before the end of the loop and it does nothing special - ONLY at the end of the loop is it important which color the frame is
* the frame could be yellow for the entire loop and turned red only at the very last moment and the entire segment will be saved and the frame will advance to the next loop slot
* the frame could be red for the entire loop and turned yellow only at the very last moment and the entire segment will be discarded and the frame will remain in its slot - the resulting state is equivalent to the frame being red at the loop end and then pressing the UNDO trigger (except that you would hear the first instants of the new loop playback before it was deleted)
