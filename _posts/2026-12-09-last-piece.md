---
layout: post
title: Last Piece
subtitle: sensing a pattern, here
tags: [sewing]
author: Cici
---

Behold...

## Nighttime Catch
This piece is made of two connected shapes that are meant to look like a fishing bucket and a lantern on a box. When the light sensor (at the top of the bucket) senses that it's dark enough, the yellow LED on the box turns on. I really wanted a lantern component for my project, because I thought that would add to the overall asthetics of a peaceful night out on the ocean.

![Nighttime Catch paper prototype bottom](../assets/img/RevCatchBot.jpg)
![Nighttime Catch paper prototype top](../assets/img/RevCatchTop.jpg)
This was the improved paper prototype of my piece. The light sensor uses pin A9, because it needs an A-pin. Pin 11, which originally planned to use, I would not work because it needs an analog data pin. The sensor's power comes from one snap, while the other snap is the negative trace that both components share.

![Nighttime Catch alligator prototype](../assets/img/fish-aligator.jpeg)
This is the alligator prototype of my piece. The clips hold onto parts of the boat with exposed pins that connect to the Arduino board inside. They run through the light sensor and yellow LED on pin A9 and pin 10 respectively. In this stage, I also figured out how to use analog write with pin 10, but that required writing to pin 3, which was already being used as a button. So instead of a fluctuating light, the lantern simply turns on and off if it's calibrated correctly.

![Nighttime Catch WIP turned on](../assets/img/fish-on.jpeg)
![Nighttime Catch turned off](../assets/img/RevCatch.jpeg)
And here is the piece. The second image include the final details, like the fish sticking out of the bucket. Components include fabric, thread, conductive thread, cardboard, an LED, and a light sensor. I had planned for the box to be more complicated, with each of the 6 faces their own piece of cardboard that I meticulously stitched together, but that was a bad idea. My original box was too large to fit in the boat, and I ended up scrapping it after spending over an hour and a half trying to attach every face of the box. Now, the box is just a stack of cardboard pieces, just like the interior of the cylindrical bucket component. Finally, the light sensor needs to be recalibrated for every room. If the darkness threshold is too close to a room's light level, or if the piece isn't properly connected to the boat, then the light just blinks on and off.

Tips to my past self:
1. If spacing might be an issue, plan out the components of the piece before creating them, and check the sizing as you go. On a similar note, don't make non-complicated parts too complicated. For stability, my box was originally going to have structural support in the center, which also was connected to everything with thread. It's much easier to just build basic shapes out of stacked layers of cardboard.
2. Make sure that the switch on the Arduino board is accessible in the final product. I can still reach it by awkwardly sliding my finger through the holes I made in advance, but my plan to increase immersion by hiding the Arduino components worked a little too well.
