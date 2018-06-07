Group 4 (Direct Detection) will be producing scripts for calculating the scattering rate of Dark Matter particles off nuclei. The Group 4 repo is here: [GSS2018_Direct](https://github.com/bradkav/GSS2018_Direct).

A good reference to start with is [arXiv:1002.1912](https://arxiv.org/abs/1002.1912).

#### Suggestions

* Write a function to calculate the Dark Matter velocity distribution. Plot this for illustration. You can check your expressions here - [SHM_summary.pdf](https://github.com/bradkav/GRAPPA_Student_Seminar_2018/blob/master/notes/SHM_summary.pdf) - but its worth trying to do the calculation yourself.
* Write a function to calculate the integral over the velocity distribution (often called η).
* Write a function to calculate the nuclear ('Helm') form factor for a given nucleus.
* Put these components together to calculate the nuclear recoil spectrum, dR/dE. It may be useful to calculate the rate as a function of the spin-independent DM-proton cross section σp_SI (see e.g. Sec. IIA in [arXiv:1410.8051](https://arxiv.org/abs/1410.8051)).
* Calculate the total number of signal events expected in different detectors, for different energy thresholds.
* Write similar functions for calculating the scattering rate for spin-dependent (SD) interactions.
* *If time allows:* the Earth's speed varies as a function of time. Write code to calculate and plot the total event rate in a detector over the course of a year.

#### Outputs

* Plot showing the Maxwell-Boltzmann velocity distribution of Dark Matter
* Plot showing the nuclear recoil spectra dR/dE for a range of nuclear targets (Xe, Ar, Ge) and for a range of DM masses
* Plot showing the total number of signal events in different detectors, as a function of energy threshold.


