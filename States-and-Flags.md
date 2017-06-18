## States and Flags

To operate Loopidity proficiently you must mind only the following:
* Which state the program is currently in
* Which flag is controlled by each primary trigger
* What will happen when the scene rolls over given the current state and flags

The Loopidity design goal is to keep this state graph as small and linear as possible so that it can be easily memorized; as not to hinder your workflow but to quickly become an intuitive activity. To this goal, the following are the key points to note:
* There are only two primary triggers
* Each primary trigger controls exactly one flag
* There are only three active states
* Each state has only one ordinary transition in and one ordinary transition out


Runtime Flags and Toggles
-------------------------

* The Scene-Change Flag is controlled by the Scene Toggle button and is represented by the Scene Cursor.
* The Arm Flag is controlled by the Loop Toggle button and is represented by the Loop Cursor.
* Refer to the [[Default-Controls-Cheat-Sheet]].

The semantics of the Scene-Change Flag and the behavior of the Scene Toggle never changes and is indicated by the position of the Scene Cursor. Whichever scene that the Scene Cursor indicates will become the next active scene and indicated as such by the Active Scene Indicator upon state transitions and scene rollovers.

The semantics of the Arm Flag and the behavior of the Loop Toggle depend on the state as described below.


State-Zero
----------

State-Zero is the special idle state that the program is in when it launches where there are no existing loops. It is the only state where there are no loops and no active scene and the program is nether recording nor playing. The Reset-All Trigger can be used as a shortcut immediately into State-Zero with all of the implied destruction.

In State-Zero, the Arm Flag has no semantics nor indicator and selection of the initlal scene via the Scene Toggle is arbitrary. The Loop Toggle acts only as a trigger in this special state and is the only trigger out of it.

The transition out of State-Zero is always to the Initialization State.


The Initialization State
------------------------

The Initialization State is the special state where there are no existing loops but the sole "pulse" for the active scene loop is recording. The Reset-Scene Trigger can be used as a shortcut immediately into the Initialization State with all of the implied destruction.

With the exception of the one-time boot-strap transition from State-Zero and the Reset-Scene Trigger, the only ordinary transition in is from the Active State upon a rollover where the Scene-Change Flag is set to an empty scene.

In the Initialization State, the Arm Flag has no semantics nor indicator; but the sole base loop is always armed and this is indicated by the color of Loop Cursor. Like State-Zero, the Loop Toggle acts only as a trigger in this special state and is the only trigger out of it.

The transition out is usually to the Active State; but there exists a self-transition immediately back into the Initialization State upon a transition out where the Scene-Change Flag is set to another empty scene. A weaker form of self-transition can be induced manually via the Undo Trigger; whereby the scene does not change and no new loop is saved but the beginning point of the base "pulse" loop is reset.

Upon transition into the Initialization State, the beginning point of the base "pulse" loop of the empty scene is set.

Upon transition out of the Initialization State, the ending point of the base "pulse" loop is set and the newly recorded loop is saved.


The Active State
----------------

The Active State is where most of the time is spent. This is the only state where loops are playing and indeed, some loops are always playing.

The only transition in is the direct result of the Loop Trigger being pressed in the Initialization State.

In the Active State, the Arm Flag acquires it's normal semantics and is indicated by the color of Loop Cursor. The Loop Toggle acts as a toggle for the Arm Flag in this state.

The only transition out is to the Initialization State; but unlike the other states, this can only occur automatically upon a rollover where the Scene-Change Flag is set to an empty scene.


Scene Changes
-------------

Although it may be tempting to think of scene changes as state changes; they really are not. Regardless of the active scene, the state of the program is either that of the Initialization State, where no loops are playing and the base loop is recording; or that of the Active State, where loops are always playing. To be clear, loops may be muted or deleted but some loops are always playing. Scene changes only determine which set of loops is playing and which is paused.

Upon a scene change, all loops of the previous scene are paused at the seam, which is indicated by the grey color of their frames; and all existing loops of the next scene begin playing, which is indicated by the color of their frames.
