# Lecture 2: Astronomical distances
 
In this lecture we will look at how we measure the positions of stars in the night's sky. From this we will see how we can measure the sizes of stars and determine how far away they are.

## Angles

Before we discuss the sizes and distances of astronomical objects it’s worth briefly explaining how astronomers measure the positions of stars. Astronomers observe the ‘celestial sphere’. When we observe the separation between objects, we observe an angular separation (the physical separation depends on the distance). Because the night's sky is so huge, while stars can be very close together, we break down angles into smaller segments. So angles are typically quoted in degrees($^\circ$), arcminutes ($'$), and arcseconds ($''$), where $1^\circ = 60' = 3600''$. However, recall that the SI unit of angle is the radian ($\mathrm{rad} = \mathrm{deg} \times \pi / 180$).

Astronomers measure the positions of objects on the sky using **Right Ascension** (RA, measured in degrees or hours), and **Declination** (Dec, measured in degrees). You can think of RA as the equivalent of longitude and Dec as the equivalent of latitude. However, because of the rotation of the Earth the local position of stars (*altitude* - how far above the horizon and *azimuth* - the angle clockwise from the north) is constantly changing. Astro students will spent a lot of time learning how to translate between these values. However, this is **NOT** needed for this module. For this module you only need to remember that the position of an object on the sky is given by its RA and Dec, which are both angles

## Angular sizes

It’s worth thinking about how we intuitively estimate the sizes and distances to objects in our everyday lives. We do this (without even thinking about it) through apparent angular size and/or using our stereoscopic vision

Consider a spherical object of radius $R$ a large distance away ($d$):

```{figure} figures/parallax2.png
:name: figasize
:align: center
:alt: Illustration of the angular size of a sphere
```

When viewed from position A the sphere has an apparent angular size measured from B to C, i.e. the angle $\alpha$. Basic trigonometry tells us that:

$$
\sin \left( \frac{\alpha}{2} \right) = \frac{R}{d}
$$

Because the object is so far away $R << d$ and hence $\alpha << 1$ and we can use the small angle approximation to simplify this equation to:

$$\begin{eqnarray}
\sin \left( \frac{\alpha}{2} \right) & \approx & \frac{\alpha}{2} = \frac{R}{d} \\
\alpha & \approx & \frac{2R}{d}
\end{eqnarray}$$

Which relates the distance, radius and angular size of a star. So in principle, if we can measure the angular size of a star and know how large it truly is, then we can measure its distance.

> **Question**: What is the angular size (in arcseconds) of the Sun as seen from Earth?
>
> $$
  \alpha_\odot \approx \frac{2 R_\odot}{1\,\mathrm{au}} \approx \frac{1.39 \times 10^9}{1.50 \times 10^{11}} \approx 0.0093\,\mathrm{rad} = 0.533^\circ = 1918''
  $$
>

> **Question**: What is the angular size (in arcseconds) of a nearby star?
>
> $$
  \alpha_* \approx \frac{2 R_\odot}{1\,\mathrm{pc}} \approx \frac{1.39 \times 10^9}{3.09 \times 10^{16}} \approx 4.51 \times 10^{-8}\,\mathrm{rad} = 2.58 \times 10{^{-6}}^\circ = 0.009''
  $$
>

### The diffraction limit

For modern telescopes resolutions of $<0.1$ arcsec are possible. The bigger a telescope, the smaller its angular resolution which is set by the diffraction limit (and the atmosphere which we’ll talk about later). The limiting angular resolution, $\Theta$, of a telescope is (in radians):

$$
\Theta = 1.22 \frac{\lambda}{D}
$$

where $\lambda$ is the wavelength of the light being observed and $D$ is the diameter of the telescope mirror. This equation essentially tells us how spread out the light of an unresolved source will be. For example, for the Hicks 16 inch telescope ($D=0.4$ m) observing at optical wavelengths ($\lambda = 500\,\mathrm{nm} = 5 \times 10^{-7}$ m), the theoretical diffraction limit is $\Theta = 1.53 \times 10^{-6}$ radians $= 0.35''$. In practice the atmosphere limits this to more like 2 to 3 arcseconds in Sheffield. We can’t see any details at angular scales smaller than this. So this means that actually resolving stars (i.e. measuring their angular sizes) is not really possible and we need another method to measure the distances to astronomical objects.

## Trigonometric parallax

What we observe are the relative positions of objects on the celestial sphere, and we measure angles. What we’d really like to know is how far away things are. Are two things close together on the sky really close together in space? If they are, how can I turn my angle into a distance?

**Parallax** is the name given to the phenomenon where an object appears to move, relative to the background, when viewed along two different lines of sight. Parallax is easily experienced by holding your thumb up at arms length and then closing one eye, and then the other. Your thumb appears to move relative to the background. The effects of parallax mean that each eye sees a subtly different scene; having two eyes with overlapping fields of view is what allows your brain to measure the distances to everyday objects and gives you depth perception.


```{figure} figures/parallax3.png
:name: figpar
:align: center
:alt: A figure demonstrating how parallax is measured, via the angle between the Sun, a distant star and the Earth
```

In astrophysics, parallax is the **only** method we have for obtaining *direct* measures of distance for objects outside our solar system. The way it works is illustrated in figure  [2](#figpar). As the Earth moves round the Sun, we observe different lines of sight towards a nearby star. Because nearby objects experience larger parallax than further objects (it should hopefully be obvious why, from figure [2](#figpar)), the nearby star appears to move, relative to the distant, background stars. From figure [2](#figpar) we can see that we can draw a triangle and basic trigonometry again tells us:

$$
\tan p = \frac{\text{Earth-Sun distance}}{d} =  \frac{1\,\mathrm{au}}{d}
$$

Where the Earth-Sun distance is known as an astronomical unit (au or AU), which is $1.50 \times 10^{11}$ m. Again $p$ will be a very small angle, so we can use the small angle approximation $\tan p \approx p$ to simplify this to:

$$
d\,[\text{in m}] = \frac{1.50 \times 10^{11}}{p\,[\text{in radians}]}
$$

We can make life much easier for ourselves by some careful choice of units. For a start, parallax angles are so small that a radian is an awkward unit. We would be better off using arcseconds. Secondly, the Earth-Sun distance and typical stellar distances are too large to be easily measured in metres. What we will do is define a new unit, the parsec, so that an object at a distance of 1 parsec (1 pc) will have a parallax of 1 arcsecond. If we do this, the parallax equation becomes:

$$
d\,[\text{in pc}] = \frac{1}{p\,[\text{in arcsec}]}
$$

How large is a parsec? Basic trigonometry reveals that a parsec is 206,265 AU, $3.09 \times 10^{16}$ m, or 3.26 light years. It is a very convenient unit for distances in astronomy as it turns out to be the typical distance between stars in this part of the galaxy. We will be using this unit throughout this module. 

### Typical parallaxes

Recall the diffraction limit of a telescope meant that resolving even nearby stars is not practical. What about measuring their parallaxes? Let's look at one of the closest stars to the Sun: Alpha Centauri. It is located at a distance of just $d=1.33$ pc. So what is its parallax?

$$
p_\text{alpha cen} = \frac{1}{1.33} = 0.75''
$$

Although this is still challenging to detect, this is possible. For reference, this is roughly the same angle as that subtended by a 2 pence piece at a distance of 5km! However, since this is one of the closest stars, this is pretty much as large as parallaxes get. For example, the star Betelgeuse (one of the brightest in the sky) has a parallax of only $0.005''$ (=200 pc). A star at the centre of our galaxy (8 kpc away) would have a tiny parallax of just $0.0001''$

As an historical aside, the difficulty of observing parallax was one of the main reasons the Heliocentric model of the Solar System took so long to be accepted. In general, people assumed that the stars were not much further away than the planets of our own Solar System. Since they didn’t show large parallaxes, the logical conclusion was that the Earth itself did not move. The first successful measurement of stellar parallax did not come until 1838, when Friedrich Bessel measured the parallax of 61 Cygni to be $\sim0.3''$. Modern measurements of parallax have achieved an astonishing level of accuracy. By moving to space, we can overcome the blurring effects of the atmosphere and measure very small shifts in stellar positions. Up until recently, the highest precision of stellar parallaxes was achieved by the Hipparcos satellite, which achieved accuracies of roughly $\pm0.001''$ ($\pm 1$ milliarcsec) for the brightest stars. The current state of the art is ESA’s Gaia satellite, whose third data release (DR3) achieved precisions of $\pm 0.00004''$ ($\pm 0.04$ milliarcsec - that's the equivalent angular size of a 10p coin at 100,000 km!) for the billion brightest stars in the sky.

## Summary

- Astronomers measure angles on the celestial sphere. The position of a star can be quoted in terms of its right ascension (RA - equivalent to the longitude on the sky) and its declination (Dec - equivalent to the latitude on the sky)
- The SI unit of angle is the radian. However, in astronomy we generally use degrees, arcminutes (=1/60 of a degree) and arcseconds (=1/60 of an arcminute, 1/3600 of a degree). Make sure you use the right units in an equation (not always obvious in astronomy)!
- For a spherical object like a star (with a radius $R$) its angular size ($\alpha$) is related to its distance ($d$) via $\alpha \approx 2R/d$
- Due to the diffraction limit, the angular sizes of stars are too small to be resolved practically, so this isn’t a useful way to measure distances
- Astronomers measure the distances to nearby stars using the trigonometric parallax method: $d = 1 / p$, where $d$ is in units of parsecs and $p$ is in units of arcseconds.
- This method defines the parsec distance unit (1pc = $3.09 \times 10^{16}$ m) as the distance that subtends 1 arcsecond over 1 au
- The parallax method is the only way to directly measure the distances to objects outside our solar system. All other methods are calibrated from these measurements