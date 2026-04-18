# Summary
Yes, it's possible to retrofit your existing roller shades to be motorized and automated without involving a contractor. The potential savings? Probably anywhere from 10K to 20K for a typical Infinity corner living room with 7 window shades.

# What you get

- Powered shades ... can be hardwired or run several months on battery
- Controllable and automated via Homekit or other smart home apps
- Important features
  - Any shade can be programmed with a raised, lowered, and favorite position.
  - Automations can be set to bring any set of shades into any combination of positions.
  - Shades can be operated manually via a motorized pull cord.
- Most frequent use cases
  - Raise or lower all shades with a single smart switch
  - Automatically raise or lower the shades at specific times
  - Automatically raise or lower shades depending on if you're in or out of the unit

# What you need and what you don't

You keep:
- Your existing roller tubes and shades (if you want to change that out, that's a different type of DIY and more costly)

You need:
- Eve MotionBlinds (Matter) Upgrade Kit for Roller Blinds ([amazon.com](https://www.amazon.com/Eve-MotionBlinds-Upgrade-Roller-Blinds/dp/B0D54KR9W7)) ([evehome.com](https://www.evehome.com/en-us/eve-motionblinds))
  - One per shade, about 220 USD as of April 2026.
- A Dremel
- A 3 step ladder typically ... you need to be able to reach the ceiling!
- A flathead screwdriver or hex head.

Overview
- For each shade, we're going to:
  - Get the Motionblinds kit ready
    - Unpack
    - Connect to USB-C to charge
    - Connect to Homekit
    - Upgrade the firmware in Homekit
  - Remove the existing roller shade
  - Mark the position of each bracket and the associated mounting holes
  - Remove each bracket and eyeball the desired placement of the new Motionblinds bracket in its place
  - Dremel out a bit of the new bracket to allow the bracket to fit
  - Mount roller shade to the new brackets
  - Calibrate the raised and lowered position of each shade

# Glitches
  - There are some glitches with this setup that I ought to mention. None are dealbreakers but could be improved.
  - List
    - Slight rhythmic stutter when lowering the shade
      - This can be mitigated by adding more weight to the shade, but I can't find a clean way to mount more weight given my particular shades.
      - I don't think this is alignment related or friction related based on my experiments.
      - It self resolves when the shade is about half lowered since more effective weight is pulling down on the shade.
      - It's possible a motor firmware upgrade might also help with this, but I'm not counting on that.
      - Obviously sitting there and watching the shades go down isn't something very important, so not a deal breaker.
    - Homekit / Matter hub crashes
      - Our curtains will occasionally lose connectivity to the Matter hub controlling them.
      - This is slightly more annoying, but can be resolved by rebooting the Homekit hub controlling them (usually a particular Apple TV in our case)
      - My next items to look into here are some sort of automated health check, scheduled reboot, or a different Matter hub that is more stable.

# Summary
Overall, we're very happy with this solution. It's no longer a chore to raise or lower the shades, and we do it frequently now. We generally keep the shades down in the morning when the sun is most intrusive. In the afternoon and evenings, we had gotten tired of raising and lowering the shades constantly ... but now we have our view back! And in the very early morning, we've automated the shades to lower so that the day starts off with the shades lowered just how we like them.

While we've encountered a couple of glitches and imperfections, none are even remotely large enough to make us want to deal with "professional" installers ... both in terms of cost and time wasted, which can be its own special form of hell. Even the more traditional solutions are not permanent or perfect ... whereas if any of these break, they are easily replaceable and reasonably low cost.

Recommended.