# Lecture 7: Thermal continuum radiation 2
 
In this lecture we will look at the impact of interstellar gas and dust on starlight. We will also see how we can use the Planck function to calculate the bolometric fluxes and luminosities of blackbodies and relate this to the magnitudes of stars. Finally, we will briefly look at some other (non-thermal) continuum radiation sources

## Interstellar dust

We’ve seen how to calculate the colours of stars and how this relates to their temperatures. However, there is one complication that we’ve yet to account for, which is interstellar dust. The space between stars is not completely empty, but is comprised of tenuous amounts of gas and dust, known as the **interstellar medium** or ISM for short. Around 1% of the ISM is dust (the other 99% is gas - mostly H and He). These are extremely small (sub-micron) sized particles that can be made of carbon compounds, silicates or metals (usually iron).

Interstellar dust will absorb  and scatter the light of background stars as it passes through the ISM. Because of the small sizes of these particles they will preferentially affect light at shorter wavelengths, changing the colours of stars. The ISM is extremely tenuous, so this has little effect at small distances, but the cumulative effect can add up for far away objects (where their light has had to pass through more ISM to reach Earth).

So interstellar dust will have two main effects on the light that pass through the ISM:
- It will absorb light, making object seem fainter than they truly are - **extinction**
- It will preferentially absorb light at shorter wavelengths, making objects look redder than they truly are - **reddening**

It is really important to account for these effects if we want to understand astronomical objects correctly and measure their properties accurately.

### Reddening

If the intrinsic (i.e. true) colour of a star is $(B-V)_0$ and the observed colour of the star is $B-V$, then the difference, i.e. the reddening, also known as the colour excess, $E(B-V)$ is:

$$
E(B-V) = (B-V) - (B-V)_0
$$

This value will increase the further away we look, but there are also regions of the galaxy where there are larger concentrations of dust, meaning that reddening is also highly directional. Extreme amounts of reddening can make a very hot (blue) star appear very red (cool), so not correcting for it can mean completely misunderstanding the properties of a star.

Reddening is also strongly dependent on the bands being used. For example, $E(J-H)$ is significantly smaller than $E(B-V)$ for the same source because the $J$ (1.2 microns) and $H$ (1.7 microns) bands are in the infrared.

### Extinction

Extinction ($A_X$, where $X$ is the band) will make an object look fainter. In other words it will *increase* the apparent magnitude of a star (i.e. $A_X = m_\mathrm{X,observed} - m_\mathrm{X,intrinsic}$):

$$
m_X = M_X + 5 \log_{10} \left( \frac{d}{10} \right) + A_X
$$

This will be different in every band and will depend of the location of the object. However, it should hopefully be clear that reddening and extinction are not independent of each other. The exact relationship depends on the properties of the dust, but for the standard type of dust seen in the Milky Way:

$$
A_V = 3.1 \times E(B-V)
$$

Again, this number will be different in every band. However, this general relationship will be true for any star in our Galaxy (i.e. it will not depend on the location or distance of the star). Extinction and reddening are the main reason why observations of very dusty regions of the galaxy are performed at infrared wavelengths 

> **Question**: Two stars are located next to each other in our Galaxy. Star A has the same temperature as Vega and has a measured colour of $B-V=0.5$ mag. Star B has apparent magnitudes of $B=20.0$ mag and $V=17.5$ mag. Both stars are located 750 pc away.
>
> 1. What is the colour excess, $E(B-V)$, of these stars?
>
> Star A has same temperature as Vega so $(B-V)_0 = 0.0$, hence:
>
> $$ E(B-V) = (B-V) - (B-V)_0 = 0.5 - 0.0 = 0.5\,\mathrm{mag} $$
>
> 2. What is the true $B-V$ colour of star B?
>
> $$ (B-V)_0 = B - V - E(B-V) = 20.0 - 17.5 - 0.5 = 2.0\,\mathrm{mag} $$
>
> 3. What is the $V$ band extinction, $A_V$, to these stars?
>
> $$A_V = 3.1 \times E(B-V) = 3.1 \times 0.5 = 1.6\,\mathrm{mag}$$
>
> 4. What is the absolute $V$ band magnitude of star B?
>
> $$ \begin{eqnarray}
M_V & = & m_V - 5 \log_{10} \left( \frac{d}{10} \right) - A_V \\
 & = & 17.5 - 5 \log_{10} \left( \frac{750}{10} \right) - 1.6 = 6.6\,\mathrm{mag}
 \end{eqnarray} $$
>
> 5. If we didn’t account for the extinction, what distance would we have predicted for these stars?
>
> Ignoring $A_V$:
>
> $$ \begin{eqnarray}
m_V - M_V & = & 5 \log_{10} \left( \frac{d}{10} \right) \\
17.5 - 6.6 & = & 5 \log_{10} \left( \frac{d}{10} \right) \\
d & = & 1510\,\mathrm{pc}
 \end{eqnarray} $$
>
> Double the true distance!

## The Stefan-Boltzmann Law

So far we have focused on monochromatic fluxes. But often we want to know the total energy emitted by a star (across all wavelengths/frequencies), i.e. the bolometric surface flux. To find this, we need to integrate the Planck curve over all frequencies (I’m going to use frequency here, rather than wavelength, because it makes the integration a bit easier). So, the bolometric surface flux is given by:

$$
B(T) = \int_0^\infty B_{\nu}(T) d{\nu} = \int_0^\infty  \frac{2h\pi {\nu}^3}{c^2} \frac{1} {\exp(h\nu/kT) - 1} d{\nu}
$$

This is quite a hard integral, although it’s a **lot** easier than the derivation of Wien’s Law! This is also something that I would expect you to be able to do (i.e. you could be examined on this).

We'll start by making it look a bit simpler by substituting $x = \frac{h \nu}{k T}$, so $\nu = \frac{x k T}{h}$ and $d \nu = \frac{kT}{h} dx$:

$$
B(T)  = \int_0^\infty \frac{2\pi h}{c^2} \left( \frac{xkT}{h} \right)^3 \frac{1}{e^x - 1} \frac{kT}{h} dx
$$

If we tidy a few terms up, and take all the constant terms outside the integral, we get

$$
B(T)  = \frac{2\pi k^4 T^4}{h^3 c^2}  \int_0^\infty   \frac{x^3}{e^x - 1}  dx.
$$

The integral $\int_0^\infty   \frac{x^3}{e^x - 1}  dx$ is not trivial, but fortunately it can be looked up in a table of standard integrals. It’s value is simply a constant:

$$
\int_0^\infty   \frac{x^3}{e^x - 1}  dx = \frac{\pi^4}{15}
$$

which we can substitute to get the **Stefan-Boltzmann equation**:

$$
B(T) = \frac{2k^4 \pi^5}{15 h^3 c^2}\, T^4 \,\mathrm{W}\,\mathrm{m}^{-2}.
$$

This equation shows us that the bolometric surface flux of a black body is proportional to its temperature to the fourth power. You can also see that everything else in this equation is just constants. These are combined together and called the **Stefan-Boltzmann constant** ($\sigma = 5.67 \times 10^{-8}$ W m$^{-2}$ K$^{-4}$) to give a simplified version of this equation:

$$
B(T) = \sigma T^4 \,\mathrm{W}\,\mathrm{m}^{-2}
$$

### Bolometric luminosities of blackbodies

The Stefan-Boltzmann law gives the bolometric **surface** flux from the black body. In other words, it is the total energy emitted at all frequencies, per second and per unit area of the black bodies surface. To find the total energy emitted per second from the black body, we need to multiply by the **surface area** of the black body, so

$$
L_\mathrm{Bol} = 4\pi R^2\, \sigma T^4
$$

where $R$ is the radius of the object and $L_\mathrm{Bol}$ is measured in Watts.

For example, plugging in the values for the Sun we find:

$$
L_\mathrm{Bol} = 4 \times 3.14 \times (6.96 \times 10^8)^2 \times (5.67 \times 10^{-8}) \times 5772^4 = 3.83 \times 10^{26}\,\mathrm{W} = 1 L_\odot
$$

In fact, if we work in solar units then the Stefan-Boltzmann law simplifies even further:

$$
\frac{L}{L_\odot} = \left( \frac{R}{R_\odot} \right)^2 \left( \frac{T}{T_\odot} \right)^4 
$$

where $T_\odot = 5772$ K. So for example, the star Betelgeuse has a radius of $700 R_\odot$ and a temperature of 3779 K, so its luminosity is:

$$
L = 700^2 \times \left( \frac{3779}{5772} \right)^4 L_\odot = 90,000 L_\odot
$$

The star Sirius B has a radius of just $0.008 R_\odot$, but a temperature of 25,000K, so its luminosity is:

$$
L = 0.008^2 \times \left( \frac{25000}{5772} \right)^4 L_\odot = 0.02 L_\odot
$$

These examples show that in general **hotter and larger stars are more luminous**. But hot stars can be faint if they have small radii and cool stars can be luminous if they have large radii.

Note that because stars are mostly in thermal equilibrium the numbers we’ve just calculated must be the same as the amount of energy that they are generating internally every second. Later in the semester we will use this fact to understand the nuclear fusion taking place inside stars!

### Bolometric fluxes of blackbodies

We can use the Stefan-Boltzmann law to calculate the bolometric flux from a blackbody as well (here we mean the measured flux of the star at Earth, not the surface flux of the star). Recall the inverse square law:

$$
F = \frac{L}{4 \pi d^2}
$$

Combining this with:

$$
L_\mathrm{Bol} = 4 \pi R^2 \sigma T^4
$$

Gives:

$$
F_\mathrm{Bol} = \left( \frac{R}{d} \right)^2 \sigma T^4\,\mathrm{W}\,\mathrm{m}^{-2}
$$

Which is the total energy received on Earth from a star per second. For example, during the day we receive:

$$
\left( \frac{R_\odot}{1\,\mathrm{au}} \right)^2 \sigma T_\odot^4 = \left( \frac{6.96 \times 10^8}{1.50 \times 10^{11}} \right)^2 \times (5.67 \times 10^{-8}) \times 5772^4 = 1355\,\mathrm{W}\,\mathrm{m}^{-2}
$$

From the Sun. In reality the atmosphere reduces this to $\sim$1000 W m$^{-2}$ at sea level and this will also depend on the time of day (since the Sun’s light will travel through different amounts of atmosphere).


## Effective Temperatures and Bolometric Corrections

### Effective Temperatures

The bolometric flux equation gives us a way to measure the temperature of a star, provided we know its radius, distance and bolometric flux. We can get distances using parallax (if available) and we can estimate the bolometric flux by measuring the monochromatic flux at as many different wavelengths as possible and integrating over them. Recall that we can measure the radius of a star if we know its angular diameter ($\alpha$):

$$
\alpha \approx \frac{2R}{d}
$$

If we substitute this into the bolometric flux equation we get:

$$
F_\mathrm{Bol} = \left( \frac{\alpha}{2} \right)^2 \sigma T^4
$$

The advantage here is that we don’t need the radius or the distance, just the angular diameter of the star. However, we saw that in practice making this measurement was extremely challenging

There is a method that allows us to measure the angular size of star to a precision far better than the seeing or even the diffraction limit of a single telescope - **interferometry**. By simultaneously combining the light from multiple telescopes widely separated from each other you can effectively boost the diffraction limit. The further apart the telescopes, the smaller the angle you can measure. The exact details of interferometry are beyond this module, but just be aware that we can actually measure the angular diameters for many of the closest stars using this technique. Indeed, the angular diameter of Betelgeuse (42 milli-arcsec) was measured in 1920 using this technique.

Combining the angular diameter with the bolometric flux then gives us the temperature of a star. Temperatures measured using this technique are known as **effective temperatures**. It is the surface temperature a star would have if it radiated as a perfect black body. Like colour temperatures or temperatures from Wien’s law, effective temperatures are only an approximation, since stars are not perfect black bodies. Towards the end of this semester we’ll see a much easier method to directly measure the radii and hence temperatures of stars (eclipsing binaries).

### Bolometric Corrections

```{figure} figures/bc_rel.png
:name: figbcorr
:align: center
:alt: Plot of bolometric correction versus temperature
```

We’ve gone from monochromatic to bolometric flux and luminosity. Is there an equivalent for magnitudes?

Yes! The bolometric magnitude of a star is effectively the magnitude a star would have if we observed it without any filter using a detector that could collect light of every wavelength/frequency. This will obviously be different to the monochromatic magnitude of a star, but we can relate the two:

$$
M_\mathrm{Bol} = M_V + BC
$$

Where we have introduced a bolometric correction ($BC$). This is a temperature-sensitive function, which will be small for stars that emit most of their light in the visible (e.g. $BC = -0.08$ mag for the Sun), but much larger for very hot/cool stars that emit most of their light at ultraviolet/infrared wavelengths (see figure [1](#figbcorr) for the actual values of $BC$). $M_\mathrm{Bol}$ gives us a much better idea of the true energy output of a star compared to monochromatic magnitudes (e.g. $M_V$).

Bolometric corrections also allow us to convert from a monochromatic magnitude (easy to measure) to a bolometric one (harder to measure but potentially more useful) and then to luminosity by using the Sun as a reference point:

$$
M_\mathrm{Bol} = -2.5 \log_{10} \left( \frac{L_\mathrm{Bol}}{L_\odot} \right) + 4.74
$$

Where the +4.74 comes from the absolute bolometric magnitude of the Sun ($M_\mathrm{Bol,\odot} = 4.74$).

## Other continuum emission mechanisms

```{figure} figures/continuum_sources.png
:name: figbcsource
:align: center
:alt: Plot comparing black body, synchrotron and Bremsstrahlung spectra
```

The thermal radiation emitted by hot objects is a **continuum** emission mechanism. By that we mean that the light emitted is spread out over a broad range of wavelengths, and has no sharp features in its spectrum. It is not the only continuum emission mechanism encountered in astrophysics, and for completeness I’ll briefly mention some of the other mechanisms here.

### Synchrotron radiation

Synchrotron radiation is emitted by electrons which move at close to the speed of light, in the presence of strong magnetic fields. The electrons feel a force from the magnetic fields, which result in them spiralling around the field lines. Put another way, the electrons feel an acceleration from the magnetic field, and since all accelerated charges emit radiation, light is emitted from the electrons. Synchrotron radiation is emitted from regions where there are both fast moving electrons, and strong magnetic fields.

Synchrotron radiation has a characteristic power-law spectrum, given by

$$
F_\nu \propto \nu^{-n}
$$

where $n \sim 0.5–1.5$, see figure [2](#figbcsource). This means that most of the light emitted as synchrotron radiation is emitted at low frequencies (long wavelengths). Synchrotron radiation is a source of **radio waves**, with wavelengths longer than a cm or so.

### Bremsstrahlung

Bremsstrahlung or **braking radiation** is emitted from ionised gasses. As the electrons move past the protons, they feel an electric force, which decelerates them. Once, again, accelerated charged particles emit radiation, so the electrons emit light as they are braked. For the gas to be ionised it must be very hot, so that there is enough energy to free the electrons from atoms. It is not surprising that bremsstrahlung is mostly emitted at high frequencies. In fact, the spectrum from bremsstrahlung is flat; the amount of flux emitted is independent of wavelength. Below some cutoff wavelength, however, the flux is proportional to the square of the frequency, so very little light is emitted at low frequencies (again, see figure [2](#figbcsource)). The cutoff frequency is high; bremsstrahlung is a good source of **X-rays**.

Figure  [2](#figbcsource) also illustrate the point that the different continuum emission mechanisms produce light at very different wavelengths. As a result, the appearance of an astrophysical object can change drastically with wavelength. In the optical, we see thermal radiation from hot objects, like stars. The infrared is also dominated by thermal emission, but from cooler objects, like dust. At radio wavelengths, if an object has a strong magnetic field and can produce very fast moving electrons, we will see synchrotron radiation from those electrons. In the X-rays, we might see bremsstrahlung from hot gas, at least so long as there is sufficient ionised gas!

## Summary

- Interstellar dust makes background objects appear fainter (**extinction**) and redder (**reddening**). We need to correct for these effects when converting from apparent to absolute magnitudes:

$$
m_X = M_X + 5 \log_{10} \left( \frac{d}{10} \right) + A_X
$$

Or when calculating the colours of astronomical objects:

$$
E(B-V) = (B-V) - (B-V)_0
$$

- By integrating the Planck function we derive the Stefan-Boltzmann equation, which we can use to calculate the bolometric surface flux of a black body:

$$
B(T) = \sigma T^4\,\mathrm{W}\,\mathrm{m}^{-2}
$$

Where $\sigma = 5.67 x 10^{-8}$ W m$^{-2}$ K$^{-4}$, the Stefan-Boltzmann constant.

- We can convert this to a bolometric luminosity:

$$
L_\mathrm{Bol} = 4 \pi R^2 \sigma T^4
$$

- Which can be simplified by working in solar units:

$$
\frac{L}{L_\odot} = \left( \frac{R}{R_\odot} \right)^2 \left( \frac{T}{T_\odot} \right)^4 
$$

Where $T_\odot$ = 5,772 K.

- We can also use the Stefan-Boltzmann equation to calculate the bolometric fluxes of stars:

$$
F_\mathrm{Bol} = \left( \frac{R}{d} \right)^2 \sigma T^4\,\mathrm{W}\,\mathrm{m}^{-2}
$$

- Bolometric fluxes can be measured from Earth and if we can also know the distance and radius then we can use this equation to calculate the **effective temperature** of a star

- We can convert from monochromatic magnitudes to bolometric magnitudes using a bolometric correction ($BC$):

$$
M_\mathrm{Bol} = M_V + BC
$$

Which will be small for stars that emit most of their light at visual wavelengths, but will be larger for very hot or very cool stars

- Bolometric magnitude is related to luminosity via:

$$
M_\mathrm{Bol} = -2.5 \log_{10} \left( \frac{L_\mathrm{Bol}}{L_\odot} \right) + 4.74
$$

- There are other types of continuum emission mechanisms apart from thermal radiation. These include:
    - **Synchrotron radiation**. Caused by fast moving electrons in a strong magnetic field. Strongest at low frequencies / long wavelengths
    - **Bremsstrahlung**. Caused by fast moving electrons in an ionised gas. Strongest at high frequencies / short wavelengths
