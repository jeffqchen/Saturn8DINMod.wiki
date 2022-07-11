## Port Assembly

Clean up the perimeter of the PCB so nothing is sticking out.

<img src="../raw/main/Pics/pcb_before.jpg" width="600px" />

Populate the PCB. Choose one from these 3 options.

- For attenuated 75 Ohm CSync:
  - Solder the 100uF capacitor and the 470 Ohm resistor on to the PCB

- For unattenuated CSync:
  - Populate the 100uF capacitor, short the resistor footprint with a blob of solder or 0 Ohm SMD resistor.

- For Luma as Sync:
  - Close the "Luma Sync" jumper. Do not populate any SMD component.


<img src="../raw/main/Pics/pcb_after.jpg" width="600px" />

Note: When soldering the 100uF SMD cap, make sure the solder does NOT short the adjacent jumper pad.

Then, tin all the SMD pads on both sides pf the PCB with a good amount of solder, so you can solder metal pins onto them.

### Solder pins onto the PCB

Here is a method suggested by [Leon Kiriliuk](https://twitter.com/leonkiriliuk/status/1542005845776547842), and I find it makes a ton of sense. Unfortunately I ran out of the Saturn PCB at the time, so I used a piece of prototype board as a demonstration.

First, pick a sacrificial resistor with long legs. I bent the legs into a zigzag shape with a syringe needle, with each section about 5mm long. This will be the length we need for the pins. You could also simply mark the length with a marker pen. It's all up to you.

<img src="../raw/main/Pics/pins_1.jpg" width="600px" />

Holding the resistor body, solder the end to the pad.

<img src="../raw/main/Pics/pins_2.jpg" width="600px" />
<img src="../raw/main/Pics/pins_3.jpg" width="600px" />

Then, cut it with a side cutter.

<img src="../raw/main/Pics/pins_4.jpg" width="600px" />

Repeat the process.

<img src="../raw/main/Pics/pins_5.jpg" width="600px" />

Correct any crooked pins with the needle. I find it very easy to bend and correct pins with a syringe needle. Sometimes I use this method to bend chip pins,   including CPU pins.

<img src="../raw/main/Pics/pins_6.jpg" width="600px" />
<img src="../raw/main/Pics/pins_7.jpg" width="600px" />


-------------
## Solder in the 8-pin mini DIN port

With all the pins soldered to both sides of the PCB, we can proceed.

<img src="../raw/main/Pics/pins_soldered.jpg" width="600px" />

Before trying to feed the 8-pin mini DIN socket into the 3D printed piece, bend the shielding pins on the two side slightly outwards.

<img src="../raw/main/Pics/bend_pins.jpg" width="600px" />


Feed the 8-pin mini DIN socket from the front of the 3D-printed piece. For now, push it in only so that the pins on the back is flush with the hole on the back.

<img src="../raw/main/Pics/not_all_the_way_in.jpg" width="600px" />

Lay the PCB on the back of the 3D printed piece. Lodge the cutout on the PCB into the sticking out piece on the left side of the shroud at an angle, then close it down so it sits inside the brackets on the right side.

<img src="../raw/main/Pics/8din_insert_back.jpg" width="600px" />

Then feed the pins on the back of the 8-pin DIN through the holes on the PCB, and press the DIN port all the way in. Its rim should sit flush with the face of the piece once pushed all the way in.

<img src="../raw/main/Pics/8din_insert_front.jpg" width="600px" />

If you have problems with the pins going through the vias, especially the shielding pins on the sides, use a pair of tweezers to help guiding those pins through from the gap between the PCB and the 3D printed shroud. This is why I suggested to bend the shield pins slightly outwards before hand.

Make sure everything is tightly pressed together, then solder down at least two pins onto the PCB. Keep checking if it's tight and snug. Melt the soldered pin if you have to adjust. Then, solder in the rest of the pins on the 8-pin DIN.

<img src="../raw/main/Pics/8din_soldered.jpg" width="600px" />

-------------
## 10-pin mini DIN Removal

*This is my method WITHOUT using a desoldering gun. If you have a desoldering gun, feel free to proceed with your own ordinary method!*

Reflow every pin on the 10-pin DIN with some fresh solder. Push and wiggle the pins to exercise the solder inside the vias so that it's thoroughly reflowed.

Suck up as much as possible solder from each of the pins with solder wick. Wiggle the pins by pushing them around with the solder wick while heating it up with the iron to make sure you remove as much as the solder you can.

<img src="../raw/main/Pics/10pin_solder_sucked.jpg" width="600px" />

Then with a pair of pliers holding the 10 pin DIN from below (but not pulling YET), blast the pins directly with hot air from the top.

Wait until the solder start to melt. Then you will be able to wiggle and pull the 10-pin DIN out without too much resistance. IF you feel that you are pulling too hard and the PCB started to warp, STOP. This means your solder is not melted enough. And you will likely cause a lot of damage to the board. Be patient and give it a bit more time to melt properly.

<img src="../raw/main/Pics/10din_removed.jpg" width="600px" />

Finally, clean up the bottom of the PCB with some alcohol.

-------------
## Installation onto Saturn motherboard

Feed the assembled 8-pin DIN through the holes on the Saturn motherboard. Be careful and patient so you don't feel the leads through wrong holes.

<img src="../raw/main/Pics/8din_inserted.jpg" width="600" />

Make sure the 3D-printed piece sits tightly against the PCB. Note the front and back face of the DIN is NOT perpendicular with the PCB. This is intended. Otherwise the new 8-pin DIN port will not sit flush with the Saturn outer shell, but instead have an ugly gap.

<img src="../raw/main/Pics/not_perpendicular.jpg" width="600" />

Solder in the two outside pins so the assembly is held down. You can melt them again if the assembly does not sit properly in its place. Keep adjusting until you are satisfied.

<img src="../raw/main/Pics/8din_solder_shielding_pins.jpg" width="600" />

Solder in one row of the signal pins, then trim them.

<img src="../raw/main/Pics/8din_solder_front_pins.jpg" width="600" />
<img src="../raw/main/Pics/8din_trim_front.jpg" width="600" />

Solder in the other row of signal pins, and trim them too.

<img src="../raw/main/Pics/8din_solder_back.jpg" width="600" />

And installation is finished.

-------------
## Closing Up

You can now put the Saturn back together like normal.

Note when you try to sit the motherboard back into its place, the 8-pin DIN needs a firm press so it snaps into the hole snuggly with an audible click.

<img src="../raw/main/Pics/into_shell.jpg" width="600" />
<img src="../raw/main/Pics/8din_outside.jpg" width="600" />

When laying the top metal shield back into its place, make sure the metal tongues sit nicely into the slots on the 3D-printed piece.

<img src="../raw/main/Pics/shielding_sitting.jpg" width="600" />

With the help of the outer shell, the PCB and the metal shielding, there is no wiggle room for the new port. I expect it to be as sturdy as the original, if not better.

Enjoy your Saturn with an 8-pin mini DIN AV port!

<img src="../raw/main/Pics/gallery_1.jpg" width="400px" /><img src="../raw/main/Pics/gallery_2.jpg" width="400px" />

<img src="../raw/main/Pics/gallery_3.jpg" width="400px" /><img src="../raw/main/Pics/gallery_4.jpg" width="400px" />

<img src="../raw/main/Pics/gallery_5.jpg" width="400px" /><img src="../raw/main/Pics/gallery_6.jpg" width="400px" />

<img src="../raw/main/Pics/gallery_7.jpg" width="400px" />