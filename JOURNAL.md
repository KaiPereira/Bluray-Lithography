
## Introduction! (3 hours)

I've always had an overwhelming desire to understand everything at their absolute fundamentals.

I've gone from wiring stuff on a breadboard, to designing my own circuit boards, to building larger physical hardware projects and just wrapped up the [manufacturing of my first chip](https://kaipereira.com/projects/40-teenagers-design-a-chip)! But designing a chip is one thing, now I need to understand how to manufacture them :) 

Now there's 2 budget ways I see of manufacturing and both of them avoid the use of masks which are expensive and have a longer turnaround vs maskless lithography where you can just upload your design and it'll just get to work:
- DMD lithography which uses millions of micromirrors to shine a larger UV pattern onto a wafer
- Some sort of precision laser lithography which uses just a higher power, high-NA laser to pattern features one by one onto a wafer

Now DMD lithography sounds great, but it does use some expensive optics and setup while laser lithography can be attempted for pretty darn cheap and I'm all for budget setups because they're the most accessible to hobbyists! 

So what type of laser setup should we use? Well let's think back to our childhood, blu-ray and DVD players. If you really think about it, the features on your childhood blu-ray are about the size of the chips we want to manufacture. So what if we just use a good-old fashioned blu-ray optical optical pickup unit (OPU)?

So blu-ray uses a 405nm violet-blue laser to read discs and this just so happens to be the perfect wavelength for patterning features onto photoresist and they have a high-NA objective lens of 0.85 which means we can achieve features of a theoretical resolution of 290nm which practically means we can achieve under 1um features which is my sole goal for this project albeit very ambitious (maybe I'll have to make my own electron microscope to see these lol). These systems can also write fairly fast at 10's of mm^2/s at their 320nm track pitch which results in a very fast turnaround for patterning but do keep in mind that this is the speed for a singular line so a whole chip with thousands of lines will probably take a couple of hours when taking into account the fact that the disc is spinning. 

## Choosing a blu-ray/DVD player (3 hours)

Now we need to actually decide what disc player we want to use. It's not a crazy difficult decision for me, and I've gone ahead and ordered the Xbox 360 HD DVD player which uses the PHR-803T OPU. This OPU is pretty darn cool...


It has 3 different lasers:
- 405nm violet laser for blu-ray
- 650nm red laser for DVDs
- 780nm IR laser for CDs

![](images/Pasted%20image%2020261229162154.png)

It's also pretty commonly used in hardware circles and has open documentation about hacking and using it to expose photoresist and manufacture PCBs. 

It's also just a great choice for this project because we can use the violet laser for patterning, the red laser for tracking error and then we can potentially use the IR laser for some future fun stuff.

I've gone ahead and ordered a full Xbox 360 DVD player on Ebay and now I just need to buy some spare OPUs because these ones are apparently easy to fry and I also need to get some laser goggles to protect my eyes. 

![](images/Pasted%20image%2020261229162537.png)

Now buying triple band laser glasses is pretty difficult, so I'm just going to get dual band for the red and violet laser and worry about the IR features later because there's nothing I actually *need* it for right now. 

## Laser glasses

Now a quick overview about how laser glass ratings work...

1. Wavelength is what we're protecting from so 405nm and 650 nm in our case.
2. Optical density (OD) is the logarithmic base 10 attenuation. So attenuation = 10^OD
	1. OD 1 blocks 90% of power, 10% transmitted
	2. OD 3 blocks 99.9% of power, 0.1% transmitted
	3. OD 4 blocks 99.99% of power, 0.01% transmitted
	4. Etc.

ODs interesting though because it doesn't typically have a duration guarantee implemented in the rating so a high OD rating can melt in milliseconds. OD is typically used in North America while LB (EN 207 scale) is required in Europe which accounts for durability too and measures both the frame and not just the lens strength and must survive at least 5 seconds continuous of a laser. 

The transmitted power's danger is dependent on the wavelength too though and we represent this using energy per photon or eV. Violet photons carry 60% more energy (about 3eV vs 1.9eV) so we need to account for this when choosing the OD for our goggles, but to be fair, with the logarithmic scale, it doesn't make a crazy large difference.

One of the more important factors though is your blink reflex based off of the light. A red laser is bright enough to trigger a fast blink reflex, but a violet one sits at the edge of our vision so it likely won't, so it's more important to have more protection. 

Anyways, class 2 lasers aren't considered a hazard and are typically 1mW of continuous-wave light from 400 - 700nm, so we should get laser goggles that decrease the 100mW light of our violet laser, down to at least this mark, which means we should get at least OD3.5 to be safe but OD4 would be even better especially because you might not notice a stray violet beam and the same pretty much for red lasers. 

## Awesome Sources:

This is a collection of all the resources I've found really cool during this project:
- https://www.sciencedirect.com/science/article/abs/pii/S0143816611003617 - Using the PHR-803T for photolithography but with a separate XY stage
- https://docs.hackerfab.org/home the lithography hackers and their discord server!
- https://scholar.google.com/citations?user=0sqEbLEAAAAJ&hl=en - Edwin En-Te Hwu, a great researcher of DVD players and a collection of his publications
- https://pmc.ncbi.nlm.nih.gov/articles/PMC6066758/ - turning the PHR-803T into a laser scanning microscope
- https://www.loneoceans.com/projects/project405/ - great site for understanding the PHR-803T and the KES 400A if you're looking at that laser diode too

