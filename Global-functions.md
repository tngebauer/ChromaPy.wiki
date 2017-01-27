## Functions included in the global Chroma object:

### getConnectedDevices
returns a list of all connected Chroma-devices.

`Chroma.getConnectedDevices() #returns ['ORNATA_CHROMA', 'MAMBA_CHROMA_TE', 'FIREFLY_CHROMA']`

### setColor
sets all LED-Grids to one color. It takes one color as an argument.

`Chroma.setColor(RED) or Chroma.setColor((255,0,0)) //RGB for RED`