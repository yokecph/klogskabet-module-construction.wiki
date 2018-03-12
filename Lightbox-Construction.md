[[/images/lightbox/hero.jpg|Display module with lightbox]]

# Overview

The lightbox is an addon to the display modules. It's a simple box containing LED strips, covered with an LED diffuser panel, that attaches to the back of a display module. It can be used to light artefacts in the display module, or to backlight graphics placed behind the display module's optional plexiglass front panel.

## Notes
Some parts can be substituted with alternatives, but the following instructions assume that the parts listed below are used. The parts need not be bought from the mentioned retailers; the links are only given for reference.

# Prerequisites
The following assumes you know the basics of soldering, woodworking, etc. in order to fully assemble a Klogskabet lighbox.

https://www.led1.de/shop/lng/en/solarox-flat-led-strip-eco-neutral-white-4000k-5m-reel.html
https://www.led1.de/shop/lng/en/led-switching-power-supply-24v-3a.html

# Parts

| Amount | Part                                                      | Reference/notes                                                                                     |
| ------ | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 1x     | 4000K cuttable LED strip                                  | https://www.led1.de/shop/lng/en/solarox-flat-led-strip-eco-neutral-white-4000k-5m-reel.html         |
| 1x     | 24V, 3A power supply                                      | https://www.led1.de/shop/lng/en/led-switching-power-supply-24v-3a.html                              |
| 1x     | Feeder cable                                              | https://www.led1.de/shop/lng/en/led-accessories/feeder-cable-for-8mm-single-color-led-strips.html   |
|        | A few lengths of medium guage wires                       |                                                                                                     |
|        | Flat metal brackets or metal straps                       |                                                                                                     |
|        | Thin nails                                                |                                                                                                     |
|        | A pre-built display module                                |                                                                                                     |

Additionally, the laser-cut lightbox pieces should be prepared.

## Alternative parts
As mentioned, the following instructions assume that the exact items on the list above have been acquired. However, some components can be substituted with very similar alternatives though they may require alterations to the overall design. Notable alternatives are:

- The LED strip can be any cuttable LED strip. A 4000K white provides a nice, bright light that's a good fit, but in theory a warmer (or colder) light could be used - or full RGB lighting could be used. **Note:** Make sure to get the right power supply for the chosen LED strip!
- The simple 24V power supply could be replaced with a supply that offers built-in PWM dimming.
- A dimmer - either PWM or simple voltage control - can be added in series with the LED strip to allow for brightness control.
- Ready-made clip-on cables can be used instead of manually soldered wires.

# Tools

**For electronics assembly and testing**
- Soldering iron + solder
- Wire stripper
- Cutting pliers
- Heat-shrink tubing and heat gun
- Multimeter (recommended)

**For module assembly**
- Power drill/screwdriver and 2-3mm drill bits
- Strong wood glue
- Sandpaper (coarse and fine grit)
- Hacksaw blade
- Cable ties and cable tie pads
- Hot glue gun or silastic

# Electronics assembly

1. Cut 3 pieces of LED strip, each 40cm long.
2. Cut 4x 7-10cm pieces of medium-guage wire, and strip no more than 2mm of insulation off the ends.
3. Place the LED strips end-to-end, and - making sure to observe their polarity - solder the wires in between. You should end up the LED strips all connected in series. Note that the solder pads on LED strips often have a thin layer of plastic or conformal coating on them, making soldering difficult; use a sharp object to carefully and gently scrape the pads, of you're having difficulty getting the solder to stick.
4. Use alligator clips or similar to test the strips, making sure they all power on (they're bright, so don't stare directly at them), or use a multimeter to ensure continuity across both poles from one end to the other.

# Module assembly
1. Assemble the wooden parts of the lightbox with strong wood glue taking care to keep them square. It's a good idea to roughen up the laser cut edges by dragging the hacksaw blade over them. This increases the surface area (compared to the smooth, cut surface), and makes the glue stick much better. 
2. Once the glue has set, drill a hole for the power cable in the back of the box, right where one end of the LED strip will sit.
3. Feed the power cable through the hole (cut off the clip-on end, if any), and solder it to the end of the LED strip.
4. Test to make sure everything is connected correctly.
5. Use the LEDs tape backing to set them in place in the box, running an "S" shape.
6. Optionally use hot glue to hold the wires that connect the 3 pieces of LED strip in place inside the box.
7. Secure the power cable to back of the box, so the weight of the cable isn't being held by the solder connection to the strip itself.
8. 2-4 places along the lip of the box, carefully drill 2-3mm pilot holes for nails. Insert the nails, and cut off their heads, so you're left with a few pins sticking out of the lip of the box. 
9. Remove the back of a display module and set it aside. Before you remove it, make the sides of the backing plate and the sides of the display module itself, so the module can more easily be reassembled later, should you need to.
10. Place the box on the display module, and mark where holes need to be drilled for the the pins, then carefully drill those holes slightly bigger than the nails.
11. The lightbox should now fit snugly on the back of the display module, using the pins to align itself.
12. Place the diffuser panel between the box and the display module, so it fits in the nothes on the box's lip.
13. Use brackets or small metal straps on the sides of the box and module to hold the module in place. 
    
    [[/images/lightbox/brackets.jpg|Brackets]]

And you're done!

[[/images/lightbox/done.jpg|Finished display module with lightbox]]
