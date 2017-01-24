Many improvements can still be made on the sensor: 

## Electrical
* More sophisticated/less noisy analog circuitry. Maybe something along the lines of: http://www.ti.com/tool/TIDA-00378#1
* More sophisticated particle counting scheme. The same link above has information about this as well. 
* Extra room for the analog circuitry, and include bigger/clustered test points
* Reroute placement of leads for the laser and fan. They are currently in places that are difficult to solder to
* Push all components on the pcb away from the edge, to have less complicated lip on the lid
* Microcontroller IC on board rather than pre-certified module
* Reduce power consumption/find leaks (currently 2mA sleeping, but should be lower)
* Open drain GPIO leaks power through pull-up resistor.

## Mechanical
* Design a jig to help with finding the focal length of the laser. Maybe something that mates with the hole under the photodiode? 
* Alternate ways for fixturing the laser accurately? (modeling how much misalignment between the photodiode and laser the sensor can tolerate, and pick a suitable/cost effective solution) 
* Specing out alternate lasers with fixed focal length
* Way other than shims to keep the inside channel stationary with respect to the outside case? 

## Other thoughts
* Adaptive sampling? (sample more when particle concentration is low to get a better reading), sample less when it is extra high) - optimizing for accuracy/power consumption
* Fully laser cut assembly for the air flow channel? Since most features are straight extrusions
* Redesigning the air flow channel around a small diaphragm pump (those used in blood pressure monitors). Could allow for even tighter packing density, as the pump could pull the air through smaller orifices, removing the need for more complex flow geometries to block out ambient light.
* Diaphragm pump could maybe be cheaper than the fan currently used, as they are used frequently in blood pressure monitors.











