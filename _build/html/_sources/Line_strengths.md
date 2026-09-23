# Lecture 12: Line strengths
 
In the last lecture we dealt with two of the puzzles arising from early astronomical spectroscopy (the presence of spectral lines and the Kirchhoff-Bunsen rules). Now, we turn to the last puzzle - the Harvard spectral classification sequence. We'll also see how we can finally start using the spectra of stars to measure their properties

## The Harvard sequence in more detail

| Spectral type | Characteristics |
|---------------|-----------------|
| O             | Blue-white stars with few lines <br/> Strong He II lines <br/> He I absorption lines becoming stronger at lower temperatures |
| B             | Blue-white stars <br/> Strong He I lines (peak at B2) <br/> H I (Balmer) lines becoming stronger at lower temperatures |
| A             | White stars <br/> Strong Balmer lines (peak at A0) <br/> Ca II lines becoming stronger at lower temperatures|
| F             | Yellow-white stars  <br/> Ca II line strength increasing as Balmer lines decrease at lower temperatures  <br/> Neutral metal lines (e.g. Fe I, Cr I) start to appear at lower temperatures |
| G             | Yellow stars (solar-like)  <br/> Ca II lines getting stronger at lower temperature  <br/> Neutral metal lines continue to strengthen at lower temperatures |
| K             | Orange stars  <br/> Ca II lines peak at K0  <br/> Spectra dominated by neutral metal lines |
| M             | Red stars  <br/> Spectra dominated by molecular absorption bands (TiO, VO)  <br/> Strong neutral metal lines |

The Harvard sequence classifies stars according to the strength of their absorption lines. There are various ways of presenting this information. The table above present a summary of the trends in text form – Note that in the table the term "metal" is used to denote any element heavier than helium. This is a standard convention in astronomy. It arises because hydrogen and helium are by far the most abundant elements in the Universe. Figure [1](#figspseq) below shows the important trends in line strength in a graphical sketch, similar to how we have seen this previously:

```{figure} figures/harvard_sequence2.png
:name: figspseq
:align: center
:alt: The relative line strengths as a function of spectral type
```

What is the physical basis for the Harvard sequence? Since it is based on absorption line strengths, we must try and understand what controls the absorption line strength in stars. Why does one star have strong hydrogen lines, and another have weak hydrogen lines? Our first guess might be that it is related to the **abundance** of hydrogen in the star’s photosphere. Some easy observations show that this is not the case; figure [2](#figorion) shows a beautiful view of the Orion nebula. Located halfway down Orion’s sword, this cloud of dust and gas is a stellar nursery. The stars we see here are only a million years old. Crucially, they have all formed from the same cloud of gas, and so we expect them to have the same composition. Nevertheless, the familiar Harvard sequence can still be seen in the young stars of Orion. So the abundance of elements in stars is not the primary cause of their line strength variations.

```{figure} figures/orion_nebula.jpg
:name: figorion
:align: center
:alt: A HST image of the Orion Nebula
```

## Line strengths

```{figure} figures/Halpha.png
:name: fighalpha
:align: center
:alt: A diagram of the hydrogen atom showing various transitions
```

To see what factors control line strengths consider the first line of the Balmer series, H$\alpha$. An H$\alpha$ absorption line is caused by an electron absorbing a photon and moving from the $n=2$ energy level to the $n=3$ level (figure [3](#fighalpha)). Of course, for this to occur means that some electrons had to be in the $n=2$ energy level in the first place. Since an excited electron will tend to decay into the ground state ($n=1$), how do the electrons get into the $n=2$ level in the first place?

Electrons can be excited into higher energy levels by two mechanisms. As we have seen, they can absorb photons of the correct energy. This process is particularly important in stellar atmospheres. Collisions between atoms can also excite electrons by passing energy from one atom to another. Both of these processes depend upon the **temperature**; the higher the temperature, the higher the mean energy of atoms and photons, and more photons or atoms are capable of exciting electrons. Therefore, we might expect the number of electrons in the $n=2$ energy level of hydrogen to increase with increasing temperature.

### The Boltzmann equation

To understand this process in a quantitative way, we need to return to **statistical physics**, which we discussed earlier. Remember that, in **thermal equilibrium**, the probability of a particle having energy E was given by

$$
P(E) \propto e^{-E/kT}.
$$

If we are comparing two energy levels (labelled 1 and 2), then the ratio of the probability $P_2$ that an electron is in level 2 to the probability $P_1$ that an electron is in level 1 is given by

$$
\frac{P_2}{P_1} = \frac{e^{-E_2/kT}}{e^{-E_1/kT}} = e^{-(E_2-E_1)/kT}.
$$

Suppose $E_2$ is greater than $E_1$. Therefore, as the temperature tends towards zero, the quantity $-(E_2-E_1)/kT$ tends towards $- \infty$, and $P_2 / P_1$ tends towards zero. In this case, **all** the electrons would be in level 1. However, as the temperature increases, the proportion of electrons in energy level 2 also increases.

Our current model of the atom imagines a set of unique energy levels that an electron can occupy. In reality quantum mechanics tells us that there are many different quantum states available to an electron with the same energy. These quantum states are said to be **degenerate**. This means that, there can be many different states for an electron to be in, but with the same energy (hence any transitions to/from those states will absorb/emit photons with the same energy). 

We define $g_n$ to be the number of states with energy $E_n$. So now the probability that the electron will be in any of the $g_2$ states with energy $E_2$ – $P(E_2)$ – compared to any of the $g_1$ states with energy $E_1$ – $P(E1)$ – is:

$$
\frac{P(E_2)}{P(E_1)} = e^{-(E_2-E_1)/kT}.
$$

Since astronomical objects contain very large numbers of atoms, the **number** of atoms $N_2$ with energy $E_2$ is indistinguishable from the probability that an atom has energy $E_2$. Thus, the ratio of the numbers of atoms in one energy level to another is given by the **Boltzmann equation**

$$
\frac{N(E_2)}{N(E_1)} = \frac{g_2}{g_1} e^{-(E_2-E_1)/kT}.
$$

The Boltzmann equation can also be expressed in logarithmic units,

$$
\log \frac{N(E_2)}{N(E_1)} = \log \frac{g_2}{g_1} -\frac{5040}{T} (E_2-E_1)
$$

where $E_1$ and $E_2$ are expressed in terms of electron volts (eV).

> **Question**: what is the relative population of hydrogen atoms with electrons in the $n=2$ and $n=1$ levels in the solar photosphere? The temperature of the photosphere is $T=5777$ K and the degeneracies of the states are $g_2=8$ and $g_1=2$
>
> Recall that for hydrogen:
>
> $$E_n = - \frac{R_H}{n^2} $$
>
> where $R_H = 13.6$ eV. So:
>
> $$ \begin{eqnarray}
  \log \frac{N(E_2)}{N(E_1)} & = & \log \frac{g_2}{g_1} -\frac{5040}{T} (E_2-E_1) \\
  \log \frac{N(E_2)}{N(E_1)} & = & \log \frac{8}{2} -\frac{5040}{5777} \times 13.6 \times \left(\frac{1}{2^2} - \frac{1}{1^2} \right) \\
  \log \frac{N(E_2)}{N(E_1)} & = & -8.3 \\
  \frac{N(E_2)}{N(E_1)} & = & 0.000000005
\end{eqnarray}$$
>

This might seem like a really tiny number, but there are $\sim 10^{41}$ hydrogen atoms in the photosphere of the Sun, so $\sim 5 \times 10^{32}$ hydrogen atoms will have electrons in the $n=2$ orbit, capable of creating Balmer lines. That's still plenty of atoms!

```{figure} figures/highTprob.jpg
:name: fighighT
:align: center
:alt: The fraction of hydrogen atoms with electrons in the n=2 energy level as a function of temperature
```

Figure [4](#fighighT) shows the number of electrons in energy level $n=2$, divided by the total number of electrons, derived using the formula above. We can see that the number of electrons in $n=2$ level is a rapidly rising function of temperature.

This provides us with something of a puzzle. Recall that the Balmer lines are produced by electrons in the $n=2$ level absorbing photons. The Balmer lines reach their peak strength at spectral types A0, corresponding to temperatures of roughly 9500 K. Clearly, according to the Boltzmann equation, at temperatures higher than 9500 K an even greater number of electrons will be excited to the $n=2$ level. If this is the case, why do the Balmer lines decrease in strength towards the hotter O and B stars?

### The Saha equation

The solution to this puzzle was finally solved by Indian astrophysicist Meghnad Saha in 1920. The answer lies in considering the number of atoms in different states of **ionisation**. The ionisation of an atomic species follows:

$$
X^I + h \nu \rightleftharpoons X^{I + 1} + e^-
$$

Clearly, as the temperature increases, the number of photons with $h \nu > E_\mathrm{ionisation}$ will also increase. If a hydrogen atom is ionised (i.e. has its electron removed) then it can no longer produce Balmer lines. This explains why the Balmer line strength peaks around 9500 K. At temperatures above this a larger and larger fraction of hydrogen atoms are ionised, leaving fewer atoms in the right state to produce Balmer lines.

```{figure} figures/BoltSaha.jpg
:name: figboltsaha
:align: center
:alt: The behaviour of hydrogen atoms at different temperatures
```

The balance between excitation and ionisation is illustrated in figure [5](#figboltsaha). At low temperatures the electrons are stuck in the $n=1$ energy level and hence cannot create Balmer lines, while at high temperatures the hydrogen atoms are ionised and hence there is no electron available to generate Balmer lines, leaving a sweet spot around 9500 K where conditions are just right to make very strong Balmer absorption lines.

Just as we did for electron excitation above, we can apply statistical physics to the process of ionisation to derive the **Saha equation**

$$
\frac{N^{I+1}}{N^I} = \frac{2}{N_e} \frac{Z^{I+1}}{Z^I} \left( \frac{2\pi m_e kT}{h^2} \right)^{3/2} e^{-E_I/kT}.
$$

Since the derivation of this equation is beyond us, at least we can examine it to see if it makes intuitive sense. The Saha equation is proportional to $e^{-E_I/kT}$; we should now expect this from our familiarity with statistical physics. The electron density $N_e$ also enters the equation. This is not too surprising. Ionisation involves the creation of a free electron. The more free electrons that are present, the more likely an ionised atom is to capture an electron. Therefore the amount of ionisation should decrease as the electron density increases. This is what we see in the Saha equation. The term $Z_I$ also appears in the Saha equation. This is a quantity known as the **partition function**. It represents a weighted sum of the number of ways a species can arrange its electrons with the same energy, with more energetic (and hence less likely) configurations receiving less weight. One very important point to keep in mind; all of these results in statistical physics assume thermal equilibrium. The Saha equation, like the Boltzmann equation, is only strictly valid for systems in thermal equilibrium.

Note that there is no need for you to remember the Saha equation or calculate anything from it, but you should be aware of how changing the physical conditions will affect this balance (i.e. increasing the temperature will lead to a higher ionisation fraction).

```{figure} figures/BoltSaha2.jpg
:name: figboltsaha2
:align: center
:alt: The fraction of hydrogen atoms with electrons in the n=2 energy level as a function of temperature
```

If we combine the Saha and Boltzmann equations, we can calculate the number of electrons in the $n=2$ level of hydrogen as a function of temperature. The results are shown in figure [5](#figboltsaha2). The number of electrons in the $n=2$ level peaks around 9900 K. This is in reasonable agreement with the temperature of A0 stars (around 9500 K), where the Balmer line strength peaks.

## A physical interpretation of the Harvard sequence

Finally, we are in a position to understand the Harvard spectral sequence as a sequence in **temperature**. The line strengths of species vary along the sequence due to the interplay of electron **excitation** and **ionisation**.

- **Balmer lines of hydrogen** - at low temperatures (spectral types K to A) the excitation effect dominates and line strength rises as the population of the $n=2$ energy level rises. However, at high temperatures (spectral types A to O) the ionisation of hydrogen increases and the Balmer line strength drops.

- **Metal lines** - at low temperatures (spectral types M to G), lines from neutral metals dominate, but neutral metal line strengths (e.g. Ca I, Fe I) decrease from K to G as the gas becomes ionised. From spectral types G to A the lines from singly ionised metals (e.g Mg II, Si II) become more prominent as the temperature rises and ionisation increases but eventually the gas becomes even more highly ionised and these lines also decrease in strength between spectral types A and B. Some metals (i.e Fe and Ca) have quite low ionisation energies and Ca II lines are strong between G and M-type stars.

- **Molecular bands** - the M stars are dominated by molecular bands, especially those from titanium oxide (TiO) and vanadium oxide (VO). The generally become weaker as the temperature increases because those molecules are **dissociated** to form atoms of Ti, V and O. Like excitation and ionisation, dissociation can also occur due to collisions or the absorption of photons.

Based on this information we now know that

- **O** type stars have temperatures $>$ 30,000 K
- **B** type stars have temperatures between 10,000 K and 30,000 K
- **A** type stars have temperatures between 7,500 K and 10,000 K
- **F** type stars have temperatures between 6,000 K and 7,500 K
- **G** type stars have temperatures between 5,000 K and 6,000 K
- **K** type stars have temperatures between 4,000 K and 5,000 K
- **M** type stars have temperatures $<$ 4,000 K

### Stellar temperatures re-visited

The Saha and Boltzmann equations give us two more ways of measuring the temperature of the stellar photosphere. Remember, the photospheric temperature can be derived from the peak of the continuum spectra (the Wien temperature), or from measurements of the flux at two wavelengths (the colour temperature), or from the bolometric luminosity and distance (the effective temperature).

Measurements of line strengths give us two more ways of measuring the photospheric temperature. The **excitation temperature** is measured from the Boltzmann equation, after using the relative line strengths to measure the population of electrons in different excited strengths. The **ionisation temperature** is measured from the relative populations in different ionisation stages (for example He I and He II), using the Saha equation:

| Method | Temperature of surface of the Sun |
|--------|-----------------------------------|
| Colour temperature | 5640 K |
| Wien temperature   | 6200 K |
| Effective temperature | 5772 K |
| Excitation temperature | 5600 K |
| Ionisation temperature | 6200 K |

The table above shows the temperature of the Sun’s photosphere, measured using some of these techniques. The temperature measurements do not agree with each other, which by now should come as no surprise to you. All of these temperature estimates are only approximate, because they all assume the Sun’s photosphere is in perfect **thermal equilibrium**, which is not true!

## Luminosity classes

While the ionisation balance is primarily driven by temperature, we saw that the electron density ($N_e$) was an important part of the Saha equation, or in other words, the pressure ($P_e = N_ekT$). Pressure has a secondary effect on the spectra of stars. This means that stars with the same spectral type can look slightly different if the pressure in their atmospheres are different.

**Higher pressure leads to broadening of spectral lines**. This is because higher pressure leads to more frequent collisions between atoms, which perturbs their energy levels, leading to a larger spread in wavelengths of light that they can absorb - hence broader spectral lines.

The pressure in the atmosphere of a star is primarily set by the gravitational potential. If gravity is larger, the atmosphere will be compressed and the pressure will rise. The gravitational potential (g - also known as the "surface gravity") is related to the mass ($M$) and radius ($R$) of the star:

$$
g = \frac{GM}{R^2}
$$

Where $G$ is the gravitational constant ($6.67 \times 10^{-11}$ m$^3$ kg$^{−1}$ s$^{−2}$). This means that the spectrum of a star tells us something about its size!

Modern spectral classification factors this in by assigning a star both a spectral class and a **luminosity class**, this is known as the Morgan, Keenan & Kellman scheme (MK scheme):

| Luminosity class | Type of star | Pressure/gravity |
|------------------|--------------|------------------|
| I                | Supergiant   | Extremely low    |
| II               | Bright giant | Very low         |
| III              | Giant        | low              |
| IV               | Subgiant     | low              |
| V                | Dwarf (main sequence) | High    |

Note that class I is often separated into Ia (lowest gravity) and Ib (slightly higher gravity). Using the MK scheme **the Sun is a G2V star** - i.e. it has a spectral class of G2 and a luminosity class of V (it is a dwarf star).

A star with a classification of G2I will have the same temperature as the Sun, but will have a much lower gravity (larger radius - supergiant star). The spectrum of this star will look similar to the Sun, but with narrower spectral lines. A star with a classification of K2V will have a lower temperature than the Sun, but a similar gravity (a dwarf star). The lines in the spectrum of this star will have a similar broadness to the Sun’s, but there will be different lines present (hydrogen lines will be much weaker, neutral metal lines will be stronger).

## Abundances from line strengths

Once the line strength variations due to temperature have been accounted for, it turns out we **can** see line strength variations caused by differences in the abundances of elements in the stellar photosphere. It was found that differences in the abundances of main sequence stars of the same population were very small. By the far the most abundant element in the photospheres of almost all stars is hydrogen. In the 1920s <a href="https://physicsworld.com/a/cecilia-payne-gaposchkin-the-woman-who-found-hydrogen-in-the-stars/" target="_blank"> Cecilia Payne</a> (later Payne-Gaposchkin) first established that stars were primarily composed of hydrogen in her PhD thesis, described by Otto Struve as “undoubtedly the most brilliant PhD thesis ever written in astronomy”. The solar abundances by mass are detailed in this table:

| Element | Solar abundance |
|---------|-----------------|
| H       | 73.4 %          |
| He      | 24.9 %          |
| C       | 0.29 %          |
| N       | 0.10 %          |
| O       | 0.77 %          |
| Fe      | 0.16 %          |

There is no need to remember the exact values in this table, but you should know that the Sun is primarily composed of hydrogen, with helium the next most abundant element and everything else making up a tiny fraction.

### Stellar populations

In general the abundances of elements do not change much from star to star, however there **are** differences. In particular, there are two distinct populations of stars in our Galaxy. **Population I stars** like the Sun are rich in metals (it might not seem like it from the table above, but the Sun is quite a metal rich star!). But there are other stars in our Galaxy, known as **Population II stars**, which have far fewer metals in their photospheres (up to a million times lower iron abundance that the Sun). 

As we will see later in the module, metals are produced by the death of stars, so over time the universe becomes richer in metals and newer generations of stars have higher metal abundances (known as **metallicity**). This means that population II stars are older than population I stars. So the metal abundance of a star is a very rough proxy for its age.

Right at the end of the module we will see that the Universe started with a composition of almost pure hydrogen and helium, meaning that the first (or "primordial") generation of stars to form in the universe, known as **Population III stars**, were metal free. Although we have never directly observed one of these stars, there are hints of their existence in the latest JWST observations of very distant galaxies.

## Summary

- Trends in absorption line strength across the Harvard spectral classification sequence are understood as primarily a **temperature** sequence, due to the effects of excitation, ionisation and molecular dissociation

- We can determine the ratio of atoms with electrons in different excitation states using the Boltzmann equation: 

$$
\log \frac{N(E_2)}{N(E_1)} = \log \frac{g_2}{g_1} -\frac{5040}{T} (E_2-E_1)
$$

- The Boltzmann equation shows that at low temperature there is not enough energy available to allow electrons in hydrogen atoms to jump between energy levels and hence the Balmer lines weaken and eventually disappear at very low temperature

- We can determine the ratio of atoms with different ionisation states using the Saha equation (no need to remember the equation itself)

- The Saha equation tells us that as the temperature increases more hydrogen atoms become ionised and therefore unable to produce Balmer lines

- The same trends apply to all other species. The temperatures where the peak line strength occurs for each species is different, but in general it is lower for heavier elements and higher for larger ionisation states

- Molecules can form in the atmospheres of the very coolest stars, but these are dissociated at higher temperatures and so these features disappear from the spectra of stars hotter than M type

- Absorption lines give two more temperature estimates; ionisation and excitation temperatures

- Pressure (hence gravity) also affects the spectra of stars. Higher pressure/gravity causes atoms to interact more often and perturbs their energy levels, leading to broader spectral lines

- The pressure/gravity of a star is indicated by its luminosity class (from lowest to highest: I, II, III, IV, V). In this classification scheme, the Sun is a G2V star

- After accounting for the effects of temperature, elemental abundances can be measured from the strengths of spectral lines

- Cecilia Payne-Gaposchkin showed that stars are mostly made of hydrogen ($\sim$73%) and helium ($\sim$25%), with all other elements contributing 1-2%

- Stars with similar amount of metals to the Sun are known as population I stars. Older, more metal-poor stars are population II stars. The first generation of metal-free stars are population III stars
