## Functions and constants included in the Chroma Headset object:

Initialize:

`Headset = Chroma.Headset()` 


## Functions:

### setColor

sets the Headset-LED-Grid to one color.


Usage: `setColor(Color)`


Example:

`Headset.setColor(RED) or Headset.setColor((255,0,0)) //RGB for RED`


### setbyLED

sets a specific LED of the Headset-LED-Grid to one color.

Usage: `setbyLED(LED, Color)`


Example:

`Headset.setbyLED(3,RED) or Headset.setbyLED(3,(255,0,0)) //RGB for RED`


### clearLED

clears the Headset-LED-Grid.

Usage: `clearLED()`


Example:

`Headset.clearLED()`


### applyLED

applies the Headset-LED-Grid to the Mousepad.

Usage: `applyLED()`


Example:

`Headset.applyLED()`


### setBreathing 

sets the Headset to Breathing.

Usage: `setBreathing(Color)`


Example:

`Headset.setBreathing(RED)`


### resetEffect

resets the current Chroma-Effect.

Usage: `resetEffect()`

Example:

`Headset.resetEffect()`


## Constants:

### MaxLED

Maximum LEDs of the Headset-LED-Grid. Hint: Use this as iteration borders.

Example:

`Headset.MaxLED`

