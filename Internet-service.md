# Google Fiber (formerly Webpass)
- Gigabit speed
- Reliable service. Slightly prone to outages during rain (the building uplink is wireless) ... but very infrequently an issue in my experience.
- 70 per month, amortized to 63 / month if you prepay for a year.
- The first gigabit provider at the Infinity.
- Great for a while, but tech support has gone completely to hell. If you never interact with them, you'll probably be fine, but I had the displeasure of dealing with them at another internet property, and it was so incompetently bad that I voted with my wallet and switched away regardless.
- More expensive than the other providers, so there's also a financial incentive to switch.
- Mostly acquired by private equity [Ars Technica link](https://arstechnica.com/tech-policy/2026/03/google-fiber-will-be-sold-to-private-equity-firm-and-merge-with-cable-company/) so there's a high likelihood of price increases in the future.

# Sail Internet

- Gigabit speed
- Currently running a promotion for 40 / month (price is guaranteed for 5 years, no contract required).
- 5 / month extra if you use their router (Eero).
- CGNAT by default, which can be a bit surprising. A simple form can be requested to opt out and get a dynamic IP if you are a more advanced user that needs to be able to game or VPN back to your IP, etc. (That's me!).
  - You will need to restart your router to pick up the new CGNAT setting, it won't happen on its own.
  - Supposedly it takes a few days to get your IP settings changed over. I can confirm I didn't get official notification until after a week had passed and I nagged them.  I did not try to reboot my router until I got confirmation, so it's possible they had changed the setting earlier and I never noticed.
- Installation
  - Regardless of what tech support says, if you are already wired into an existing internet service via an ethernet cable to your wiring enclosure (in particular, Webpass / Google Fiber), the tech does not even need to enter your unit.  They just need to move the cable in the data closet from the other provider's switch to their own.
  - They will need the MAC address of your WAN interface. Presumably they lock the internet service to this MAC.
  - They will typically get you on the phone as they swap your connection so that they can confirm they are moving the correct cable.  The actual swap takes less than 5 min, maybe 30 min end to end from talking to the tech to confirming everything is done.
  - It's a good idea to set up a ping from a computer to the internet so you can watch the connection come back up, assuming you are technical enough to do so.
- My ping to 8.8.8.8 went up from 2.8ms to 5.8ms. Technically worse but basically a wash.
- My speed test averages around 860 mbps down, 930 mbps up.

<img width="416" height="132" alt="image" src="https://github.com/user-attachments/assets/497b8b37-1968-4ce4-b116-0aa97c36bf86" />
