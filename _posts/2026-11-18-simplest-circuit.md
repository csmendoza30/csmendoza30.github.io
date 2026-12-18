---
layout: post
title: Simplest Circuit
subtitle: so many wires
tags: [etext]
comments: true
mathjax: true
author: Cici
---

This snake proudly presents...
## Dancing Jellies!
![Dancing Jellies piece](../assets/img/RevOcean.jpeg)
I chose to make "Dancing Jellies" to represent the Dance of the Moonlight Jellies event in Stardew Valley, one of my favorite sequences. It marks the end of summer, where everything is calm and peaceful for just a moment between the rush of selling summer crops and preparing for fall. I also thought it would make a nice substitute for the firefly lights from a previous assignment. Dancing Jellies includes three blue LEDs that simultaneously blink in a different pattern and a button that activates them. Each LED is surrounded by embroidered jellyfish, and the button is the sea monster. The button's mechanism is entirely homemade; it's hollow and has a patch on the top and bottom that connect when the body is squeezed downward. Thus it controls the lights by receiving headpats!!

![Dancing Jellies Paper Prototype](../assets/img/oceanpaper.jpeg)
But while the ocean itself is my simplest piece, it still needs to be connected to the Arduino to control the LEDs. That's why it also has three patches to individually connect each LED, and it has a snap to ground all of them. A second snap runs through the button, and together, the two snaps line up the rest of the patches. The paper prototype above shows my initial plan for the "Dancing Jellies" circuit, and the final product is very faithful to it.

![Dancing Jellies Aligator Prototype](../assets/img/oceanaligator.jpg)
The image above is my alligator prototype for this project. I began by writing coding for each light and took some inspiration from the previous firefly assignment, but most of the behaviors are unique. One jellie (A6) reuses the big dipper script, with a shorter interval and lower maximum value; one jellie (A7) shifts between bright and dim every two seconds; and the last one (A8) blinks three times in a row every five seconds. Pressing the button (A3) turns them on and off.

![Dancing Jellies piece](../assets/img/RevJelliesWork.jpeg)

If I had two tips for my past self, it would be this:
1. Don't underestimate the work load. I kept telling myself that the ocean piece wouldn't take too long to complete, but I hadn't realized how long I would have to spend figuring out the Arduino board. I had to make the bottom of the boat for this portion so that the jellies would work. And since I had to stitch the Arduino to the fabric, I also had to connect conductive thread for the other pins, since I wouldn't be able to sew them in afterward.
2. I've said this before, but it was especially true for this project: make use of the demos I have access to. This includes the examples built into Arduino and the scripts provided on Moodle after every class. They are very helpful for guiding my script writing, and debugging when my code breaks.
