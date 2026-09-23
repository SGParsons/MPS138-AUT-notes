# Lecture 18: Measuring masses 1

Having dealt with the theory of gravity, let’s start to use it to measure mass. The mass of an object is probably the most fundamental and important measurement we can make for an object (for example, a star’s brightness, lifetime and evolution are mainly determined by its mass). In almost all cases, measuring the mass of an object involves measuring the effect of its gravity on nearby objects. We will start with a example which is close to home; the masses of planets in our solar system.

## Planets in the solar system

Recall that, for a star and a planet, the general form of Kepler’s third law is:

$$
P^2 = \frac{4 \pi^2 a^3}{G (M_* + m_p)}
$$

We can directly measure $P$ and $a$, but we can see that Kepler's law only tells us the **sum of the masses**. Even worse, the mass of the star will be much larger than the mass of the planet, meaning that any error on $M_* + m_p$ will lead to huge uncertainties on the mass of the planet. So how can we actually measure the masses of the solar system planets? And can we do it in a way that doesn't rely on adding the masses together?

```{figure} figures/moon_meas.png
:name: figmoons
:align: center
:alt: Diagram of a moon in orbit around a planet, which is in turn in orbit around a star
```

If a planet has a moon we can use Kepler’s law to calculate the **ratio** of the masses, which is far more useful than the sum of the masses, particularly when one mass is much larger than the other. Figure [1](#figmoons) shows the geometry. We have a planet of mass $m_p$ in orbit a distance $a_p$ from the star of mass $M_*$. Orbiting the planet is a moon of mass $m_m$ at a distance $a_m$. We can treat the two systems separately and use Kepler's 3rd law to determine the period of the planet around the star

$$
P_p^2 = \frac{4 \pi^2 a_p^3}{G (M_* + m_p)},
$$

and the moon around the planet

$$
P_m^2 = \frac{4 \pi^2 a_m^3}{G (m_p + m_m)}.
$$

We can then take the ratio of these two periods

$$ \begin{eqnarray}
\left( \frac{P_p}{P_m} \right)^2 & = & \left( \frac{a_p}{a_m} \right)^3 \left( \frac{m_p + m_m}{M_* + m_p} \right) \\
 & = & \left( \frac{a_p}{a_m} \right)^3 \frac{m_p}{M_*} \left( \frac{1 + m_m/m_p}{1 + m_p/M_*} \right).
\end{eqnarray} $$

Now we can use the very different masses to our advantage. Because $m_m \ll m_p$ and $m_p \ll M_*$ we can simplify the last bracket, since $1+m_m/m_p \approx 1$ and $1+m_p/M_* \approx 1$ and hence the entire last term is roughly 1. Therefore:

$$
\frac{m_p}{M_*} = \left( \frac{P_p}{P_m} \right)^2 \left( \frac{a_m}{a_p} \right)^3.
$$

Thus the relative mass of any planet with a moon can be found once the periods and semi-major axes of the moon and planet are known. The periods are easy to measure by tracking the motion of planets in the night sky, and the same data can yield distances (hence semi-major axes) using the parallax method.

### Absolute planetary masses

The equation above yields the masses of the planets in the Solar system, relative to the mass of the Sun, $M_*$. If we could measure the absolute mass of a single planet, we can find the mass of the Sun and hence the masses of all the other planets with moons. In a rare case of astronomy progressing by experiment, the mass of the Earth was measured in a beautiful experiment by Henry Cavendish in 1798 (more than 100 years after the Principia was published).

```{figure} figures/Cavendish_fig.png
:name: figcavendish
:align: center
:alt: Diagram of Cavendish's experiment to measure the mass of the Earth
```

Cavendish’s experiment is shown (in sketch form) in figure [2](#figcavendish). He attached a bar holding small masses to a torsion wire and placed two much larger masses close by. The large masses were equidistant from the smaller, test masses - a distance $r$. By considering the forces on the small masses due to the large masses, and the Earth, Cavendish could calculate the mass of the Earth.

The force on the test masses due to the large masses is

$$
F_p = \frac{G m M_p}{r^2},
$$

and the force on the test masses due to the Earth is

$$
F_E = \frac{G m M_E}{r_E^2}
$$

Taking the ratio of these forces gives:

$$
\frac{F_E}{F_p} = \frac{r^2}{r_E^2} \frac{M_E}{M_p}
$$

or

$$
M_E = \frac{F_E}{F_p} \left( \frac{r_E}{r} \right)^2 M_p.
$$

All of the quantities on the right hand side of this equation can be measured. $F_p$ is measured from the twist of the torsion wire. $F_E = m a$ can be measured by measuring the gravitational acceleration of the test particles when dropped – The distance $s$ travelled in a time $t$, under constant acceleration $a$ is $s = at^2/2$. The radius of the Earth is easily measured using geometrical techniques. $r$ is directly measured in the experiment and $M_p$ is already known beforehand.

In this way, Cavendish determined the mass of the Earth, and hence the absolute mass of all the planets with moons. Cavendish’s equipment was remarkably sensitive. The force involved in twisting the torsion balance was very small, roughly equivalent to the weight of a large grain of sand. To prevent air currents and temperature changes from interfering with the measurements, Cavendish placed the entire apparatus in a wooden box about 0.6 m thick, 3 m tall, and 3 m wide, all in a closed shed on his estate. Through two holes in the walls of the shed, Cavendish used telescopes to observe the movement of the torsion balance’s horizontal rod. The motion of the rod was only about 4mm, and Cavendish had to account for the constant swaying of the rod, which was never still. Cavendish’s experiment was repeated many times, but his accuracy wasn’t bettered for nearly 100 years.

## Stellar masses

It is phenomenal to consider that we can measure the mass of stars so impossibly distant that the light we see from them is hundreds of years old. All of the direct measurements of stellar masses we have come from stars in multiple systems; a collection of stars bound together by their own gravity. The most important of these are the binary stars - two stars which orbit each other around a common centre of mass. Binary stars are surprisingly common: over half of the stars visible to the naked eye are actually in binary systems. Binary systems are classified according to their observational characteristics. Different types of binary systems provide different ways of measuring mass, and some types of binary system allow a rich set of data to be collected. We will spend the rest of this lecture (and the whole of the next one) considering different types of binary systems in turn.

## Unresolved binaries

Recall that both diffraction and (more often) seeing limit the resolving power of a telescope (i.e. how small an angle the telescope can resolve on the sky). Typically this will be around 1$^"$ from the ground and a bit better from space. If two stars are closer together than this limit, then their light will blur together and the telescope will see just a single point - an **unresolved binary**. 

How bright will an unresolved binary be? If we know the magnitudes of the two individual stars then we can combine these to determine the total magnitude. However, since magnitudes are a logarithmic scale we can’t just add them. But we can add fluxes together (since this is a linear scale). Recall

$$
m - m_0 = -2.5 \log_{10} \left( \frac{F}{F_0} \right),
$$

where $F_0$ is the flux from the star Vega and $m_0 = 0$ is the apparent magnitude of Vega. Therefore

$$
F = F_0 10^{-0.4m}
$$

So adding two fluxes together gives us

$$
F_T = F_1 + F_2 = F_0 \left( 10^{-0.4m_1} + 10^{-0.4m_2} \right),
$$

which we can substitute back into our original equation to get

$$
m_T = -2.5 \log_{10} \left( \frac{F_T}{F_0} \right) = -2.5 \log_{10} \left(10^{-0.4m_1} + 10^{-0.4m_2} \right)
$$

Note how the $F_0$ term disappears. We don't need to know the flux of Vega to add magnitudes together. In fact, we can expand this to add together the magnitudes of an arbitrary number of stars:

$$
m_\mathrm{total} = -2.5 \log_{10} \left( \sum_{i=1}^N 10^{-0.4 m_i}  \right)
$$

Many types of binaries are unresolved systems, but there are still ways to track the individual stars (we'll see two methods in the next lecture). However, if the separation of the binary is larger than the resolution of our telescope then we will be able to see both stars and directly track their motion. These are known as **visual binaries**.


> **Question**: An unresolved binary system is composed of a G7V star with $m_V=10.8$ and $B-V=0.7$ and a K2V star with $m_V=11.7$ and $B-V=0.9$. The binary is 132 pc away.
>
> 1. What is the absolute $V$ band magnitude ($M_V$) of the binary?
>
> Using the distance modulus equation we can get the absolute magnitudes of the two stars:
>
> $$M_{V,1} = 10.8 - 5 \log_{10}(132/10) = 5.2$$
>
> $$M_{V,2} = 11.7 - 5 \log_{10}(132/10) = 6.1$$
>
> Then we add them together:
>
> $$M_{V,T} = -2.5 \log_{10} \left( 10^{-0.4 \times 5.2} + 10^{-0.4 \times 6.1} \right) = 4.8$$
>
> 2. What is the $B-V$ colour index of the binary?
>
> We've just calculated $M_{V,T}$ so we just need $M_{B,T}$ to calculate the colour index. Since we know the individual colours:
>
> $$B_1 - V_1 = 0.7 \rightarrow B_1 = 5.9$$
>
> $$B_2 - V_2 = 0.9 \rightarrow B_2 = 7.0$$
>
> Combine these:
>
> $$M_{B,T} = -2.5 \log_{10} \left( 10^{-0.4 \times 5.9} + 10^{-0.4 \times 7.0} \right) = 5.6$$
>
> So $M_{B,T} - M_{V,T} = 5.6 - 4.8 = 0.8$
>
> 3. Sketch a HR diagram indicating the location of the two individual stars and the binary system
>
> ```{figure} figures/bin_q.png
> :name: figunres
> :align: center
> :alt: HR diagram with an unresolved binary indicated
> ```
>
> Note how in figure [3](#figunres) the unresolved binary sits above the main sequence.


## Visual binaries

Just because two stars are close together on the sky, it doesn’t mean they are necessarily in a binary system. To be a visual binary we need to see the orbital motion of the stars, to know that they are gravitationally bound to each other. For a star to be a visual binary the components must be widely separated, and both components must be bright enough to detect. Visual binaries are very useful for measuring masses simply, with a minimum of observations.

```{figure} figures/circ_orbs.png
:name: figcorb
:align: center
:alt: Diagram of a binary system
```

In some visual binaries, we are fortunate that the orbital period is short enough that we can actually watch the stars move around their orbits. By patiently watching visual binaries, we can measure the size of the orbits. Figure [4](#figcorb) shows the geometry of a binary star system with circular orbits. From the definition of the centre of mass, we know that the sizes of the star’s orbits $r_A$ and $r_B$, are related through

$$
M_A r_A = M_B r_B.
$$

Therefore the **mass ratio** is:

$$
\frac{M_A}{M_B} = \frac{r_B}{r_A}.
$$

From images of the binary we measure the angular sizes of the orbits ($\alpha_A$, $\alpha_B$), which are small, so $r_A = d \alpha_A$ and $r_B = d \alpha_B$, where $d$ is the distance to the binary. If we substitute these into our mass ratio equation we get

$$
\frac{M_A}{M_B} = \frac{d \alpha_B}{d \alpha_A} = \frac{\alpha_B}{\alpha_A},
$$

so we can measure the ratio of the masses purely from the angular sizes of the orbits, without even knowing the distance to the binary! If do know the distance, then we can calculate the semi-major axis:

$$
a = r_A + r_B = d (\alpha_A + \alpha_B).
$$

Note that if $d$ is measured in pc and $\alpha_A$ and $\alpha_B$ are in arcsec then $a$ will be in au. Otherwise remember that $\alpha_A$ and $\alpha_B$ need to be in radians if working in SI. If we put this into Kepler's third law we find

$$
M_A + M_B = \frac{4 \pi^2 a^3}{G P^2} = \frac{4 \pi^2 d^3 (\alpha_A + \alpha_B)^3 }{G P^2}.
$$

Everything on the right hand side is measurable and now we know $M_A/M_B$ and $M_A + M_B$ we can solve for the individual masses!

### Orbital Inclination

```{figure} figures/incl.png
:name: figincl
:align: center
:alt: Diagram of an inclined binary system
```

Our discussion of using visual binaries to measure mass above presents quite a simplified picture. In reality, the analysis of the data is more complex because we do not know the **inclination** of the binary orbit to our line of site. The true situation is shown in figure [5](#figincl).

When we track the motion of stars in a visual binary, we do not see the true orbit, but the projection of the orbit onto the plane of the sky. Instead of measuring the true sizes of the orbits $r_A$ and $r_B$ we instead measure the projected sizes $r_A' = r_A \cos i$ and $r_B' = r_B \cos i$. This is also true of the angular sizes of the orbits, where the measured angular sizes are related to the true angular sizes via $\alpha_A' = \alpha_A \cos i$ and $\alpha_B' = \alpha_B \cos i$. Fortunately, we can still measure the mass ratio without knowing the inclination because

$$
\frac{M_A}{M_B} = \frac{\alpha_B}{\alpha_A} = \frac{\alpha_B'}{\cos i} \times \frac{\cos i}{\alpha_A'} = \frac{\alpha_B'}{\alpha_A'}
$$

Since the $\cos i$ terms cancel out, we don't need to know the inclination. However, we do need to know the inclination to measure the total mass, since we measure a projected semi-major axis

$$
a' = a \cos i = d (\alpha_A' + \alpha_B').
$$

Rearranging for the true semi-major axis gives

$$
a = \frac{d (\alpha_A' + \alpha_B')}{\cos i}.
$$

Substituting this into Kepler's third law we find

$$
M_A + M_B = \frac{4 \pi^2}{GP^2} \left( \frac{d (\alpha_A' + \alpha_B')}{\cos i} \right)^3.
$$

Therefore, whilst a visual binary can yield the mass ratio without knowing the orbital inclination or distance, a full solution for the individual masses needs knowledge of both the orbital inclination and distance to the binary. We might measure the distance using a parallax measurement, but how to measure the orbital inclination? It turns out that very detailed observations of the binary star orbits can tell us the orbital inclination as well.

```{figure} figures/incl2.png
:name: figincl2
:align: center
:alt: Visualisation of projecting an inclined circle onto a plane to get an ellipse
```

Figure [6](#figincl2) shows the basic idea. A circular orbit (shown in blue) is inclined to our line of sight at 45 degrees. It’s projection onto the plane of the sky is an ellipse. Therefore, a star on this orbit **appears** to follow an elliptical orbit. However, if the orbit is measured accurately, it is clear that something is not right. The star orbits on an elliptical orbit, but the centre of the orbit is **not** at one of the focii of the ellipse. Instead, the centre of the orbit is in the centre of the ellipse. Thus, the star appears to violate Kepler’s first law! Therefore the inclination of the true orbit can be determined by comparing the observed stellar positions with mathematical projections of various orbits onto the plane of the sky (something that is beyond this module).

Therefore, detailed measurements of the orbits of visual binaries can be used to measure the mass ratio, and the inclination of the binary orbit. Combined with a distance measurement, the total mass of the binary (and hence the individual stellar masses) can also be determined.

> **Question**: A face-on visual binary system is found in which one star moves in a circle with an angular diameter of $0.46^"$, while the other star moves in a circle with an angular diameter of $0.69^"$. The binary has a parallax of $0.05^"$ and an orbital period of 30.0 years.
>
> 1. What is the mass ratio of the binary?
>
> $$2 \alpha_A = 0.46^" \rightarrow \alpha_A = 0.230^"$$
>
> $$2 \alpha_B = 0.69^" \rightarrow \alpha_B = 0.345^"$$
>
> $$ \frac{M_A}{M_B} = \frac{\alpha_B}{\alpha_A} = \frac{0.345}{0.230} = 1.5 $$
>
> 2. What is the sum of the masses of the two stars?
>
> First we calculate the semi-major axis: $a = d (\alpha_A + \alpha_B)$. For this we need to distance we we can get from the parallax: $d = 1/p = 1/0.05 = 20$ pc. So the semi-major axis is
>
> $$a = 20 (0.345 + 0.230) = 11.5\,\mathrm{au}$$
>
> We can then use Kepler's 3rd law in solar units:
>
> $$ \left( \frac{M_T}{M_\odot} \right) = \left( \frac{a}{\mathrm{au}} \right)^3 / \left( \frac{P}{\mathrm{yr}} \right)^2  = \frac{11.5^3}{30.0^2} = 1.69$$
>
> So the sum of the masses is $M_T = M_A + M_B = 1.69\,M_\odot$
>
> 3. What are the individual masses of the two stars?
>
> We know that $M_A / M_B = 1.5$ and $M_A + M_B = 1.69\,M_\odot$, substitute the first equation into the second:
>
> $$1.5M_B + M_B = 1.69 \rightarrow M_B = \frac{1.69}{2.50} = 0.68\,M_\odot$$
>
> and hence $M_A = 1.5M_B = 1.5 \times 0.68 = 1.01\,M_\odot$
>

### A visual binary case study: Sirius

I've already mentioned Sirius in passing a few times throughout the module, but this star (the brightest in the night's sky) is in fact a visual binary system consisting of the very bright Sirius A and the much fainter Sirius B. The position of these two stars over many years is plotted in figure [7](#figsirius1):

```{figure} figures/siriusab_path.png
:name: figsirius1
:align: center
:alt: The position of Sirius A and B over time
```

Note that the parallax term has been removed from this plot. Sirius is located just 2.6 pc away, so it should be unsurprising to learn that it has a very large proper motion of roughly 1.3 arseconds per year (it is moving down and to the left in figure [7](#figsirius1)). However, on top of this proper motion we can also see the two stars periodically moving towards and away from each other as they orbit around their centre of mass.

If we remove the proper motion term and plot the position of Sirius B relative to Sirius A we get the plot shown on in figure [8](#figsirius2):

```{figure} figures/sirius_relative.jpg
:name: figsirius2
:align: center
:alt: The position of Sirius B relative to Sirius A
```

Detailed modelling of this orbit shows that the inclination is 44 degrees and the size of the orbit is $\alpha_A + \alpha_B = 7.56^"$. Combining this with the distance measurement tell us that the semi-major axis is

$$
a = d (\alpha_A + \alpha_B) = 2.6 \times 7.56 = 19.7\,\mathrm{au}.
$$ 

The orbital period of Sirius is 50.1 years, so Kepler’s third law tells us that $M_A+M_B \approx 3\,M_\odot$. From the motion of the two stars in figure [7](#figsirius1) the orbit of Sirius B is roughly twice as large as Sirius A. So:

$$
\frac{M_A}{M_B} = \frac{\alpha_B}{\alpha_A} \approx 2
$$

So Sirius A has twice the mass of Sirius B. Combining these two constraints tells us that Sirius A is roughly $2\,M_\odot$, while Sirius B is roughly $1\,M_\odot$. Recall that Sirius A is an A1V star, but Sirius B is a white dwarf.

## Summary

- We can measure the mass of solar system planets, relative to the Sun by using the orbits of their moons: 

$$
\frac{m_p}{M_*} = \left( \frac{P_p}{P_m} \right)^2 \left( \frac{a_m}{a_p} \right)^3.
$$

- With a single independent measurement of the mass of any planet we can then get the mass of all of them by this method.

- The mass of the Earth was measured by Henry Cavendish using masses hanging from a bar on a torsion wire 

- The only place where we can directly measure the masses of stars is binary systems

- There are many different types of binaries, based on their observational properties 

- If the two stars in a binary are so close that we can’t separate their light with a telescope we call it an **unresolved binary**. The magnitude of this binary is a combination of the two stars:

$$
m_\mathrm{total} = -2.5 \log_{10} \left( 10^{-0.4m_1} + 10^{-0.4m_2} \right) 
$$

- If the orbit is wide enough that we can see both stars it is a **visual binary**

- The ratio of the masses is directly related to the ratio of the angular sizes of the orbits:

$$
\frac{M_A}{M_B} = \frac{\alpha_B}{\alpha_A}
$$

- If we also know the distance then we can get the total mass of the binary:

$$
M_A + M_B = \frac{4 \pi^2 d^3 (\alpha_A + \alpha_B)}{GP^2}
$$

- Hence we can directly measure the masses of both stars

- This is complicated by inclination effects, but careful observations can be used to measure the inclination directly for visual binaries
