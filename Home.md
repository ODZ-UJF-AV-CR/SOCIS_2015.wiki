# Welcome to the ESA Summer of Code in Space 2015 - Idea List
[Department of Radiation Dosimetry of the Nuclear Physics Institute of the Czech Academy of Sciences](http://www.odz.ujf.cas.cz/)
![SOCIS 2015](https://github.com/ODZ-UJF-AV-CR/SOCIS_2015/blob/master/socisLOGO.png)

The research activities of the Department of Radiation Dosimetry lie at the border of basic and applied research in the domain of dosimetry of ionizing radiation. Research studies are often interdisciplinary and include physics, chemistry and biology. 

This ideas are done by group of scientist who measure cosmic rays radiation on board of aircraft. 

## Introduction
Extreme solar events like coronal mass ejections and solar particle events can rapidly change the intensity, energy and composition of cosmic radiation. These events should change significantly doses of radiation of aircraft and spacecraft crew.

![Cosmic Ray Shower](http://unews.utah.edu/wp-content/uploads/Protonshower1.jpg)

Our group do systematic measurements of induced radiation from cosmic rays with silicone spectrometers on board of aircraft from the year 2001 till now. We have a bunch of measurements which is partially show for public at [Aircraft measurements web](http://hroch.ujf.cas.cz/~aircraft/ltm.html). 

![Liulin Measurements](http://hroch.ujf.cas.cz/~aircraft/images/routes.jpg)

## Task for a student in SOCIS program
### CR Spectrometry Database Tools
We need a database of measurements for visualization and sorting of our data and tools for parsing a data from detector devices. This database will be used for further research in the field of cosmic ray radiation. 

An off-line software application for GNU/Linux operating system is needed for making snapshots of measured data. The snapshots will be presented for instance as png pictures and than will be displayed with some on-line web based application with selected attributes which have to be parsed from measurement data and from data about a track provided by airlines corporations.

![Software block diagram](https://github.com/ODZ-UJF-AV-CR/SOCIS_2015/blob/master/block_diagram.jpg)

The application has to be ready for plugin drivers for further models of cosmic rays detectors which is under development in our department. Application for parsing a measured data has to have a sort of drivers for connection dosimeters/spectrometers with different kind of interfaces like RS232C, I2C, SPI, USB... The drivers for basic interfaces have to be part of the off-line application.

![Liulin](http://hroch.ujf.cas.cz/~aircraft/images/liulin.jpg)

### Requirements
- Scripting languages
- Data parsing
- HTML plus web programming
- Serial data Protocols
- Measurement evaluation methods
- Analytical thinking

## Expected result
A public database will be developed and filled with measurements of cosmic rays.

### References

Spectrometry of linear energy transfer and dosimetry measurements on board space- and aircrafts,
F. Spurný, O. Ploc, I. Jadrníčková, Phys. Part. Nuclei Letters 6(1) (2009) 70-77.

Routine individual monitoring of aircraft crew exposure; Czech experience and results 1998-2008,
A. Malušek, O. Ploc, I. Kovář, K. Brabcová, F. Spurný, Rad. Prot. Dos. 144(1-4) (2011) 519-522.

Measurement of dose equivalent distribution on-board commercial jet aircraft,
J. Kubančák, I. Ambrožová, O. Ploc, K. Pachnerová Brabcová, V. Štěpán, Y. Uchihori, Rad. Prot. Dos. (2013).

Publicly available database of measurements with the silicon spectrometer Liulin on board aircraft,
O. Ploc, I. Ambrožová, J. Kubančák, I. Kovář, T.P. Dachev, Rad. Meas. 58 (2013) 107-112.