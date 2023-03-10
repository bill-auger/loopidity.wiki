States and Flags
----------------

In order to operate Loopidity proficiently, you must mind only the following:
* Which state the is program currently in?
* Which flag is controlled by each primary trigger?
* What will happen when the scene rolls over, given the current state and flags?

The Loopidity design goal is to keep this state graph as small and linear as possible; so that it can be easily memorized, as not to hinder your creative workflow, but to quickly become an intuitive activity. To this goal, the following are the key points to note:
* There are only two primary triggers.
* Each primary trigger controls exactly one primary flag.
* There are only three useful states.
* Each state has only one ordinary transition in, and one ordinary transition out.


Runtime Flags and Toggles
-------------------------

* The _**Scene-Change Flag**_ is controlled by the _**Scene Toggle**_ button and is represented by the _**Scene Cursor**_.
* The _**Arm Flag**_ is controlled by the _**Loop Toggle**_ button and is represented by the _**Loop Cursor**_.
* Refer to the [[Default Controls Cheat Sheet]] regarding the _**Triggers**_ and _**Toggles**_ mentioned here.

The semantics of the _**Scene-Change Flag**_, and the behavior of the _**Scene Toggle**_, never changes, and is indicated by the position of the _**Scene Cursor**_. Whichever scene that the _**Scene Cursor**_ indicates, will become the next active scene, and indicated as such by the _**Active Scene Indicator**_, upon state transitions and scene rollovers.

The semantics of the _**Arm Flag**_, and the behavior of the _**Loop Toggle**_, depend on the state as described below.


State 0: The Idle State
--------------------------

The _**Idle State**_ is the special inactive state, which the program is in, only when it is first launched, and after it is fully reset. It is the only state where there are no loops existing, no active scene, and the program is neither recording nor playing.

#### Transition In:

The ordinary transition into the _**Idle State**_, is automatically, upon startup. From any other state, the _**Reset-All Trigger**_ can be used, as a shortcut immediately into the _**Idle State**_, with all of the implied destruction.

#### Semantics:

In the _**Idle State**_, the _**Arm Flag**_ has no semantics nor indicator; and selection of the initial scene via the _**Scene Toggle**_, is arbitrary. The _**Loop Toggle**_ acts, only as a trigger in this special state, and is the only trigger out of it.

#### Transition Out:

The transition out of the _**Idle State**_, is always to the _**Initialization State**_, which starts recording immediately.


State 1: The Initialization State
---------------------------------

The _**Initialization State**_ is another special state, where there are no existing loops to play, but the sole base loop (or "pulse") for the active scene is recording.

#### Transition In:

With the exception of the one-time boot-strap transition from the _**Idle State**_, and the destructive _**Undo Trigger**_ and _**Reset-Scene Trigger**_, the ordinary transition into the _**Initialization State**_ is from the _**Active State**_ automatically, upon a rollover where the _**Scene-Change Flag**_ is set to an empty scene. From any state other than the _**Idle State**_, the _**Reset-Scene Trigger**_ can be used as a shortcut, immediately into the _**Initialization State**_, with all of the implied destruction.

Upon transition into the _**Initialization State**_, the beginning point of the base "pulse" loop is set.

#### Semantics:

In the _**Initialization State**_, the _**Arm Flag**_ has no semantics nor indicator; but the sole base loop is always "armed" to be saved implicitly; and this is indicated by the color of _**Loop Cursor**_. As in the _**Idle State**_, the _**Loop Toggle**_ acts only as a trigger in this special state, and is the only trigger out of it.

#### Transition Out:

The transition out of the _**Initialization State**_, is normallly to the _**Active State**_; but there exists an automatic implicit transition, immediately back into the _**Initialization State**_, upon a transition out, where the _**Scene-Change Flag**_ is set to another empty scene. There is also the special case of the _**Undo Trigger**_ or the _**Reset-Scene Trigger**_ being activated while in the _**Initialization State**_; whereby the scene does not change, and no new loop is saved, but the beginning point of the base "pulse" loop is reset. That case is technically not an transition though, but a soft reset of the very same state, which breaks linearity temporarily.

Upon transition out of the _**Initialization State**_, the ending point of the base "pulse" loop is set, and the newly recorded loop is saved.


State 2: The _**Active State**_
-------------------------

The _**Active State**_ is where most of the time is spent. This is the only state, where any loops are playing; and indeed, some loops are always playing.

#### Transition In:

The only transition into the _**Active State**_, is the direct result of the _**Loop Trigger**_ being pressed, in the _**Initialization State**_.

#### Semantics:

In the _**Active State**_, the _**Arm Flag**_ acquires it's normal semantics, which is indicated by the color of _**Loop Cursor**_. The _**Loop Toggle**_ acts as a toggle for the _**Arm Flag**_ in this state.

#### Transition Out:

The only transition out of the _**Active State**_, is to the _**Initialization State**_. This ordinarily occurs automatically, upon a rollover, where the _**Scene-Change Flag**_ is set to an empty scene. It can also occur, due to a destructive full scene reset, per the _**Reset-Scene Trigger**_, or due to repeated use of the _**Undo Trigger**_, such that the scene becomes empty.


Scene Changes
-------------

Although it may be tempting to think of scene changes as state changes; once the _**Initialization State**_ has completed for the scene (the pulse is set), scene changes do not change the state, ordinarily. Loops may be muted or deleted; but some loops are always playing, when the scene has a pulse. Scene changes only determine which set of loops (or "scene") is playing, and which are paused.

A scene change can occur, only at the loop seam of the currently active scene, upon a rollover, where the _**Scene-Change Flag**_ (as selected by the _**Scene Cursor**_) is set to another scene.

Upon a scene change, all loops of the previous scene are paused at the seam, which is indicated by the dull color of their frames; and all existing loops of the next scene begin playing, which is indicated by the color of their frames.
