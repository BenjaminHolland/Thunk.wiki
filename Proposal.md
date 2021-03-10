# Summary
Create a version of the force-activated timer concept that doesn't suck.

# Goals
## Sturdy construction

A user should be able to chuck it at a wall and have the product come out with minimal scratching/damage.
## Good tactile feel 

Should have a smooth finish with no flex, and feel like a single, cohesive unit. 
## Hackable 

* The internals should be accessible to the end user, so no welding things shut. 
* The hardware should be programmable over USB using standard tools.
* The product should be accessible via Bluetooth to allow for software control.
* The product should be repairable. Each part should be user replaceable, with the possible exception of the main board if we choose to custom print one. The specs for such a board should be public, and not use difficult to find or licensed parts. 

# Non-Technical Description
Product is a fist sized cube with rounded edges. Graspable by one entire adult hand (think "hand slot" in an RPG). 3"x3"x3" outer dimensions seems a reasonable starting point. 

The front, back, left, and right sides of the cube have either 2 7-segment displays or a single 24x24-ish monochrome panel in the center of the face. Each of these displays is behind a protective layer of some appropriately transparent material. These panels are intended to display the times that will be set by rotating the cube so that the given face is "up". A bonus feature might be to increase this to 15-segment displays instead, which would allow a user to support non-time actions easily. 
The bottom of the cube has a 1-inch monochrome LED display in the center of the face, protected by a layer of protective material flush with the surface of the cube.   The primary display displays countdown information. The buttons are intended to be used as inputs to the running program.

The top of the cube has a single button with an integrated tricolor LED, and two buttons to the left and right, all flush with the surface. These buttons allow interaction with the device without reprogramming it.

### Alternative Button Layout
Instead of having 3 buttons on a single side, it might be better to have a single tricolor LED button on each non-axial side, as well as one on top. 
In the POWER USER scenario, it would be a better user experience to have play be the "top" button while the buttons on the sides control track switching. 
Why LED Buttons? I want RGB OK?! ITS COOL.

## User Story: Timer
Assume the user has loaded appropriate firmware to the device (We should provide this), and the cube is charged.
The user wants to set a timer. The user finds the Thunk, and picks it up, waking the cube, which displays 5, 10, 15, and 20 on it's non-axial sides. The user sets the cube down with the side reading 5 facing up. The display updates to be properly oriented and read "05:00" and begins counting down. When the timer expires, the cube emits some noise for a time, waits for 30 seconds, and then enters sleep mode.

## User Story: POWER USER
The user has loaded firmware that communicates with their android device over Bluetooth and registering it as a media controller, and will send an intent to the device that will start Spotify with a given playlist per side. The user picks up the cube, waking it from sleep mode. The user sets it down on face 1, which starts country music playing on the phone, which passes metadata about the played song down to the cube which is displayed on the face. The user rotates the cube to face 2, which starts techno playing. The user presses one of the buttons on the "back" of the device, which advances to the next track. The user gets tired of techno, and puts the cube bottom down, stopping playback.

# Required Components
* Small Programmable SOC
* Bluetooth Module
* IMU Module
* Speaker Module OR Buzzer Module (LOUD)
* 8 7-15-segment displays
  * Need to be SPI/I2C to prevent a cluster-F of wires.
  
* 1 ~1" low-res LED display
  * Monochrome OLED is sufficient
  * Square aspect preferred for orientability
  * [This thing](https://www.adafruit.com/product/3787)
  * [Or maybe this one](https://www.amazon.com/SSD1306-Display-MELIFE-Module-Arduino/dp/B087CW1YLK/ref=sr_1_10?dchild=1&keywords=oled+spi&qid=1615393561&sr=8-10)
  * [Adafruit OLED](https://www.adafruit.com/product/4741)
* 1-5 tricolor LED/instant button combo that can be made flush
  * [Example](https://www.rjselectronics.com/products/led-tactile-switches-spd2t-push-button-switch/)
  * [Use Keyboard Key?](https://www.aliexpress.com/item/32814736846.html?spm=a2g0o.productlist.0.0.155349d3NXCxu6&algo_pvid=fad3025d-9e72-4271-b743-9aa722d5c081&algo_expid=fad3025d-9e72-4271-b743-9aa722d5c081-15&btsid=0b0a556f16153993509285787e1bbd&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)
* 2 instant buttons that can be made flush

 

