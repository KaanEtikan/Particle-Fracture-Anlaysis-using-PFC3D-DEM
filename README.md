# Particle-Fracture-Analysis-using-PFC3D-DEM
README
======

Title: Particle-Fracture-Analysis-using-PFC3D-DEM
By M.Kaan Etikan, Denis Jelagin, and Erik Olsson

Introduction
--------------

This repository provides implementations of granular mechanics–based contact and fracture laws used in Discrete Element Method (DEM) simulations of unbound granular materials (UGMs). 
The main purpose of this repository is to present the numerical implementations of:

	- contact law, implemented in C++, and
	- particle fracture law, implemented using FISH scripting in PFC3D.

These models are used for particle interaction, contact-induced damage, and particle fracture within UGMs in DEM simulations.
The data obtained for 'no-fracture model' can be found in the following link: https://doi.org/10.5878/9qam-fe18 

To demonstrate the application of these models, an example simulation of a confined uniaxial monotonic compression tests on UGM is included. 
The example material consists of Granite36 aggregates, and the provided scripts reproduce the particle generation, confinement, loading procedure, and data extraction used in the DEM analysis.

The theoretical background of the contact law, the fracture model, and the material characterization of Granite36 aggregates are described in the following publications:

	1. Olsson, E., Jelagin, D., & Forquin, P. A. (2019a). Computational framework for analysis of contact-induced damage in brittle rocks. 
	   International Journal of Solids and Structures, 167, 24-35. https://doi.org/10.1016/j.ijsolstr.2019.03.001
	2. Etikan, M. K., Jelagin, D., Olsson, E., & Partl, M. N. (2024). Experimental and numerical analyses of crushing resistance of unbound road materials. 
	   International Journal of Pavement Engineering, 25(1), 2330630. https://doi.org/10.1080/10298436.2024.2330630 
	3. Etikan, M. K., Jelagin, D., Olsson, E., & Partl, M. N. (2025). A new statistical fracture model for particles in unbound road materials. 
	   Materials and Structures, 58(6), 228. https://doi.org/10.1617/s11527-025-02760-4 

For complete metadata, contact information, and detailed descriptions of the dataset acquisition and visualization procedures, readers are encouraged to consult
the publications Etikan et al. (2024) and Etikan et al. (2025), where the experimental procedures, DEM implementation, and visualization of the simulation results are described in detail.

Dataset organisation:
---------------------
The repository contains contact law, fracture law and the a DEM model for uniaxial compression test created using PFC3D version 6. 

Files for the contact law are:

	- model.cpp
	- model.h

File for the fracture law:

	- implementations_of_fracture_law.fis 

Run files for the compression are:

	- recretate_UGM.p3dat
	- G36_file_run.p3dat

Supplemantary files to compression are:

	- model_creation_and_compression.fis
	- particle_generation.fis
	
Description of creating the contact model:
------------

The contact model is built upon the Hertz contact model provided by Itasca and modified according to the formulation presented in Olsson et al. (2019).

To run the DEM code, the contact law for particle interaction must first be compiled as a contact model plugin using the following files:

	-  model.cpp 
	-  model.h

Installation and compilation instructions can be found in the official PFC documentation:
 	- https://docs.itascacg.com/pfc600/pfc/docproject/source/manual/optional_features/plugins/install_qt.html
	- https://docs.itascacg.com/pfc600/pfc/docproject/source/manual/optional_features/plugins/cmodel_plugins.html#cmodel-plugins

Please follow these instructions to correctly install and compile the contact model plugin before running the DEM simulations.

Description of fracture law:
------------

"implementations_of_fracture_law.fis" contains functions of:

		- Creating and assigning fracture forces to each particle contact
		- Periodically writing data required for post-analysis. The stored data consist of:
			-  Contact Id
			-  Each particles raidus [m]
			-  Each particles names
			-  Normal contact force [N]
			-  Fracture forces assigned to each particle's contact [N]
			-  Particles names
			-  Overlapping between the particles [m]

Description of DEM model:
------------

The provided example corresponds to Granite36 aggregates. 
All the FISH and run files needs to be imported on a PFC3D project:

	- model_creation_and_compression.fis
	- particle_generation.fis
	- implementations_of_fracture_law.fis

Supplementary files for unixaxial compression test: 

The FISH files contain functions used by the run files. Additional details are provided as comments within the code.

1. "model_creation_and_compression.fis" contains functions of:
   
		- Creating the confining walls (boundary) 
		- Controlling the loading head
		- Running the compression function, which evaluates the model periodically every 1 second of compression time.

2. "particle_generation.fis" contains functions of:
   
		- Generating particles
		- Defining particle radii according to the references cited above and importing them into the model. 



Run files for unixaxial compression test:

1. recretate_UGM.p3dat

This script performs the following steps:

	- Generates the confinement boundaries
	- Randomly generates particles within the confined space
	- Assigns the contact model to particle and wall elements
	- Applies gravity to allow particles to fall and settle
	(gravity remains active throughout the compression process)
	- Creates the UGM model

2. G36_file_run_2.p3dat
   
		- Loads the UGM model
		- Performs compression
		- Saves the 3D model at selected time intervals 

