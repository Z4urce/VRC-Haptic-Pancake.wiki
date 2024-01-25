# Prerequisites

1. Access to a 3D printer (or a 3D printer service)
2. A 10x2mm, 3.3V max, micro DC vibration motor for each tracker. (recommended: [Micro DC Vibrating Motor](https://www.aliexpress.com/item/1005004653448729.html "Link to Aliexpres"))

# Guide

1. 3D Print the pancake:
   * Download and print the STL file from the [Releases](https://github.com/Z4urce/VRC-Haptic-Pancake/releases) page.
   * Any material should work, however the recommended material is TPU as its dampening effect may reduce strain on the IMU sensors, which could negatively impact tracking performance.
   * Place the motor in its designated hole. If the fit isn't snug enough, adhesive tape (such as duct tape) may be used.

   ![Assembly instructions, where the motor has been inserted in its corresponding hole in the pancake](Images/pancake.png)

2. Attach the cables:
   * Push the pogo pins down with a finger or nail, then insert the corresponding motor's cable inside its housing. The pressure of the pogo pin's spring should lock it in place.
   * Refer to the image for a visual explanation

   ![Assembly instructions, where the pancake has been placed on the tracker, and the motor's cables inserted on the respective pogo pins](Images/cable.png)

3. Screw back the tracker on the strap

   ![Assembly instructions, where the tracker and pancake combo has been screwed back on a velcro strap](Images/sandwitch.png)
