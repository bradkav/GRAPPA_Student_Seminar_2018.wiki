Group 2 (Dark Matter Candidates) will be producing scripts for calculating the thermal freeze-out of Dark Matter particles. The Group 2 repo is here: [GSS2018_Candidates](https://github.com/bradkav/GSS2018_Candidates).

A good reference to start with is the book [Modern Cosmology (2013)](https://www.sciencedirect.com/science/book/9780122191411) by Scott Dodelson, in particular Chapter 3. You can also check out these lectures: [arXiv:1301.0952](https://arxiv.org/abs/1301.0952).

#### Suggestions

* Write a function to calculate the Hubble constant as a function of temperature (thermal evolution of the universe).
* Write a function to calculate the equilibrium number density of particles as a function of temperature (for relativistic particles and non-relativistic particles of mass m).
* In the instantaneous freeze-out approximation, write a solver which determines the freeze-out temperature for _hot dark matter_ (i.e. relativistic at freeze-out) relics, and the value of x = T/m when freeze-out occurs for _cold dark matter_ relics, as a function of the annihilation cross section.
* Use this to calculate the Dark Matter freeze-out density in the Universe for the cold dark matter case (WIMP miracle)
* Generalize the above calculation for a simple expression of the annihilation cross section that includes the DM and mediator mass (e.g. eq. 4 in [arXiv:1301.0952](https://arxiv.org/abs/1301.09529))
* Can you go beyond this simple approach: freeze-out is not instantaneous, how can this be taken into account? What happens if annihilation proceeds through a massive mediator? How does the mediator affect freeze-out?
useful references are [Gondolo&Gelmini](http://adsabs.harvard.edu/abs/1991NuPhB.360..145G) and [Steigman](https://arxiv.org/pdf/1204.3622.pdf)

#### Outputs

* Plot demonstrating the freeze-out process, showing the number density of particles n/T^3 as a function of the temperature of the Universe, m/T.
* Plot showing the relic abundance as a function of the particle mass and annihilation cross section.