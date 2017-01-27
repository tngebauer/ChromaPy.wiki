## Functions included in the global Chroma object:

### getConnectedDevices
returns a list of all connected Chroma-devices.

Example:

`Chroma.getConnectedDevices() #returns ['ORNATA_CHROMA', 'MAMBA_CHROMA_TE', 'FIREFLY_CHROMA']`



### setColor
sets all LED-Grids to one color. It takes one color as an argument.

Example:

`Chroma.setColor(RED) or Chroma.setColor((255,0,0)) //RGB for RED`


### applyEffect
applies all LED-Grids to their devices.

Example:

`Chroma.applyEffect()`

### resetEffect
resets the current Chroma-Effect on all connected devices.

Example:
`Chroma.resetEffect()`