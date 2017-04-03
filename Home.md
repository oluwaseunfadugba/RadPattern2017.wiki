
**Radiation Pattern Project**

**1.0 Introduction**

As a stone dropped vertically into a pond produces waves that propagates outward from the point of impart, earthquakes also propagates from the epicenter. Figure 1 shows that the amplitude of the wave produces in the water decreases with distance. Also, it can be seen that the wave propagates as concentric circles and the amplitude at a certain distance from the center, from any azimuth, is the same. Even though, this model can be used to model the propagation of earthquake, it does not totally represent the measured amplitude with distance. The amplitudes of waveforms from earthquakes do not only decrease with distance away from the epicenter, but also changes with azimuth. This is phenomenon is referred to as Radiation Pattern. These changes in amplitude with azimuth also changes with the type of waves i.e. P-, SV- or SV-wave. The aim of this project is to explain the influence of radiation pattern on amplitude of propagating wave in two dimensions from an epicenter using different sources in a homogeneous isotropic half-space. Another aspect of the program is to generate a time-map of the wave propagation with epicentral distance given an input waveform at the source. This program requires the type of force (point force, force dipole, double couple or single couple) that radiation pattern should be generated for. The program also requires the type of wave e.g. P-, SV- or SH- waves and the rock properties through they propagate. The project will show the amplitude variation in a time step over a grid specified by the user. The default source input waveform in this program is a Gaussian function. Lastly, we can display the waveform at a particular epicentral distance after incorporating the influence of radiation pattern for the particular waveform as input.

<p align "center">
[[/images/stone.jpeg]]

**2.0 Governing equations**

<p align "center">
[[/images/rad_pattern.png]]

Radiation pattern has been studied greatly in the field of seismology. Figure 2 shows theoretical radiation pattern of P- and S-waves from a strike slip fault oriented in the E-W direction. In the P-wave radiation pattern, the first motion in the first and third quadrants is positive (compression) while the first motion in the second and fourth quadrant is negative (dilation). The nodal planes in the P-wave radiation pattern are the E-W and N-S axes. It can be observed that the amplitude of the propagating P-wave is zero at locations on the nodal planes. Note that the amplitude of the S-wave radiation pattern is not zero on the nodal planes.

These radiation pattern changes with different sources and equations have been developed to model them. The following equations can be used to determine the P-, SV- and SH- wave radiation patterns.

a.	**Single Couple**


<p align "center">
[[/images/Rad_Single.png]| width= "100"]


b.	**Double Couple**


<p align "center">
[[/images/Rad_Double.png]]

c.	**Force Dipole**


<p align "center">
[[/images/Rad_Force_dipole.png]]

d.	**Point force**


<p align "center">
[[/images/Rad_Point.png]]


The displacement (amplitude) of the waves can also be modeled using the following equations for different sources as they propagate from the source. 

a.	**Single Couple**


<p align "center">
[[/images/Displ_Single.png]]



b.	**Double Couple**


<p align "center">
[[/images/displ_Double.png]]


c.	**Force Dipole**


<p align "center">
[[/images/displ_Force_dipole.png]]


d.	**Point force**

<p align "center">
[[/images/displ_Point.png]]

**3.0 The structure of the Code**


<p align "center">
[[/images/Structure.png]]



The structure of the code comprises of some input data into a system of codes to produce output files (Fig. 3). These output files will be post-processed using MATLAB or Paraview for visualization. The components of the code are discussed in the following subsections.

**3.1 Input**

The input parameters are passed into the code using a parameters.in file. The input file consists of the following parameters:

a.	Types of forces: Single couple, double couple, force dipole or point force.

b.	Types of waves: P, SV or SH.

c.	P- and S-wave velocities and density of the domain.

d.	Time step – dt.

e.	Total time – T.

f.	Input waveform at source. The default in the program is a Gaussian function.

g.	Grid:    i. dimensions x and y
                ii. grid spacing: dx and dy.

h.	Moment, C1


**3.2 System**

The system is the heart of the code. The code is written in C++. The flow chart of the system is discussed below and the flow chart in figure 4.


<p align "center">
[[/images/flow_chart.png]]





1.	**Read in parameters.in file**

The first is thing is to read in the parameters necessary for the code via a parameter.in file. The code automatically writes the inputted parameters into a log file. This log file should be the same as the parameter.in file if the code successfully read in the parameters.

2.	**Input waveform**

The next thing is to read in the input waveform that will be used at the source. The user is expected to supply the filename of the file containing the input  waveform data. The default is a Gaussian function using the time step and total time inputted in the parameter.in file.

3.	**Derivative of the input waveform**

The next thing is to determine the derivative of the input waveform (source time function) used in some of the equations of the displacements

4.	**Mesh generation**

The grid parameters i.e. x, y, dx and dy are used to create a mesh of the domain. The grid centers are also determined in Cartesian coordinate and stored in a variable. 

5.	**Create an output file**

The next thing is to create a binary file with appropriate header information and set up the structure of the file. This structure comprises of the coordinate of the grid centers and required field i.e. radiation patterns and displacements.

6.	**Loop over the number of the grid centers**

a.	Convert the Cartesian to spherical coordinate i.e. (x, y, z) to (r, theta, phi).

b.	Determine Radiation Pattern using the discussed equations.

c.	Determine the displacements.

d.	Write the radiation pattern and displacements at respective coordinates in the output file.

7.	**Close the output and log files**

8.	**Stop the program**


**3.3 Output**

The output of the program includes a log file and an output binary file. The binary file contains the radiation patterns and the displacements at respective grid centers.

**3.4 Post-processing using MATLAB**

A MATLAB function will be written to plot the radiation pattern and the displacements in a time step pattern. 



