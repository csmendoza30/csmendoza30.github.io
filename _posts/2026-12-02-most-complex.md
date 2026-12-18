---
layout: post
title: Most Complex Piece
subtitle: oh boy
tags: [textiles]
author: Cici
---
I knew from the beginning that I wanted to hide the circuitry as much as possible, so I thought I would hide the Arduino board in the boat and tuck the buzzer and vibe board under the boat seats. I think that helps with immersion. This piece, like the others, is inspired by Stardew Valley. I now present to you...

## Ol' Mariner

![Ol Mariner paper prototype](../assets/img/RevBoatProt.jpg)
This is my paper prototype. It shows all the components of both layers of the boat. The bottom layer, the Arduino, has conductive thread extending from every single pin except for the left power. And the male snaps are actually on the very bottom of the boat, since they connect to piece 1, Dancing Jellies. Since they're on a different layer, their traces technically overlap on the paper prototype. The top layer has the vibe board (pin 11) and buzzer (A4), both of which will be hidden under boat seats. Between them is a trace (A5) that connects to a fishing rod, which is part of the fishing game. It also has female snaps and patches to connect to piece 3, Nighttime Catch. 

![Ol Mariner aligator prototype](../assets/img/boat-alligator.jpeg)
Above is the alligator prototype for Ol' Mariner. Four data pins are used and connected to a sheet of conductive fabric, which is also connected to a ground pin. Both red clips are interactable buttons, one of which toggles the music and the other is used to catch a fish at the correct time interval. The green clip connects to a vibe board, which gives the queue for when to catch a fish (it also interrupts the music upon a successful catch). The yellow clip connects to the buzzer. The song that plays is called "Night Market" by Concerned Ape. I coded the music using [the table ](https://electricalelibrary.com/en/2018/08/26/arduino-tutorial-part-9-music-and-keypad/)from Electrical Library as a reference for the note frequencies.

![Ol Mariner final](../assets/img/RevOlMar.jpeg)
I use a combination of the running stitch and blanket stitch to bring every piece together, including the two layers and walls of the boat. The bottom layer is made of fabric and cardboard and it has a hole to plug the Arduino board into the computer, and the top layer is made of leather with holes poked in it to embroider the conductive thread. The leather also has a piece of muslin underneath to make sure the traces from both layers don't touch. Cardboard reinforces the sides of the boat, and darker fabric fills the gabs between each side piece. The buzzer hides under the front seat while the vibe board hides under the back one. Also on the front seat is a "bait" box which serves as a homemade switch, since closing the box closes the circuit and turns on the music. A straightened paperclip serves as the fishing rod, slotted into one of the leather holes and tied to the side of the boat. A loose piece of conductive thread hangs from the end like a fishing line, and paper clip piece bent in the shape of a hook is tied to the end of that.

My two tips to my past self would be:
1. Stacking fabric to make small 3d objects is much more efficient and manageable than trying to make those objects out of small cardboard pieces. The first attempt at my music button, the A2 bait box, was a waste of time
2. Compile the pieces in an order that makes sense. Once something is atatched and buried, it's wholly inaccessible, like the Arduino board. Planning is key.
