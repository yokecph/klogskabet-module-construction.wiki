[[/images/receipt/hero.jpg|Receipt module]]

# Overview

The receipt module consists of a Raspberry Pi that’s responsible for input and output, and an Epson TM-T20II receipt printer (thermal printer). A single button triggers the Raspberry Pi to print a receipt that functions as a sort of calling card and memento for Klogskabet, and helpful instructions for the visitor, if they want to explore the library's digital offers.

The Raspberry Pi is connected to the printer over USB, and to the button with 2-4 wires, depending on whether the button has a built-in LED. Alternatively, an LED can be wired in separately from the button. In either case, the button provides users (and staff) with simple feedback, telling them when the printer can print (the is LED lit), pausing between prints (blinking for a few seconds), or some sort of error occurred (blinking continously). The LED is non-critical to the function of the receipt module, but highly recommended.

## Notes
Some parts can be substituted with alternatives, but the following instructions assume that the parts listed below are used. The parts need not be bought from the mentioned retailers; the links are only given for reference.

# Prerequisites
The following assumes you know the basics of painting, soldering, woodworking, etc. in order to fully assemble a Klogskabet receipt module.

# Parts

| Amount | Part                                                      | Reference/notes                                                                                |
| ------ | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1x     | Raspberry Pi (model B 3)                                  | http://dk.rs-online.com/web/p/processor-og-mikrocontroller-udviklingssaet/8968660/             |
| 1x     | Raspberry Pi power supply                                 | http://dk.rs-online.com/web/p/stromforsyning-netstikshus/9098126/                              |
| 1x     | Momentary, NO push-button with LED                        | E.g. https://dk.rs-online.com/web/p/trykknapafbrydere-og-trykknapomskiftere/7083049/           |
| 1x     | Current-limiting resistor for the LED (typ. ~120 Ohm)     |                                                                                                |
| 1x     | Epson TM-T20II thermal printer with USB                   | https://www.computersalg.dk/i/2322551/epson-tm-t20ii-kvitteringsprinter                        |
|        | 12” female-female jumper wires (min. 4 individual wires)  | Bundle of 20 wires: https://www.adafruit.com/product/793                                       |
|        | M4 threaded rod (or two M4 bolts), M4 nuts, and washers   |                                                                                                |
|        | Mounting screws, stand-offs, cable ties etc.              |                                                                                                |

Additionally, the laser-cut receipt module front panel and brackets should be prepared.

## Alternative parts
As mentioned, the following instructions assume that the exact items on the list above have been acquired. However, some components can be substituted with very similar alternatives though they may require alterations to the overall design.

In this case, the only easy substitution is to use a non-LED push-button, and instead install a separate LED. For this, a white LED is recommended to match the aesthetic of Klogskabet.

If a push-button with a built-in LED is used, take care to choose the correct value for the current-limiting resistor, unless the button has one built in. Running the LED without a current-limiting resistor will destroy the resistor, and can possibly damage the Raspberry Pi by drawing too much current.

# Tools

**For software setup and testing**
- Computer monitor with HDMI input
- HDMI cable
- USB keyboard
- Accessible WiFi or Ethernet cable

**For electronics assembly and testing**
- Soldering iron + solder
- Wire stripper
- Cutting pliers
- Heat-shrink tubing and heat gun
- Multimeter (recommended)

**For module assembly**
- Power drill/screwdriver and 4-6mm drill bits
- Sharp wood chisel
- Paint (same as for furniture)
- Strong wood glue
- Sandpaper (coarse and fine grit)
- Short wood screws
- Adjustable spanner
- Screwdriver
- Hacksaw blade
- Cable ties and cable tie pads
- Hot glue gun or silastic

# Raspberry Pi setup
See [the general Raspberry Pi setup instructions](https://github.com/yokecph/klogskabet-module-construction/wiki/Raspberry-Pi-Setup) and [the readme for the receipt module software](https://github.com/yokecph/klogskabet-receipt-printer).

# Electronics assembly

[[/images/receipt/circuit.png|Circuit]]

1. Solder 2 jumper wires to the push-button's terminals
2. Attach the wires to pins #9 (GND) and #11 (GPIO17) on the Raspberry Pi (order doesn't matter)
3. Solder the resistor to one of the two LED terminals (doesn't matter which)
4. Solder 2 wires jumper to the LED; one to the resistor, one to the other LED terminal.
5. Attach the LED's positive wire (LED anode) to pin #37 (GPIO26) and the negative (LED cathode) to pin #39 (GND) on the Raspberry Pi.
6. Plug the thermal printer's USB cable into one of the Raspberry Pi's USB ports.

Now test the setup: Connect the Raspberry Pi and the printer to power. Turn on the printer, and boot up the Raspberry Pi. Provided the software was installed correctly, the LED should (once the Pi has booted) blink briefly and then be lit continuously. Press the button, and the printer should spit out a receipt.

If for some reason it doesn't work, ensure that the software has been installed correctly, as is running. You can also try shorting pins # and # directly, instead of pressing the button.

# Module assembly

[[/images/receipt/verso.png|Component placement]]

1. Test-fit the front panel in the furniture to make sure it fits with just a little bit of tolerance (to allow for layers of paint).
2. On the back of the front panel, use a wood chisel to carve out a 2-3mm deep "hole" next to the large cutout. This is to allow the printer, which has a plastic lever that sticks out a little, to rest against the front panel. Take care to keep a few millimeters of clearence to the large cutout.
3. Sand the front of the panel with fine-grit sandpaper to produce a smooth surface (do not sand the back of the panel, as it’ll be used for glue, and is better left rough).
4. Paint the front panel (several coats should be applied and each allowed to dry for at least a day; the paint will fully cure/harden over several days).
   **Note:** The inner edges of the cutout for the paper should be sanded and painted. The button cutout can be left unpainted.
5. Assemble the side-brackets for the printer with strong wood glue (as shown below), taking care to keep them square. It's a good idea to roughen up the laser cut edges by dragging the hacksaw blade over them. This increases the surface area (compared to the smooth, cut surface), and makes the glue stick much better. 
6. Use the printer itself to help align the brackets on the back of the front panel, and mark where the they should be placed.
   **Note** that the printer is _not_ symmetrical; the opening that the paper comes out of is slightly off-center.
7. Glue the brackets firmly in place, again making sure to roughen up smooth surfaces for better glue adherence. Use a weight to make sure the brakcets bind properly to the front panel, as they'll be carrying the weight of the printer once assembled.
8. Once the glue has set, place the printer on a table, and lay the front panel on top of it, aligning the printer with the front panel's cutout. The printer is _not_ flat or square, so apply pressure to the front panel to make sure it rests only against the "mouth" of the printer. Ensure that the grey lever on the printer, fits in the "hole" chiseled earlier. Now use something sharp mark out the spots on the printer's sides that align with the holes in the brackets.
9. Drill through the printer's sides (it's just a few millimeters of ABS plastic) where you marked.
10. Pass the threaded rod through the holes in the brackets and the printer, cut it to length if necessary, and use nuts and washers to hold it in place.
11. The printer should now be able to "hinge" back from the front panel, and lie snugly against the panel when tilted forward, and locked in place with its locking plate.
12. Screw the Raspberry Pi in place using standoffs and screws.
13. Plug in all cables and wires, and do a test print. Make sure that the paper doesn't curl into a gap between the printer and the front panel. If it does, use thin cardboard or weather stripping to fill the gap.
14. Mount the button in its hole, using a spanner to tighten the nut.
15. Use cable ties etc. to hold cables in place. Take care to relieve the drag/stress on the printer itself and the outermost parts of the brackets, so they don't carry all the weight of hanging cables.

And you're done!

[[/images/receipt/done.png|Assembled receipt module]]
