The trajectory the electrons take will depend on their initial kinetic energy and electromagnetic interactions. Due to the speed of the electrons and the sub-meter length of SPARC, gravity is being neglected in both our design calculations and the simulations done in the SPARC app.

Electron Gun Muzzle Velocity
----------------------------
Muzzle velocity of the electron gun (the cathode ray tube) will depend on the kinetic energy the electrons gain while moving through the electric field of the electron gun. By scaling the voltage $U$ in volts by the charge of an electron $q$ in coulombs, we can set an upper bound to the energy that each electron will have in joules.

$$
\begin{align}
    E &= qU\\
    E &= 1.60217663 \times10^{-19}\cdot U
\end{align}
$$

### Non-Relativistic Calculation
From here, using the fact that the rest mass of an electron is $9.1093837\times10^{-31}$ kilograms, we can calculate the velocity of each electron. However, note that when using a trial case of 50kV with the classic relation $E_K = \frac12mv^2$ we get:

$$\begin{align}
    E_K &= 8.01088315\times10^{-15}J\\
    v &= \sqrt{\frac{2E_K}{m}}\\
    v &= 132620511\\
    c &= 299792458\\
    \frac{v}{c} &= 0.442374409184 \hspace{0.15cm} \frac{m}{s}
\end{align}$$

### Relativistic Calculation

Since the electrons are travelling at a considerable fraction of the speed of light relativistic effects become noticeable. Let's recalculate the velocity of the electron while taking relativistic effects into account. The relativistic kinetic energy is:

$$\begin{align}
    E_k &= \left(\frac{1}{\sqrt{1-\frac{v^2}{c^2}}}-1\right)mc^2\\
    \frac{E_k}{mc^2} &= \frac{1}{\sqrt{1-\frac{v^2}{c^2}}}-1\\
    \left(\frac{1}{1+\frac{E_k}{mc^2}}\right)^2 &= 1-\frac{v^2}{c^2}\\
    v &= c\sqrt{1-\left(\frac{1}{1+\frac{E_k}{mc^2}}\right)^2}
\end{align}$$

Using our previous value for kinetic energy, the velocity becomes: 

$$\begin{align}
    v &= 123720202.894\\
    \frac{v}{c} &= 0.41268617536
\end{align}$$

Electron Diffraction
------------
Electron diffraction is a classic demonstration of the wave-like properties of electrons. Much like waves, electrons passing through slits undergo diffraction, generating an interference pattern on the other side of a slitted barrier. Whereas water waves undergo diffraction based on the interference of accumulated groups of water molecules, electron diffraction occurs because of interference in the superposition of wave-functions of the electrons passing through each slit.

Thermionic Emission
-------------------
The electrons in the electron beam are released from a tungsten filament via thermionic emission. This type of interaction involves heating a material to such a high temperature that the thermal energy present is greater than the work function necessary to allow electron escape. In the first main iteration of SPARC, a tungsten filament will be heated (in much the same manner as an incandescent light bulb) to around 2500 degrees Celsius to allow thermionic emissions to occur. 

Lorentz Force
=============
The Lorentz force is the force that acts upon charge carriers in the presence of electric and magnetic fields. In the classical version of the Lorentz force, it can be described by the following equation:
$$\mathbf{F} = q\mathbf{E} + q\mathbf{v}\times\mathbf{B}$$
In this expression, $\mathbf{F}$ is the Lorentz force, $q$ is the signed charge of the a point charge, $\mathbf{E}$ is the electric field, $\mathbf{v}$ is the velocity of the point charge, and $\mathbf{B}$ is the magnetic flux density.

References
----------
