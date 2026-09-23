# Lecture 1: Introduction
 
The first half of this lecture is an introduction to the course and includes important information about how the course will run and be assessed. The second half of the lecture is a recap of some very basic concepts that most people should already be familiar with.

## About the course

This module will provide you with an understanding of important physical concepts and techniques involved in astrophysics, with an emphasis on how fundamental results can be derived from observations. You’ll apply basic physical principles to astrophysical problems, exploring topics such as planetary systems, the properties and evolution of stars and galaxies, as well as the origins and fate of the Universe.

More formal learning objective are:
1. Apply basic principles of electromagnetic radiation, thermal continuum radiation and kinetic theory to astrophysical problems.
2. Explain quantitatively energy levels in atoms and ions and qualitatively how these relate to the spectra of astrophysical sources.
3. Apply the basic principles of Newtonian gravity to determine masses of various astronomical systems from simple observations.
4. Explain the structure of the Milky Way and the evolution and fate of stars.
5. Explain observational evidence supporting our current understanding of the origin and evolution of the universe.

This course will cover all the key areas of modern astronomy and astrophysics, going from the basics and assumes no prior astrophysics knowledge. We’ll use plenty of the maths/physics that you learned during your A-levels and that you are covering in your other modules, but otherwise we will go over everything from the basics. There are likely to be some topics that some of you may have already come across, but the key is to get everyone up to the same level by the end of the module and there will definitely be new material for everyone at some point! Astro students will return to all of these topics multiple times throughout their degree. For everyone else this module should give you a good foundation in astrophysics and there are plenty of links to non-astro material throughout the course.

Textbooks are an excellent source of extra information and explanation. There is no requirement to use a textbook in this module, but they can help if you are struggling with a concept. See the Blackboard site for suggestions, but any recent astronomy textbook or university website should be a good source. I particularly recommend ‘An Introduction to Modern Astrophysics’ by Carroll & Ostlie. However, do note that this (and most) textbooks will go up to a much more advanced level than this module. But if you are an astronomer you will do everything at a much higher level later anyway. The web is a great resource but be careful because the web does contain some incorrect information (even wikipedia!). AI tools can be useful for summarising text for you or pointing you in the right direction when you get stuck, but they are a poor way to learn new concepts.

### Assessment

This course is assessed via:

1. A 1.5 hour exam in January, covering the content from semester 1 (40% of your final grade).
2. A 1.5 hour exam in May, covering the content from semester 2 (40% of your final grade).
3. 4 homeworks (2 in semester 1, 2 in semester 2). Each homework is worth 5% of your final grade

### Bonus material

At the end of some lectures I will present some additional content beyond the course material. These slides are designed to give you a little extra information or context for the slides in the lecture as well as highlighting some of the science done here at the University of Sheffield.

However, I would never ask an exam question about anything on these extra material slides and I don’t expect you to know this material. I will also **not** cover this extra material in these notes.

## Astronomy/astrophysics

Astronomy and astrophysics are the science of the formation and evolution of the Universe and its contents. This covers everything from small asteroids in our solar system up the the entire Universe and everything in between. 

Astronomy is a rather unusual branch of science because we cannot perform experiments, but instead rely on passive observations mainly through electromagnetic radiation obtained through telescopes. Worse still, because most astronomical processes occur on timescales of millions or even billions of years, we only see a single snapshot in time. Fortunately, the Universe is very big! So we can see one snapshot in the life time of a star in one part of the Universe and see a different snapshot of a similar star elsewhere. Our job is then to understand how these snapshots fit together to tell the larger story of the evolution of the Universe.

There is remarkably little that we can actually directly measure for a star. It is essentially its position, brightness and colour (or spectrum, i.e. how its brightness changes with wavelength). We can also measure how all these quantities change with time. Amazingly, from just this small amount of data we can determine a huge amount of information about stars, from their fundamental parameters (e.g. mass, radius) to their evolution and final fates.

### Units and scale

Units and scales in astrophysics are truly 'astronomical', generally having values far larger than anything we are used to here on Earth. As such, while SI units are still used in most equations they are not usually sensible units to use when talking about astronomy. This is because we typically need numbers to have values between a few and a few hundred to easily compare them in our head. So, for example, it is much easier to say that one star is 8 parsecs away and another is 45 parsecs away rather than saying one is $2.5 \times 10^{17}$ m and the other $1.4 \times 10^{18}$ m away.

You will often see number written in shorthand powers of 10 (e.g. km for 1000 m, Gyr for $10^9$ years etc.). As a reminder the shorthand for powers of 10 are:
- n (nano) $= 10^{-9}$
- $\mu$ (micro) $= 10^{-6}$
- m (milli) $= 10^{-3}$
- k (kilo) $= 10^{3}$
- M (mega) $= 10^{6}$ (million)
- G (giga) $= 10^{9}$ (billion)

This also means that we often work in log space in astrophysics. We are used to thinking in linear space in our every day life (i.e. this thing is about twice the size of that thing etc.), but it's a good idea to get used to thinking of things in log space (i.e. this thing is an order of magnitude larger than that thing etc.). This will make some of the concepts easier to follow and give you an idea if the answers your giving on an exam are likely to be right!

## Light

As previously mentioned, we cannot perform experiments in astronomy and so rely on observations to guide our understanding. Almost all of these observations use light (electromagnetic radiation) as the main tool (although neutrino and gravitational wave observations are also possible and we will cover these later).

We detect light from distant objects and can determine the temperature, density, composition, kinematics etc. of the body that emitted that light. If the light passes through any intervening material (e.g. gas and dust) it can tell us about the properties of that material as well. So an understanding of how light behaves and is emitted, absorbed, scattered etc. is essential for astronomy and we will spend much of this semester on this topic

As in most areas of physics, in astrophysics it is best to think of light as both:
- a **wave** with a particular frequency/wavelength
- a **particle** - a photon - with a particular energy

### The wave nature of light

```{figure} figures/double_slit_schematic.png
:name: fig-1
:align: center
:alt: An illustration of the double-slit experiment
```

It is easy to demonstrate that light behaves like a wave. The famous Young’s slit experiment is an elegant demonstration (see figure [1](#fig-1)). In this experiment, a thin plate with two parallel slits are illuminated by a single light source, and the light passing through the slits strikes a screen behind them. When we look on the screen, we see a diffraction pattern, made up of a series of bright and dark fringes. The diffraction pattern is easily understood if we think of light as a wave propagating through some medium, like water waves on a lake. In our experiment, each slit acts as a source of light waves; a wavefront of light spreads out from each slit. The two wavefronts of light hit the screen, and the brightness of light at that point depends on how the wavefronts interfere. If the light waves are in **phase** (if the peaks of both waves line up), then we get a bright region. If the two waves are out of phase (the peak of one wave corresponds to a trough in the other), the light waves cancel out, and we see a dark region (see the right-hand side of figure  [1](#fig-1)).

Like any wave, its speed of propagation is given by the wave equation:

$$
c = \nu \lambda
$$

Where $c$ is the speed of light ($3 \times 10^8$ m s$^{-1}$), $\nu$ is the frequency and $\lambda$ is the wavelength.

### The particle nature of light

```{figure} figures/Photoelectric_effect.png
:name: fig-2
:align: center
:alt: An illustration of the photoelectric effect
```

Whilst it is easy to demonstrate that light behaves like a wave, it is also possible (though nowhere near as easy!) to demonstrate that light behaves like a particle. When a metal plate is illuminated with blue or ultraviolet light, electrons absorb the energy from the light, and can escape from the metal. This phenomenon is known as the photoelectric effect. If light is a wave, we might think that the energy of the escaping electrons would increase as the **intensity** of light increased, but the frequency of that light wouldn’t matter. In fact, the energy of the released electrons increases in proportion to the frequency of the light, and below a certain frequency, **no** electrons are emitted from the metal at all (see figure [2](#fig-2)). It is extremely difficult to explain this result by thinking about light as a wave.

The photoelectric effect's dependence upon frequency was **predicted** by Einstein, in 1905, based upon a model of light as particles of light, called photons. He suggested that each photon has an energy ($E$) which is proportional to its frequency,

$$
E = h \nu
$$

where $h$ is Planck's constant ($6.6 \times 10^{-34}$ J s). An electron requires a certain amount of energy to free it from the metal. If we call this amount of energy $W$ (known as the work function) then the energy of the freed electron should be given by $E = h \nu - W$. Thus, the energy of the emerging electron is proportional to the frequency of the incident light, just as we see in the photoelectric effect. What happens if the frequency of the light is reduced, so that the energy carried by the photons is less than $W$? In this case, no single photon has enough energy to liberate an electron, and so no electrons can escape the metal. These were the predictions made by Einstein for the behaviour of the photoelectric effect. Einstein's predictions of the frequency dependence of the photoelectric effect, based upon the photon model, were confirmed in painstaking experiments by Millikan in 1913-1914. Although Millikan didn't believe in the particle nature of light at the time, his experiments earned him the Nobel prize, and gave tremendous support to the picture of light as discrete particles of light.

The photoelectric effect tells us that each photon has an energy given by $E = h \nu$. Photons also have a momentum, given by $p = E / c = h \nu / c$, although to understand why requires us to study Einstein’s theory of special relativity, which is beyond this module.

### The wave-particle nature of light

So we have some experiments which show that light behaves as a wave, and other which show quite clearly that light behaves as a particle. In fact, there are even experiments that show that light can behave as both a particle and a wave at the same time! We are going to go back to the Young’s slit experiment described earlier, but perform an experiment in which we reduce the intensity of the light so much that only one photon illuminates the plate with the slits at any one time. Now, let us put a special camera in place of the screen, that can detect each photon as it arrives at the screen. What we find is astonishing. The light is clearly behaving like photons, because we see each one hit the screen individually. The location of each photon as it hits the screen is seemingly random; one photon arrives at a given location and a moment later another photon arrives somewhere else. Over time, however, as we watch the photons arrive one-by-one, we find more photons are hitting the screen where the bright regions of the original diffraction pattern were! How can this be? The diffraction pattern was made by the interference of waves of light. The photons are going through the slit one-by-one and so cannot be interfering with each other. What is going on is that the photons are interfering with themselves; behaving as a particle and a wave at the same time. Thus, whilst light sometimes behaves as a wave, and sometimes as a particle, in reality it is neither. The true nature of light is much stranger, and is given by quantum mechanics, which you will study later in the Physics course. In the remainder of this module, we will choose to describe light as either a particle or a wave, depending on which suits us most!

### The electro-magnetic spectrum

```{figure} figures/emwaves.jpg
:name: fig-3
:align: center
:alt: An illustration of the wave-like nature of light
```

If light is a wave, what is it a wave **in**? The answer is that light is an electro-magnetic wave. Modern theory describes light as electric and magnetic fields which oscillate in phase, perpendicular to the velocity of propagation, but in planes oriented at 90 degrees to each other. Confused? Have a look at figure [3](#fig-3).

Light of different frequencies is referred to by different names; visible light is only a tiny portion of the electro-magnetic spectrum, which is shown in figure [4](#fig-4). In astronomy one of the most useful techniques available to us is to exploit the full electro-magnetic spectrum. Because light is described both by the wave equation ($c= \nu \lambda$) and by $E= h \nu$, we can describe a position on the electro-magnetic spectrum by wavelength, frequency, or energy. Visible light (frequencies around $10^{15}$ Hz) tells us much about the thermal emission from stars and galaxies, but infrared and microwave radiation (wavelengths from 1 micron to 1 cm) can show us the location of very cool stars and dust, whilst high-energy radiation ($\gamma$-rays, X-rays and UV emission) tells us about the most energetic processes in the Universe.

```{figure} figures/EM_spectrum.png
:name: fig-4
:align: center
:alt: The electromagnetic spectrum
```

## Summary

- There are a huge range of scales in astronomy, meaning that we frequently work in log space. This also means that astronomy has many unique (non-SI) units
- Almost everything we know about astronomical objects is determined by the light that they emit. Understanding how the properties of astronomical objects changes that light is what astronomers do!
- Light can be described as both a wave and particle. In this module we will frequently switch between these two scenarios depending on the situation
- The wave equation is $c= \nu \lambda$
- The energy of a photon is given by $E = h \nu = h c / \lambda$