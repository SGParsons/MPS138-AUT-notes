# Lecture 3: The brightness of stars
 
In this lecture we will look at how we measure the brightness of astronomical objects, both how bright they appear to be in the night's sky and how intrinsically bright they are. We will also see what effect the Earth's atmosphere has on starlight

## Measuring light - Brightness

The most basic thing we can measure about the light from an astrophysical object is it’s quantity. How much light is emitted from a star. To do this usefully we need to define some quantities. The first is the **monochromatic flux**. This is the energy falling on a unit area, per unit time, at a given frequency. Actually, we need to be careful how we state that last part, ''at a given frequency''. In the same way that no light falls on a single point, because a point has no area, no light is emitted at a single frequency. Instead, we should properly ask how much light is emitted in a infinitesimally small range of frequency, $d\nu$. Suppose we have a perfect telescope, which detects all the light that falls on it. The collecting area of this telescope is $\Delta A$. Suppose we tune that telescope so it is only sensitive to light over a frequency range $\Delta \nu$, and collect light for a time interval of $\Delta t$. We detect an amount of energy given by $\Delta E$. The amount of energy detected per unit time, area and frequency is then given by $\frac{\Delta E}{\Delta t \Delta A \Delta \nu}$. To find the monochromatic flux, we must let all these intervals become infinitesimally small. In other words, the monochromatic flux is given by:

$$
\begin{split}F_{\nu} = \lim_{\substack{
	\Delta A \to 0 \\
 	\Delta\nu \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta A\, \Delta\nu}.\end{split}
$$

Alternatively, we can measure the monochromatic flux over a tiny wavelength range, $\Delta \lambda$, instead:

$$
\begin{split}F_{\lambda} = \lim_{\substack{
	\Delta A \to 0 \\
 	\Delta\lambda \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta A\, \Delta\lambda}.\end{split}
$$

$F_{\nu}$ has units of J s$^{-1}$ m$^{-2}$ Hz$^{-1}$ = W m$^{-2}$ Hz$^{-1}$. What about $F_{\lambda}$? Things get a little tricky here, since using SI units gives J s$^{-1}$ m$^{-2}$ m$^{-1}$ = W m$^{-2}$ m$^{-1}$! However, 1 m of wavelength is huge (at least at optical wavelengths). So it's better to use units that match the wavelength of light you're interested in, i.e.: W m$^{-2}$ nm$^{-1}$. In this case we need to make sure that $\Delta \lambda$ is measured in nm. We'll see some worked examples in the next lecture that should make this clearer.

As well as the monochromatic flux, which measures the amount of light as a function of wavelength, we may want to know the amount of light across all wavelengths. This quantity is known as the **bolometric flux** and is given by:

$$
F_\mathrm{Bol} = \int_0^\infty F_{\nu}\,d\nu = \int_0^\infty F_{\lambda}\,d\lambda.
$$

Since we are integrating across all frequencies/wavelengths, the units of $F_\mathrm{Bol}$ will be W m$^{-2}$.

### Monochromatic flux in more detail

$F_{\nu}$ and $F_{\lambda}$ are clearly related, but how exactly? Over a small frequency range $d\nu$, what is the total energy received per unit area and time? It is an amount equal to $F_{\nu} d\nu$. Clearly, this amount of energy doesn’t change, whether we measure the monochromatic flux in wavelength or frequency units, since we are measuring it over an infinitesimally small range. Using this fact, we can write

$$
F_{\nu} d\nu = F_{\lambda} d\lambda
$$

where $d \lambda$ is the small wavelength range that corresponds to the frequency range $d \nu$. We also know from the wave equation that $\nu = c / \lambda$. So differentiating the wave equation we get:

$$
\frac{d \nu}{d \lambda} = - \frac{c}{\lambda^2}
$$

Since we only care about the size of these wavelength/frequency ranges and not their direction, we take the modulus of this:

$$
| d \lambda | = \frac{\lambda^2}{c} | d \nu |
$$

Substituting this into our earlier equation gives:

$$
F_{\nu} d\nu = F_{\lambda} \frac{\lambda^2}{c} d \nu
$$

The $d \nu$ terms cancel out on either side, leaving us with:

$$
F_{\nu} = F_{\lambda} \frac{\lambda^2}{c}
$$

## Luminosity

Both the monochromatic and bolometric fluxes tell us about how bright the source appears from here on Earth. What we would often like to be able to measure is the total energy emitted by the source (in all directions). This is known as the **luminosity** and is a fundamental property of the source. The monochromatic luminosity is defined as the energy emitted by the source in unit time, per unit frequency/wavelength, i.e.

$$
\begin{split}L_{\nu} = \lim_{\substack{
 	\Delta\nu \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta\nu}\end{split}
$$

Or in wavelength units:

$$
\begin{split}L_{\lambda} = \lim_{\substack{
 	\Delta\nu \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta\lambda}\end{split}
$$

The units $L_{\nu}$ are W Hz$^{-1}$ and for $L_{\lambda}$ it is W nm$^{-1}$ (or whatever the most appropriate wavelength unit is). Just as flux has a monochromatic and bolometric definition, we can also define the bolometric luminosity, which is the total energy emitted by the source per unit time, at all frequencies/wavelengths,

$$
L_\mathrm{Bol} = \int_0^\infty L_{\nu}\,d\nu = \int_0^\infty L_{\lambda}\,d\lambda.
$$

$L_\mathrm{Bol}$ has units of W and is the total energy output of the source.

## Inverse Square Law

```{figure} figures/inverse_square_law.png
:name: figinvsq
:align: center
:alt: Image of a star in the centre of a sphere of radius "d"
```

How are the luminosity and flux related? Consider a sphere at a distance $d$ from the source (shown in figure [1](#figinvsq)). Assuming the source is isotropic, the energy from the source is evenly spread over the surface of sphere of radius $d$; the energy is spread over an area $4 \pi d^2$. The total amount of energy emitted per unit time is the bolometric luminosity, $L_\mathrm{Bol}$. Therefore, the total energy arriving at the sphere, per unit time and per unit area (the bolometric **flux**) is given by the inverse square law

$$
F_\mathrm{Bol} = \frac{L_\mathrm{Bol}}{4\pi d^2}.
$$

The same relationship is true for monochromatic fluxes ($F_\nu$, $F_\lambda$) and luminosities ($L_\nu$, $L_\lambda$)

> **Question**: During the day the Earth receives a bolometric flux of $1.4 \times 10^3$ W m$^{-2}$ from the Sun. What is the bolometric luminosity of the Sun?
>
> $$
  F_\mathrm{Bol} = \frac{L_\mathrm{Bol}}{4\pi d^2} \rightarrow L_\mathrm{Bol} = 4 \pi d^2 F_\mathrm{Bol}
  $$
>
> Earth-Sun distance is 1 au = $1.5 \times 10^{11}$ m so:
>
> $$
  L_\mathrm{Bol} = 4 \pi d^2 F_\mathrm{Bol} = 4 \times 3.14 \times (1.5 \times 10^{11})^2 \times (1.4 \times 10^3) = 4 \times 10^{26}\,\mathrm{W} = L_\odot
  $$
>

## The Earth's atmosphere

```{figure} figures/atmos.png
:name: figatmos
:align: center
:alt: A plot showing the transmission of Earth's atmosphere as a function of wavelength.
```

The flux from a star decreases the further away it is. But the Earth’s atmosphere can also block and scatter light. This is a problem, since most astronomy is done from the surface of the Earth. Earth’s atmosphere blocks light of many wavelengths from reaching the surface, particularly short wavelengths (see figure [2](#figatmos)), and also absorbs light at other wavelength (we’ll return to this in a few weeks time). Since the shortest wavelength light (e.g. $\gamma$-rays, X-rays, UV) are all blocked by the atmosphere, in order to observe the stars at these wavelengths we have to go to space.

Stars also 'twinkle'. This is a change in the apparent position and brightness of the star due to turbulence in the Earth’s atmosphere.  This effect is known as **seeing** and results in stars appearing extended and 'smeared' to a telescope. Seeing is measured in arcseconds and the best sites have seeing of 0.5-1$''$. The best we’ve measured from the roof of the Hicks building is  around $2''$. This needs to be accounted for when calculating accurate fluxes from astronomical images (although exactly how this is done is beyond this module).

Given the diffraction limit of a 10 cm telescope is around $1''$, the angular resolution of ground-based telescopes is generally limited by seeing and not the diffraction limit. Large modern telescopes use adaptive optics which use lasers to monitor the atmosphere and then correct for the turbulence in order to overcome seeing and reach the diffraction limit. From the ground the best solution is to put big telescopes as high as possible in as dry a place as possible (Mauna Kea on Hawaii at 4000 m; VLT in the Atacama desert at 2500 m), since this will limit the amount of atmospheric turbulence.

## Summary

- Monochromatic flux is the energy falling on a unit area, per unit time, at a given frequency (or wavelength):

$$
\begin{split}F_{\nu} = \lim_{\substack{
	\Delta A \to 0 \\
 	\Delta\nu \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta A\, \Delta\nu}\end{split}
$$

$$
\begin{split}F_{\lambda} = \lim_{\substack{
	\Delta A \to 0 \\
 	\Delta\lambda \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta A\, \Delta\lambda}\end{split}
$$

- $F_\nu$ and $F_\lambda$ are not the same! But they are related:

$$
F_{\nu} = F_{\lambda} \frac{\lambda^2}{c}
$$
- If we integrate across all frequencies/wavelengths then we have the bolometric flux (essentially a measure of the total energy received from that star here on Earth):

$$
F_\mathrm{Bol} = \int_0^\infty F_{\nu}\,d\nu = \int_0^\infty F_{\lambda}\,d\lambda
$$

- The luminosity of a star tells us about the total output from the star (it is a fundamental property of a star) and can also be monochromatic or bolometric:

$$
\begin{split}L_{\nu} = \lim_{\substack{
 	\Delta\nu \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta\nu}\end{split}
$$

$$
\begin{split}L_{\lambda} = \lim_{\substack{
 	\Delta\nu \to 0 \\ 
	\Delta t \to 0}} \frac{\Delta E}{\Delta t\, \Delta\lambda}\end{split}
$$

$$
L_\mathrm{Bol} = \int_0^\infty L_{\nu}\,d\nu = \int_0^\infty L_{\lambda}\,d\lambda.
$$

- Flux and luminosity (monochromatic and bolometric) are related to each other via the inverse square law:

$$
F = \frac{L}{4\pi d^2}.
$$

- Our atmosphere can block light and causes 'seeing'. Both of these effects need to be taken into account for accurate flux measurements (although how exactly this is done is beyond this module)