# Summary
Yes, it's possible to retrofit your existing roller shades to be motorized and automated without involving a contractor. The potential savings? For a typical Infinity corner living room with 7 window shades, this runs about 1600 with some elbow grease. Paying someone else to do it? Could be 10K to 20K! Pretty sure they won't just let you use your existing treatments, which just adds to the cost.

# What you get

- Powered shades ... can be hardwired or run several months on battery
- Controllable and automated via Homekit or other smart home apps
- Important features
  - Any shade can be programmed with a raised, lowered, and favorite position.
  - 5 selectable speeds, trading off noise vs speed.
  - Selectable orientation (motor on right or left side of tube)
  - Automations can be set to bring any set of shades into any combination of positions.
  - Shades can be operated manually via a motorized pull cord.
- Most frequent use cases
  - Manually raise or lower any shade independently with a single pull instead of repeatedly pulling a chain up and down.
  - If you're worried about the safety implications of low hanging pull chains around children, the pulls for these are at adult height and are just rods ... i.e. not possible to get tangled in.
  - Raise or lower all shades with a single smart switch
  - Automatically raise or lower the shades at specific times
  - Automatically raise or lower shades depending on if you're in or out of the unit

# What you need and what you don't

You keep:
- Your existing roller tubes and shades (if you want to change that out, that's a different type of DIY and more costly)

You need:
- Eve MotionBlinds (Matter) Upgrade Kit for Roller Blinds ([amazon.com](https://www.amazon.com/Eve-MotionBlinds-Upgrade-Roller-Blinds/dp/B0D54KR9W7)) ([evehome.com](https://www.evehome.com/en-us/eve-motionblinds))
  - One per shade, about 220 USD as of April 2026.
  - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/Retrofit-Thumbnail-CM-03-E__FocusFillWyIwLjAwIiwiMC4wMCIsMTYwMCw5MDBd_jpg.webp?raw=true" width="512">
- A Dremel
- A 3 step ladder typically ... you need to be able to reach the ceiling!
- A flathead screwdriver or hex head.

# Overview per shade
- Get the Motionblinds kit ready
  - Unpack
  - Connect to USB-C to charge
  - Attach parts to the pull rod
  - Connect to Homekit (scan the QR code under the cover in the pull rod)
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/motionblinds_pull_cord_retracted.jpeg?raw=true" width="512">
    - One of our shades had to be factory reset to connect ... the manual does not account for this possibility. Look it up online.
  - Upgrade the firmware in Homekit
- Remove the existing roller shade
  - NOTE: While slightly tricky to do with one person, it is still perfectly doable.
  - First, ensure the shade is rolled up.
  - Move your ladder next to the right bracket. It has a small hook that can be pushed on the bottom end to uncover the slot which the roller shade drops into. After opening the slot, leave the shade in place.
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/bracket_right_original.jpeg?raw=true" width="512">
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/bracket_right_original_released.jpeg?raw=true" width="512">
  - Move the ladder over to the left bracket. The tube actually just slides to the side and off of the bracket when you're ready, but may be a bit wedged after a few years. I found that using a flathead screwdriver to pry the tube away from the bracket just slightly helped to get it moving.
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/bracket_left_original_mounted.jpeg?raw=true" width="512">
  - Move your ladder to the middle of the shade. Now lift the right side of the shade out of the bracket slot and a bit to the side of the bracket. Then pull the left side of the shade away from the left bracket.
  - Voila, the shade is loose!
  - Both original tube inserts can be removed by prying them loose with a flathead screwdriver. You don't need them any more.
  - Original left end of the tube
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/roller_shade_left.jpeg?raw=true" width="512">
  - Original right end of the tube
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/roller_shade_right.jpeg?raw=true" width="512">
- Mark the position of each bracket and the associated mounting holes
  - Our goal is to reuse the existing mounting holes and be aware of the current bracket alignment, so I recommend using a pencil to outline the current position of each bracket
- Remove each bracket and eyeball the desired placement of the new Motionblinds bracket in its place
  - Again, the goal is to re-use the holes. In our experience, the mounting holes of the newer brackets are narrower than the existing holes, so our goal will be to widen out the bracket holes a bit.
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/bracket_old_vs_new.jpeg?raw=true" width="512">
  - Make sure to note which TapCon screw went into which hole. It can sometimes make a difference!
  - While general advice is often to not reuse these kinds of holes in concrete, these shades are relatively light in the grand scheme and reusing them is perfectly fine.
  - The contractors who installed the original shades were not incredibly consistent about spacing ... surprise! With that said, you should simply bring the new brackets up and try to align the holes of the new bracket with the existing holes to judge what you need to Dremel out.
- Dremel out a bit of the new bracket to allow the bracket to fit
  - Use eye protection, wear a mask, but while a bit time consuming it doesn't take more than a few minutes per bracket!
- Mount the new brackets
  - Left bracket - Halfway mounted
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/bracket_left_new_mid_mount.jpeg?raw=true" width="512">
  - Right bracket - mounted
    - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/bracket_right_new_mounted.jpeg?raw=true" width="512">
- Install the motor into the roller shade tube.
  - Mostly you'll be following the manual, but some tips follow.
    - Installation manual for CM-03-E: [Link](https://publications.motionblinds.com/installation-guide-cm-03-e-retrofit/page/1)
    - Setup/User manual for CM-03-E: [Link](https://www.evehome.com/sites/default/files/inline-files/Manual_User_MOTION_CM-03-E-Matter_44.pdf)
    - These upgrade kits come with various spacers to put on the motor to adapt it to various size tubes.
      - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/motionblinds_motor_spacer.jpeg?raw=true" width="512">
    - The instructions for the spacer to use are in my experience incorrect. It wants to to measure against the outer diameter of the tube to figure out what spacer to use ... but this makes no sense because the inner tube diameter is what matters.
    - In our experience, after struggling with the instructions and trying unsuccesfully to force the motor + spacer in, we used the orange spacer and simply felt it out so that the motor with the spacer would fit with just a bit of tightness and scraper of the spacer plastic at the end. In our case we placed the orange spacer such that 3 dots were visible.
      - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/orange_spacer_placement.png?raw=true" width="512">
    - Our existing roller shade tube has 4 raised indentations inside the tube. It's important to align the internal "grips" of the motor spacer and opposite tube insert around these indentations. They seem to be there to help the motor grab the inside of the tube while operating.
      - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/roller_shade_interior.jpeg?raw=true" width="512">
      - <img src="https://github.com/dhilley/sfinfinity-owners-info/blob/main/images/window_treatments_diy/motionblinds_spacer_right.jpeg?raw=true" width="512">
- Mount roller shade to the new brackets
  - This is relatively easy. Just slide the right side of the tube over the right bracket's mounting peg, then align the left side's motor and push it upwards to clip into place on the left side bracket.  The wires in the motor should be pointing up, and you should take special care not to catch the wires in the bracket, as that can cut them off (ask me how I know).
- Calibrate the raised and lowered position of each shade
  - Really you just go into the Eve Home app and do it. It can be tricky to get perfect alignment as moving the shades up and down has a bit of lag and the shades move up and down when idling in the programming mode (which ironically obviously makes it hard to set the position).  But if you just back off a few inches and hold and release to try and get the perfect position, you'll get it.

# The End Result

[YouTube - Eve Motionblinds Retrofit](https://youtube.com/shorts/fOHj_bvU8UU?si=TfFNQsW4UmrjYaFR)

# Glitches
There are some glitches with this setup that I ought to mention. None are dealbreakers but could be improved.
  - List
    - Slight rhythmic stutter when lowering the shade
      - This can be mitigated by adding more weight to the shade, but I can't find a clean way to mount more weight given my particular shades.
      - I don't think this is alignment related or friction related based on my experiments.
      - It self resolves when the shade is about half lowered since more effective weight is pulling down on the shade.
      - It's possible a motor firmware upgrade might also help with this, but I'm not counting on that.
      - Obviously sitting there and watching the shades go down isn't something very important, so not a deal breaker.
    - Homekit / Matter hub crashes
      - Our curtains will occasionally lose connectivity to the Matter hub controlling them, meaning the smart switch and automations we have stop working.
      - This is pretty annoying / imperfect, but I'm pretty confident I can resolve it long term.
      - The curtains are still strictly better than the manual shades we had before, since the manual operation is still just a single pull and that never stops working.
      - In the short term it's fixable it by rebooting the Homekit hub controlling them (usually a particular Apple TV in our case)
      - My next items to look into here are some sort of automated health check, scheduled reboot, or a different Matter hub that is more stable.
    - Imperfect synchronization when raising and lowering
      - The shades generally do not raise or lower in perfect sync ... being a split second off between them. I consider this a pretty minor issue. This feels like a nearly unavoidable side effect of coordinating a bunch of motors wirelessly, but worth mentioning.

# Summary
Overall, we're very happy with this solution. It's no longer a chore to raise or lower the shades, and we are doing it frequently now. We generally keep the shades down in the morning when the sun is most intrusive. In the afternoon and evenings, we had gotten tired of raising and lowering the shades constantly ... but now we have our view back! And in the very early morning, we've automated the shades to lower so that the day starts off with the shades lowered just how we like them.

While we've encountered a couple of glitches and imperfections, none are even remotely large enough to make us want to deal with "professional" installers ... both in terms of cost and time wasted, which can be its own special form of hell. Even the more traditional solutions are not permanent or perfect ... whereas if any of these break, they are easily replaceable and reasonably low cost.

Recommended.