# Tundra Trackers
Tundra trackers are compatible with the software, however they require a special [IO Expansion Board](https://tundra-labs.com/products/tundra-tracker-io-expansion-board) or a [Developer Board](https://tundra-labs.com/products/tundra-tracker-developer-board).

# Custom Tracker Intensity
Sometime trackers other than the Vive ones require a larger intensity multiplier for the haptics to trigger (My speculation is that the firmware wasn't prepared for that usage [In case of using controllers as trackers] or it's been coded in disregard of the standard specifications)
* A Vive Wand starts working over the multiplier of `200.0`
* An Index controller starts working over the multiplier of `400.0`
* A Tundra tracker through an IO Expansion board starts working over the multiplier of `150.0`

# The over-current problem
The Problem: The Vive's out pin's maximum allowed current flow is 16mA. Our recommended motor exceeds this multiple times.

### Research #1:
> Okay so I've reverse engineered my 3.0 tracker based upon the FCC internal photos in my replied post and what I tore down/photographed/searched/modelled on my 3.0 tracker. Equivalent circuit for all pogo pins on the 3.0 tracker (Model 2QAB100) is shown in the attached schematic.

> TL;DR for the output pin:
1-It has a series 0201 sized 1/20W 33 ohm resistor to protect from brief shorts to ground. Extended (> several seconds) shorts to ground isn't recommended IMO.

> 2-It has a protection zener diode on the output pogo pin so it is safe from back EMF from vibe motors / ESD.

> 3-The actual chip driving the output pogo pin doing the grunt work (behind the 33ohm resistor) is marked as "YK". From some searches/probing/measurements gives this part ( https://assets.nexperia.com/documents/data-sheet/74LVC1G58.pdf ). It can handle 50mA continuous absolute max stressed, ~32mA recommended continuous safe max. So with the 33ohm series resistor  + ~31 ohms of the vibe motor + 21ohm max output resistance of the IC results in a peak current of 38mA @ 3.3V  . This is in between the recommended maximum and the stress maximum of the IC. However the resistor is only rated for 1/20W thermal dissipation ( ~38.5mA max continous flowing through it).

**Conclusion:**

Given bullet point 3. I'd really recommend keeping the duty cycle in software to a maximum of  80% on time. (Within a 1 second period, only allow the vibe motor to be on for 800mSec maximum). That remaining 200mSec should allow the IC+resistor to cool down enough (they're tiny parts so they heat/cool down quickly). With the duty cycle limitation in software. No external series resistors/transistors are required to drive a single small vibration motor per tracker.

I don't know if the 2.0 trackers are like this since I don't own them but I'd imagine the circuitry is very similiar. Thus the duty cycle limitation should work too. 

### Research #2:
We will commence a stress test to get answers for two questions:
- Does the Vive tracker have an over-current protection mechanism for similar situations?
- How long can a Vive tracker vibrate constantly

The answers will determine our next step. Until them, hooking up a resistor between the motor and the pins seems like a safe solution.