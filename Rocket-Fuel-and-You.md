# So You Want To Go To Space

## Part 2: Fuel

Fuel is the bread and butter of space travel. Rockets in PSF require two liquids, both collectively called "fuel" here: [Kerosene] and [Liquid Oxygen].

In the last part you built a lot of tanks, but unfortunately at the moment they are sitting empty and sad. Time to fill them!

### Kerosene

Kerosene is the heart of the spacecraft, the actual reactant that is burned to create thrust. Creating it is simple, feed some coal, charcoal, or logs into the [Kerosene Extractor].

### Liquid Oxygen

Liquid Oxygen is the oxidizer for the rocket, required for burning things without air! We're surrounded by the stuff (in gaseous form), but how do we get it out of that pesky atmosphere?

First, create one or more [Air Intakes]. These act as vents that simply pull in and filter air to feed into other machines.

![](images/recipes/air-intake.png)

The next step in the process is to compress the air, preparing it to be separated. This is done with, shockingly, an [Air Compressor].

![](images/recipes/air-compressor.png)

[Filtered Air] can be transferred into the air compressor via pipes, or by simply placing the intake directly on the compressor. Both the intake and compressor must be [powered] to function.

##### Important

All machines in PSF can be rotated, and must have input/output done on the correct sides. The air filter only outputs Filtered Air from the back. Likewise, the Air Compressor will accept Filtered Air only on the input side (to the left from where you placed it), and only output Compressed Air on the right. Further machines have similar restrictions, so be sure to pay attention to the rotation when building.

By now, you might have a setup that looks like this:  
![](images/fuel-stage1.png)

What mod you use for power is up to you. What's important here is that they are have some power to run. You can open the GUI for the air compressor to see it working. If the tank on the right is full of Compressed Air, it's working!
