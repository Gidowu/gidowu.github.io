---
layout: post
title: "Project Collection Piece: Study Timer Pouch"
date: 2026-12-06
---

## Study Timer Pouch

The Study Timer Pouch is a small felt pouch that holds my pencil and also works as a study timer. It has a button, a green LED, and a buzzer sewn onto the front. When I press the button, the timer starts. While the timer is running, the green LED fades in and out, and the buzzer makes a short tick about once every second. When time is up, the LED turns off and the buzzer plays a short four-note tune.

Unlike the Cup Cozy, the Study Timer Pouch does not have its own Arduino. I designed it to connect to the Cup Cozy through four snaps (A2, A3, negative, and ~6). This allows both pieces to use the same LilyPad USB Plus.

**Why I made it:** When I study late at night, I sometimes lose track of time. I also find myself checking my phone to see how long I have been studying, which can be distracting. I wanted to make a timer that would help me know when to take a break without having to look at my phone. Since I usually have a pencil with me when studying, I thought it would be nice to combine a pencil pouch with a study timer.

**Inputs and outputs:** For this piece, I used one input and two outputs.

- Button (A3), a digital input
- Green LED (~6), an output that uses PWM to change brightness
- Buzzer (A2), an output that makes a short tick and plays a tune

**How the program works:** I used a while loop to keep the timer running while changing the brightness of the LED and making the buzzer tick. The loop uses a delay of 20 milliseconds between steps. I used a long instead of an int to store the number of steps because a 25-minute timer requires 75,000 steps, which is too large for an int on this Arduino.

## Materials

- Purple felt (3 inches by 5 inches)
- LilyPad Buzzer
- LilyPad Button
- One green LilyPad LED
- Four snap halves for connecting the Pouch to the Cup Cozy
- Conductive thread
- Plain thread
- A small piece of felt to cover the threads on the back
- Sewing needle
- Scissors
- Ruler
- Pencil
- Sewing pins
- Clear nail polish to seal the knots
- Alligator clips for testing
- Micro USB cable
- Cup Cozy with its LilyPad USB Plus Arduino
- LiPo battery to use the Pouch without my laptop

## Revised Paper Prototype

I made a paper prototype to figure out where each component would go and how the threads would connect to the four snaps. I used red lines for positive connections, black lines for negative connections, and blue lines for connections to the Arduino pins. My actual felt is purple, but I used green in the drawing to make the connections easier to see.

**Right side (front):** The buzzer, button, and green LED are on the front of the Pouch. I left some space between the components so that they would not touch each other.

[![Study Timer Pouch paper prototype, right side (front), showing the buzzer, button and green LED](/assets/img/study-timer-pouch-front.png)](/assets/img/study-timer-pouch-front.png)

**Wrong side (back):** The four snaps and the conductive thread connections are on the back. I connected the positive side of the buzzer to A2, the signal of the button to A3, and the positive side of the green LED to ~6. All three components share the same negative connection.

The dashed circle in my drawing represents the Arduino on the Cup Cozy. I included it to show which Arduino pins the four snaps connect to.

[![Study Timer Pouch paper prototype, wrong side (back), showing the four snaps, the thread paths and the Arduino pins they touch](/assets/img/study-timer-pouch-back.png)](/assets/img/study-timer-pouch-back.png)

## Alligator Clip Prototype

Before I started sewing, I tested the components using alligator clips. I started with the button and used the Serial Monitor to check that the Arduino could detect when I pressed it. I then added the green LED and the buzzer.

Testing each component separately made it easier to find problems before putting everything together. I also tested the LED and buzzer together to make sure the LED could fade while the buzzer was ticking.

The photo below shows my alligator clip prototype working.

[![Study Timer Pouch alligator clip prototype with the buzzer and green LED clipped to the Arduino and the LED lit](/assets/img/pouch-alligator-working.jpg)](/assets/img/pouch-alligator-working.jpg)

## Testing the Study Timer Pouch

**Waiting:** When the timer is not running, the green LED is off and the buzzer is quiet. Nothing happens until I press the button.

[![Study Timer Pouch with the green LED off while it waits for the button](/assets/img/pouch-off.jpg)](/assets/img/pouch-off.jpg)

**Timer running:** When I press the button, the green LED starts fading in and out, and the buzzer makes a short tick about once every second. I used a 10-second timer during testing so that I would not have to wait 25 minutes every time I made a change to the code.

[![Study Timer Pouch with the green LED lit while the timer is running](/assets/img/pouch-on.jpg)](/assets/img/pouch-on.jpg)

**Time is up:** When the timer ends, the green LED turns off and the buzzer plays a short tune to remind me to take a break. The program then waits for another button press.

## Two Tips for My Past Self

**Tip for my past self #1:** Test the components together, not just separately. My button, LED, and buzzer worked fine on their own. However, when I tried to make the buzzer tick while the LED was fading, the LED did not fade properly. I fixed this by using digitalWrite() instead of tone() for the short buzzer tick. Testing everything together earlier would have helped me find this problem before sewing.

**Tip for my past self #2:** Pin your parts down and take a photo before you sew. Once the buzzer, button, and LED were pinned, I could see right away if any of them were too close together. It is much easier to move a pin than to undo a line of conductive thread.
