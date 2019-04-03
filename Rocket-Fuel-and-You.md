# So You Want To Go To Space

## Part 2: Fuel

Fuel is the bread and butter of space travel. Rockets in PSF require two liquids, both collectively called "fuel" here: [[Kerosene]] and [[Liquid Oxygen]].

In the last part you built a lot of tanks, but unfortunately at the moment they are sitting empty and sad. Time to fill them!

### Kerosene

Kerosene is the heart of the spacecraft, the actual reactant that is burned to create thrust. Creating it is simple, feed some coal, charcoal, or logs into the [[Kerosene Extractor]].

![](images/recipes/kerosene-extractor.png)

### Liquid Oxygen

Liquid Oxygen is the oxidizer for the rocket, required for burning things without air! We're surrounded by the stuff (in gaseous form), but how do we get it out of that pesky atmosphere?

First, create one or more [[Air Intakes|Air Intake]]. These act as vents that simply pull in and filter air to feed into other machines.

![](images/recipes/air-intake.png)

The next step in the process is to compress the air, preparing it to be separated. This is done with, shockingly, an [[Air Compressor]].

![](images/recipes/air-compressor.png)

[[Filtered Air]] can be transferred into the air compressor via pipes, or by simply placing the intake directly on the compressor. Both the intake and compressor must be [[powered|Power]] to function.

##### Important

**All machines in PSF can be rotated, and must have input/output done on the correct sides. The air filter only outputs Filtered Air from the back. Likewise, the Air Compressor will accept Filtered Air only on the input side (to the left from where you placed it), and only output Compressed Air on the right. Further machines have similar restrictions, so be sure to pay attention to the rotation when building.**

By now, you might have a setup that looks like this:  
![](images/fuel-stage1.png)

What mod you use for power is up to you. What's important here is that they are have some power to run. You can open the GUI for the air compressor to see it working. If the tank on the right is full of Compressed Air, it's working!

The final step in the process is the [[Air Separator]].  

![](images/recipes/air-separator.png)

This machine takes compressed air, and using its natural energy from the pressure, separates it into its components, namely [[Liquid Oxygen]] and [[Liquid Nitrogen]]. Multiple separators can be stacked, and they will work together, combining tanks and boosting each others' speed. A separator tower accepts input Compressed Air from the top and/or bottom, and outputs Liquid Oxygen/Liquid Nitrogen from the ports on opposite sides. The outputs must be *pulled* from the machine, unlike the other, powered, machines.

Liquid Oxygen is the good stuff, Liquid Nitrogen is (currently) only a waste product.

A finalized basic setup might look something like this:  
![](images/fuel-stage2.png)

You can see the Liquid Oxygen and Liquid Nitrogen collecting in the tanks on the sides.

### Putting Them Together

Now you have your Kerosene and Liquid Oxygen, it's time to put them in the rocket. You could grab some buckets and start putting fluid in each tank individually, but that's boring. What you need is the [[Fuel Valve]].

![](images/recipes/fuel-valve.png)

The fuel valve can be placed into any tank on your spacecraft to convert it into a valve. Kerosene and Liquid Oxygen can then be pumped into the valve block to fill up all tanks at once. You can also right click the valve to get a GUI where you can place buckets.

![](images/gui/fuel-valve.png)

Once your rocket is full of both fuel components, you're ready for [[Launch|Getting to Space]]!

![](images/first-rocket-stage3.png)
