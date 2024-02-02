# Tundra Trackers
Tundra trackers are compatible with the software, however they require a special [IO Expansion Board](https://tundra-labs.com/products/tundra-tracker-io-expansion-board) or a [Developer Board](https://tundra-labs.com/products/tundra-tracker-developer-board).

# Custom Tracker Intensity
Sometime trackers other than the Vive ones require a larger intensity multiplier for the haptics to trigger (My speculation is that the firmware wasn't prepared for that usage [In case of using controllers as trackers] or it's been coded in disregard of the standard specifications)
* A Vive Wand starts working over the multiplier of `200.0`
* An Index controller starts working over the multiplier of `400.0`
* A Tundra tracker through an IO Expansion board starts working over the multiplier of `150.0`

# The over-current problem
The Vive's out pin's maximum allowed current flow is 16mA. Our recommended motor exceeds this multiple times. We will commence a stress test to get answers for two questions:
- Does the Vive tracker have an over-current protection mechanism for similar situations?
- How long can a Vive tracker vibrate constantly

The answers will determine our next step. Until them, hooking up a resistor between the motor and the pins seems like a safe solution.