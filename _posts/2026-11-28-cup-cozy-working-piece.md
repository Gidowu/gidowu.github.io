---
layout: post
title: "Project Collection Piece: Cup Cozy"
date: 2026-11-28
---

## Cup Cozy

The Cup Cozy is a felt sleeve that wraps around a mug and helps me tell how hot my drink is. There is a temperature sensor on the inside of the felt that touches the mug. When I wrap the cozy around the mug and close the snap, the Arduino uses the sensor readings to control the LEDs and Vibe Board.

When the drink is hot, the red LED is fully on and the Vibe Board buzzes once. As the drink cools down, the red LED gets dimmer and the blue LED gets brighter. Once the drink has cooled off, only the blue LED is on. When I open the cozy, both LEDs and the Vibe Board turn off.

**Why I made it:** I usually study late at night, and sometimes I forget about my drink while working. I either try to drink my tea when it is too hot or realize much later that it has gone cold. I wanted to make something that would help me tell how hot my drink is just by looking at the LEDs.

This is the most complex piece of my Night Owl Study Set. I wanted to use one Arduino for the whole set, so I designed the Cup Cozy with four extra snaps (A2, A3, negative, and ~6) that allow me to connect the Study Timer Pouch to the same Arduino.

**Inputs and outputs:** For this piece, I used two inputs and three outputs.

- Snap closure switch (A4)
- Temperature sensor (A5)
- Red LED (~A8)
- Blue LED (~A7)
- Vibe Board (11)

The temperature sensor is an analog input, while the snap closure is a digital input. I used PWM to control the brightness of the two LEDs and a digital output to control the Vibe Board.

**Stitchwork:** I designed the conductive thread paths to the LEDs as wavy lines that look like steam rising from a cup. I wanted the stitching to be part of the design rather than just a way of connecting the components. The same stitches that make the steam pattern also carry current to the LEDs.

## Materials

- Purple felt (10 inches by 3.5 inches)
- LilyPad USB Plus Arduino
- LilyPad Temperature Sensor
- LilyPad Vibe Board
- One red LilyPad LED
- One blue LilyPad LED
- Six snap halves (two for the closure and four for connecting the Study Timer Pouch)
- Conductive thread
- Plain thread
- Sewing needle
- Scissors
- Ruler
- Pencil 
- Sewing pins
- Alligator clips for testing
- Micro USB cable
- LiPo battery to use the cozy without my laptop
- Cup
- Hot and cold water for testing

I cut the felt about 1.5 inches longer than the circumference of my mug so that the ends could overlap when I closed the snap.

## Revised Paper Prototype

I made a paper prototype to figure out where each component would go and how I would connect them before sewing. I used red lines for positive connections, black lines for negative connections, and blue lines for connections to the Arduino pins. Although my actual felt is purple, I used green in the drawing to make the connections easier to see.

**Right side (outside):** The Arduino, Vibe Board, LEDs, battery, and connecting snaps are on the outside of the cozy. The Vibe Board, both LEDs, and the closure snap share a negative connection. I connected the Vibe Board to pin 11, the red LED to ~A8, and the blue LED to ~A7. The four extra snaps on the left are for connecting the Study Timer Pouch.

[![Cup Cozy paper prototype, right side (outside), showing the Arduino, Vibe Board, red and blue LEDs, battery, closure snap and the four Pouch snaps](/assets/img/cup-cozy-outside.png)](/assets/img/cup-cozy-outside.png)

**Wrong side (inside):** I placed the temperature sensor on the inside so that it could touch the mug directly. The sensor has three connections: positive, negative, and signal (A5). I also connected one half of the closure snap to A4. When I wrap the cozy around the mug, this snap meets the negative snap on the other end and closes the switch.

[![Cup Cozy paper prototype, wrong side (inside), showing the temperature sensor, its three connections to the Arduino, and the A4 snap](/assets/img/cup-cozy-inside.png)](/assets/img/cup-cozy-inside.png)

## Alligator Clip Prototype

Before I started sewing, I tested everything using alligator clips. I started with the temperature sensor and used two alligator clips to act as my closure switch. I opened the Serial Monitor to check the temperature readings and make sure the switch was working.

Once I had both inputs working, I added the red LED, blue LED, and Vibe Board. Testing the components separately made it easier to figure out whether a problem was coming from an input or an output.

The photo below shows my alligator clip prototype working with the red LED on.

[![Cup Cozy alligator clip prototype with the temperature sensor, Vibe Board and LEDs clipped to the Arduino, and the red LED lit](/assets/img/cozy-alligator-working.jpg)](/assets/img/cozy-alligator-working.jpg)

## Testing the Cup Cozy

I used the Serial Monitor to figure out what readings I should use for hot and cold drinks. I got a reading of about 184 for cold water from the fridge, about 210 at room temperature, and between 300 and 340 for boiling water.

Based on these readings, I decided to use 260 and above for hot drinks and 225 and below for drinks that have cooled off. These are the readings from the sensor, not the actual temperature in degrees.

**Hot drink:** I wrapped the cozy around a mug containing hot water. The sensor reading went above 300, so the red LED turned on at full brightness. The Vibe Board also buzzed once to let me know that the drink was hot.

[![Cup Cozy around a mug of hot water with the red LED glowing](/assets/img/cozy-hot.jpg)](/assets/img/cozy-hot.jpg)

**Cooling down:** Instead of having both LEDs turn off when the temperature is between the two limits, I decided to use what we learned about PWM in class. As the temperature goes down, the red LED gets dimmer and the blue LED gets brighter. I like this approach because I can see the drink cooling down rather than waiting for the blue LED to suddenly turn on.

**Cooled off:** I also tested the cozy with cold water from the fridge. The sensor reading was about 184, so the blue LED turned on at full brightness while the red LED stayed off.

[![Cup Cozy around a mug of cold water with the blue LED glowing](/assets/img/cozy-cool.jpg)](/assets/img/cozy-cool.jpg)

## Two Tips for My Past Self

**Tip for my past self #1:** Use the Serial Monitor before deciding on the temperature limits. At first, I tried to guess what numbers would represent a hot or cold drink. When I actually tested the sensor with hot and cold water, the readings were quite different from what I expected. Testing first would have saved me some time adjusting the numbers in my code.

**Tip for my past self #2:** Check the pin labels on the Arduino before drawing the wiring plan or starting to sew. Some of the pin names in my first sketch were based on what I thought they were rather than the labels on the board. I also found it helpful to test the inputs first and then add the outputs using alligator clips. It is much easier to move an alligator clip than to undo a line of conductive thread.

