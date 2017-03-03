==== Outline ====
My project work focuses on parameter estimation of precessing systems, attempting to better understand degeneracies involved and to try and understand how well spin parameters can be constrained. I am doing this by examining the matches between waveforms for a range of parameters, and then using the pycbc inference code to more closely study the regimes where we have the most sensitivity to precessing systems, and those where we have the least.

==== Basic Matches ====
These plots aren't terribly interesting but they look pretty. The colourbar indicates the match between two waveforms with parameters varying according to the axis. Y axis label is wrong on the first plot, should be 'change in mass2'. [[https://github.com/Plaetean/LIGO-Project-Codes/blob/master/Matching/paraLoop.py|Code generated in python.]]

{{:cardiff:chris:mass.png?500| x label is wrong here, should just be 'Change in m2'}}
{{:cardiff:chris:massspin.png?500}}


==== Spin determination ====
These matches focus on precessing systems. The following plots show the match between systems with 0 in-plane spin and incrementally increasing spins for a range of inclinations and matches.[[https://github.com/Plaetean/LIGO-Project-Codes/blob/master/Matching/paraLoop.py|Code generated in python.]]
{{:cardiff:chris:spindegen_m15.png?400}}{{:cardiff:chris:spindegen_m25.png?400}}
{{:cardiff:chris:spindegen_m35.png?400}}{{:cardiff:chris:spindegen_m45.png?400}}

==== Match limits ====
From the previous matches it is clear that our ability to distinguish spins is dependent on (at least) the inclination and mass ratio. So the code was extended to loop over incrementally increasing spin values until the match between a precessing and non-precessing waveform dropped below a critical value (I've set this to 0.95 for now). The colour plot below shows these spin differences for a range of mass ratios and inclinations. For this plot, the spin on m2 is 0. [[https://github.com/Plaetean/LIGO-Project-Codes/blob/master/Matching/spinDegen.py| Data generated in python]]

{{:cardiff:chris:spindegen.png?500}}

Same plot again shown below, this time the spin on m2=1 and is aligned with the orbital angular momentum. Higher spin difference is needed for the match to drop below critical value, although note that the y axis has a higher range here.

{{:cardiff:chris:aligned_full.png?500}}

Same again with spin on m2=1 and the spin is totally in-plane, i.e. this is a maximally precessing waveform.

{{:cardiff:chris:fullprecess.png?500}}

This can be understood better looking at the waveforms themselves:

{{:cardiff:chris:noinc_lowmr.png?250}}{{:cardiff:chris:noinc_midmr.png?250}}{{:cardiff:chris:noinc_highmr.png?250}}
{{:cardiff:chris:pi2inc_lowmr.png?250}}{{:cardiff:chris:pi2inc_midmr.png?250}}{{:cardiff:chris:pi2inc_highmr.png?250}}
==== Inferences =====
Plotting a few histograms of the pycbc output file. From left to right, a broad sample across all iterations, then mid range around iteration ~5000, then the results from the final 50 iterations (9500-9999). The distribution seems significantly tighter for the last set of iterations.


{{:cardiff:chris:broadsample.png?250}}{{:cardiff:chris:5kit.png?250}}{{:cardiff:chris:lastits.png?250}}


==== My immediate to do list =====
Because if I write them in enough places maybe I'll do them.

1. Find out why plot_posterior isn't working (poss just write my own)

2. Plot my own histograms to compare with posterior plots

3. Figure out how to plot low SNR inferences to compare with high SNR inferences

4. Figure out how to plot injected waveforms

5. Reorganise git repo