The trajectory the electrons take will depend on their initial kinetic energy and electromagnetic interactions. Due to the speed of the electrons and the sub-meter length of SPARC, gravity is being neglected in both our design calculations and the simulations done in the SPARC app.

Electron Gun Muzzle Velocity
-----------------------------
Muzzle velocity of the electron gun (the cathode ray tube) will depend on the kinetic energy the electrons gain while moving through the electric field of the electron gun. By scaling the voltage $U$ in volts by the charge of an electron $q$ in coulombs, we can set an upper bound to the energy that each electron will have in joules.

$$
\begin{align}
    E &= qU\\
    E &= 1.60217663 \times10^{-19}\cdot U
\end{align}
$$

Non-Relativistic Velocity Calculation
-------------------------------------
-------------------------------------

From here, using the fact that the rest mass of an electron is $9.1093837\times10^{-31}$ kilograms, we can calculate the velocity of each electron. However, note that when using a trial case of 50kV with the classic relation $E_K = \frac12mv^2$ we get:

$$
\begin{align*}
    E_K &= 8.01088315\times10^{-15}\hspace{0.3cm} \text{Joules}\\
    v &= \sqrt{\frac{2E_K}{m}}\\
    v &= 132620511 \hspace{0.15cm} \frac{m}{s}\\
    c &= 299792458 \hspace{0.15cm} \frac{m}{s}\\
    \implies \frac{v}{c} &= 0.442374409184
\end{align*}
$$

