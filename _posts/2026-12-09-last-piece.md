---
layout: post
title: Last Piece
subtitle: sensing a pattern, here
tags: [sewing]
author: Cici
---

Perhaps my plushy's theme was foreshadowing. It's technically the 10th now, and I've just gotten to a decent place with the final piece of my project: **Nighttime Catch**. This piece is made of two connected shapes that are meant to look like a fishing bucket and a lantern on a box, but the final details will come later. When the light sensor (at the top of the bucket) senses that it's dark enough, the yellow LED on the box turns on. I really wanted a lantern component for my project, because I thought that would add to the overall asthetics of a peaceful night out on the ocean.
![Dancing Jellies Paper Prototype](../assets/img/fish-paper-bottom.jpeg)
![Dancing Jellies Paper Prototype](../assets/img/fish-paper-top.jpeg)
This was the improved paper prototype of my piece. The light sensor uses pin A9, because it needs an A-pin, and pin 11 (that I originally planned to use) would not work. I had also planned to add a mini "quilt" or "satchel" to help cover up the exposed patches on the boat, but I didn't get around to making them. 
![Dancing Jellies Paper Prototype](../assets/img/fish-aligator.jpeg)
This is the alligator prototype of my piece. The clips hold onto parts of the boat with exposed pins that connect to the Arduino board inside. They run through the light sensor and yellow LED on pin A9 and pin 10 respectively. In this stage, I also figured out how to use analog write with pin 10, but that required writing to pin 3, which was already being used as a button. So instead of a fluctuating light, the lantern simply turns on and off.
![Dancing Jellies Paper Prototype](../assets/img/fish-off.jpeg)
![Dancing Jellies Paper Prototype](../assets/img/fish-on.jpeg)
And here is the pieces. Components include fabric, thread, conductive thread, cardboard, an LED, and a light sensor. I had planned for the box to be more complicated, with each of the 6 faces their own piece of cardboard that I meticulously stitched together, but that was a bad idea. My original box was too large to fit in the boat, and I ended up scrapping it after spending over an hour and a half trying to attach every face of the box. Now, the box is just a stack of cardboard pieces, just like the interior of the cylindrical bucket component. Finally, while the light sensor seems to be able to detect the presence of light, its reads start glitching at low levels, so instead of steadily powering the LED, the light constantly fluctuates between about 250 and 15, making the LED blink instead. I don't know why this happens, but I can ask later in class.

Tips to my past self:
1. If spacing might be an issue, plan out the components of the piece before creating them, and check the sizing as you go. On a similar note, don't make non-complicated parts too complicated. For stability, my box was originally going to have structural support in the center, which also was connected to everything with thread. It's much easier to just build basic shapes out of stacked layers of cardboard.
2. Make sure that the switch on the Arduino board is accessible in the final product. I can still reach it by awkwardly sliding my finger through the holes I made in advance, but my plan to increase immersion by hiding the Arduino components worked a little too well.
