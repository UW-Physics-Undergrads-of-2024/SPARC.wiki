Welcome to the SPARC wiki!

This wiki will document the entirety of the Student Particle Accelerator Reproduction Chamber (SPARC) project, including both the hardware and the software components.

About this Project
---------------------

This project is aimed at creating a multidisciplinary experience in constructing an apparatus that demonstrates some concept of undergraduate-level physics using accelerated electrons. Using configurable extensions, the SPARC apparatus is intended to replicate several classic experiments in physic such as the double slit diffraction of electrons and the Stern-Gerlach experiment demonstrating the quantized nature of electron magnetic moments. It will also be used to reproduce other effects introduced in elementary physics, such as relativistic effects on high velocity particles. The software app being written will be a simulation of the electron beam's trajectory given the configuration of the SPARC apparatus. 

Project Plan Outline
----------------------
The first phase of the project will consist of assembling the cathode ray tube on a pegboard along with the phosphor screen and the required electrical connections. For this trial version, a cathode ray tube will be sourced from an old television set. This will run concurrent to developing the first iteration of the app that will simulate the electron beam. It is expected that the electrical connections within the same television set will be used to connect the apparatus to a standard 120V outlet. This phase of the project is aimed at building confidence and experience in assembling electrical components.

The second phase of the project will be focused on updating the hardware with a cathode ray tube that is created from scratch. This will also allow a variable DC power output to be used instead. This phase of the project will be focused on creating the basic configuration SPARC apparatus and familiarizing the contributors with a more elegant design approach that directly calls upon their understanding of the physics involved. There may be updates to the app as well during this phase, but no new features are expected to be added.

The third phase of the project will add extensions to the basic configuration, allowing experiments like the double slit diffraction of electrons to be replicated. Changes will be made to both the hardware as well as the app to adequately simulate the electron beam and the transformations being done by the modules added in the extensions. 

Basic Configuration
----------------------
![SPARC_basic_config](https://user-images.githubusercontent.com/89618353/202931284-d538a0ce-e20e-4f10-9c64-39bc75457c46.png)
In the basic configuration, SPARC consists of a simple vacuum tube containing a cathode with a tungsten filament and a copper coil anode. Electrons are emitted via thermionic emissions which are then accelerated towards the copper coil. The beam of electrons that weren't scattered by impacting the copper coil then fly towards a phosphor screen which will light up where the electron beam impacts the screen. 



