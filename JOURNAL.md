
## Introduction!

I've always had an overwhelming desire to understand everything at their absolute fundamentals.

I've gone from wiring stuff on a breadboard, to designing my own circuit boards, to building larger physical hardware projects and just wrapped up the [manufacturing of my first chip](https://kaipereira.com/projects/40-teenagers-design-a-chip)! But designing a chip is one thing, now I need to understand how to manufacture them :) 

Now there's 2 budget ways I see of manufacturing and both of them avoid the use of masks which are expensive and have a longer turnaround vs maskless lithography where you can just upload your design and it'll just get to work:
- DMD lithography which uses millions of micromirrors to shine a larger UV pattern onto a wafer
- Some sort of precision laser lithography which uses just a higher power, high-NA laser to pattern features one by one onto a wafer

Now DMD lithography sounds great, but it does use some expensive optics and setup while laser lithography can be attempted for pretty darn cheap and I'm all for budget setups because they're the most accessible to hobbyists! 

So what type of laser setup should we use? Well let's think back to our childhood, blu-ray and DVD players. If you really think about it, the features on your childhood blu-ray are about the size of the chips we want to manufacture. So what if we just use a good-old fashioned blu-ray optical optical pickup unit (OPU)?

So blu-ray uses a 405nm violet-blue laser to read discs and this just so happens to be the perfect wavelength for patterning features onto photoresist and they have a high-NA objective lens of 0.85 which means we can achieve features of a theoretical resolution of 290nm which practically means we can achieve under 1um features which is my sole goal for this project albeit very ambitious (maybe I'll have to make my own electron microscope to see these lol). These systems can also write concerningly fast at 10's of mm^2/s at their 320nm track pitch which results in a very fast turnaround for patterning. 




## Awesome Sources:

This is a collection of all the resources I've found really cool during this project:
- https://www.sciencedirect.com/science/article/abs/pii/S0143816611003617
- https://docs.hackerfab.org/home and their discord server!

