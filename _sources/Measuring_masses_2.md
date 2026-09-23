# Lecture 19: Measuring masses 2

Last time we looked at visual binary systems and saw that we can directly measure the masses of stars. However, we also saw that it takes a long time (periods are measured in decades and we really want to cover several orbits to be sure we are correct) and needs very detailed modelling to correctly determine the orbital inclination. Today we will look at two more types of binaries: **spectroscopic** and **eclipsing**, both of which are a type of **unresolved binary**. We’ll see that they have some advantages over visual binaries when it comes to measuring stellar parameters, but they also have some issues.

## Spectroscopic binaries

```{figure} figures/spec_bin.jpg
:name: figspecbin
:align: center
:alt: Diagram of a double-lined spectroscopic binary system
```

What if we cannot resolve each of the stars individually? In that case, we cannot measure the orbit of the binary directly, but there is still a wealth of information that can be extracted from the **spectra** of binary stars. If the orbital motion has a component along the line of sight, a periodic radial velocity shift will be observable. Remember, we can determine a stars radial velocity because the Doppler shift will change the wavelength of absorption or emission lines from the star. If the velocity of the star along the line of sight is constantly changing, then we will measure changes in the Doppler shift, as shown in figure [1](#figspecbin).

The orbital motion of the binary will cause a sinusoidal shift in the position of absorption lines. For half the orbit one of the stars will be moving towards us (blueshifted) and for the other half of the orbit it will be moving away from us (redshifted). The other star will show the reverse pattern as shown in figure [2](#figrvcurve) below:

```{figure} figures/rvcurve.png
:name: figrvcurve
:align: center
:alt: Radial velocity curve
```

For a circular orbit, the radial velocity of the star will vary over time as:

$$
v_\phi = v_\mathrm{cm} + K \sin(2 \pi \phi),
$$

where $v_\mathrm{cm}$ is the velocity of the centre of mass (also known as the **systemic velocity**), $K$ is the **radial velocity semi-amplitude** (i.e. how big the sinusoid is) and $\phi$ is the **orbital phase** (time / orbital period, normalised from 0 to 1). In the curves shown in figure [2](#figrvcurve) we can see that $v_\mathrm{cm} = 25$ km s$^{-1}$ (easily measured from the velocities of the two stars when the curves cross), $K_1 = 150$ km s$^{-1}$ and $K_2 = 250$ km s$^{-1}$, from half of the amplitudes of the sinusoids.

Figure [2](#figrvcurve) also shows us that at phases $\phi=0$ and $\phi = 0.5$ neither star has any radial velocity (other than the systemic velocity), since this is when the orbital motion of the stars is entirely within the plane of the sky, while the radial velocity is maximum at phases $\phi=0.25$ and $\phi = 0.75$, which is when the orbital motion of the stars is entirely within the direction towards/away from Earth (radial direction). We know from the last few lectures that (for a circular orbit) the *orbital velocities* of the stars are constant, but the *radial velocities* of the stars are constantly changing as they move towards and away from us. Therefore the semi-amplitude ($K$, which tells us the radial velocity at the phase when all of the motion is radial) is the orbital velocity of the star!

```{figure} figures/incl3.png
:name: figincl3
:align: center
:alt: Diagram of the effects of inclination
```

As with the visual binaries before, the angle of inclination between the line of sight and the orbit effects the observed radial velocities as illustrated in figure [3](#figincl3). Therefore, the actual orbital velocity of the star is related to the measured radial velocity semi-amplitude via

$$
v = \frac{K}{\sin i}
$$

Since $\sin i < 1$, this means that $K$ only gives us a lower limit to the true orbital velocity, unless we know the inclination.

### Double-lined spectroscopic binaries

If both stars are comparably bright, we will be able to see absorption lines from both stars in the binary. Such a binary is called a **double-lined spectroscopic binary (SB2)**. Double-lined binaries are very useful for mass determinations, as we will see below.

Recall that for a circular orbit the velocity of a star $v$, is related to its distance from the centre of mass $r$, and the orbital period $P$, via $v = 2 \pi r / P$. Therefore

$$\begin{eqnarray}
v_1 = \frac{2 \pi r_1}{P} = \frac{K_1}{\sin i} & \rightarrow & r_1 = \frac{P K_1}{2 \pi \sin i} \\
v_2 = \frac{2 \pi r_2}{P} = \frac{K_2}{\sin i} & \rightarrow & r_2 = \frac{P K_2}{2 \pi \sin i}.
\end{eqnarray}$$

Recall the definition of centre of mass tells us that $M_1 r_1 = M_2 r_2$ hence we can determine the mass ratio as

$$
\frac{M_1}{M_2} = \frac{r_2}{r_1} = \frac{K_2}{K_1}
$$

Remember that $K$ is what we actually measure from the radial velocity curve, so we can determine the mass ratio of an SB2 binary without needing to know the inclination (just like visual binaries).

However, just like visual binaries, if we want to measure the total mass we do need to know the inclination, since the semi-major axis will be

$$
a = r_1 + r_2 = \frac{P}{2 \pi \sin i} (K_1 + K_2).
$$

Hence the total mass will be

$$
M_1 + M_2 = \frac{4 \pi^2 a^3}{G P^2} = \frac{P}{2 \pi G} \left( \frac{K_1 + K_2}{\sin i} \right)^3
$$

So if we know the inclination we can measure the masses. Otherwise this equation just gives us a lower limit on the total mass of the binary (by assuming $\sin i = 1$. We can also see that SB2 binaries have the added advantage that we don’t need to know the distance to measure masses.

> **Question**: A double-lined spectroscopic binary is found with an orbital period of 15.0 days. The radial velocity semi-amplitudes of the stars were measured to be 50 km s$^{-1}$ and 80 km s$^{-1}$. The orbital inclination is unknown.
>
> 1. What is the mass ratio of the binary?
>
> $$\frac{M_1}{M_2} = \frac{K_2}{K_1} = \frac{80}{50} = 1.6$$
>
> 2. What are the lower limits on the masses of the two stars?
>
> Converting everything to SI: $K_1 = 50,000$ m s$^{-1}$, $K_2 = 80,000$ m s$^{-1}$ and $P=15.0\,\mathrm{d} = 1.296 \times 10^6$ s. For the minimum mass we assume $\sin i = 1$ so:
>
> $$M_1 + M_2 > \frac{P}{2 \pi G}(K_1 + K_2)^3 = \frac{1.296 \times 10^6}{2 \times 3.14 \times (6.67 \times 10^{-11})} (50000 + 80000) = 6.79 \times 10^{30}\,\mathrm{kg}$$
>
> $6.79 \times 10^{30}\,\mathrm{kg} = 3.41\,M_\odot$, so combining this with the mass ratio:
>
> $$1.6 M_2 + M_2 > 3.41\,M_\odot \rightarrow M_2 > 1.31\,M_\odot$$
>
> Hence:
>
> $$M_1 = 1.6 M_2 = 1.6 \times 1.31 = 2.10 \rightarrow M_1 > 2.10\,M_\odot$$
>
> 3. The inclination is found to be 60 degrees. What are the true masses of the two stars?
>
> $i = 60^\circ$ hence $\sin i = 0.866$ and $\sin^3 i = 0.65$. So we know that:
>
> $$M_1 + M_2 = \frac{3.41\,M_\odot}{\sin^3 i} = \frac{3.41}{0.65} = 5.26\,M_\odot$$
>
> Therefore $M_2 = 5.26/2.6 = 2.02\,M_\odot$ and $M_1 = 1.6 \times 2.02 = 3.24\,M_\odot$.
>

### Single-lined spectroscopic binaries

Obviously, the mass ratio and total mass can only be measured if the radial velocities of both stars are measurable. This requires that absorption or emission lines from both stars are visible in the spectrum of the binary. If one star is much brighter than the other the spectrum of the fainter star will be overwhelmed. Such a binary is called a **single-lined binary (SB1)**. In this case we can only measure $K_1$, not $K_2$. Because of this it is clear that in this case we cannot directly measure the mass ratio. But what can we constrain?

We saw for an SB2 binary:

$$
M_1 + M_2 = \frac{P}{2 \pi G} \left( \frac{K_1 + K_2}{\sin i} \right)^3,
$$

and also $M_1 / M_2 = K_2 / K_1$, hence $K_2 = \frac{M_1}{M_2} K_1$. Substituting this into the previous equation gives

$$
\frac{M_2^3}{(M_1 + M_2)^2} \sin^3 i = \frac{P K_1^3}{2 \pi G}
$$

The right hand side of this equation is known as the **mass function**. It only depends on observable quantities of a single-lined binary, the period and radial velocity semi-amplitude of the visible component. The left-hand side of the equation is always less than $M_2$, since $M_1 + M_2 > M_2$ and $\sin i \le 1$. Therefore, the mass function provides a **lower limit** for the mass of the unseen component, $M_2$, which can still be extremely useful.

> **Question**: A star is found in a 13.2 hour binary with an unseen companion. Its radial velocity semi-amplitude is measured to be 560 km s$^{-1}$
>
> 1. What is the minimum mass of the unseen companion?
>
> Convert to SI: $P = 13.2$ hours $= 47520$ s. $K_1 = 560$ km s$^{-1}$ = 560,000 m s$^{-1}$.
>
> $$M_\mathrm{2,min} = \frac{P K_1^3}{2 \pi G} = \frac{47520 \times 560000^3}{2 \times 3.14 \times (6.67 \times 10^{-11})} = 1.99 \times 10^{31}\,\mathrm{kg} = 10.0\,M_\odot $$
>
> 2. The star is a G2V type star. Explain why the companion must be an unusual object
>
> G2V star is the same as the Sun, so should have a mass around $1\,M_\odot$. The companion is 10 times more massive than the G2V star, but doesn't contribute any light. It is probably a black hole!
>

## Eclipsing binaries

We have seen how spectroscopic binaries can be used to directly measure stellar masses. However, the unknown inclination is a major issue. Unlike visual binaries, careful measurements won’t tell us the inclination of a spectroscopic binary, since we can’t directly observe the shape of the orbit. We need another way to determine the inclination. Fortunately for a particular type of binary we can: **eclipsing binaries**.

```{figure} figures/eclipse.png
:name: figeclipse1
:align: center
:alt: Diagram of an eclipse
```

Eclipsing binaries have high inclinations ($i \sim 90^\circ$), which allows us to see the stars passing in front of each other, causing eclipses. Put another way, if we see eclipses, we know the orbital inclination is close to $90^\circ$. Even if it were assumed that $i = 90^\circ$, while the actual value was close to $i = 75^\circ$, the resulting error in $\sin^3 i$ would only be around 10%, with a corresponding error in the total mass. Thus, the observations of eclipses in a binary star’s lightcurve (figure [4](#figeclipse1)) immediately allows us to roughly guess the orbital inclination, and get a decent estimate of the stellar masses.

Eclipsing binaries not only give us the inclination of the binary system, but they also allow us to directly measure the sizes of stars. With the exception of interferometry, all our previous radius measurements have been indirect - i.e. we’ve had to assume blackbody radiation, thermal equilibrium etc. but with eclipsing binaries we don't need to make any assumptions to measure the radii of the two stars.

### Measuring radii

To get the radii we need to measure the times of the 4 eclipse **contact points**. These are illustrated at the top of figure [4](#figeclipse1):

- The time between $t_1$ and $t_2$ is called the **ingress**
- The time between $t_3$ and $t_4$ is called the **egress** and (for a circular orbit) will be the same as the ingress
- The time between $t_1$ and $t_4$ is the **total eclipse duration**
- The time between $t_2$ and $t_3$ is the **totality phase**

Let's look at the ingress first:

```{figure} figures/eclipse2.png
:name: figeclipse2
:align: center
:alt: Diagram of a binary system during the ingress
```

How long does the ingress take? Let's assume an edge-on orbit ($i = 90^\circ$). If we look at figure [5](#figeclipse2), then the ingress duration is just the distance the stars move between the start and end of the ingress divided by the velocities of the stars. We can see from figure [5](#figeclipse2) that star 2 travels a distance of $2 R_2$ between $t_1$ and $t_2$.

We need the relative velocity of the two stars, which is just their sum

$$
v_\mathrm{rel} = v_1 + v_2 = \frac{2 \pi r_1}{P} + \frac{2 \pi r_2}{P} = \frac{2 \pi a}{P}.
$$

Therefore the duration of the ingress is

$$
t_2 - t_1 = \frac{2 R_2}{v_\mathrm{rel}} = \frac{P R_2}{\pi a}
$$

and hence the radius of star 2 is

$$
R_2 = \frac{\pi a}{P}(t_2 - t_1),
$$

where everything on the right hand side is directly measurable! Now let's look at the total eclipse duration:

```{figure} figures/eclipse3.png
:name: figeclipse3
:align: center
:alt: Diagram of a binary system during the full eclipse
```

We can see from figure [6](#figeclipse3) that in this case star 2 moves a distance of $2(R_1 + R_2)$ and the relative velocity of the two stars will be the same. Hence the total eclipse duration is:

$$
t_4 - t_1 = \frac{2 (R_1 + R_2)}{v_\mathrm{rel}} = \frac{P(R_1 + R_2)}{\pi a}.
$$

Rearranging:

$$
R_1 + R_2 = \frac{\pi a}{P}(t_4 - t_1)
$$

and substituting in the value for $R_2$ from the ingress:

$$
R_1 = \frac{\pi a}{P}((t_4 - t_1) - (t_2 - t_1)),
$$

Again everything here is directly measurable, hence we can determine the radii of both stars!

> **Question**: An eclipsing binary system is composed of stars with $M_1=1.0\,M_\odot$, $M_2=0.5\,M_\odot$, $R_1=1.0\,R_\odot$, $R_2=0.6\,R_\odot$ in a 5.0 day orbit. Assuming the orbit is edge-on:
>
> 1. How long is the eclipse ingress?
>
> Ingress duration:
>
> $$ t_2 - t_1 = \frac{P R_2}{\pi a}$$
>
> Need to calculate $a$ from Kepler's 3rd law:
>
> $$a^3 = \frac{P^2 G (M_1 + M_2)}{4 \pi^2}$$
>
> Convert everything to SI: $P = 5.0$ d $= 432000$ s, $M_1 = 1.0\,M_\odot = 1.99 \times 10^{30}$ kg and $M_2 = 0.5\,M_\odot = 9.94 \times 10^{29}$ kg. So:
>
> $$a^3 = \frac{432000^2 \times (6.67 \times 10^{-11}) \times (1.99 \times 10^{30} - 9.94 \times 10^{29})}{4 \times 3.14^2} = 9.4 \times 10^{29}$$
>
> Therefore $a = (9.4 \times 10^{29})^{1/3} = 9.8 \times 10^9\,\mathrm{m} = 14.1\,R_\odot$. So the ingress duration is:
>
> $$t_2 - t_1 = \frac{P R_2}{\pi a} = \frac{432000 \times 0.6}{3.14 \times 14.1} = 5860\,\mathrm{s}$$
>
> which is about 1.6 hours.
>
> 2. How long is the total eclipse duration?
>
> $$t_4 - t_1 = \frac{P (R_1 + R_2)}{\pi a} = \frac{432000 \times (1.0+0.6)}{3.14 \times 14.1} = 15620\,\mathrm{s}$$
>
> which is about 4.3 hours.
>
> 3. How long is the totality phase? 
>
> We know total eclipse duration = ingress + totality + egress, and we know that the ingress and egress have the same duration. Hence:
>
> $$t_3 - t_2 = (t_4 - t_1) - 2(t_2 - t_1) = 15620 - 2\times 5860 = 3900\,\mathrm{s}$$
>
> which is about 1.1 hours.
>

### Measuring effective temperatures

```{figure} figures/eclipse4.png
:name: figeclipse4
:align: center
:alt: Diagram showing the full light curve of an eclipsing binary
```

There are more stellar parameters that we can measure from eclipsing binaries. If we can see both stars being eclipsed then we can also measure the ratio of their temperatures. Note that in general the deeper eclipse is called the **primary eclipse**, while the shallower eclipse is called the **secondary eclipse**. In the case shown in figure [7](#figeclipse4) the primary eclipse occurs when the smaller star is completely eclipsed, while the secondary eclipse occurs when the larger star passes behind the smaller one, blocking out some of its light. This might not always be the case because the depths of the eclipses depend on the ratio of the fluxes of the stars (indeed, it will often be the larger star that is the brighter, in which case the primary and secondary eclipses will be the other way round).

Remembering that for a black body, the surface flux (energy emitted per second, per unit area) is given by:

$$
F = \sigma T_\mathrm{eff}^4
$$

Out of the eclipses, when both stars are visible the luminosity of the binary will therefore be:

$$
L_T = \pi R_1^2 F_1 + \pi R_2^2 F_2
$$

During the primary eclipse the light from the smaller star (star 2) is completely blocked so we only see star 1, hence:

$$
L_\mathrm{pri} = \pi R_1^2 F_1
$$

During the secondary eclipse the light from the larger star (star 1) is partially blocked. We see some of its surface, but an area equal to $\pi R_2^2$ is obscured. We also see all of the light from the smaller star. Hence:

$$
L_\mathrm{sec} = \pi R_2^2 F_2 + \pi(R_1^2 - R_2^2)F_1
$$

So the depth of the primary eclipse is $L_T - L_\mathrm{pri}$, likewise the depth of the secondary eclipse is $L_T - L_\mathrm{sec}$. Taking the ratio of these:

$$
\frac{L_T - L_\mathrm{pri}}{L_T - L_\mathrm{sec}} = \frac{\pi R_1^2F_1 + \pi R_2^2 F_2 - \pi R_1^2 F_1}{\pi R_1^2F_1 + \pi R_2^2 F_2 - \pi R_2^2 F_2 - \pi(R_1^2 - R_2^2)F_1}
$$

Which simplifies to:

$$
\frac{L_T - L_\mathrm{pri}}{L_T - L_\mathrm{sec}} = \frac{F_2}{F_1} = \left( \frac{T_2}{T_1} \right)^4
$$

So we can measure the temperatures of the stars without knowing the distance!

Since there can sometimes be confusion regarding which star is being eclipsed during the primary and secondary eclipses, a more general version of this equation is:

$$
\frac{\text{Deeper eclipse depth}}{\text{Shallower eclipse depth}} = \left( \frac{T_\mathrm{hotter}}{T_\mathrm{cooler}} \right)^4
$$

If we take a spectrum during the primary eclipse (when star 2 is completely hidden) then it will only contain the light of star 1 and we can determine its temperature from the line strengths. We can then use the equation above to measure the temperature of the other star! With temperatures and radii we can then determine the luminosities of both stars via $L = 4 \pi R^2 \sigma T^4$.

So by observing different kinds of binaries we can directly measure many fundamental parameters for stars across the HR diagram. From this we can build and test models of how stars work and how they change across the HR diagram.

## Summary

- Spectroscopic binaries can be double-lined (SB2 - where we see spectral lines from both stars), which we can use to measure the masses of the stars:

$$
\frac{M_1}{M_2} = \frac{K_2}{K_1}
$$

$$
M_1 + M_2 = \frac{P}{2 \pi G} \left( \frac{K_1 + K_2}{\sin i} \right)^3
$$

Where $K_1$ and $K_2$ are the radial velocity semi-amplitudes of the two stars. However, we do still need to know the inclination.

- We can also have single-lined spectroscopic binaries (SB1 - where we only see spectral lines from one star). In this case we can place a lower limit on the mass of the unseen object using the mass function:

$$
\frac{M_2^3}{(M_1 + M_2)^2} \sin^3 i = \frac{P K_1^3}{2 \pi G}
$$

- Eclipsing binaries tell us the inclination must be close to 90 degrees, allowing us to measure the masses directly.

- They also allow us to directly measure the radii of the two stars by timing the eclipse phases:

$$
R_1 = \frac{\pi a}{P}((t_4 - t_1) - (t_2 - t_1))
$$

$$
R_2 = \frac{\pi a}{P}(t_2 - t_1)
$$

- The ratio of the primary (deeper) to secondary (shallower) eclipse depths also tells us the ratio of the temperatures of the stars:

$$
\frac{\text{Deeper eclipse depth}}{\text{Shallower eclipse depth}} = \left( \frac{T_\mathrm{hotter}}{T_\mathrm{cooler}} \right)^4
$$

- Double-lined eclipsing binaries therefore allow us to measure all of the fundamental parameters of stars and hence calibrate and test our models
