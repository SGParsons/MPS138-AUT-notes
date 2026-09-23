# Lecture 4: Magnitudes
 
In this lecture we will look at how fluxes and luminosities are actually measured. We will also introduce the magnitude system for brightnesses and see how to convert between these and fluxes/luminosities.

## Photometry

Last time we introduced the idea of (monochromatic and bolometric) fluxes and luminosities and saw how they relate to each other. But we haven’t seen how these values are measured in practice. The technique used for measuring the brightness of astronomical objects is called **photometry**. Recall:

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

In an ideal case we want to make all these values infinitesimally small. But this is not practical in reality and so we need to correct for the finite values of these numbers. In other words: monochromatic fluxes are a measurement of the energy received per unit time, per unit area, per unit frequency/wavelength.

So if we look at a star with a telescope $\Delta t$ is just the exposure time of our camera and $\Delta A$ is just the area of the telescope mirror. But what about $\Delta E$ and $\Delta \nu$/$\Delta \lambda$? How can we measure the energy received by a telescope? And how do we know the frequency/wavelength of this energy?

### Filters

```{figure} figures/JC_filters.png
:name: figJCfilts
:align: center
:alt: The transmission curves of the Johnson-Cousins filters
```

In order to ensure that our telescope is only sensitive to light at specific frequencies/wavelengths we use filters. These are specially designed pieces of glass that are placed in front of the camera and either let through or block light, depending on its frequency/wavelength in order to measure a monochromatic flux.

An example filter set is shown in figure [1](#figJCfilts) (the widely used Johnson-Cousins filter set). There are dozens (if not hundreds) of different filters used in astronomy, covering a wide range of different wavelengths, extending well beyond the visible. These are also commonly referred to as 'wavebands' or just 'bands' for short. For example, if you look at  figure [1](#figJCfilts) you can see that the Johnson-Cousins U band will only let light with wavelengths between 3000-4000Å through (note 1 Å = 10 nm and is a common wavelength unit in the optical) and blocks light of all other wavelengths.

```{figure} figures/perfect_filter.png
:name: figfilt
:align: center
:alt: Transmission curve of an idealised filter
```

Let's consider the idealised filter shown in figure [2](#figfilt). It has a central (average) wavelength of $\lambda_c = 600$ nm and a width of $\Delta \lambda = 100$ nm. So only light between 550-650 nm will be recorded. We now have our value for $\Delta \lambda$, the width of the filter! We can convert this to $\Delta \nu$ if we need, using the equation we derived last time. For our ideal filter this is:

$$\begin{eqnarray}
\Delta \nu & = & \frac{c}{\lambda^2} \Delta \lambda \\
\Delta \nu & = & \frac{3 \times 10^8}{(600 \times 10^-9)^2} \times (100 \times 10^9) \\
\Delta \nu & = & 8.3 \times 10^{13}\,\mathrm{Hz}
\end{eqnarray}$$

Note how we need to use SI units to make this conversion.

So the value missing to calculate fluxes is $\Delta E$, the total energy received. Our camera will record the total number of photons that it received during an exposure, so we need to convert from ''number of photons'' to total energy received. 

Firstly, we need to account for the fact that our telescope+camera system won’t be perfect and will only record a fraction ($\eta$) of the total number of photons that fell on it (i.e. it has a efficiency of $\eta$). Therefore, if we detect $N$ photons, the total number of photons which fell on our telescope was $N / \eta$. On average the photons will have a wavelength of $\lambda_c$, therefore the average energy of a photon will be:

$$
E = h \nu = \frac{h c}{\lambda_c}
$$

And hence the total energy which arrived will be:

$$
\Delta E = \frac{N h c}{\eta \lambda_c}
$$

And we finally have everything we need to calculate the monochromatic flux! Note that since we want $\Delta E$ in Joules we need to convert $\lambda_c$ into meters before using it in this equation.

> **Question**: Our idealised filter is placed on a 4 m diameter telescope. The efficiency of the telescope+camera is 80%. If we record 4000 photons from a star in 100 seconds, what is the monochromatic flux of this star?
>
> $$
  \Delta E = \frac{N h c}{\eta \lambda_c} = \frac{4000 \times (6.6 \times 10^{-34}) \times (3.0 \times 10^8)}{0.8 \times (600 \times 10^{-9})} = 1.7 \times 10^{-15}\,\mathrm{J}
  $$
>
> $$\Delta T = 100\,\mathrm{s}$$
>
> $$\Delta A = \pi R^2 = 3.1 \times 2^2 = 12.6\,\mathrm{m}^2$$
>
> $$\Delta \lambda = 100\,\mathrm{nm}$$
>
> Therefore:
>
> $$
  F_\lambda = \frac{\Delta E}{\Delta t \Delta A \Delta \lambda} = \frac{1.7 \times 10^{-15}}{100 \times 12.6 \times 100}
  $$
>
> $$ F_\lambda = 1.3 \times 10^{-20}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{nm}^{-1}$$
>
> Note the units! Because we kept $\Delta \lambda$ in nm our final answer is in this unit.
>

## Magnitudes

Fluxes are extremely useful values (they are *absolute* and *linear*) and we will be using them many times throughout this module. But they are a bit unwieldy. What does $1.3 \times 10^{-20}$ W m$^{-2}$ nm$^{-1}$ really mean? Is this a bright star? A hot star? How does it compare to other stars we might be familiar with? Instead, astronomers use the **magnitude system** to get a better idea of how the brightnesses of stars compare. Warning: astronomy uses a lot of crazy units, but this has got to be one of the worst!

The scale upon which magnitude is now measured has its origin in the ancient Greek practice of dividing those stars visible to the naked eye into six magnitudes. The brightest stars were said to be of first magnitude ($m = 1$), while the faintest were of sixth magnitude ($m = 6$), the limit of human visual perception (without the aid of a telescope). However, in terms of the amount of energy received, a sixth magnitude star is not 6 times fainter than a first magnitude star, but more like 100 times fainter, due to the eye's non-linear response to light.

The magnitude system was formalised by English astronomer Norman Pogson in 1856. He proposed that a 6th magnitude star should be precisely 100 times fainter than a 1st magnitude star. This means that each change in magnitude corresponds to a change in brightness of $100^{1/5} = 2.512$. The magnitude range was also extended to brighter and fainter values.

For example:
- A star of magnitude 2 is $2.512^1=2.512$ times fainter than a star of magnitude 1
- A star of magnitude 6 is $2.512^2=6.310$ times fainter than a star of magnitude 4
- A star of magnitude 25 is $2.512^5=100$ times fainter than a star of magnitude 20

Note how it is only the magnitude difference that determines the brightness ratio of two stars, not the absolute value of their magnitudes. Also, note that **smaller magnitudes mean brighter stars**. Getting this the wrong way round is a classic mistake. The smaller the magnitude, the brighter the star.

More formally, we can relate the brightness ratio to the difference in magnitudes using **Pogson’s equation**:

$$
\frac{F_1}{F_2} = 2.512^{-(m_1 - m_2)}
$$

Here the fluxes can be either $F_\lambda$, $F_\nu$ or bolometric, so long as they are a linear measurement of the brightness of the stars (and of course $F_1$ and $F_2$ should be in the same units). Note the minus symbol in the exponent ensures that smaller magnitudes are brighter.

Taking the logarithm of Pogson’s equation gives:

$$
\log_{10} \left( \frac{F_1}{F_2} \right) = -(m_1 - m_2) \log_{10}(2.512) = -0.4(m_1 - m_2)
$$

Or more conveniently:

$$
\frac{F_1}{F_2} = 10^{-0.4(m_1 - m_2)}
$$

$$
m_1 - m_2 = -2.5 \log_{10} \left( \frac{F_1}{F_2} \right)
$$

> **Question**: A star is 10 times brighter than another. What is the magnitude difference?
>
> $$
  m_1 - m_2 = -2.5 \log_{10}(10) = -2.5
  $$
>
> So the magnitude difference is 2.5

### Zeropoints

We have seen that magnitudes are a relative scale, that depends on the flux ratio of stars. It therefore makes sense to define a zero point, i.e. to choose a star that represents a magnitude of 0. We can then measure the magnitudes of all other stars relative to this.

The bright star Vega was chosen as the primary *standard star* and therefore, by definition, has a magnitude of exactly. Since then, many more standard stars have been used to calibrate the magnitude scale:

$$\begin{eqnarray}
m_1 - m_\mathrm{std} & = & -2.5 \log_{10} \left( \frac{F_1}{F_\mathrm{std}} \right) \\
m_1 & = & m_\mathrm{std} + 2.5 \log_{10}(F_\mathrm{std}) - 2.5 \log_{10}(F_1)
\end{eqnarray}$$

The two first terms on the right-hand side of this equation are collected together to create the zero point:

$$
ZP = m_\mathrm{std} + 2.5 \log_{10}(F_\mathrm{std})
$$

Finally giving:

$$
m = -2.5 \log_{10}(F) + ZP
$$

So we can observe a standard star to measure $ZP$ and use this to convert flux measurements of other stars directly into magnitudes. The value of $ZP$ will depend on our telescope, the filter we are using etc. so we need to observe a standard with whatever setup we are using.

Magnitudes are measured in the same way as monochromatic fluxes - i.e. using filters. We denote which filter the magnitude corresponds to with a subscript. For example:

- A star with $m_U = 5.6$ has a magnitude of 5.6 in the $U$ band
- A star with $m_V= 15.6$ has a magnitude of 15.6 in the $V$ band

By definition Vega has a magnitude of 0 in every band. You may already see how this can distort things, since in reality Vega will not emit uniformly across all wavelengths, so the zero point will be different for every filter!

### Colours

As well as comparing magnitudes between stars, we can also compare the magnitudes of the same star, but in different filters. Known as **colour indices** (or ''colour'' for short). For example: 

$$\begin{eqnarray}
m_B - m_V = B-V &=& -2.5 \log_{10}(F_B) + ZP_B + 2.5 \log_{10}(F_V) - ZP_V \\
B-V &=& 2.5 \log_{10} \left( \frac{F_V}{F_B} \right) + \mathrm{const}
\end{eqnarray}$$

Colours are given in terms of the shorter wavelength filter minus the longer wavelength filter. The colour tells us about the ratio of the fluxes in these two bands. We’ll see in lecture 6 how this can provide valuable information about the temperatures of stars! Notice also that colour is independent of distance, so it is an intrinsic property of a star.

Since Vega has a magnitude of zero in all bands, it will also always have a colour of 0, regardless of what filters are used. Any star with a colour $<0$ is ''bluer'' than Vega, since it is brighter (smaller magnitude) in the shorter wavelength band. A star with a colour $>0$ is ''redder'' than Vega since it is brighter in the longer wavelength band. For reference, the Sun has $B-V=0.6$ mags and is therefore redder than Vega.

### Apparent and absolute magnitudes

So far we have just discuss the magnitudes of stars as seen from here on Earth. These are known as **apparent magnitudes** and since they are related to fluxes, they will be a property of both the source and the distance. The inverse square law tells us that a star could have a faint apparent magnitude either because it is intrinsically faint, or because it is very far away.

We would like a measure of intrinsic brightness for the magnitude scale; the magnitude equivalent of luminosity. This measure, which we will call the **absolute magnitude**, is defined as ''the magnitude an object would have, if it were 10 parsecs away''. We can therefore relate apparent and absolute magnitudes using the inverse square law:

$$
\frac{F_d}{F_\mathrm{10\,pc}} = \frac{L/4 \pi d^2}{L/4 \pi 10^2} = \left( \frac{10}{d} \right)^2
$$

Combining this with Pogson's equation gives:

$$
m_d - m_\mathrm{10\,pc} = -2.5 \log_{10} \left( \left(\frac{10}{d}\right)^2 \right)
$$

which simplifies to:

$$
m - M = 5 \log_{10}\left( \frac{d}{10} \right)
$$

In this equation the distance $d$ must be in parsecs. We use lower case $m$ to denote apparent magnitude and upper case $M$ to denote absolute magnitude. These magnitudes must be in the same band. The term $m-M$ is also known as the **distance modulus**.

> **Question 1**: The star Procyon has an apparent magnitude in the $V$ band of $m_V=0.38$ mags, and an absolute magnitude in the $V$ band of $M_V=2.66$ mags. What is the distance to this star in parsecs?
>
> $$
  m_V - M_V = 0.38 - 2.66 = -2.28 = 5 \log_{10}\left( \frac{d}{10} \right)
  $$
>
> $$ -0.456 = \log_{10}\left( \frac{d}{10} \right) $$
>
> $$ 10^{-0.456} = \frac{d}{10} = 0.35$$
>
> $$d = 3.5\,\mathrm{pc}$$
>
> **Question 2**: Procyon has an apparent magnitude in the $B$ band of $m_B=0.80$ mags. Is this star bluer or redder than Vega?
>
> $B-V = 0.80 - 0.38 = 0.42$ mags. This is $>0$, so Procyon is redder than Vega
>
> **Question 3**: What is the absolute magnitude of Procyon in the B band?
>
> $B-V = 0.42 = M_B - M_V \rightarrow M_B = 0.42 + M_V = 0.42 + 2.66 = 3.08$ mags (colour is independent of distance, so $m_B-m_V$ is the same as $M_B-M_V$).
>

## Summary

- Photometry is the method used to measure monochromatic fluxes and magnitudes. This involves placing a filter in front of the detector, that only lets through light of specific wavelengths/frequencies
- After accounting for the amount of time, telescope size, wavelength range of the filter and the overall efficiency of a telescope+camera system, the amount of photons detected tells us the monochromatic flux
- Fluxes are an *absolute* and *linear* scale, but astronomers often measure brightness using magnitudes instead (which are a *relative* and *logarithmic* scale)
- Magnitudes work backwards, with each successive magnitude 2.512 times fainter (Pogson’s equation):

$$
\frac{F_1}{F_2} = 2.512^{-(m_1 - m_2)}
$$

- Magnitudes ($m$) and monochromatic fluxes ($F$) are related via:

$$
m = -2.5 \log_{10}(F) + ZP
$$

where $ZP$ is the zero point for that filter (designed so that the star Vega will have $m=0$)

- We can measure the magnitude of a star in different bands, then compare them to determine the colour index (or ''colour'') of the star (magnitude in shorter wavelength band - magnitude in longer wavelength band)
- Stars with colours $<0$ are ''bluer'' than Vega, while stars with colours $>0$ are ''redder'' than Vega.
- The magnitude of a star as measured from here on Earth is the apparent magnitude ($m$)
- The absolute magnitude ($M$) of a star is the apparent magnitude it would have if the star were at a distance ($d$) of 10 parsecs:

$$
m - M = 5 \log_{10} \left( \frac{d}{10} \right)
$$

Remembering that the distance must be in units of parsecs
- The difference between the apparent and absolute magnitudes of a star ($m-M$) is known as the distance modulus of the star
