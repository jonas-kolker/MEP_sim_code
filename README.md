### Simulations

These are the notebooks I used to simulate various portions of my thesis. 

`eom_simulations.ipynb`: The EOM modulation on the input laser light is modelled. The intensity of the resulting signal is calculated, and FFT is applied to find the contributions of the component sidebands. This is used to create Figure 3.2a in the report.

`FB_sim_and_two_tone_sim.ipynb`: Spectral properties of cavities are modelled by either Airy or Lorentzian models. These can then be incorporated into larger simulations that model the interference of sidebands reflected off the cavity. This code is used to create the plots in Figures 2.5, 4.4b, 4.9, and 4.11.

`time_res_sim.ipynb`: The expected phase shift is simulated, and from that the minimum resolvable time resolution is calculated. This is used to create Figure 4.10.

`cav_polarization_sympy.ipynb`: The proposed experiment from Chapter 5 is simulated. Figure 5.3 is generated from this code. 

