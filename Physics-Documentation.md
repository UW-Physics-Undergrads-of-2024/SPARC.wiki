The trajectory the electrons take will depend on their initial kinetic energy and electromagnetic interactions. Due to the speed of the electrons and the sub-meter length of SPARC, gravity is being neglected in both our design calculations and the simulations done in the SPARC app.

# Electron Gun Max Velocity

The velocity of the electrons at the cathode will depend on the kinetic energy the electrons gain while moving through the electric field of the electron gun. By scaling the voltage $U$ in volts by the charge of an electron $q$ in coulombs, we can set an upper bound to the energy that each electron will have in joules.

$$
\begin{align}
    E &= qU\\
    E &= 1.60217663 \times10^{-19}\cdot U
\end{align}
$$

## Non-Relativistic Calculation
From here, using the fact that the rest mass of an electron is $9.1093837\times10^{-31}$ kilograms, we can calculate the velocity of each electron. However, note that when using a trial case of 50kV with the classic relation $E_K = \frac12mv^2$ we get:

$$\begin{align}
    E_K &= 8.01088315\times10^{-15}J\\
    v &= \sqrt{\frac{2E_K}{m}}\\
    v &= 132620511\\
    c &= 299792458\\
    \frac{v}{c} &= 0.442374409184 \hspace{0.15cm} \frac{m}{s}
\end{align}$$

## Relativistic Calculation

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
# Electron Diffraction

Electron diffraction is a classic demonstration of the wave-like properties of electrons. Much like waves, electrons passing through slits undergo diffraction, generating an interference pattern on the other side of a slitted barrier. Whereas water waves undergo diffraction based on the interference of accumulated groups of water molecules, electron diffraction occurs because of interference in the superposition of wave-functions of the electrons passing through each slit.

# Thermionic Emission
The electrons in the electron beam are released from a tungsten filament via thermionic emission. This type of interaction involves heating a material to such a high temperature that the thermal energy present is greater than the work function necessary to allow electron escape. In the first main iteration of SPARC, a tungsten filament will be heated (in much the same manner as an incandescent light bulb) to around 2500 degrees Celsius to allow thermionic emissions to occur. 

# Lorentz Force
## Nonrelativistic Calculations
The Lorentz force is the force that acts upon charge carriers in the presence of electric and magnetic fields. In the classical version of the Lorentz force, it can be described by the following equation:
$$\mathbf{F} = q\mathbf{E} + q\mathbf{v}\times\mathbf{B}$$
In this expression, $\mathbf{F}$ is the Lorentz force, $q$ is the signed charge of the a point charge, $\mathbf{E}$ is the electric field, $\mathbf{v}$ is the velocity of the point charge, and $\mathbf{B}$ is the magnetic flux density.

## Relativistic Calculations
### Electromagnetic tensor
#### Covariant definition
To develop the relativistic notation, we consider the electromagnetic four-potential $\displaystyle{A^\mu = \left( \frac{1}{c} \phi, A^i \right)}$. This is a four-vector (i.e. invariant under the Lorentz group, although not necessarily under the full Poincaré group). Here, $\phi$ is the electric potential and $A^i$ is the magnetic potential.

Now, we can define a new tensor (the electromagnetic tensor) as the exterior derivative of $A^\mu$,

$$F = \text{d} A$$

In index notation,

$$
\begin{align}
F_{\mu \nu} & = \left( \text{d} A \right)_{\mu \nu} \\
 & = 2 \partial_{[ \mu} A_{\nu ]} \\
 & = \partial_\mu A_\nu - \partial_\nu A_\mu
\end{align}
$$

Notice that the above expression is covariant; indeed, we find that in any coordinate system,

$$
\begin{align}
\nabla_\mu A_\nu - \nabla_\nu A_\mu & = \left( \partial_\mu A_\nu - A_\rho \Gamma^\rho_{\phantom{\rho} \mu \nu} \right) - \left( \partial_\nu A_\mu - A_\rho \Gamma^\rho_{\phantom{\rho} \mu \nu} \right) \\
 & = \partial_\mu A_\nu - \partial_\nu A_\mu - A_\rho \left( \Gamma^\rho_{\phantom{\rho} \mu \nu} - \Gamma^\rho_{\phantom{\rho} \nu \mu} \right) \\
 & = \partial_\mu A_\nu - \partial_\nu A_\mu - A_\rho T^\rho_{\phantom{\rho} \mu \nu}
\end{align}
$$

where $T^\rho_{\phantom{\rho} \mu \nu}$ is the torsion tensor. Working in a torsion-free spacetime, the torsion tensor disappears, giving,

$$\nabla_\mu A_\nu - \nabla_\nu A_\mu = \partial_\mu A_\nu - \partial_\nu A_\mu$$

This fact can be exploited usefully, in, for example, cylindrical coordinates when describing the magnetic field of a bar magnet.

Note that since $F$ is a differential form of rank $2$, we have, 

$F_{\mu \nu} = \left( -1 \right)^{2+1} F_{\nu \mu} = - F_{\nu \mu}$

Thus, $F$ is antisymmetric.

#### Components in 'laboratory' frame

Let us find the components of the contravariant electromagnetic tensor (using the mostly-minus convention for the Lorentzian signature) in a chosen reference frame in a holonomic basis. Firstly, since $F$ is antisymmetric, we have,

$$F^{\mu \mu} = 0$$

Now, recall that by the definition of the electromagnetic four-potential,

$$
\begin{align}
E^i & = c \left( \partial^0 A^i - \partial^i A^0 \right) = c F^{0 i} \\
B^k & = E^{\phantom{ij} k}_{ij} \partial^i A^j
\end{align}
$$

where $E^{\phantom{ij} k}_{ij}$ is the Levi-Civita tensor with a raised index covariant under 3-rotations. Therefore, the spacetimelike components of the electromagnetic tensor are those of the electric field,

$$F^{0 i} = - F^{i 0} = \frac{1}{c} E^i$$

To find the spacelike components, we show the following:

$$
\begin{align}
B^k & = E^{\phantom{ij} k}_{ij} \partial^i A^j \\
\implies B^k & = E^{\phantom{ji} k}_{ji} \partial^j A^i \\
 & = - E^{\phantom{ij} k}_{ij} \partial^j A^i \\
\therefore B^k & = \frac{1}{2} E^{\phantom{ij} k}_{ij} \left( \partial^i A^j - \partial^j A^i \right) \\
& = \frac{1}{2} E^{\phantom{ij} k}_{ij} F^{ij}
\end{align}
$$

In the above, we want to isolate $F^{ij}$. (In progress)

# Equations of Motion for Lorentz Force Configuration
There are two forces acting on the electrons, the electrostatic force caused by the electric field between the parallel capacitor plates and the Lorentz force caused by the electron moving through the magnetic field of the magnets placed on the sides of the SPARC apparatus. 
## Classical


# References