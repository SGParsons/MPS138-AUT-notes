# Lecture 11: The Bohr model of the atom
 
In today's lecture we are going to explain the origin of spectral lines. In order to do this we need to explain how light is absorbed an emitted by atoms, so we need to understand the structure of atoms. We'll also see how quantum mechanics is necessary to explain these lines. Finally, we'll also see how to calculate the wavelengths of spectral lines from certain atoms. In the next lecture we'll see how this relates to the spectra of stars and how they are classified.

## Rutherford model of the atom

In the final years of the 19th century, J.J Thomson discovered the electron. Since matter (and hence atoms) is neutral, this discovery meant that the atom consists of negatively charged electrons, and some distribution of positive charge. In 1911, Ernest Rutherford showed that the positive charge was confined to a tiny, massive nucleus. He did so by firing energetic alpha particles at thin metal foils. Astoundingly, some of the alpha particles bounced off the foil.

Rutherford wrote: "It was quite the most incredible event that has ever happened to me in my life. It was almost as incredible as if you fired a 15-inch shell at a piece of tissue paper and it came back and hit you."

Rutherford’s work led to a picture of the atom in which negatively charged electrons orbited around a tiny, positively charged and massive nucleus. This atomic picture had two major flaws. Firstly, it was known from Maxwell’s theories of electromagnetism, that accelerating charges emit radiation. An electron in a circular orbit is constantly accelerating – Its speed may be constant, but its **direction** is constantly changing. This is because it feels the attractive force of the nucleus; it is this force that provides the acceleration – and so it should emit radiation, lose energy and spiral into the nucleus. This should all happen in less than a second! Obviously matter is stable on very long timescales, so this is a major flaw in the model! Secondly, the atom as described by Rutherford couldn’t explain the work of Kirchhoff and Bunsen, who showed that atoms absorb and emit light at discrete wavelengths.

## Niels Bohr and the 'semi-classical' atom

At the same time as Rutherford was beginning to understand the nature of the atom, theoretical physicists were beginning to grasp the quantised nature of light. Einstein’s work on the photoelectric effect showed that light existed as photons with quantised energy, and this idea was exploited by Max Planck, who used it to derive the Planck curve for Black Body emission.

The Danish physicist, Neils Bohr made a great step towards solving the structure of the atom by making a massive leap of intuition. Bohr noted that the dimensions of Planck’s constant [J s] are equivalent to [kg m$^2$ s$^{-1}$], the dimensions of angular momentum. What if the angular momentum of the electron was quantised? Just as an electron magnetic wave, made out of $n$ photons of frequency $\nu$, could only have an energy of $E = n h \nu$, Bohr wondered about the consequences of an atom in which the electrons could only have quantised angular momenta given by

$$
l = n \hbar = \frac{nh}{2 \pi}
$$

where $\hbar$ is known as the reduced Planck constant ($=h/2\pi=1.05 \times 10^{-34}$ J s), the $2 \pi$ factor arises as a result of the fact that we are considering an electron in orbit around a nucleus, so we need to consider angular frequency, $\omega$, rather than linear frequency, $\nu$, and these terms are related via:

$$
\omega = 2 \pi \nu
$$

As we will see, Bohr’s model atom allows us to understand why atoms only absorb and emit light at certain wavelengths. He was also able to explain why the atom was stable; an electron in an orbit with an "allowed" angular momentum could not spiral into the nucleus, since that would involve passing through "forbidden" values of angular momentum. Bohr was not able to explain **why** the electron’s angular momentum was quantised. This would require full quantum mechanical theory, which described electrons in the atom not as particles orbiting a nucleus, but as **probability waves**, which describe the **likely** position, energy and momentum of an electron. Nevertheless, Bohr’s success in overcoming the problems faced by the classical model of the atom was a sign he was on the right track. To show this, let’s look at why Bohr’s model explains the line emission from atoms.

## Energy levels of electrons in the Bohr atom

Bohr’s model meant that electrons could only occupy certain orbits; those with allowed values of angular momentum $L = nh / 2 \pi$. What happens when an electron moves from one orbit to another? The electron’s energy must change, and that change results in the absorption or emission of a photon **of the same energy**. To calculate the energy involved, we need to work out the energy of electron orbits in the Bohr model. We’ll look at a hydrogen atom, as that is the simplest case we can consider.

```{figure} figures/bohr2.png
:name: figbohr1
:align: center
:alt: Illustration of the Bohr model of the hydrogen atom
```

In a hydrogen atom we have an electron of mass $m_e$ and charge $e^-$ in orbit around a proton of charge $e^+$. The electron is in an allowed orbit, a distance $r$ from the proton, and orbits with a speed $v$ (see figure [1](#figbohr1)). We need to work out the total energy of the orbit.

The total energy will be the sum of the kinetic and potential energy. Let’s start with the kinetic energy. We can calculate this by realising that the centripetal force must balance against the electrostatic attraction between the electron and proton:

$$
\frac{m_e v^2}{r} = \frac{Z e^2}{4 \pi \varepsilon_0 r^2}
$$

where $Z$ is the atomic number (the number of protons in the nucleus, $Z=1$ for hydrogen) and $\varepsilon_0$ is the permittivity of free space ($8.85 \times 10^{-12}$ F m$^{-1}$, where F is Farad, the SI unit of electrical capacitance). We can rearrange this equation to get the kinetic energy:

$$
\frac{1}{2} m_e v^2 = K.E = \frac{Z e^2}{8 \pi \varepsilon_0 r}
$$

To calculate the potential energy due to electrostatic attraction we look at the work done assembling the atom. We start with the electron at an infinite distance from the proton, and move it a small distance $dr$ towards the proton. The work done in moving this small distance is $F dr$, where $F$ is the electric force on the electron. To find the potential energy of the atom, we have to add up all the work done in moving the electron from infinity to $r$. The potential energy is then given by

$$
P.E = - \int_\infty^r F dr
$$

The value is negative because we define the potential to be 0 at an infinite distance (i.e. we would need to add energy to move the electron back to infinity). We can then substitute in the electrostatic force. Note that this will be negative because the electrostatic force points inwards, towards the proton and away from infinity (in other words, our minus signs will cancel out):

$$
P.E = - \int_\infty^r \left( \frac{-Z e^2}{4 \pi \varepsilon_0 r^2} \right) dr = \int_\infty^r \left( \frac{Z e^2}{4 \pi \varepsilon_0 r^2} \right) dr
$$

This is a relatively straightforward integration, which gives

$$ \begin{eqnarray}
P.E & = & \frac{Z e^2}{4 \pi \varepsilon_0} \int_\infty^r \frac{1}{r^2} dr \\
    & = & \frac{Z e^2}{4 \pi \varepsilon_0} \left[ - \frac{1}{r} \right]_\infty^r \\
    & = & - \frac{Z e^2}{4 \pi \varepsilon_0 r}
\end{eqnarray}$$

The total energy is the sum of the potential and kinetic energy:

$$ \begin{eqnarray}
E & = & K.E + P.E \\
  & = & \frac{Z e^2}{8 \pi \varepsilon_0 r} - \frac{Z e^2}{4 \pi \varepsilon_0 r} \\
  & = & - \frac{Z e^2}{8 \pi \varepsilon_0 r}
\end{eqnarray}$$

The total energy is negative because the electron is bound to proton; if we wish to free the electron from the proton, we must add energy. So far, our derivation has been entirely classical. We make a **semi-classical** model by adding Bohr’s hypothesis that the angular momentum is quantised, so

$$
L = m_e v r = \frac{n h}{2 \pi},
$$

where $n = 1,2,3 \ldots \infty$. We can use this to solve the radius of the electron’s orbit, $r$. If we return to the balance between centripetal and electrostatic forces:

$$
\frac{m_e v^2}{r} = \frac{Z e^2}{4 \pi \varepsilon_0 r^2},
$$

we can substitute Bohr’s assumption into this relation:

$$ \begin{eqnarray}
\frac{4 \pi \varepsilon_0}{m_e r} (m_e v r)^2 & = & Z e^2 \\
\frac{4 \pi \varepsilon_0}{m_e r} \left( \frac{n h}{2 \pi} \right)^2 & = & Z e^2 \\
\end{eqnarray} $$

Rearrange to give the radius of the $n^\mathrm{th}$ orbit ($r_n$):

$$
r_n = \frac{4 \pi \varepsilon_0}{m_e Z e^2} \left( \frac{n h}{2 \pi} \right)^2
$$

Now we know the sizes of the orbits we can use the total energy equation we derived earlier to calculate the energies of these orbits:

$$
E_n = - \frac{Z e^2}{8 \pi \varepsilon_0 r_n} = - \frac{Z e^2}{8 \pi \varepsilon_0} \left[ \frac{m_e Z e^2}{4 \pi \varepsilon_0} \left( \frac{2 \pi}{n h} \right)^2 \right] = - \frac{m_e e^4 Z^2}{8 \varepsilon_0^2 h^2 n^2}
$$

We can define a new constant

$$
R_\infty = \frac{m_e e^4}{8 \varepsilon_0^2 h^3 c},
$$

known as the **Rydberg constant** ($1.097 \times 10^7$ m$^{-1}$). Substituting this into our equation gives

$$
E_n = - \frac{R_\infty h c Z^2}{n^2}
$$

$R_\infty h c$ is known as the **Rydberg energy** ($2.1799 \times 10^{-18}$ J = 13.606 eV). You may have noticed the slightly odd symbol used for the Rydberg constant. This is because we have assumed that the proton does not move (essentially that it has infinite mass, hence the infinity symbol), which isn’t quite true. Accounting for this changes the equation to:

$$
E_n = - \frac{R_Z Z^2}{n^2}
$$

where $R_Z$ is the Rydberg energy of element $Z$:

$$
R_Z = \frac{\mu}{m_e} R_\infty h c.
$$

Here $\mu$ is the **reduced mass**, given by

$$
\mu = m_e \left( \frac{M}{m_e + M} \right)
$$

where $M$ is the mass of the nucleus. So for hydrogen:

$$
\mu = m_e \left( \frac{m_p}{m_e + m_p} \right) = 0.99946 m_e
$$

This means that the Rydberg energy of hydrogen is

$$
R_H = \frac{\mu}{m_e} R_\infty h c = 0.99946 R_\infty h c = 2.1787 \times 10^{-18}\,\mathrm{J} = 13.598\,\mathrm{eV}
$$

Therefore, the integer $n$, known as the **principal quantum number** completely determines the radius and energy of each orbit of the Bohr atom. When the electron is in the lowest energy level ($n=1$, the ground state), its energy is simply $E_1 = -R_H$. It would take an amount of energy equal to $R_H$ to remove the electron from the atom, so $R_H$ is the **ionisation energy** of the atom.

## Atomic lines of hydrogen

We are finally in a position to understand and calculate the lines emitted by the spectrum of hydrogen. When an electron moves between orbits it emits or absorbs a photon with an energy given by the difference in energy between the two orbits:

$$
E_\mathrm{photon} = | E_{n_1} | - | E_{n_2} | = R_H \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right)
$$

Since, for a photon $E = h \nu$, the corresponding frequency of the photon is

$$
\nu_{1,2} = \frac{R_{H}}{h} \left( \frac{1}{n_{1}^2} - \frac{1}{n_{2}^2} \right).
$$

And, finally, we can use the wave equation $c = \nu \lambda$ to obtain the wavelength of the photon as

$$
\begin{split}\lambda_{1,2} = \frac{hc}{R_{H}} \left(\frac{1}{n_{1}^2} - \frac{1}{n_{2}^2} \right)^{-1} \\\end{split}
$$

Where $hc/R_H  = 9.1176 \times 10^{-8}$ m.

> **Question 1**: An electron in the $n=3$ orbit of a hydrogen atom emits a photon to drop down into the $n=2$ orbit. What is the wavelength of the photon emitted by the electron?
>
> $n_1 = 3$ and $n_2 = 2$ therefore:
>
> $$\lambda_{1,2} = \frac{hc}{R_{H}} \left(\frac{1}{n_{1}^2} - \frac{1}{n_{2}^2} \right)^{-1} = 9.1176 \times 10^{-8} \left( \frac{1}{3^2} - \frac{1}{2^2} \right)^{-1} = -6.56 \times 10^{-7}\,\mathrm{m} = -656\,\mathrm{nm}$$
>
> Value is negative because energy is lost from the electron, so the wavelength of the **emitted** photon is 656 nm
>
> **Question 2**: An electron in the $n=2$ orbit of a hydrogen atom absorbs a photon to jump up into the $n=3$ orbit. What is the wavelength of the photon absorbed by the electron?
>
> $n_1 = 2$ and $n_2 = 3$ therefore:
>
> $$\lambda_{1,2} = \frac{hc}{R_{H}} \left(\frac{1}{n_{1}^2} - \frac{1}{n_{2}^2} \right)^{-1} = 9.1176 \times 10^{-8} \left( \frac{1}{2^2} - \frac{1}{3^2} \right)^{-1} = 6.56 \times 10^{-7}\,\mathrm{m} = 656\,\mathrm{nm}$$
>
> Value is positive because energy is gained by the electron, so the wavelength of the **absorbed** photon is 656 nm
>

### Hydrogen line series

```{figure} figures/Hlines.jpg
:name: figHlines
:align: center
:alt: The energy levels in the hydrogen atom
```

Considering the energy levels in more detail, it is clear that the line spectrum of hydrogen will exhibit a number of "series", associated with transitions to and from a given orbit. For example, transitions from the $n=3,4,\ldots,\infty$ energy level to the $n=2$ level cause a series of emission lines known as the **Balmer series**, often denoted with the letter H (see figure [2](#figHlines)). The line we considered above, when the electron jumps between the $n=3$ and $n=2$ orbits is part of the Balmer series. In fact, it is the first line of the Balmer series, $H\alpha$. It’s wavelength of 656 nm is in the middle of the optical part of the spectrum. The Balmer series is exactly the same series of lines observed by Kirchhoff and Bunsen. There are also series of lines in the ultraviolet, corresponding to transitions to and from the $n=1$ ground state (the **Lyman series**) and an infrared series of lines, corresponding to transitions to and from the $n=3$ orbit (the **Paschen series**).

Look at the spacing of the energy levels in figure [2](#figHlines), and compare it to the energy equation we derived earlier:

$$
E_n = - \frac{R_H}{n^2}.
$$

As $n$ increases, the energies of the orbits become more closely spaced. Therefore the difference in energy, or frequency, or wavelength between successive lines in a series gets smaller as $n$ increases. Eventually, the spacing of the energy levels approaches zero, and the emission or absorption lines get very closely spaced indeed. We say the series has reached its limit. So for the Balmer series this corresponds to a wavelength of

$$
\lambda_\mathrm{limit} = \frac{hc}{R_{H}} \left(\frac{1}{2^2} - \frac{1}{\infty^2} \right)^{-1} = 3.65 \times 10^{-7}\,\mathrm{m} = 365\,\mathrm{nm}
$$

```{figure} figures/HD162393.png
:name: figAstar
:align: center
:alt: Spectrum of the star HD 162393
```

The spectrum of the star HD 162393 is shown in figure [3](#figAstar) and the Balmer series is very clear, so too is the series limit at roughly 365 nm. There are also a couple of clear features at 589 nm (the sodium D lines) and 393 nm (the calcium K line).

### Hydrogen-like atoms

When we derived the energy levels for hydrogen, we set the atomic number, $Z=1$. However, you would get a similar series of energy levels for any atom consisting of a **single** electron orbiting a nucleus containing $Z>1$ protons. An example of this would be singly ionised helium. We call these **hydrogen-like atoms**.

We can calculate the energy levels of these atoms using the same formula but with $Z>1$:

$$
E_{1,2} = R_Z Z^2 \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right) 
$$

and the corresponding frequency

$$
\nu_{1,2} = \frac{R_Z Z^2}{h} \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right),
$$

and wavelength

$$
\lambda_{1,2} = \frac{h c}{R_Z Z^2} \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right)^{-1}.
$$

We need to remember that the value of $R_Z$ will depend on the atomic mass of the nucleus. For example, for singly ionised helium we have an atomic mass of 4.0015 u (where u is the atomic mass unit = $1.66 \times 10^{-27}$ kg), so the reduced mass is

$$
\mu = m_e \left( \frac{4.0015\,\mathrm{u}}{m_e + 4.0015\,\mathrm{u}} \right) = 0.99986 m_e.
$$

So the Rydberg energy for this atom is

$$
R_\mathrm{He} = \frac{\mu}{m_e} R_\infty h c = 0.99986 R_\infty h c = 2.1796 \times 10^{-18}\,\mathrm{J} = 13.604\,\mathrm{eV}.
$$

So the energy of the ground state of this atom is

$$
E_1 = - \frac{R_\mathrm{He} 2^2}{1^2} = -8.72 \times 10^{-18}\,\mathrm{J} = -54.4\,\mathrm{eV},
$$

hence the ionisation energy of singly ionised helium is 54.4 eV.

We can also calculate the equivalent of the H$\alpha$ line (i.e. the $n=3$ to $n=2$ transition):

$$
\lambda = \frac{hc}{R_\mathrm{He} 2^2} \left( \frac{1}{3^2} - \frac{1}{2^2} \right)^{-1} = 164.1\,\mathrm{nm},
$$

which is very different to the hydrogen atom, demonstrating how each element (and even each ionisation state) will have a unique set of lines!

### More complex atoms

```{figure} figures/Helines.jpg
:name: figHelines
:align: center
:alt: Energy levels for neutral helium atom
```

Bohr’s model is very successful in describing the line spectrum of hydrogen-like atoms. However, it is important to note that Bohr’s model atom is not correct. Although the angular momentum is quantised, it is not quantised in the way suggested by Neils Bohr. To some extent, it is a matter of good luck that we obtained the correct energy level diagram for hydrogen! To calculate the energy level of more complex atoms, it is necessary to use the complete quantum theory, and to account for the interactions between electrons, as well as between the electron and the nucleus. This calculation rapidly becomes extremely complex, and the number of possible energy levels grows rapidly as the number of electrons in the atom rises. Figure [4](#figHelines) shows a simplified energy level diagram for atomic helium (i.e. not the singly ionised version we just discussed). Even with a single extra electron, the energy level diagram is already much more complex, and there are many more possible transitions with corresponding emission and absorption lines.

## The Kirchhoff-Bunsen laws

We are now in a position to understand the Kirchhoff-Bunsen laws, which describe what kind of spectrum will be seen from a given source.

- A hot dense gas or hot solid produces a continuum spectrum with no spectral lines – Since a solid is made of atoms, why don’t solids also emit a line spectrum? The answer is that **interactions** between the closely spaced atoms change the energy levels available to the electrons, so that electrons can have a large range of energies. As a result, the object can emit or absorb light across a large range of wavelengths – If the body is in thermal equilibrium, this spectrum is described by the Planck curve.

- A hot, diffuse gas produces emission lines. Because the gas is hot, electrons exist in excited states. When the electrons decay to lower energy orbits the energy lost is carried away by a single photon. This photon can only have certain, discrete energies, corresponding to the differences in energy between allowed orbits.

- A cool, diffuse gas in front of a continuous spectrum source (a hot solid or dense gas) produces absorption lines in the continuous spectrum. Absorption lines are produced when an electron makes a transition from a lower energy orbit to a higher energy orbit. If a photon in the continuous spectrum has exactly the right amount of energy, equal to the energy difference between two orbits, that photon can be absorbed and the electron makes the transition to a higher orbit. The cool diffuse gas thus absorbs light from the continuous spectrum, but only at discrete wavelengths. This produces an absorption line spectrum.

## The use of spectral lines

It turns out that the presence of absorption and emission lines in the spectra of astrophysical objects is one of the most powerful tools available to astronomers. We can use the lines to measure velocities, using the Doppler effect. The wavelengths of lines act as fingerprints for the material in an object. What we will look at in the next lecture is that the relative strengths of these absorption lines depends upon the physical properties of the emitting gas. These properties (temperature, density and pressure) can be determined by a careful examination of spectral lines. We will see that the strengths of the spectral lines (and thus the explanation for the Harvard spectral sequence) is strongly dependent on the temperature; giving us yet more ways of measuring the temperature of astrophysical objects!

## Summary

- Ernest Rutherford showed that the atom is composed of a small but massive nucleus, surrounded by electrons, but his model of the atom was unstable and did not predict spectral lines

- Niels Bohr created a "semi-classical" model of the atom, but assuming that the angular momentum of the electrons is quantised

- This forces electrons into specific orbits and hence creates a stable atom. It also naturally explains spectral lines as a result of electrons moving between discrete energy levels

- For hydrogen ($Z=1$) or hydrogen-like ($Z>1$ but a single electron) atoms the energy of orbit n is given by:

$$
E_n = - \frac{R_Z Z^2}{n^2}
$$

Where $R_Z$ is the Rydberg energy of the atom:

$$
R_Z = \frac{\mu}{m_e} R_\infty h c
$$

And the reduced mass is

$$
\mu = m_e \left( \frac{M}{m_e + M} \right)
$$

- We can use these relationships to calculate the energy, frequency and wavelength of a photon emitted or absorbed by an electron moving between energy levels (in a hydrogen-like atom):

$$
E_{1,2} = R_Z Z^2 \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right) 
$$

$$
\nu_{1,2} = \frac{R_Z Z^2}{h} \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right)
$$

$$
\lambda_{1,2} = \frac{h c}{R_Z Z^2} \left( \frac{1}{n_1^2} - \frac{1}{n_2^2} \right)^{-1}
$$

- Transitions to the $n=1$ orbit create the Lyman (Ly) series of lines in the UV. Transitions to the $n=2$ orbit create the Balmer (H) series of lines in the optical and to the $n=3$ orbit create the Paschen (Pa) series of lines in the IR

- Lines are then labelled with greek letters from longest to shortest wavelength (e.g. H$\alpha$ caused by transition from $n=3$ to $n=2$ orbits, H$\beta$ from $n=4$ to $n=2$ transition etc.)

- These series reach a limit as the energy levels get closer together

- The Bohr model cannot accurately describe more complex atoms (with more than one electron), but the same principles apply (lines are created by electrons moving between orbits)

- More complex atoms have a huge number of possible energy levels leading to many lines in their spectra

- We can use the Bohr model of the atom to explain the Kirchhoff-Bunsen rules:
    - Dense gases or solid objects contain so many atoms, so closely spaced that our isolated atom assumption breaks down as we instead get emission over a wide range of wavelengths. If it is in thermal equilibrium we will get a black body spectrum
    - Hot, low density gas contains atoms with electrons in high energy orbits. These electrons can de-excite to lower energy orbits and emit a photon with the exact energy as the difference between the orbits, creating an emission line spectrum
    - A cool, low density gas contains atoms with electrons in low energy orbits. These can absorb light travelling through the gas, but only if the photon has exactly the same energy as the difference between orbits, creating an absorption line spectrum
