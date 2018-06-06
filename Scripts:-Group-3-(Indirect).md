Group 3 (Indirect Detection) will be producing scripts for calculating 'J-factors', line of sight integrals of the Dark Matter density in astrophysical objects. The Group 3 repo is here: [GSS2018_Indirect](https://github.com/bradkav/GSS2018_Indirect).

A good reference to start with is [arXiv:1604.00014](https://arxiv.org/abs/1604.00014).

#### Suggestions

* Write a function to calculate the Dark Matter density as a function of radius in the Milky Way (for different density profiles and parameters).
* Imagine we are looking towards the Galactic centre. Then imagine we look away from the Galactic centre by an angle θ. Write a function which calculates the Galactocentric radius of a point which is at an angle θ, at a given distance from us.
* Write a function to calculate the integral of the DM density-squared along a given line-of-sight. Hint: [arXiv:1604.05599](https://arxiv.org/pdf/1604.05599.pdf) may contain useful material 
* Calculate the J-factor for the inner Galaxy (e.g. for a region within ~1° away from the Galactic Centre and NFW profile) and for a dwarf galaxy. Consider both particle physics and astrophysical units (see e.g. [clumpy](https://lpsc.in2p3.fr/clumpy/intro.html)) and compare with a simplified estimate (see e.g. slide 4 of [slides](http://www.physics.ntua.gr/corfu2017/Talks/moritz_huetten@desy_de_01.pdf))
* Calculate the corresponding D-factor for DM *decay* rather than annihilation.
* Most of the time, an emission from DM annihilation/decay can  be mimicked by some astrophysical phenomenon (see e.g. [arXiv:1802.00636](https://arxiv.org/pdf/1802.00636.pdf)). The positron excess is an example. Try to estimate the expected positron flux from a nearby pulsar (e.g. Geminga) or few nearby pulsars by using eq. A-4 in [arXiv:0905.0636](https://arxiv.org/pdf/0905.0636.pdf) and compare it to the positron flux measured by AMS. Hint: To normalize the expected flux, you can consider eq. 8 in [arXiv:0812.4457](https://arxiv.org/pdf/0812.4457.pdf))


#### Outputs

* A plot showing the range of possible DM density profiles near the Galactic Centre.
* A plot showing the J-factors for DM annihilation (and decay) as a function of opening angle.
* A plot comparing J-factors from different sources (Galactic Centre, Dwarf Galaxies, Clusters).
