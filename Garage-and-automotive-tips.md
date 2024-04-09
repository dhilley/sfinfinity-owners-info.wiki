# Car battery maintenance

If you are living your best city life and not driving your car very much, your car battery will slowly drain over time to the point where your car may not start. I've had cars that go dead in about 3-4 weeks, and our current car seems to die off around 2 months.

The HOA ostensibly has a portable jump starter available for use, but having this be both available and working properly has been spotty in my experience. In addition, by the time the battery has drained to the point it needs to be jump started, the battery may be on its way to permanently degrading.

My preferred solution is a portable battery powered outlet and trickle charger consisting of the following:

[RYOBI 150-Watt Powered Inverter](https://www.amazon.com/150-Watt-Inverter-Generator-Lightweight-Convenient/dp/B07TGJ7WWQ) - $70

[RYOBI 18-Volt ONE+ 4.0 Ah Lithium-Ion Battery (2-Pack)](https://www.homedepot.com/p/RYOBI-18-Volt-ONE-4-0-Ah-Lithium-Ion-Battery-2-Pack-P145/306703572) - $79 (best deal as of this writing, prices vary)

[Ryobi P118B 18V Battery Charger](https://www.amazon.com/Ryobi-P118B-18V-Battery-Charger/dp/B07N97B2NR/ref=sr_1_5?dchild=1&keywords=ryobi+charger&qid=1611978977&sr=8-5) - $19

[CTEK - 40-206 MXS 5.0 Fully Automatic 4.3 amp Battery Charger and Maintainer 12V (40-206)](https://www.amazon.com/CTEK-40-206-5-0-12-Battery-Charger/dp/B00CD44RQO/ref=sr_1_1_sspa?dchild=1&keywords=ctek+charger&qid=1611976462&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyWEs5RUNXR0RHWjNHJmVuY3J5cHRlZElkPUEwNzg3NTAzM0U2MjNDV0U0TUZCUiZlbmNyeXB0ZWRBZElkPUEwNTI1Njk0Mk5EQjUwVklGRVZLVSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) - $80

Once a month (or really however often you need to do it), do the following with the car off and not running:
1. Make sure the CTek charger is not plugged in.
2. Open the hood and attach the positive and negative clamps on the CTek charger to the appropriate car battery terminals. Note that some cars can also be trickle charged through the cigarette lighter adapter with the CTek Comfort Connect Cigarette Lighter Plug.
3. Turn the inverter on (with a charged Ryobi battery inserted to power it, obviously)
4. Plug the charger into the inverter.
5. Set the charging mode to the car symbol.
6. Wait for charging to finish! A single fully charged Ryobi 18V 4Ah battery, used with the inverter, should get you about 70 minutes of charge time.  You can use higher capacity 18V batteries or the 40V line of batteries and inverters for even more continuous charge time. Note that the CTek charger draws an extremely minimal amount of power from the car battery if it doesn't have power itself, so it's OK to just let the charger do its thing and run out of juice unattended.
7. Remove the clamps from the car battery in reverse order (aka remove black first, then red).
8. Close the hood. You're all done.

If you have a multimeter, a battery with good charge should read above 12.4V.  Below that and you start to risk the car not being able to start.  Ideally you'd want it to be somewhere above 12.9 after charging.

With the CTek charger alone, you can remove the car battery and charge it up in your unit. This is what I did prior to having the Ryobi inverter. The Ryobi inverter is a lot less work!

Ironically, although I have an electric car charger installed at my parking spot, there does not seem to be an official way to convert this power to a standard NEMA 5-15R receptacle to plug my CTek charger into.

# Evercharge and Tesla charging

This section describes first gen charging station behavior with a 2023 Tesla Model Y (unless explicitly noted otherwise), since that's what I have for a reference.

## Why Evercharge?

The entire point of Evercharge is to centrally manage the total charging capacity across all vehicles and also balance that load with the rest of the building's power consumption.  If too many EV's try to charge at the same time, it will limit the power going to each EV to avoid exceeding the programmed limits.

Without these controls in place, the HOA would have to run a great deal of extra dedicated power to account for worst case EV charging scenarios that are unlikely to actually happen.

## Charging hardware

***

### First generation

These charging stations appear to be white label or customized [Bosch EV200](https://www.boschevsolutions.com/en-ca/charging-stations/ev200-series?sku=EL-51245-B) chargers.  They are capable of charging at up to 240V/30A.

At the Infinity, these chargers run off a 208V circuit and up to 30A, subject to load management.

<img src="https://github.com/dhilley/sfinfinity-owners-info/raw/main/images/evercharge/EverCharge-press-1.jpg" width="512">

***

### Second generation

These look custom to me as opposed to the 1st generation chargers, although I haven't done a lot of research in this area. There are two 240V capable models ... 48A and 80A. So quite a bit above the 30A of the first gen chargers.

At the Infinity, these again run off a 208V circuit, and up to 48A (subject to load management). It would appear there is no point to installing the 80A model here.  And I'm not sure anyone has done that.

Are there practical benefits if we move from 30A to 48A charging? On an individual basis, probably very little for most. Both 30A and 48A are more than enough to add a great deal of range overnight.

If you do have a real need to refill at home as quickly as possible during the day, then of course 48A will be useful.  This would mean you are draining a lot of range during the day, coming home to charge, and then going out for another long trip.

On an aggregate basis, howeer, 48A is useful is just for getting cars off the charger as quickly as possible.  A faster "race to idle" means better shared utilization of the maximum load.

<img src="https://github.com/dhilley/sfinfinity-owners-info/raw/main/images/evercharge/EV02_Desktop_Product-Page_Image-2.jpeg" width="512">

***

Cost to install is variable, depending on the mounting points available at your location, distance from power and the associated length of a conduit run, and the charger itself.

As of Jan 2023, the charger is 1300 dollars. The other installation/labor costs are variable but 4000 dollars is around the range we've seen.

## Theoretical charging speed
The charger itself is capable of charging at 240V/30A. It's connected to a 40A breaker. However, Evercharge has referenced a 24A charging rate in some communications to me.

Tesla has a useful charging speed chart on their [Wall Connector page](https://www.tesla.com/support/home-charging-installation/wall-connector). 

Putting together all of that, we can work out some theoretical charging rates in miles of range per hour for the Tesla Model Y.

| Voltage | Amps | Miles of range per hour |
| ------- | ---- | ----------------------- |
| 240 | 30 | 28 |
| 240 | 24 | 22.5 |

## Empirical charging speed
Of course, theory doesn't always match reality, so here's what I'm actually seeing with Evercharge. The following data comes from observed behavior while charging my 2023 Model Y.

First, it appears the charging voltage seen by my car is only 200V, not 240V.  This cuts our maximum charging speed as follows.

| Voltage | Amps | Miles of range per hour |
| ------- | ---- | ----------------------- |
| 200 | 30 | 23.5 |
| 200 | 24 | 18.75 |

Second, supplied amps also varies. This is what Evercharge's system load manages.  I've seen it vary from 15-29A.

The maximum and also typical amperage negotiated by my car is 29A.
Starting around 5PM, I see the negotiated amps drop from the typical 29A to around 23A.
I've seen the negotiated amps drop as low as 15A for brief periods.

| Voltage | Amps | Miles of range per hour |
| ------- | ---- | ----------------------- |
| 200 | 29 | 22.7 |
| 200 | 22 | 17.2 |
| 200 | 15 | 11.7 |

## Putting Evercharge charging speed in context
200V/30A is on the lower end of what you would see in a garage. However, as far as EV charging goes, it's perfectly convenient for the vast majority of drivers, allowing you to recover 180 miles of range in an 8 hour charging stint. Unless you are coming home with a nearly empty charge frequently (requiring around 4 hours of continuous driving), you will be more than fine.

## Charging cost

The current rate from Evercharge as of Jan 2023 is 24 cents per kWh, plus a 15 dollar per month fee if any charging activity takes place during the month. This compares favorably with PG&E residential rates, but looks to be a 20% surcharge per kWh over the building's commercial rate.

There is no charge whatsoever if no charging occurs during the month.

Rough math comparing cost with a gas powered car.

| Compact SUV | Miles Per Gallon | Dollars per gallon | Cents per mile |
| --- | --- | --- | --- |
| Porsche Macan | 21 | 4.5 | 21 |
| Honda CR-V | 28 | 4.5 | 16 |
| Lexus GX 460 | 16 | 4.5 | 28 |
| Toyota Prius (hybrid) | 52 | 4.5 | 8 |
| Volvo XC40 | 26 | 4.5 | 17 |
| Lexus UX 250h (hybrid) | 42 | 4.5 | 10 |

| Electric SUV | Miles Per kWh | Dollars per kWh | Cents per mile |
| --- | --- | --- | --- |
| Tesla Model Y | 3.5 | 0.24 | 6.9 |

## Charging behavior

The Evercharge site is oddly vague about what happens when you leave a car on the charger for an extended period of time. Here's what actually happens (on the first gen charger ... if you know how the second gen charger behaves, add notes here!)

### Initial charge

1. You wave your Evercharge NFC card over the charger's designated reader area.
2. It will sound a quick double beep to indicate it read the card.
3. After a few seconds, it will sound another quick double beep to indicate that the charger is now ready to be used. The light on the charger should now be flashing between green and amber.
4. Plug the charger into your car. Charging should begin within seconds and the light on the charging station should begin blinking green.
5. At any point after this, you may press the release button on the charging nozzle to remove the nozzle. This will trigger a disconnect event on the charger, which means to use the charger again, the NFC card will need to be swiped again. This prevents a rogue actor from taking the nozzle out of your car and charging their own car with it on your dime.
6. If you don't unplug manually and the car finishes charging, the charging station light will flash green and amber again.
7. Typically, EV's will slow their charging rate after passing 80%. Evercharge ratchets down the available current in lockstep when this occurs.
    1. For example, if the car reduces its actual charging amps to 15A out of an available 30A, the system will soon respond to simply clamp the available amps to 15A. It will then appear to your car as if it's pulling 15A of 15A.
    2. This behavior makes sense as it frees capacity for other cars immediately.
    3. It does leave open a tiny edge case where if you were charging slowly for some reason and suddenly decided you needed to charge a lot more quickly, you would have to manually unplug and replug to reset charging behavior.

### After the initial charge
Once you plug your car in and it finishes charging, the charger turns off charging to the car. However, if you leave it plugged in, the charger will check in 24 hours after charging stopped to top off the car again ... and so on and so forth. This means you can indeed leave the charger plugged in and your car will stay charged.

Note that it is possible to ask Evercharge to change the "top off interval" to something quicker. Why would you want to do this? Well, for the best battery life, most EV's should not be kept at a high state of charge for very long. Charging to 100% should really only be done for long trips. So my use case is:

1. Charge the car to 50% and keep it there most of the time. (this reduces "calendar aging" on the battery), I actually find 50% to be more than sufficient for day trips around the Bay Area.
2. Charge to 80% for a long road trip.  I don't charge to 100% for an actual road trip as 80% -> 20% is long enough a drive for us as is without a break, and gets us to a supercharger easily.
3. I may charge to 90% or 100% if we have a long distance day trip and it makes sense to avoid a supercharger stop for the day ... say, Gilroy or Yountville. This is quite infrequent.

The original Evercharge behavior for this was buggy.  I had the check-in interval set to 4 hours. Regardless of what the check-in interval was (I tried 2, 4 and 24 hours), the charging would cut off after approximately 90 minutes, and then wait the full check-in interval before trying to charge again.  Worst case in an 8 hour period ... you could wait for 4 hours, charge 90 minutes, and then wait another 4 hours ... only getting 90 minutes of charge total.

I worked with Evercharge on this issue and now it is behaving the way I expect ... it checks in as often as specified, and once charging starts up again, it charges to the amount specified by the car without stopping unexpectedly. Big win!  A 2 hour check-in interval with this improved behavior is just about perfect for me.

I'm not sure this behavior has been rolled out to other chargers besides mine yet.

## Charging connector
The J1772 standard connector used by Evercharge is the universal charging standard used here in the United States, so it makes sense that it's being used with EverCharge's chargers. Note that Evercharge did at one point offer a Tesla connector option for their chargers, but they no longer do this. In addition, I don't believe that connector had any integration associated with a native Tesla charging system (such as simply bringing the nozzle near the charging port in order to open it).

## Using the J1772 charging connector with a Tesla

A J1772 connector is somewhat less than seamless to use with Tesla vehicles, which have their own proprietary Tesla charging port. A J1772 connector will require that you attach the [SAE J1772 Charging Adapter](https://shop.tesla.com/product/sae-j1772-charging-adapter) from Tesla to it ... then you'll be able to charge your Tesla.

However, with this adapter attached, it obviously won't dock to the charger. And, as you can imagine, constantly removing and reattaching the adapter gets old fast. You could let the connector + adapter just hang off the cable management hook, but this looks sloppy and potentially allows grime to build up on the connector.

The solution to this is creating a makeshift adapter plate to use along with a wall mounted holster designed to hold the J1772 to Tesla adapter. I chose to use a piece of wood ... although a 3d printed version of this would be very cool! Anyway, we'll mount the plate to the charger, and the new Tesla compatible holster to the plate. Problem solved!

It turns out that the J1772 holster on the EverCharge station is simply a plastic piece externally mounted to the charger with 4 M4 screws with a Torx drive on top.  So it's completely safe to remove and no electricity is involved.

Steps are as follows:

1. Remove the J1772 nozzle holster plate from the EverCharge dock by unscrewing 4 M4 screws.

<img src="https://github.com/dhilley/sfinfinity-owners-info/raw/main/images/evercharge/tesla_adapter_plate/evercharge_oem_j1772_holster_front.jpeg" width="512">
<img src="https://github.com/dhilley/sfinfinity-owners-info/raw/main/images/evercharge/tesla_adapter_plate/evercharge_oem_j1772_holster_back.jpeg" width="512">

2. Trace the plate on a piece of wood, including screw holes. I used 1/2" thick wood.  Cut the template out with about 2mm extra on each side. Then drill the screw holes out with a 3/16" drill bit.

<img src="https://github.com/dhilley/sfinfinity-owners-info/raw/main/images/evercharge/tesla_adapter_plate/J1772_wood_adapter_plate.jpeg" width="512">

3. Purchase the [Grizzl-E Heavy Duty Easy EV Plug (J1772)](https://www.amazon.com/Grizzl-Heavy-Duty-Easy-J1772/dp/B09BSJ42SF/ref=sr_1_2?crid=2MGCXARJN9989&keywords=grizzl-e+dock&qid=1676624546&sprefix=grizzl-e+dock%2Caps%2C133&sr=8-2)
4. Mark two points on the wooden template for mounting the Grizzl-E holster with some wood screws.  I believe I ended up with two mounting points about 3/4" from the top and 1" apart centered horizontally.  But you should double check this yourself. Note that I deliberately did not vertically center the mounting holes on the adapter plate because the rear of the Grizzl-E holster didn't quite fit into the recessed area of the Evercharge charger in that position.
5. Drill pilot holes for the wood screws.
6. Mount the wood adapter to the EverCharge charger. I purchased a [M4 screw kit](https://www.amazon.com/gp/product/B0B6HZ7CCF/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) and used the 20mm screws with the included lock washers and washers to do this.
7. Verify that your pilot holes are over the recessed part of the mounting area and not over actual plastic. You don't want your wood screws going into plastic in the next step!
8. Use two flat head #8 1-1/2" wood screws to mount the Grizzl-E holster to the wood adapter plate.
    1. For your information, the Grizzl-E holster has about 1" of depth internally for the screws, and since the wood adapter itself is about 1/2" thick, you want to use 1 1/2" length screws.
    2. Note that there is a significant recess behind the mounting area where our wood screw pilot holes should be, so even if our screws poke thru the wood a little bit, we're totally fine.

<img src="https://github.com/dhilley/sfinfinity-owners-info/raw/main/images/evercharge/tesla_adapter_plate/evercharge_mounting_area.jpeg" width="512">

9. You should be all done!  Try docking your J1772 cable with Tesla adapter to the mounted Grizzl-E holster.  It should have a decent amount of wiggle side to side by design (I don't love this but it seems to be a purely aesthetic problem). Gravity and the hook in the holster should keep the charging nozzle in place quite securely until you lift it out.

<img src="https://raw.githubusercontent.com/dhilley/sfinfinity-owners-info/main/images/evercharge/tesla_adapter_plate/evercharge_with_grizzle_installed.jpeg" width="512">
