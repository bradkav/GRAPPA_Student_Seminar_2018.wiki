Group 1 (Cosmology) will be producing scripts for calculating temperature anisotropies of the Cosmic Microwave Background (CMB). The Group 1 repo is here: [GSS2018_Cosmology](https://github.com/bradkav/GSS2018_Cosmology).

A good reference to start with is [arXiv:0802.3688](https://arxiv.org/abs/0802.3688). See also [this pedagogical discussion](http://background.uchicago.edu/index.html) on Wayne Hu's website. You may also be familiar with the [Advanced Cosmology Notes](https://www.dropbox.com/s/glzpfz2xfdbcpvw/AdvCosmo.pdf?dl=0) by Daniel Baumann.

It's a little tricky to jump straight in at the deep end of plotting the CMB, so many of the 'suggestions' below will be exploratory in nature, adding different physics and contributions as we go.

#### Suggestions
 
* Calculate the Hubble parameter H(z). Use this to calculate the distance travelled by a photon from the time of recombination D* as well as the size of the sound horizon at recombination, s*. Note that if you change the amount of Dark Matter, baryons and Dark Energy in the Universe, you change these distances.
* Write a function which calculates the 'C_l's for an arbitrary power spectrum of temperature fluctuations. See e.g. Eq. (38) of [arXiv:0802.3688](https://arxiv.org/abs/0802.3688). What does this look like for a scale-invariant (k-independent) power spectrum?
* Write a function to calculate the power spectrum of primordial density fluctuations from inflation - see Eq. (3.53) in the [Advanced Cosmology Notes](https://www.dropbox.com/s/glzpfz2xfdbcpvw/AdvCosmo.pdf?dl=0). This provides the 'initial conditions' for the temperature fluctuations. We now need to evolve these to (and past) the epoch of recombination.
* Consider a fictional universe made up only of photons, with no gravity. Calculate and plot the acoustic oscillations in the temperature fluctuation Θ (as a function of sound horizon, s) for different modes (i.e. different values of k). See, for example, Fig. 9 of [arXiv:0802.3688](https://arxiv.org/abs/0802.3688).
* Evaluating the correlation function of the temperature fluctuations Θ at recombination and using the primordial power spectrum as initial conditions, you can now calculate the CMB anisotropy power spectrum ('C_l's) in this simple approximation (ignoring gravitational forces, redshifts, etc.).
* Consider now a more realistic universe - including photons, baryons and dark matter. This will require you to add more physics (step by step) - the Doppler Effect, Gravitational Forcing, Baryon Loading, etc. - to get a better and better approximation to the observed CMB temperature anisotropies. Try this:
    * Include the most basic effects of Baryon loading, by including the R parameter (which accounts for the Baryon momentum). See Eqs. (100) and (101) in [arXiv:0802.3688](https://arxiv.org/abs/0802.3688). Assume for now that R and the potentials are constant. How does this affect the C_l's?
    * In reality, the Baryon-Photon momentum ratio R varies as a function of time (see Eq. (47) in [arXiv:0802.3688](https://arxiv.org/abs/0802.3688)). Using the equations of motion of the system, numerically evolve the observed temperature fluctuations (ϴ + Ψ) from t = 0 until recombination. Include the time variation of R but assume that the potentials remain constant. How do the C_l's look? Vary the baryon density, which appears in the normalisation of R to see what effect it has.
    * The effects of small scale damping (coming from, among other things, the finite mean free path of the photons) can be included approximately by adding an exponential cut-off to the integral of k - see e.g. Eq. (12) of [astro-ph/9406050](https://arxiv.org/abs/astro-ph/9406050).
* Eventually, we may want to include the full co-evolution of ϴ, Ψ, density perturbations, etc. ('linearised evolution') but for now let's see how far we can get with these simple approximations and try to understand where different parameters (baryon density, DM density, etc.) appear.

#### Outputs

* Plot showing the size and shape of the acoustic oscillations, with and without baryons, with and without dark matter
* Plot showing the CMB anisotropies for a number of different 'cosmological scenarios' (no dark matter, all dark matter, no cosmological constant, etc.)
