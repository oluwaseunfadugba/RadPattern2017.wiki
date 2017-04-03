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

[**Back to homepage**](https://github.com/oluwaseunfadugba/RadPattern2017/wiki)
