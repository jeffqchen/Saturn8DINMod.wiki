## Issues with the 10-pin mini DIN

The Sega Saturn opted for a strange 10-pin mini DIN connector for its AV output. Decades of abuse and oxidation has rendered a lot of them inoperable. Some horror story has it shorting +5V to GND internally, almost killing the machine itself.

<img src="../raw/main/Pics/flaky10din.jpg" width="600px" />

*Flaky old 10-pin mini DIN*

"Just replace it with a new one!" You may say. But looking around the internet, it's impossible to find an exact replacement 10-pin mini DIN female socket.

On the other hand, if you want to hook up a Saturn to your setup, you will need a 10-pin AV cable. This cable will only work with the Saturn since no other device uses the same type of connection. Bummer. This cable is also known for it's flaky connection. Accidentally sneeze on it, your picture turns blue and you lose an audio channel. To add salt to injury, there is no way to buy that male 10-pin mini DIN plug either, even if you plan to build your own dream cable. Oof.

Meanwhile, 8-pin mini DIN sockets are eye-watering cheap and abundantly available on Aliexpress 🤡

<img src="../raw/main/Pics/8din_aliexpress.jpg" width="800px" />

This is why I made this decision - the 10-pin mini DIN connector has to go.

<img src="../raw/main/Pics/3-10_din.jpg" width="400px" />

## Standard explained

Looking at the Saturn's schematic, its RGB lines are properly DC-decoupled with 220uF caps. Its CSync line needs to be attenuated and DC-decoupled for normal 75 ohm devices. This is very similar to an XRGB 8-pin DIN video cable, which is just straight pass-throughs with no extra components.


<img src="../raw/main/Pics/XRGB_pinout.jpg" width="400px" />

Consoles that use 8-pin mini DIN RGBS cables that I am aware of:
- NESRGB (8-pin mini DIN version)
- 3DORGB
- Supergun Minigun

If you have a cable for any of these devices above, you are already set!

## Compatible cables

<img src="../raw/main/Pics/8din_scart.jpg" width="400px" />

*[Mini-DIN 8p to RGB SCART adapter](https://etim.net.au/shop/shop.php?crn=203&rn=543&action=show_detail) from Tim Worthington*

Retro Gaming Cables from UK sells a cable that's similar to Tim's cable [Here](https://www.retrogamingcables.co.uk/8PIN-MINI-DIN-TO-RGB-EUROSCART-TIM-WORTHINGTON-NES-RGB-ATARI-2600-HAS-SUPERGUN-Sega-Game-Gear-Philips-CDi-Colecovision-Intellivision-Panasonic-3DO).

Retro Access sells an [XRGB to BNC adapter](https://retro-access.com/collections/xrgb-adaptors/products/bnc-to-8-pin-mini-din-for-extron-to-xrgb-mini-pro-coaxial-multicore?variant=45853115731).

Since this port conforms to the XRGB standard, the signal can go straight into the RGB IN port on a Framemeister with an 8-pin mini DIN cable.

But of course, if you don't have any of those above, you can still build my [8DIN2VGA dongle](https://github.com/jeffqchen/8DIN2VGA) and output from a VGA cable!

<img src="../raw/main/Pics/8din2vga.jpg" width="400px" />