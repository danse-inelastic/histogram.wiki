[[Image(images:histogramgui-screenshot.png, 15%, align=right)]]
= Histogram: a fundamental data object for data reduction and data analysis =

== Menu ==

 - [wiki:Installation Downloads]
 - [wiki:Docs Documentation]
 - [wiki:License License]
 - [wiki:Feedback Feedback]
 - [wiki:ForDevelopers Developers]

     
== Introduction ==
Histogram package is a python package which provides one fundamental data structure: histogram. This data structure can be useful for developers of data reduction and data analysis software packages. The histogram data structure is a container of axes and datasets (counts and errorbar squares). It also keeps track of units, and has builtin numerical operations that propagate errors. You might want to read these [wiki:FAQ FAQs] to find out why a histogram data object is important.

This histogram package also provides a simple GUI application with an embedded python shell. That GUI application is useful when users want to interactively manipulate histogram data and view what he has done to histograms immediately. This [http://docs.danse.us/DrChops/current/reduction/Software-UserGuide/movies/histogram-manipulations.html demo video] can give you a flavor of what this GUI can do for you, and some of the most important histogram operations.

The histogram package is a product of the [http://danse.us DANSE project].

== Features ==
The histogram package provides some basic functionalities to create, manipulate, and visualize histograms.
 * Creating histograms
   * Can easily create histograms from existing data
   * Can easily create histograms from numerical functions ([wiki:histogram_fromfunction keyword fromfunction])
   * Carries axes (For each axis, name, bin centers or bin boundaries, and unit), data, and error bars
   * Support multi-dimensional histograms
 * Manipulating histograms
   * Slicing
   * Partial sum
   * Common numerical operations
 * Viewing histograms
   * Command line interface
   * A simple GUI with builtin python shell
 * File I/O
   * save/load histograms to/from (compressed) hdf5 files
   * python pickle support

Here is the [wiki:Docs#Quickreference cheat sheet] of the Histogram package.

For more details, please read [wiki:Docs the Histogram package documentation].

== Products ==
The current release version is [milestone:release-0.1 0.1]. You can download it [wiki:Installation here].

Histogram is distributed under a modified BSD [wiki:License license].

== References ==
"histogram: a fundamental data object for data reduction and data analysis",
     Jiao Lin,  Tim Kelley, Michael !McKerns, and Michael Aivazis, unpublished;
     http://dev.danse.us/trac/histogram

== Acknowlegement ==
This software was developed as part of the Distributed Data Analysis of Neutron Scattering Experiments ([http://danse.us DANSE]) project funded by the US National Science Foundation under grant DMR-0520547.

== Misc == 
 * [http://pypi.python.org/pypi/histogram pypi page for the Histogram package]
