---
title: "Macropad"
github: "https://github.com/alberrttt/macropad"
description: "A keyboard macro pad! I want to learn some electronics"
created_at: "2026-11-11"
total_time: "10h 12m"
---

# November 11, 2026: Started the project
<!-- fabricate:entry 2662 -->

I've never used KiCad before... So it took me a while to get this all setup. So far I've got my switches and my microcontroller. I don't have a single clue as to how I'm going to do this, so I'll just log this for now. I have lots to learn

![](https://fabricate.hackclub-assets.com/95d4d9e25a82294eda5e356f67ff5dd03e3d04c080063cd15fcb1a54ed24576d/image-png/image.png)

**Total time spent: 48m**

# November 11, 2026 (entry 2): Routed the PCB
<!-- fabricate:entry 2665 -->

Wow... Firstly I wired up on the schematic side. I reiterated on this again once I realized I could use labels to save the wiring.  Oh yeah, I added the diodes but somehow they weren't wired up? I don't know it was confusing. It visibly looked like they were but they weren't.

Now onto the PCB editor: I spent a long time trying to orient and organize my switches. It was very frustrating since I couldn't get the grid to cooperate with me lol. I now understand more about routing. 

This is my initial routing, and I was stumped as to why it did this. But I soon realized it was cause they were on the same layer.

![](https://fabricate.hackclub-assets.com/2ad1e0dfc522f82c0899b96e08d28f412718730aac6388dd05321e8fb1569321/image-png/image.png)

My final route looks like this: 
![](https://fabricate.hackclub-assets.com/43c6dca1916cdc7b77776ddab24732761aa18d36e6ceab6074019eeb09e452b5/image-png/image.png)

Anyways, for my first PCB, I'd say I did pretty good :).

**Total time spent: 2h**

# December 16, 2026: Added another column of keys
<!-- fabricate:entry 6646 -->

I added another column of keys. I also then decided to reroute my PCB and use different pins so the wiring would look cleaner. I don't think it's that significant though, might've been okay to keep it the same.

![](https://fabricate.hackclub-assets.com/b2672d4cb06010213c8ad620591808ea2302050ead92340a9cc3ad4414b3b0e6/image-png/image.png)


![](https://fabricate.hackclub-assets.com/d0bdb66b70ad3eb04378e8774c120a8408f802f092b17c869d4d4f18c1b33ab8/image-png/image.png)

**Total time spent: 1h**

# December 21, 2026: Did the case
<!-- fabricate:entry 7309 -->

![](https://fabricate.hackclub-assets.com/7c12f9f740deb3aec3e439921fd332b5294346b63827f074bc74de0a4c67e2df/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d20d111518f1555606c14f4f28811f93a40c56bf4cd998004104e266e7b1aaaf/image-png/image.png)

There was a steep learning curve for Fusion atuodesk. I got very frustrated at times. I was familiar with blender atleast, but not much transferred over. 

![](https://fabricate.hackclub-assets.com/8fac19bb856f42193a461327bba8ce27e9da0c18db7d92395a8fe521c0e7d62a/image-png/image.png)

This will be my USBC port. I don't have the switches or seeed xiao rendered but I consulted some sources for the size of the usbc port and surely this is sufficient.

Next steps: I have to figure out how I want to mount my plate.

**Total time spent: 3h**

# December 21, 2026 (entry 2): Added a switch and friction lip
<!-- fabricate:entry 7339 -->

![](https://fabricate.hackclub-assets.com/d096ff8fc97c88f0b6584a61f5b4735a4c742950e4fa04ff06d8047f8d6c8bed/image-png/image.png)

The 3D model of the switches fit, and the plate is correct size (1.50 mm). 
I got really frustrated (again lol!) because Fusion wouldn't let me import the switch, but eventually I got it.

In addition I added a friction lip so the plate would move less.

Oh yeah I also remade the case because it was messed up for some reason. Very frustrating. But this time I learned how to use joints and stuff, so if I extrude the case higher the plate will follow it. Kinda neat.

**Total time spent: 2h**

# December 25, 2026: Added Rotary Encoder
<!-- fabricate:entry 7839 -->

Okay so I already forgot how to use KiCad a little bit.

![](https://fabricate.hackclub-assets.com/8a78b5ae0615b9e691efabc6d3ef31351f730dbaed2f6a9e1614da70b319001d/image-png/image.png)
![](https://fabricate.hackclub-assets.com/94d0902c1c5dfe6aa7cb2d1986db14880e90ea5077d44eb76a637dece16781e8/image-png/image.png)

I decided to replace SW10 with a rotary encoder, and then I wired it back up, including the three pins that the rotary encoder uses. It also functions as a switch.

I tried the "reset annotations" and that did not go well. I ended up undoing it but that wasted a good chunk of my time. 

Time to redo my case tomorrow. :(

**Total time spent: 48m**

# December 31, 2026: Finish the case
<!-- fabricate:entry 8725 -->

Fusion 360 is a little bit annoying with the timeline. I thought I had to add a special cutout for the rotary encoder but it seems the dimensions will work with just the cherry mx cut out. I spent a little bit trying to replace my old pcb model with the new one, but that was pointless.

Anyways, I think I'm done with the pcb and case!

![](https://fabricate.hackclub-assets.com/952bb5dacc2ceefb511b0eda3f7d18f31620292557dd618b26f302e795a33ee0/image-png/image.png)

![](https://fabricate.hackclub-assets.com/03f4b7e238f987a4d243b1d397d6d9fe00f920bd28c2af4a34172028c49a2f29/image-png/image.png)


(Note, the rp2040 board and the rotary encoder are not rendered)

**Total time spent: 18m**

# December 31, 2026 (entry 2): Added the final 3d models
<!-- fabricate:entry 8727 -->

Per the guide, I'm supposed to have ALL of my electronics rendered? So I spent some time adding the rotary encoder cad and Seeed Xiao cad. Got them from grabcad. 

![](https://fabricate.hackclub-assets.com/c9507042fddf035901368dafc737a62f81e918cc76391597d6c65f82c770f4ca/image-png/image.png)

Added the seeed xiao also.

![](https://fabricate.hackclub-assets.com/ec9ce94c23f03508d6a5bfc5892c96c5188b7efd5e84307bb8f5778f913a6221/image-png/image.png)

**Total time spent: 18m**
