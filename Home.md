Welcome to the NWF-PBE-model wiki!

These programs were partly modified from Tongli Shen's Fortran program.
# System Requirements
1. Python 2.7
2. Numpy
3. Matplotlib 
4. Cartopy (click [here](http://bbs.06climate.com/forum.php?mod=viewthread&tid=33601) for how to install it)

# File List
* ## main 
The main program can read ASCII files, do numerical forecast and plot figures for 24 hours in 20*16 fields. You can change "zc.T" into "zr.T" to plot the initial fields and it is the same with "uc" and "ur", "vc" and "vr".

* ## subroutine
It is a collection of subroutines which are listed below.

* ### cmf
cmf is used to compute map factors(rm) and Coriolis parameter(f).

* ### cgw
cgw is used to compute geostrophic winds(u,v) by imputting geo-potential height(z). 

* ### ti
ti is time integrations. 

* ### ts
ts is time smoothing.

* ### ssip
ssip stands for space smoothing for internal points. l=1 stands for forward smoothing l=2 is forward and reverse smoothing.

* ### ssbp
ssbp stands for space smoothing for boundary points.

* ### ta
ta is transmiting arrays.

* ### tbv
tbv is transmiting boundary values. 

