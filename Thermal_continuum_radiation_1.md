# Lecture 6: Thermal continuum radiation 1
 
In today's lecture we will look at how the temperature of an object affects the light that it emits. We'll then see how we can use this information to measure the temperatures of stars, purely from the light we receive from them.

## Black body radiation

In everyday life, most objects are visible because of the light which they **reflect**. You and I are visible because of the sunlight we reflect, not because of the light we emit ourselves. We do, however, emit light. All material objects give of some radiation: the hotter they are, the more radiation they emit. Can we be more specific about the properties of light emitted by warm objects?

We can if we make one very important approximation; that the radiation emitted by an object is in **thermal equilibrium** with it’s surroundings. What do we mean by that? Suppose we heat an object up; it will radiate light. This radiation carries away energy and so the object cools. Now, we’ll put our object into a special box, which absorbs and re-emits **all** of the radiation which falls upon it. Now, as our object cools, the box fills with photons. Some of these will be absorbed by our object, and provide a small heating effect. Eventually, a balance will be set up, where for every photon absorbed another is emitted by the object. At this point the box, the radiation and the object are all in **thermal equilibrium**. This is a stable situation; the spectrum of the radiation does not change with time. The radiation within the box is called thermal equilibrium radiation. It is often called **black-body radiation**, because the best way to get the box walls to absorb and emit all the radiation is to make them black.

Suppose we now make a tiny, tiny hole in the box. Just large enough to allow some light to escape, but not so large as to break the thermal equilibrium within the box. What does the spectrum of the light look like?

```{figure} figures/bbody_spec.jpg
:name: figbbody
:align: center
:alt: Black body curves for different temperatures
```

Black-body spectra for objects at three temperatures are shown in figure  [1](#figbbody). The curves show a steep rise to a well-defined peak, and then a tail of emission towards longer wavelengths. As the temperature increases, the peak moves to shorter wavelengths, and the area under the curve increases. A derivation of the formula which describes the black-body spectrum is not easy, and produced the first quantum mechanical formula ever known. The German physicist, Max Planck, first determined the formula empirically, by fitting the observed curve with a function that gave an extremely good fit. Classical physics was completely unable to explain why this formula worked so well, but quantum mechanics provided the answer. The formula, now known as the **Planck function** is:

$$
B_\nu (T) = \frac{2h\pi {\nu}^3}{c^2} \frac{1} {\exp(h\nu/kT) - 1}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{Hz}^{-1}
$$

All of these values should be familiar to you, with the possible exception of $k$, the Boltzmann constant ($1.4 \times 10^{-23}$ J K$^{-1}$). $B_\nu (T)$ is the monochromatic **surface** flux. It is still the amount of light per unit time, per unit frequency and per unit area, but now that unit area refers to a small unit of area on the surface of the emitting object. Note that $B_\nu (T)$ is usually the radiance (direction dependent - hence the solid angle term in figure [1](#figbbody)), but for this module we will ignore this effect. However, this introduces an extra factor of $\pi$ that you may not see elsewhere.

Since $B_\nu (T)$ is the flux from a unit area of the surface, if we multiply by the total surface area of a star (i.e. a sphere) then we’ll get the total flux emitted, i.e. the monochromatic luminosity:

$$
L_\nu = 4 \pi R^2 B_\nu (T),
$$

where $R$ is the radius. The Planck function is extremely important in astrophysics, and we shall examine some of the implications of it in the next couple of lectures. But before we do; what objects actually emit as black bodies?

### Black bodies in astrophysics

The pedantic answer to the question above is that **nothing** emits as a black body. Perfect thermal equilibrium is impossible to achieve. However, there are important classes of object that are very nearly in thermal equilibrium, and so emit roughly as black bodies. What properties does an object need to be close to thermal equilibrium? It must be a near perfect absorber of light, or else it will reflect and the spectrum will differ from a black body. Also, since it absorbs perfectly, it must also emit perfectly, or else it will steadily absorb energy and heat up. Obviously, the object needs to have a stable temperature (it needs to be in thermal equilibrium).

A good example is **dust grains**. Dust grains are bathed in radiation from the surrounding stars. Moreover, they are good absorbers and emitters. Therefore, they quickly reach a temperature where the radiation emitted from the grains balances that absorbed from the background starlight. These dust grains have typical temperatures of 10s to 100s of K, so most of their light is emitted at long wavelengths (infrared wavelengths)

However, the most important example of black bodies in astrophysics are stars themselves. Since the energy lost through radiation is balanced by heat from nuclear fusion in their cores, stars have a stable temperature. And they are so dense in their interiors that nearly every photon is absorbed (they are very good absorbers and re-emitters). However, stars are not perfect black bodies. This is because the outer layers of the star is not a perfect absorber/emitter of radiation. Instead, near the surface of the star, the absorption of light is a strong function of wavelength (we'll look at this in much more detail in a few lectures time). Starlight is therefore only approximated by the Planck curve.

```{figure} figures/Solar_Spectrum.png
:name: figsolar
:align: center
:alt: A spectrum of the Sun shown at the top of the atmosphere and at sea level, demonstrating the effects of Earth's atmosphere.
```

Figure  [2](#figsolar) shows the Solar spectrum. After correction for the absorption by the atmosphere, the Sun’s spectrum is pretty closely predicted by the Planck function, but the agreement is not perfect. The fact that we can, to a rough approximation, treat stars as black bodies allows us to make many important deductions about their properties.

### The Planck function in wavelength units

The Planck function above is the formula for the spectrum of blackbody radiation in frequency units. It is a monochromatic surface flux, so it gives the energy emitted per unit surface area, per unit time and per unit **frequency**. What is the corresponding curve in wavelength units? You might remember we solve this question by realising that the amount of energy emitted in a small frequency range must equal the amount of energy contained within the corresponding wavelength range, $F_\nu d \nu = F_\lambda d \lambda$, which lead to:

$$
F_\nu = F_\lambda \frac{\lambda^2}{c}.
$$

We can use this same equation to write the Planck curve in wavelength units:

$$
\begin{split}\begin{align}
B_{\lambda}(T) & =  B_{\nu}(T) \frac{c}{\lambda ^2} \\
B_{\lambda}(T) & =  \frac{2h\pi {\nu}^3}{c\lambda^2} \frac{1} {\exp(h\nu/kT) - 1}.
\end{align}\end{split}
$$

Substituting $\nu=c / \lambda$ into this equation and we get:

$$
B_{\lambda} (T) = \frac{2h\pi c^2}{\lambda^5} \frac{1} {\exp(hc/\lambda kT) - 1}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{m}^{-1}
$$

Note the units! Given the form of this equation it is easier to do all calculations in SI (i.e. convert your wavelength into meters before computing this equation). If we want to convert to other units do so afterwards. For example, if we want the number in units of W m$^{-2}$ nm$^{-1}$ then:

$$
B_\lambda (\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{nm}^{-1}) = 10^{-9} B_\lambda (\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{m}^{-1})
$$

Again, we can convert this to a monochromatic luminosity by multiplying by the total surface area:

$$
L_\lambda = 4 \pi R^2 B_\lambda (T)
$$

## Wien’s Law

We can see that the wavelength of the peak of a black body spectrum is highly dependent on the temperature of the object. So how can we calculate this value (i.e. at what wavelength does a black body emit the most light)? In principle this is simple, essentially we want to know the maximum of the function, which we can find by differentiating it and setting the value to zero. In other words, the peak wavelength, $\lambda_\mathrm{peak}$ is the one which satisfies

$$
\frac{d B_\lambda (T)}{d \lambda} = 0
$$

The solution to this equation is not so straightforward. I’m going to include (most of) it here, because it serves as a useful example of how to solve a complex differentiation problem. The derivation is non-examinable, however, and so the truly math-phobic might want to skip to [the answer](#the-answer).

### The derivation

<div class="alert alert-block alert-info"> <b>NOTE:</b> The following is not examinable. </div>

We want to solve

$$
\frac{dB_{\lambda} (T)}{d\lambda} =  \frac{d}{d\lambda} \left[ \frac{2h\pi c^2}{\lambda^5} \frac{1} {\exp(hc/\lambda kT) - 1} \right] = 0
$$

We make a start by writing $B_\lambda (T) = u v$, where

$$
\begin{split}\begin{align}
u &= \frac{2h\pi c^2}{\lambda^5}, \text{and} \\
v &= \frac{1} {\exp(hc/\lambda kT) - 1}. 
\end{align}\end{split}
$$

From the **product rule**, $\frac{dB}{d \lambda} = u \frac{d v}{d \lambda} + v \frac{d u}{d \lambda}$. First, we calculate $v \frac{d u}{d \lambda}$ easily

$$
v\frac{du}{d\lambda} = 2\pi hc^2 \left( \frac{-5}{\lambda^6} \right) \left[ \frac{1}{\exp(hc/\lambda kT) -1}\right].
$$

Next, we calculate $u \frac{d v}{d \lambda}$. This is a little harder.

$$
u\frac{dv}{d\lambda} = \frac{2h\pi c^2}{\lambda^5} \frac{d}{d\lambda} \left[ \frac{1} {\exp(hc/\lambda kT) - 1} \right]
$$

We can’t easily do the differential in the square brackets, so we try to apply a few standard tricks to make it easier. In this case, we make a substitution $x = \frac{h c}{\lambda k T}$.

$$
u\frac{dv}{d\lambda} = \frac{2h\pi c^2}{\lambda^5} \frac{d}{d\lambda} \left[ \frac{1} {\exp(x) - 1} \right],
$$

and using the **product rule**

$$
\frac{d}{d\lambda} \left[ \frac{1} {\exp(x) - 1} \right] = \frac{dx}{d\lambda} \frac{d}{dx} \left[ \frac{1} {\exp(x) - 1} \right].
$$

Since $x = \frac{h c}{\lambda k T}$,

$$
\frac{dx}{d\lambda} = \frac{-hc}{\lambda^2kT}.
$$

Substituting this in to our earlier equation, we find

$$
u\frac{dv}{d\lambda} = \frac{-2h^2\pi c^3}{\lambda^7 kT} \frac{d}{dx} \left[ \frac{1} {\exp(x) - 1} \right].
$$

But we still can’t simply write the answer for the differential in the formula above. However, we are now very close, because we can apply the **quotient rule**,

$$
\frac{d}{dx} \left[ \frac{f(x)}{g(x)} \right] = \frac{g\frac{df(x)}{dx} - f\frac{dg(x)}{dx}}{g(x)^2},
$$

and set $f(x) = 1$, and $g(x) = e^x - 1$. It follows that $d f / d x = 0$ and $d g / d x = e^x$. If we use this, we find

$$
\frac{d}{dx} \left[ \frac{1} {\exp(x) - 1} \right] = \frac{-e^x}{\left( e^x -1 \right) ^2}.
$$

So now we have,

$$
\begin{split}\begin{align}
u\frac{dv}{d\lambda} &= \frac{-2h^2\pi c^3}{\lambda^7 kT} \frac{d}{dx} \left[ \frac{1} {\exp(x) - 1} \right]
= \frac{2h^2\pi c^3}{\lambda^7 kT} \frac{e^x}{\left( e^x -1 \right) ^2}\\
&= \frac{2h^2\pi c^3}{\lambda^7 kT} \frac{\exp(hc/\lambda kT)}{\left( \exp(hc/\lambda kT) - 1 \right)^2}.
\end{align}\end{split}
$$

Phew! So now going back to $\frac{d B(T)}{d \lambda} =  u \frac{d v}{d \lambda} + v \frac{d u}{d \lambda} = 0$, we find

$$
\begin{split}\begin{align}
\frac{dF}{d\lambda} &=  2\pi hc^2 \left( \frac{-5}{\lambda^6} \right) \left[ \frac{1}{\exp(hc/\lambda kT) -1}\right] + \frac{2h^2\pi c^3}{\lambda^7 kT} \frac{\exp(hc/\lambda kT)}{\left( \exp(hc/\lambda kT) - 1 \right)^2} \\
 &= \frac{2\pi hc^2}{\lambda^6 (\exp(hc/\lambda kT) - 1)} \left[ -5 + \frac{hc}{\lambda kT} \frac{\exp(hc/\lambda kT)}{ \exp(hc/\lambda kT) - 1 } \right] \\
 &= 0.
\end{align}\end{split}
$$

The term outside the square bracket in that equation is always positive, and never zero. That means the term inside the square brackets should be zero and so we arrive at...

$$
-5 + \frac{hc}{\lambda kT} \frac{\exp(hc/\lambda kT)}{ \exp(hc/\lambda kT) - 1 } = 0
$$

Unfortunately the answer we’ve reached is not very useful. We can’t use it to find the value of the wavelength at the peak of the black body function yet. Worse, it is fiendishly difficult (though possible) to solve this equation analytically. Instead, we can use a computer to solve it **numerically**, in which case we arrive at...

### The answer

$$
\frac{hc}{\lambda kT} = 4.9651
$$

We can make this answer even more memorable by re-arranging, and substituting in S.I values for $h$ and $c$, to get

$$
\lambda_\mathrm{peak} = \frac{b}{T} = \frac{2.898 \times 10^{-3}}{T}
$$

Where the temperature is in Kelvin and the wavelength is in meters. The constant in this equation is known as Wien’s displacement law constant, $b=2.898 \times 10^{-3}$ m K. This formula is known as **Wien’s Law**, after Wilhem Wien, who derived it (following a different line of argument) in 1893. It shows that the peak wavelength of the Planck curve is inversely proportional to temperature.

At a room temperature of roughly $290$ K, $\lambda_\mathrm{peak}$ is about 10 microns. This is well into the infrared spectrum of light, and our eyes are not sensitive to these wavelengths. This explains why we see objects only from the sunlight they reflect and scatter. If our eyes were sensitive to infrared light, we would see the thermal radiation from everyday objects.

Our Sun, has a temperature around 5800 K. Using Wien’s law, the Sun’s spectrum peaks at about 0.5 microns. It is by no means a coincidence that this is close to the middle of the range of light to which our eyes are sensitive! The middle curve in figure [1](#figbbody) is a decent approximation to the Sun’s spectrum. You’ll notice that the sun emits light more or less evenly across the whole visual range. Sunlight is thus a pretty even mix of colours, and we perceive it as white. However, the sunlight which reaches the Earth has passed through the atmosphere. Since the atmosphere preferentially scatters blue light most of the blue part of the Sun’s spectrum is scattered. That is why the Sun looks yellow, and the sky looks blue.

## Colours and colour temperature

In principle, Wien’s Law gives us a way to obtain a measurement of stellar temperature. In practice we often don’t have sufficient data to measure the peak wavelength accurately. However, we can easily measure the **colours** of stars using photometry, and since Wien’s law tells us that objects get bluer as they get hotter, it shouldn’t be a surprise that the colour of a star can provide a measure of the temperature.

```{figure} figures/colourtemp.png
:name: figcoltemp
:align: center
:alt: Comparison of the fluxes of two black bodies in the B and V filters
```

Recall that the colour index is the difference in magnitude, as measured in two filters, e.g.

$$
B - V = +2.5 \log_{10} \frac{F_V}{F_B} + \mathrm{const}.
$$

Using the Planck curve, we can see that the colour index is a direct measure of temperature. Figure  [3](#figcoltemp) shows two blackbodies, one at 4,000 K and another at 12,000 K. The 4,000 K blackbody emits less light at $B$ than at $V$, and so it’s $B-V$ colour index is positive. By contrast, the 12000 K blackbody emits more light at $B$ than at $V$, and so it’s $B-V$ colour index is negative. Thus, we see that $B-V$ gets smaller as the star gets hotter and bluer.

We can get a temperature estimate directly from a star’s $B-V$ colour. We simply ask what black body curve would show the same $B-V$ colour as we observe. Temperatures derived in this manner are called **colour temperatures**. Of course, since the star is not a perfect black body, the colour temperature is only an approximation to the star’s true temperature.

The conversion between colour index and temperature will be different depending on the filters being used. The exact conversion between colour index and colour temperature is beyond this module, but you should have an understanding of how these quantities relate to each other.

> **Question**: Sirius is the brightest star in the night sky. It has a temperature of 9800 K, a radius of 1.7 $R_\odot$ and is 2.6 pc away. Assuming that it emits as a black body:
>
> 1. At what wavelength does Sirius emit the most light?
>
> $$ \lambda_\mathrm{peak} = \frac{2.898 \times 10^{-3}}{T} = \frac{2.898 \times 10^{-3}}{9800} = 3 \times 10^{-7}\,\mathrm{m} = 300\,\mathrm{nm} $$
>
> 2. What is the monochromatic surface flux ($B_\lambda$) of Sirius at this wavelength (in W m$^{-2}$ nm$^{-1}$)?
>
> $$
B_\lambda (T) = \frac{2h\pi c^2}{\lambda^5} \frac{1} {\exp(hc/\lambda kT) - 1}$$
>
> $$ B_\lambda (T) = \frac{2 \times (6.6 \times 10^{-34}) \times 3.1 \times (3.0 \times 10^8)^2}{(3 \times 10^{-7})^5} \left( \frac{1}{\exp([(6.6 \times 10^{-34}) \times (3.0 \times 10^8))] / [(3 \times 10^{-7}) \times (1.4 \times 10^{-23}) \times 9800]) - 1} \right)$$
>
> $$B_\lambda (T) = 1.3 \times 10^{15}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{m}^{-1} = 1.3 \times 10^6\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{nm}^{-1}$$
>
> 3. What is the monochromatic luminosity of Sirius at this wavelength (in W nm$^{-1}$)?
>
> $$ L_\lambda = 4 \pi R^2 B_\lambda (T) = 4 \times 3.1 \times (1.7 \times 7.0 \times 10^8)^2 \times (1.3 \times 10^6) = 2.3 \times 10^{25}\,\mathrm{W}\,\mathrm{nm}^{-1} $$
>
> 4. As observed from Earth, what is the monochromatic flux of Sirius (in W m$^{-2}$ nm$^{-1}$)?
>
> $$ F_\lambda = \frac{L_\lambda}{4 \pi d^2} = \frac{2.3 \times 10^{25}}{4 \times 3.1 \times (2.6 \times 3.1 \times 10^{16})^2} = 2.9 \times 10^{-10}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{nm}^{-1} $$
>

## Summary

- Radiation emitted from astrophysical bodies in thermal equilibrium can be approximated as a black body, given by the Planck function in both frequency units, $B_\nu (T)$, and wavelength units, $B_\lambda (T)$:

$$
B_\nu (T) = \frac{2h\pi {\nu}^3}{c^2} \frac{1} {\exp(h\nu/kT) - 1}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{Hz}^{-1}
$$

$$
B_{\lambda} (T) = \frac{2h\pi c^2}{\lambda^5} \frac{1} {\exp(hc/\lambda kT) - 1}\,\mathrm{W}\,\mathrm{m}^{-2}\,\mathrm{m}^{-1}
$$

- The peak of this function is obtained via Wien’s law:

$$
\lambda_\mathrm{peak} = \frac{2.898 \times 10^{-3}}{T}
$$

where the temperature is in Kelvin and the wavelength is in meters.

- The colour index of a star is related to its temperature. A positive colour index (red star) means more flux at longer wavelengths, hence the star is cool. A negative colour index (blue star) means more flux at shorter wavelengths, hence the star is hot.
