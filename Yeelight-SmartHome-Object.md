## Functions and constants included in the Chroma Yeelight/SmartHome object:

### Initialize:

`Bulb = Chroma.SmartHome(IP)` 

Example:

`Bulb = Chroma.SmartHome("192.168.0.77")`


## Functions:

### setPower

sets the Yeelights/SmartHomes powerstate.


Usage: `setPower(Powerstate)`


Example:

`Bulb.setPower("on") or Bulb.setPower("off")`


### setBrightness

sets the Yeelights/SmartHomes brightness.


Usage: `setBrightness(10%-100%)`


Example:

`Bulb.setBrightness(10)[dim] or Bulb.setBrightness(100)[bright]`


### setIP

changes the current IP of the Yeelight/Smarthome object.


Usage: `setIP(IP)`


Example:

`Bulb.setIP("192.168.0.22")`


### getPower

returns the current powerstate.

Usage: `getPower()`

Example:

`state = Bulb.getPower()`


### getBrightness

returns the current brightness.

Usage: `getBrightness()`

Example:

`brightness = Bulb.getBrightness()`

### getRGB

returns the current RGB-color.

Usage: `getRGB()`

Example:

`color = Bulb.getRGB()`
