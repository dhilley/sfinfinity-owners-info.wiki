# Overview

The Bulldog replacements come in 1.5 ton and 2 ton.  The 1.5 ton is a slightly smaller form factor than the equivalent Mammoth 1.5 ton.

***

Here's a shot of the 1.5 ton HVAC with all panels removed.

<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/hvac_whole_interior.jpeg" width="512">

***

The control board is on top.

<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/hvac_control_board_1.jpeg" width="512">
<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/hvac_control_board_2.jpeg" width="512">
<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/hvac_control_board_schematic.jpeg" width="512">

***

The middle section contains the air intake.  Air is pulled through both the cooling and heating coils in series.

***

At the bottom are the compressor and valve actuators, etc.  Notably, the compressor seems to be an off the shelf LG model, which likely makes repairs far easier.

<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/compressor.jpeg" width="512">

***

Off to the bottom side is the start capacitor for the compressor (rated 35 mFD at 370 VAC).  This was the same brand (Hartland Controls) capacitor as the one that failed in my Mammoth HVAC.  It was bulging and tested completely dead.

<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/capacitor_original_1.jpeg" width="512">
<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/capacitor_original_bulging.jpeg" width="512">
<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/capacitor_original_label.jpeg" width="512">
<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/capacitor_original_zoomed_in.jpeg" width="512">

***

Another simple AmRad replacement got the HVAC back up and running in a jiffy.  Again, as you will note, I purchased a "dual run" capacitor with multiple terminals, but only used the Herm and Common terminals.

<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/hvac_bulldog/capacitor_replacement.jpeg" width="512">

***

Notably, the design for this HVAC does not use a start / run capacitor for the fan.  So you can cross that off your list of things to check.

***

# Slow leak fix / recharge refrigerant

## Introduction

HVAC's are a closed loop system ... meaning under normal circumstances, it never needs a "refill" or "recharge" of refrigerant.

Due to the newer design of the Bulldog HVAC, it uses R410A refrigerant, which is purported to be more eco-friendly ... although it has now been superseded by R-454B as of 2024-2025. In the meantime, R410A refrigerant is still available. Now, unfortunately, R410A runs at approximately twice the pressure of R22 (Freon) based equipment. The practical outcome of this is a higher incidence of leaks. In particular, slow leaks!

We define as "slow" the type of leak that might be referred to as seasonal ... wherein a recharge might last for a few months, or at least long enough to get you through the balmy season. Signs you have a slow leak ... everything seems to run on startup, but there is no cooling. When you check the recharge valve there is some pressure. If you hook up a gauge, the low side operating pressure is well below 110 psi ... in my case, around 50 psi.

What can you do about such a leak? Well, you could try to repair it, but the cost to repair is probably just as much to replace due to all the labor costs of having to pull the unit, search for the leak, weld it in one spot, then try to bring it back up. But this is theoretically spotty because leaks can really pop up anywhere in the system with age, so who's to say you won't have another leak elsewhere soon? You could also just recharge once a year as long as it's tolerable to you in terms of time and cost. This is somewhat expensive if you are calling in a tech to do it ... a few hundred dollars, mostly for labor. It's not that expensive if you DIY it.

The third option, and the one I went with, was to try a leak stop product. A lot of notes online and your HVAC repair guy will probably tell you not to use this stuff. The makers of this stuff say it circulates without harming the system and only interacts in a way that plugs the micro cracks or leaks in the system. The detractors say it eventually clogs and breaks your compressor. Who can say what is true? What I can say is that if the alternative is just replacing the entire unit anyway, what's the harm in trying it?

I went with a product that has the leakstop mixed in with the refrigerant. There are products there that shoot in a whole dose of the stuff, but I figured going with the all in one would probably be better as I can just recharge initially and watch to see if I need more.  Technically, you should be a licensed HVAC tech to handle refrigerant ... but in practice, as you can see below, there's really not much to it if you just follow instructions.

[R410a Recharge Kit with Leak Stop](https://www.refrigerantguys.com/product-p/411078c.htm) - $124.99

[Nu-Calgon 4050-05 EasySeal Ultimate SS (0.1 oz. Vessel)](https://www.amazon.com/Nu-Calgon-4050-05-EasySeal-SS-Refrigerant-Fractional/dp/B014T2K8WO/ref=sr_1_3) - 55.95

## Instructions

The steps to use this stuff are simple.

1. Turn off the HVAC at the switch.
2. Shake up the canister and screw it into one side of the gauge.
3. Screw the gauge into the low side recharge valve at the bottom right of the unit ... but only to the point right before the valve depresses. Then use the button the gauge to shoot just a tiny bit of refrigerant out. Doing this minimizes the amount of air you feed into the loop. Now screw the gauge down on the recharge valve completely.
4. Turn on the HVAC and set it to cool.
5. Wait for the compressor to actually kick in. This may take a couple of minutes as HVAC always have a safety delay built in after hard powering on the system. After that, the pressure in the gauge should drop significantly.
6. Invert the canister and intermittently press the button on the gauge to feed the refrigerant and leakstop mix into the system. 
  1. You are shooting for 110 to 130 psi on the gauge while the HVAC is running.
  2. You have about 5 minutes to feed the refrigerant in before the safety cutoff of the HVAC may cut off operation if the pressure is too low. If this happens, just turn the whole system off and repeat.
  3. The tubing will get a bit chilly when this is happening, so don't aggressively feed it in continuously.
7. Once the low side pressure is at the target, simply unscrew the gauge from the recharge valve quickly. Let the system run a bit to circulate everything.

## Wrap up
Does it work? Yes, in the short term. Because I have a "seasonal" leak, I don't know if the long term fix is in, and I will report back on that.  But in the mean time, it's extended the life of my HVAC by at least one season, so that's a pretty big win on its own. More to come!

### Update
The first product I tried - R410a Recharge Kit with Leak Stop - didn't stop the leak and definitely lost pressure after 3 months.
The next product I tried - Nu-Calgon 4050-05 EasySeal Ultimate SS (0.1 oz. Vessel) - has been going strong for 2 months so I'm hoping this will have been the magic bullet.