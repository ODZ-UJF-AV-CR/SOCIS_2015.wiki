# Welcome to the ESA Summer of Code in Space 2015 - Idea List
[Department of Radiation Dosimetry of the Nuclear Physics Institute of the Czech Academy of Sciences](http://www.odz.ujf.cas.cz/)
![SOCIS 2015](https://github.com/ODZ-UJF-AV-CR/SOCIS_2015/blob/master/socisLOGO.png)

The research activities of the Department of Radiation Dosimetry lie at the border of basic and applied research in the domain of dosimetry of ionizing radiation. Research studies are often interdisciplinary and include physics, chemistry and biology. This ideas are done by group of scientist who measure cosmic rays radiation on board of aircraft. 

## Introduction
Extreme solar events like coronal mass ejections and solar particle events can rapidly change the intensity, energy and composition of cosmic radiation. These events should change significantly doses of radiation of aircraft and spacecraft crew.

Our group do systematic measurements of induced radiation from cosmic rays with silicone spectrometers on board of aircraft from the year 2001 till now. We have a bunch of measurements which is partially show for public at [Aircraft measurements web](http://hroch.ujf.cas.cz/~aircraft/ltm.html). 

![Liulin Measurements](http://hroch.ujf.cas.cz/~aircraft/images/routes.jpg)

## Task for a student in SOCIS program
We need a database of measurements for visualization and sorting of our data and tools for parsing a data from detector devices. This database will be used for further research in the field of cosmic ray radiation. 

An off-line software application for GNU/Linux operating system is needed for making snapshots of measured data. The snapshots will be presented for instance as png pictures and than will be displayed with some on-line web based application with selected attributes which have to be parsed from measurement data and from data about a track provided by airlines corporations.

The applications has to be ready for plugin drivers for further models of cosmic rays detectors which is under development in our department. Application for parsing a measured data has to have a sort of drivers for connecting dosimeters/spectrometers with different kind of interfaces like RS232C, I2C, SPI, USB... The drivers for basic interfaces have to be part of the off-line application.

![Liulin](http://hroch.ujf.cas.cz/~aircraft/images/liulin.jpg)
