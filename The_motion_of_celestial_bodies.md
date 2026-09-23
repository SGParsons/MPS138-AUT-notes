# Lecture 15: The motion of celestial bodies
 
We have spent the last few weeks learning how to go from simple flux measurements to determining the fundamental parameters of stars (i.e. distance, temperature, luminosity, radius, surface gravity, abundances), but there are still a few very important parameters that we’ve yet to talk about or explain how they are measured:

- Mass
- Age
- Space velocity

We will cover how we measure the masses of celestial bodies next time and ages next semester. In today’s lecture will focus on space velocities (i.e. in which direction and how fast is a star travelling through the Galaxy).

Although at first glance the space velocity of a star may not seem particularly useful, it turns out that this can tell us something about the past evolution of these stars. It can also tell us about the larger scale structure and evolution of our Galaxy. Finally, the motion of a star through space needs to be accounted for when measuring other parameters.

## Apparent and proper motion

The stars are in constant motion. Much of it is apparent motion. Each night, the stars appear to move because of the rotation of the Earth (usually called **diurnal motion**). Over the course of a year the Earth moves round the Sun, causing the stars which are visible from night to night to change. And finally, as we have discussed, the Earth’s motion around the Sun causes the position of nearby stars to change, due to the phenomenon of parallax.

```{figure} figures/proper_motion.png
:name: figpm
:align: center
:alt: Diagram showing the full space velocity of a star relative to the Sun
```

Once all these apparent sources of motion have been put together however, the stars still move! A star’s motion through space is unsurprisingly called its **space velocity**. Viewed from Earth, this velocity can be broken down into two components (see figure [1](#figpm)). The component along our line of site is called the **radial velocity**, which we will discuss in more detail shortly. The second component lies in the plane of the night sky, and is called the **proper motion**.

## Proper Motion and tangential velocity

Proper motion ($\mu$) is the angular displacement of a star, measured in arcseconds per year. The actual velocity of the star in the plane of the sky is the tangential velocity ($v_t$), which we can see is related to the proper motion via:

$$
\tan (\mu) \approx \mu = \frac{v_t}{d}
$$

Where we have used the small angle approximation. Remembering that $d = 1/p$, (where the parallax, $p$, is measured in arcseconds) this becomes:

$$
v_t = \mu d = \frac{\mu}{p}\,\mathrm{AU/year}
$$

The units are a bit messy, but we can understand where they come from by remembering that 1 pc is the distance where 1 AU subtends an angle of 1 arcsecond (this is a flipped version of the parallax triangle). Therefore, a star at 1 pc, moving 1 arcsecond per year is physically moving by 1 AU/yr. We can tidy up these units to make the equation much easier to use:

$$
\frac{1\,\mathrm{AU}}{1\,\mathrm{year}} = \frac{1.496 \times 10^8\,\mathrm{km}}{3.156 \times 10^7\,\mathrm{s}} \approx 4.74\,\mathrm{km}\,\mathrm{s}^{-1}
$$

Therefore:

$$
v_t = 4.74 \frac{\mu}{p}\,\mathrm{km}\,\mathrm{s}^{-1}
$$

Where $\mu$ is measured in arcseconds per year and $p$ is measured in arcseconds.

> **Question 1**: In January 2025 the position of a star is precisely measured. Exactly one year later in January 2026 the position is measured again and the star is found to have shifted by 0.6$^"$. If the parallax of this star is 0.2$^"$ what is the proper motion and tangential velocity of this star?
>
> Proper motion is angular displacement over time, so $0.6^"$ in one year means $\mu = 0.6^"$/yr. Therefore
>
> $$v_t = 4.74 \frac{\mu}{p} = 4.74 \frac{0.6}{0.2} = 14.2\,\mathrm{km}\,\mathrm{s}^{-1}$$
>
> **Question 2**: A star has a tangential velocity of 200 km/s. 
> - If the star is 10 pc away, what is its proper motion?
>
> $$ v_t = 4.74 \frac{\mu}{p} \rightarrow \mu = \frac{p v_t}{4.74} $$
>
> Distance of 10 pc means a parallax of $p=1/d = 0.1^"$ so
>
> $$ \mu = \frac{0.1 \times 200}{4.74} = 4.2^"/\mathrm{yr} $$
>
> - If the star is 100 pc away, what is its proper motion?
>
> Distance of 100 pc means a parallax of $p=1/d = 0.01^"$ so
>
> $$ \mu = \frac{0.01 \times 200}{4.74} = 0.4^"/\mathrm{yr} $$
>
> - Given your answers, what kind of stars are likely to have the largest proper motions
>
> Closer stars are more likely to have higher proper motions.
>

**A star can have a large proper motion because it is moving very fast, is nearby or both**. Before the Gaia survey gave us precise distance measurements to more than a billion stars, the best way to find nearby stars was to measure proper motions (usually much larger than parallaxes and hence easier to measure) and search for stars with the largest values. This allowed us to distinguish between different types of stars, even without a distance measurement or a spectrum.

> **Question**: Two stars are found with the same apparent magnitude and colour index $B-V=0$. If star 1 has a large proper motion and star 2 has no detectable proper motion, which is more likely to be a white dwarf and which is more likely to be a main sequence A type star?
>
> Star 2 is more likely to be at a larger distance, so the distance modulus will be larger, hence it's absolute magnitude will be smaller (i.e. brighter). Therefore it is more likely to be the more luminous star, which is the main sequence A star. Star 1 is likely nearby, with a smaller distance modulus and hence larger (fainter) absolute magnitude. It is likely to be the white dwarf, since we know these are less luminous than main sequence A type stars.
>

Proper motions of stars are generally quite small (although often larger than their parallaxes). The star with the largest proper motion, Barnard’s star, moves around 10.4 arcseconds every year. Nevertheless over significant periods of time, the proper motions of stars can build up to quite significant changes. In recent years ESA’s Gaia satellite has measured extremely small proper motions as well as parallax measurements, with typical uncertainties of $\pm 0.00006$ arcseconds per year, such that it is capable of identifying the motion of stars in other galaxies such as the LMC (a nearby satellite galaxy of the Milky Way), from which its clockwise rotation can be seen, as illustrated in figure [2](#figlmcrot):

```{figure} figures/Rotation_of_the_LMC.png
:name: figlmcrot
:align: center
:alt: Image from the European Space Agency showing the movement of stars in the LMC, as measured by the Gaia mission
```

## Radial velocity and Doppler shift 

The other component of space velocity is the line of sight or **radial velocity**. Clearly, any motion of the star in this direction is not going to result in a movement of the star in the sky, so how can we measure this component? Fortunately we can measure the radial velocity of celestial bodies using the **Doppler shift**

```{figure} figures/dopper.png
:name: figdoppler
:align: center
:alt: Illustration of the Doppler effect
```

The cause of the Doppler shift is shown in figure [3](#figdoppler). Imagine a star which is moving away from us as it emits light. We can think of the light as being stretched out because of the movement of the star. We can work out how much the light is stretched out using some simple maths. What is the time taken by the star to emit one wavelength of light? Let us call the wavelength emitted by an object at rest $\lambda_0$. Since the wave travels at the speed of light, the time between peaks is given by

$$
\Delta t = \frac{\lambda_0}{c}.
$$

Now consider the star as it moves away from us, with a radial velocity of $v_r$. It still takes the same time to emit one wave, $\Delta t$. However, in that time, the star itself has moved a distance

$$
v_r \Delta t = \frac{v_r \lambda_0}{c}
$$

The distance between successive peaks of the light is given by the old wavelength $\lambda_0$, plus the extra distance moved by the star. So the new wavelength, $\lambda^{\prime}$, is given by

$$
\lambda^{\prime} = \lambda_0 +  \frac{v_r \lambda_0}{c},
$$

Rearranging gives the **Doppler equation**:

$$
\frac{\lambda^{\prime} -\lambda_0}{\lambda_0} \equiv \frac{\Delta \lambda}{\lambda_0} = \frac{v_r}{c}.
$$

The quantity $\Delta \lambda$ is called the Doppler shift. An object moving away from us has a positive value of$v_r$. That means the Doppler shift is positive, the wavelength increases, and so the emitted light becomes increasingly red. We say the light has been redshifted. Conversely, if an object moves towards us the emitted wavelength becomes shorter, and the light is blueshifted.

### Measuring Doppler shifts

```{figure} figures/dshift.png
:name: figdshift
:align: center
:alt: Spectrum of an A star at rest and shifted by 100 km/s
```

So how do we actually measure the Doppler shift of a star? Well, we know that the spectra of stars contain absorption lines at specific wavelengths from various elements in their atmospheres. Since we know what wavelengths these lines should have, any difference from this will give us the Doppler shift!

For example, figure [4](#figdshift) shows the spectrum of an A0V star showing the H$\alpha$ absorption line at rest (grey) and shifted by 100 km/s (black). Since we know the H$\alpha$ line has a wavelength of $\lambda_0 = 656$ nm (the rest wavelength), we can tell that the black line has been redshifted.

> **Question 1**: The spectrum of G3 star shows a strong Ca II line at 393.0 nm. If the rest wavelength of this line is 393.3 nm what is the velocity of this star in km/s?
>
> $\lambda^{\prime} = 393.0\,\mathrm{nm} = 3.930 \times 10^{-7}\,\mathrm{m}$
>
> $\lambda_0 = 393.3\,\mathrm{nm} = 3.933 \times 10^{-7}\,\mathrm{m}$
>
> $$\Delta \lambda = \lambda^{\prime} - \lambda_0 = 3.930 \times 10^{-7} - 3.933 \times 10^{-7} = -3.0 \times 10^{-10}\,\mathrm{m}$$
>
> $$ v_r = \frac{\Delta \lambda}{\lambda_0} c = \frac{-3.0 \times 10^{-10}}{3.933 \times 10^{-7}} \times 3.0 \times 10^8 = -228833\,\mathrm{m}\,\mathrm{s}^{-1} = -228.8\,\mathrm{km}\,\mathrm{s}^{-1}$$
>
> **Question 2**: The spectrum of this star also shows an absorption line of Na I at 589.15 nm. What is the rest wavelength of this line?
>
> $\lambda^{\prime} = 589.15\,\mathrm{nm} = 5.8915 \times 10^{-7}\,\mathrm{m}$
>
> $$ \Delta \lambda = \frac{v_r}{c} \lambda_0 = \frac{-228833}{3 \times 10^8} \lambda_0 = -0.00076\lambda_0$$
>
> $$\Delta \lambda = \lambda^{\prime} - \lambda_0 = 5.8915 \times 10^{-7} - \lambda_0 = -0.00076\lambda_0$$
>
> $$ \lambda_0 = 5.8960 \times 10^{-7}\,\mathrm{m} = 589.60\,\mathrm{nm}$$
>

Note in the example above how the calcium line shifted by $\Delta \lambda = -0.30$ nm, while the sodium line shifted by $\Delta \lambda = -0.45$ nm. The light is not shifted linearly with wavelength, it is stretched, so longer wavelengths get shifted by a larger amount (i.e. all wavelengths are shifted by $\Delta \lambda / \lambda_0$)

### Relativistic velocities

The Doppler equation is only strictly correct when the velocity of the star is much smaller than the speed of light ($v_r \lesssim 0.1 c$). As we’ll see towards the end of the module, when we look at very distant galaxies they appear to be moving away from us at extraordinary speeds (larger than the speed of light if you use the standard Doppler equation!). To correct for this we need to account for special relativity. This is beyond this module, so I will just state the answer here as the **relativistic Doppler equation**:

$$
\frac{\Delta \lambda}{\lambda_0} = \left(\frac{1+v_r/c}{1-v_r/c}\right)^{\frac{1}{2}} - 1
$$

However, for most observations of stars in our Galaxy we can just use the standard Doppler equation.

## Space velocities

With both tangential and radial velocities we can finally calculate the space velocity of a star: 

$$
v_s^2 = v_t^2 + v_r^2
$$

Note that this is the velocity of the star relative to the Sun. If we want to know the true velocity of the star in its orbit around the galaxy we need to correct for the Sun’s motion through the Galaxy. However, correcting for the Sun’s motion is complex and beyond this module.

However, even without correcting for the Sun’s velocity around the Galaxy, stars with large space velocities are clearly on unusual orbits around the Galaxy (or at least, or orbits very different to the Sun). Astronomers have classed stars into three broad categories based on their space velocities:

- **‘Normal’ stars** - on broadly circular orbits around the Galaxy similar to the Sun (most stars)
- **‘Runaway’ stars** - stars with space velocities $>100$ km/s. These were probably in binaries where the companion star exploded!
- **‘Hypervelocity’ stars** - stars with space velocities $>1000$ km/s. These are moving so fast they are escaping the Galaxy! Likely due to interactions with the supermassive black hole in the centre of our Galaxy

We'll talk a bit more about runaway and hypervelocity stars next semester. We'll also see how space velocities allow us to distinguish different components of the Galaxy. Hopefully this has shown you that the space velocity of a star is a useful number to measure.

## Summary

- Stars are not static but move through the Galaxy relative to the Sun (and each other)

- The velocity of a star relative to the Sun is known as the space velocity ($v_s$), which is a combination of its tangential velocity ($v_t$) and radial velocity ($v_r$):

$$
v_s^2 = v_t^2 + v_r^2
$$

- We measure the tangential velocity of a star from its proper motion ($\mu$ in arcsec/yr) and parallax ($p$ in arcsec):

$$
v_t = 4.74 \frac{\mu}{p}\,\mathrm{km}\,\mathrm{s}^{-1}
$$

- In general, nearby stars have larger proper motions, hence this can be used as a proxy for distance, although more distant stars can still have large proper motions if they are moving very fast

- We measure the radial velocity of a star using the Doppler effect and measuring the change in the position of spectral lines:

$$
\frac{\lambda^{\prime} -\lambda_0}{\lambda_0} \equiv \frac{\Delta \lambda}{\lambda_0} = \frac{v_r}{c}
$$

Where $\lambda^{\prime}$ is the observed wavelength, $\lambda_0$ is the rest wavelength and $c$ is the speed of light

- If a star is moving away from us its light is shifted to longer wavelengths - redshifted

- If a star is moving towards us its light is shifted to shorter wavelengths - blueshifted

- For very large velocities ($v_r \lesssim 0.1 c$) we need to use the relativistic Doppler equation:

$$
\frac{\Delta \lambda}{\lambda_0} = \left(\frac{1+v_r/c}{1-v_r/c}\right)^{\frac{1}{2}} - 1
$$

- The measured space velocities of stars indicate three broad groups of stars:
    - Normal - Stars with mostly circular orbits around the galaxy, similar to the Sun
    - Runaway - Stars with space velocities $> 100$ km/s. Used to be part of a binary star, but their companion exploded
    - Hypervelocity - Stars with space velocities $> 1000$ km/s. Interacted with the supermassive black hole in the centre of the Galaxy and are now being flung out of the Galaxy
