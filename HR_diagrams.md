# Lecture 14: HR diagrams
 
We have spent almost all of this module so far detailed the various methods and techniques to measure the properties of astronomical objects. Some of these may have seemed very obvious and intuitive, others perhaps took a bit longer to understand, and perhaps some of them still don't really make any sense!

In today's lecture we are going to bring together a significant number of topics that we've discussed and present these in a really clear diagram that should help you draw connections between these topics and hopefully help solidify your understanding.

At the same time, we're going to see that this diagram actually allows us to visualise the similarities and differences between stars and helps identify different types of stars.

## A "brief" recap

Before discussing Hertzsprung-Russell diagrams it's worth quickly recapping some of the relevant material we've covered this semester, since we'll be discussing some topics that we covered several weeks ago. We have covered two key methods to measure the properties of astronomical objects:

**Photometry**:

- We measure monochromatic fluxes and magnitudes in different bands using filters.
- By comparing magnitudes in different bands we can measure the colour index of a star, which is related to its temperature.
- If we know the distance to the star (e.g. via its parallax) we can convert flux to luminosity, which is related to the size and temperature of the star.
- Photometry is just taking a picture of the night's sky with a filter in front of the camera. It's quick and easy to do and we can do it for many stars simultaneously.

**Spectroscopy**:

- We measure monochromatic fluxes over a range of different wavelengths using a prism or grating (Spectrograph).
- By measuring the strengths of absorption lines we can measure the temperature of the star
- The widths of the lines are also sensitive to the surface gravity, hence mass and radius of the star
- We can also measure the metallicity of a star
- Spectroscopy is slow, since we are splitting up the light so we need to expose for longer. Also, we can only usually do it one object at a time. Also requires detailed analysis

*Summary*: It is clear that we learn a lot more about stars from spectroscopy, but it is an expensive and time consuming process. Can we apply what we’ve learned from spectroscopy to quickly learn the key parameters of stars from photometry alone?

### Spectral types and colours

We recently saw that the Harvard sequence (OBAFGKM) is a temperature sequence. We also know that the colour of a star is related to its temperature. Therefore it should be obvious that spectral types and colours are strongly related.

In general the trend is as we would expect. The hottest spectral types also have the bluest colour indices, while the coolest spectral types are the reddest. However, because stars are not perfect black bodies the exact relationship between these two quantities is complex (and beyond this module).

*Summary*: Higher temperatures = bluer colours = hotter spectral types

### Luminosity class and absolute magnitudes

We saw that the surface gravity (pressure) of a star can affect the shape of spectral lines. Recall that this is given by:

$$
g = \frac{GM}{R^2}
$$

Since the radius term is squared, gravity is far more sensitive to the radius than the mass. But stars with larger radii will also be more luminous:

$$
L = 4 \pi R^2 \sigma T^4
$$

This is why we call it a "luminosity" class, because stars with the lowest gravities have the largest radii and hence largest luminosities. This is why we refer to luminosity class I as the highest luminosity class, while V is the lowest luminosity class.

Recall as well that the absolute magnitude of a star is a measure of its luminosity (how bright the star would appear if it was 10 parsecs away) and that magnitudes work backwards, with the most luminous objects having the smallest magnitudes. Stars with the same spectral type, but a higher luminosity class will have smaller absolute magnitudes.

*Summary*: Lower surface gravity = larger radius = larger luminosity = higher luminosity class = smaller absolute magnitude

### Bringing it all together

If this all sounds a bit confusing, or even counter intuitive, it’s because it is! The combination of complex and interrelated physical processes and weird historical quirks in the way that things were measured and classified has resulted in a confusing system that is easy to get wrong.

What we need is a nice way of summarising all this information in a way that is easy to understand and gives us an overall view of the trends in the properties of stars. Fortunately there is a diagram that does exactly this: **The Hertzsprung-Russell diagram**

## Hertzsprung-Russell diagrams

```{figure} figures/Hertz.png
:name: figHertz
:align: center
:alt: Henry Russell's original HR diagram
```

In the early 20th century a growing number of stars had both a spectral classification and a rough measurement of their distance. Danish astronomer Ejnar Hertzsprung and American astronomer Henry Russell both independently developed a method to combine this information into an extremely useful diagnostic plot. Russell’s 1913 plot is shown in figure [1](#figHertz). Stars are organised by their spectral type (on the x-axis) and absolute magnitude (on the y-axis). Although still unknown at the time, the x-axis is essentially a measure of the temperature of these stars (with the hottest on the left) and the y-axis is a measure of the luminosity (with the most luminous at the top). These types of plots are known as Hertzsprung-Russell diagrams or HR diagrams for short.

Despite the relatively poor data available to them, Hertzsprung and Russell’s diagrams showed clear trends that are obvious with more precise modern measurements. Modern HR diagrams use colour index rather than spectral type on the x-axis, since we have seen that these quantities are related. This also means that we don’t need to take a spectrum of every single star to place them on the plot. For example, figure [2](#figHipp) shows the HR diagram of roughly 100,000 stars from the Hipparcos mission. For reference the Sun has $M_V=4.83$ mag and $B-V=0.66$ mag.

```{figure} figures/Hipparc.png
:name: figHipp
:align: center
:alt: A HR diagram of roughly 100,000 stars from the Hipparcos mission
```

We know that the x-axis is related to temperature and the y-axis is related to luminosity we can just plot these values directly. However, because magnitudes are logarithmic units this means that in order to match we need to plot both temperature and luminosity logarithmically.

Since we directly observe colours and absolute magnitudes (provided we have distances), plots with these axes are known as **observational HR diagrams**:

- Colour index on the x-axis, running from blue (negative colour) on the left to red (positive colour) on the right
- Absolute magnitude on the y-axis, running from negative at the top (bright objects) to positive at the bottom (faint objects)

Since we usually have to derive temperatures and luminosities from other measurements, plots with these axes are known as **theoretical HR diagrams**:

- Temperature on the x-axis, running logarithmically from hot on the left to cool on the right
- Luminosity on the y-axis, running logarithmically from low luminosity at the bottom to high luminosity at the top

The difference between these is illustrated in figure [3](#figHRaxes) below:

```{figure} figures/HR_axes.png
:name: figHRaxes
:align: center
:alt: Axes for observational and theoretical HR diagrams
```

In either case, bright objects are at the top and hot objects are on the left. While the exact shape of an observational HR diagram will depend on the specific filters being used, the broad features remain the same. What we see is that most stars ($\sim$90 %) form a diagonal line from top-left (hot and luminous) to bottom-right (cool and faint). Because most stars (including the Sun) are in this region it is called the **main sequence**. There are also a lot of stars in the top-right (cool and luminous). Since luminosity and temperature are related via

$$
L = 4 \pi R^2 \sigma T^4
$$

If a star is very luminous but also very cool then it must have a large radius, hence the stars in this region of the HR diagram are called **giants**. The other clear feature in HR diagrams is a group of objects in the bottom-left (hot and faint). Again, if they have low luminosities but high temperatures then they must have small radii, these are known as **white dwarfs**. Crucially, stars in similar locations in the HR diagram share similar properties, so a star in the same location as the Sun is likely to be another G2V star with similar properties to the Sun. The locations of these different groups are shown in figure [4](#figGaia) below, which also plots the HR diagram for roughly 4 million stars from the Gaia mission.

```{figure} figures/Gaia_HRD3.png
:name: figGaia
:align: center
:alt: A HR diagram of roughly 4 million stars from the Gaia mission
```

### The main sequence

The clearest feature in a HR diagram is the (mostly) diagonal main sequence. As we will see later in the module, this is where stars spend the vast majority of their lives, hence the reason why most stars are found on the main sequence. Stars along the main sequence are called ‘dwarfs’. This is mostly for historical reasons, Hertzsprung noticed that there were two distinct populations of red stars, he called the bright ones ‘red giants’ and the faint ones ‘red dwarfs’ - we now know that the red dwarfs just form the cool end of the main sequence.

So the Sun is a G dwarf. The ‘red dwarfs’ Hertzsprung noted are M dwarfs. At the other end we have O dwarfs (although this terminology isn’t used very often). Any luminosity class V star will be on the main sequence. Note that these dwarfs should not be confused with white dwarfs, which are a separate population of stars.

Because of a historical misunderstanding of stellar evolution, the hottest stars on the main sequence are sometimes referred to as "early type" stars (e.g. O and B stars) and the coolest stars are referred to as "late type" stars (e.g. K and M stars). I will avoid these names in this module, but you may see these in textbooks or elsewhere, since this is quite a common convention.

### Giants

With their large radii but low temperatures, giant stars occupy the top-right of the HR diagram. Since luminosity class is closely tied to radius, the very largest stars (hence highest luminosity class - I) sit at the top of the HR diagram, above giants, then sub giants and finally the main sequence.

Next semester we will see that the giants can be split up into different types (red giant stars, horizontal branch stars, asymptotic giant branch stars), which all occupy slightly different locations in this region. There are also various subtypes of supergiant stars (luminous blue variables, Wolf-Rayet stars, etc.), but we won’t look at these in much detail in this module. You may also come across luminosity class 0 stars (hypergiants), which sit even above the supergiants in the HR diagram. Again, we won’t really cover these stars in detail in this module.

### White dwarfs

In the bottom-left of the HR diagram we have white dwarfs. These must be hot but faint to sit in this region of the plot. White dwarfs have typical temperatures of around 10,000K (so similar to B and A type stars), although they span a huge range of temperatures, from hotter than 100,000 K, right down to less than 4,000 K. Given these temperatures, but low luminosities they must have extremely small radii. It turns out that they are roughly the same size as the Earth ($\sim 0.01$ R$_\odot$).

Next semester we will see that these are the end point in the evolution of Sun-like stars, which slowly cool down over billions of years. Note that neutron stars are so faint that they do not show up in HR diagrams and black holes don't emit any light, so they won't appear either.

> **Question 1**: If the sun has an absolute magnitude of $M_V=4.8$, how many solar luminosities do stars at the top of the HR diagram have ($M_V=-5.0$)?
>
> $$ \frac{L_1}{L_2} = 10^{-0.4(M_1 - M_2)} \rightarrow \frac{L}{L_\odot} = 10^{-0.4(-5.0 - 4.8)} = 8318 $$
>
> So stars at the top of the HR diagram have roughly 8300 L$_\odot$
>
> **Question 2**: Red giants are roughly 16 magnitudes brighter than red dwarfs, but have the same colour index. How much larger must they be?
>
> Take ratio of luminosities:
>
> $$ \frac{L_\mathrm{giant}}{L_\mathrm{dwarf}} = \left( \frac{R_\mathrm{giant}}{R_\mathrm{dwarf}} \right)^2 \left( \frac{T_\mathrm{giant}}{T_\mathrm{dwarf}} \right)^4 $$
>
> We know that $T_\mathrm{giant} = T_\mathrm{dwarf}$ so the last term disappears, hence:
>
> $$ \frac{R_\mathrm{giant}}{R_\mathrm{dwarf}} = \left( \frac{L_\mathrm{giant}}{L_\mathrm{dwarf}} \right)^{0.5} $$
>
> Get the luminosity ratio in the same way as question 1, since we know the difference in magnitude is 16:
>
> $$\frac{L_\mathrm{giant}}{L_\mathrm{dwarf}} = 10^{-0.4(M_\mathrm{giant} - M_\mathrm{dwarf})} = 10^{-0.4 \times -16} = 2.51 \times 10^6 $$
>
> So the radius ratio is:
>
> $$\frac{R_\mathrm{giant}}{R_\mathrm{dwarf}} = (2.51 \times 10^6)^{0.5} = 1585 $$
>
> So red giants are roughly 1500 times larger than red dwarfs
>
> **Question 3**: White dwarfs have similar colour indices to A dwarf stars, but are roughly 11 magnitudes fainter. If white dwarfs are roughly Earth sized, what is the radius of an A dwarf star (in both Earth radii and solar radii $1 R_\odot = 109 R_\oplus$)?
>
> Again, we know that $T_A = T_\mathrm{WD}$ so:
>
> $$ \frac{R_A}{R_\mathrm{WD}} = \left( \frac{L_A}{L_\mathrm{WD}} \right)^{0.5} $$
>
> And following the same logic as before:
>
> $$\frac{L_A}{L_\mathrm{WD}} = 10^{-0.4(M_\mathrm{A} - M_\mathrm{WD})} = 10^{-0.4 \times -11} = 25100 $$
>
> So:
>
> $$ \frac{R_A}{R_\mathrm{WD}} = 25100^{0.5} = 158 $$
>
> So A stars have radii of approximately 158 R$_\oplus$ or $158/109 = 1.45$ R$_\odot$
>

### Lines of constant radius

```{figure} figures/consR.jpg
:name: figconsR
:align: center
:alt: HR diagram illustrating the tracks of constant radius
```

Since the x-axis of a HR diagram is related to temperature and the y-axis is related to luminosity and these are connected via

$$
L = 4 \pi R^2 \sigma T^4
$$

we know that radius plays a key role in the location of a star in the HR diagram. However, we can use this equation to go even further. Since the axes of a HR diagram are the logarithms of these values we can rewrite this equation as

$$
\log_{10}(L) = \log_{10}(4 \pi \sigma) + 2 \log_{10}(R) + 4 \log_{10}(T)
$$

The first term on the right is just a constant and hence if we keep the radius fixed but change the temperature then we will just draw a diagonal line on the HR diagram, rising to the left with a gradient of 4 (as shown in figure [5](#figconsR)). If the radius is increased by a factor of 10, then the line has the same shape, but is moved up by a factor of 100 in luminosity (5 magnitudes). The fact that the main sequence has a larger gradient than this (see figure [5](#figconsR)) tells us that the radii of stars changes across the main sequence. The coolest stars on the main sequence must be smaller than the Sun, while the hottest stars on the main sequence must be larger than the Sun.

## Extinction/reddening in a HR diagram

```{figure} figures/Hipp_HRD2.png
:name: figHipp2
:align: center
:alt: A HR diagram of roughly 100,000 stars from the Hipparcos mission with reddening vector
```

Recall that interstellar dust makes objects look fainter and redder than they truly are. For example, in the $V$ band:

$$
M_V = m_V - 5 \log_{10} \left( \frac{d}{10} \right) - A_V
$$

So if we are plotting $M_V$ on the y-axis of our HR diagram then our objects will be **shifted downwards** (made fainter) by $A_V$ magnitudes.

At the same time recall that interstellar dust also makes object appear redder:

$$
E(B-V) = (B-V)_\mathrm{obs} - (B-V)_0
$$

So if we are plotting $B-V$ on the x-axis of our HR diagram then our objects will be **shifted to the right** (made redder) by $E(B-V)$ magnitudes. Hence stars with significant extinction and reddening will be shifted downwards and to the right in a HR diagram.

Astronomers will often draw a **reddening vector** on a HR diagram. This arrow shows how much a star would move if it suffered from that much extinction. A reddening vector is shown in figure [6](#figHipp2) and indicates how much a star would move by (and which direction) if it suffered from an extinction of $A_V=1$.

Depending on what stars are being plotted in a HR diagram they may not necessarily all suffer from exactly the same extinction. For example, the stars in figure [6](#figHipp2) are all at different distances and different regions of the Galaxy, so they will have a wide range of extinction values. In this case the reddening vector is more of a guide to show the direction stars may have moved by. In other cases (e.g. when looking at a group of stars all in the same place in the Galaxy) the reddening vector may indicate exactly how far every star has shifted.

To correct for extinction and reddening we need to move the observed values in the **opposite** direction to the arrow. The exact direction of the reddening vector will depend on the filters being used, but it will always point down and to the right

## Malmquist bias

**Brighter things are easier to see than fainter things**. This might seem really obvious, but not properly accounting for it (known as Malmquist bias) is a big problem in astronomy. We can see brighter objects further away, which means that they can appear to be more common than they really are. Likewise, we can only see fainter stars out to small distances, so they can appear to be rarer than they really are. For example, the Gaia mission can see stars as faint as $m_G=21$. A M7V star has an absolute magnitude of $M_G=15$, so Gaia can only see them out to a distance of 160 pc. Conversely, a B7V star has an absolute magnitude of $M_G=-0.4$, so Gaia can see these all the way to 190,000 pc!

If we want to create a sample of stars to analyse we can either make a **volume limited sample** - so including every star within a certain distance of Earth - or a **magnitude limited sample** - including every star brighter than a certain magnitude. Clearly volume limited samples are the best, but they can be extremely challenging to make. We are confident we probably know every star out to around 15 pc, beyond this we start losing some stars. If you want to include brown dwarfs as well then we are only complete out to around 5 pc!

## Summary

- We can compare the properties of stars by construct Hertzsprung-Russell diagrams:
    - Observationally - with colour index running right on the x-axis and absolute magnitude running downward on the y-axis
    - Theoretically - with temperature running (logarithmically) left on the x-axis and luminosity running (logarithmically) upwards on the y-axis

- There are patterns and groupings on the HR diagram: some stars must be much larger than others as they have very similar temperatures but very different luminosities (giants and dwarfs)

- More than 90% of stars (including the Sun) sit on the slightly wiggly line from top-left (hot and luminous) to bottom-right (cool and faint) call the main sequence

- There is a group of very cool but luminous stars in the top-right of the HR diagram - giant stars

- There is a group of very hot by faint stars in the bottom-left of the HR diagram - white dwarfs

- In a HR diagram, lines of constant radius run diagonally upwards to the left, with a gradient of 4

- Extinction causes stars to move downwards and reddening causes stars to move rightward in a HR diagram. This means highly obscured stars will appear further right and below their true position in a HR diagram

- Because we can see brighter stars from further away, they tend to be over-represented in samples of stars (Malmquist bias). We can correct for this by creating volume limited samples, but these are challenging to create
