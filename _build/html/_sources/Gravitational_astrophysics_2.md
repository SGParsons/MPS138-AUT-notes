# Lecture 17: Gravitational astrophysics 2

Last time we looked at Kepler’s three laws of planetary motion and derived them from Newtonian gravity. However, we focused entirely on the orbits of planets around the Sun. While this was useful in a historical context (they were derived for this purpose), it is better to consider the general case of any two objects in orbit around one another, since this will allow us to study far more astronomical systems.

Going forward, we are also going to restrict ourselves to circular orbits. This will make the mathematics much simpler, but know that much of what we discuss is relevant for any orbit, just with extra complications for those with large eccentricities.

Moreover, there are several other useful results that we can derive from Newton’s law of gravity, which we will need throughout this module and it makes sense to cover these results in this lecture. So it might seem like we are jumping around a bit, but it will all make sense by the end of the module!

## Kepler’s 3rd law revisited

```{figure} figures/circ_orbs.png
:name: figcirc
:align: center
:alt: Diagram of a binary system
```

Last time we assumed that the planets orbit the Sun and the position of the Sun is fixed. In reality, both the planet and the Sun orbit around the centre of mass of the system. Since the Sun is much more massive than a planet, the centre of mass is very close to the centre of the Sun, so it doesn’t move much. However, if we have two stars in orbit around each other, then the centre of mass can be significantly offset from either star, as illustrated in figure [1](#figcirc).

We can actually derive a more general form of Kepler’s third law by equating force and mass times acceleration. Let's consider the system shown in figure [1](#figcirc), which consists of two objects ($A$ and $B$) in orbit around the centre of mass. The acceleration of an object in a circular orbit is $v^2/r$, so equating force and mass times acceleration for object $A$

$$
\frac{G M_A M_B}{a^2} = \frac{v_A^2}{r_A} M_A,
$$

and similar for object $B$

$$
\frac{G M_A M_B}{a^2} = \frac{v_B^2}{r_B} M_B.
$$

Adding these two together, we find

$$
\frac{G (M_A + M_B}{a^2} = \frac{v_A^2}{r_A} + \frac{v_B^2}{r_B}.
$$

Now, we use one of the neat mathematical tricks that crop up throughout gravitational astrophysics. The distance round a circular orbit of radius $r$ is $2 \pi r$, and the time taken to go round the orbit is $P$. Therefore, we can write

$$
v = \frac{2 \pi r}{P}
$$

and substitute this into our equation above to get

$$
\frac{G (M_A + M_B}{a^2} = \frac{4 \pi^2 r_A}{P^2} + \frac{4 \pi^2 r_B}{P^2} = \frac{4 \pi^2}{P^2} (r_A + r_B) = \frac{4 \pi^2 a}{P^2}.
$$

Re-arranging, we find

$$
P^2 = \frac{4 \pi^2 a^3}{G (M_A + M_B)},
$$

which simplifies to the equation we got last time if we assume that one of the objects is much more massive than the other, $M_A \gg M_B$ (i.e. $M_A + M_B \approx M_A$). This equation will come up many times throughout the module, so it’s worth trying to remember it.

> **Question 1**: A star of mass $1.5\,M_\odot$ is in a 5.0 day orbit around a black hole. The star and black hole are separated by 0.1 AU. What is the mass of the black hole?
>
> $M_A = 1.5\,M_\odot = 2.98 \times 10^{30}$ kg
>
> $P = 5.0\,\mathrm{d} = 4.32 \times 10^5$ s
>
> $a = 0.1\,\mathrm{au} = 1.50 \times 10^{10}$ m
>
> $$P^2 = \frac{4 \pi^2 a^3}{G (M_A + M_B)} \rightarrow M_A + M_B = \frac{4 \pi^2 a^3}{G P^2} = \frac{4 \times 3.14^2 \times (1.50 \times 10^{10})^3}{(6.67 \times 10^{-11}) \times (4.32 \times 10^5)^2}$$
>
> $$M_A + M_B = 1.07 \times 10^{31} \rightarrow M_B = 1.07 \times 10^{31} - 2.98 \times 10^{30} = 7.72 \times 10^{30}\,\mathrm{kg} = 3.9\,M_\odot$$
>
> **Question 2**: Pluto has a mass of $1.3 \times 10^{22}$ kg and its largest moon Charon has a mass of $1.6 \times 10^{21}$ kg. Charon orbits Pluto every 6.4 days.
>
> 1. What is the separation between Pluto and Charon.
>
> $M_A + M_B = 1.3 \times 10^{22} + 1.6 \times 10^{21} = 1.46 \times 10^{22}$ kg
>
> $P = 6.4\,\mathrm{d} = 5.53 \times 10^5$ s
>
> $$a^3 = \frac{G(M_A + M_B)P^2}{4 \pi^2} = \frac{(6.67 \times 10^{-11}) \times (1.46 \times 10^{22}) \times (5.53 \times 10^5)^2}{4 \times 3.14^2} $$
>
>$$a^3 = 7.54 \times 10^{21} \rightarrow a = 1.96 \times 10^7\,\mathrm{m} = 19,600\,\mathrm{km}$$
>
> 2. Pluto has a radius of 1,190 km. Is the centre of mass of the Pluto-Charon system inside or outside Pluto?
>
> From definition of centre of mass: $M_A r_A = M_B r_B$, and $a = r_A + r_B$ so
>
> $$a = r_A + r_B = r_A \left( 1 + \frac{M_A}{M_B} \right)$$
>
> $$19,600\,\mathrm{km} = r_A \left( 1 + \frac{1.3 \times 10^{22}}{1.6 \times 10^{21}} \right) \rightarrow r_A = 2,150\,\mathrm{km}$$
>
> $r_A$ is the distance from the centre of Pluto to the centre of mass and is larger than the radius of Pluto ($1,190$ km), so the centre of mass is outside of Pluto.

## Gravitational potential energy

We're now going to quickly cover a number of other topics related to gravity, which will be useful later on in the module. We'll start by calculating the gravitational potential energy of an object in orbit. We can do this in a similar way to how we calculated the potential energy of the electron in the Bohr atom, but using Newtonian gravity rather than the electrostatic force.

Recall that potential energy is just the total amount of work done moving an object from infinity to an orbit of $r$:

$$
P.E = - \int_\infty^r F dr
$$

Remembering that the force will be negative because it points inwards:

$$
P.E. = - \int_\infty^r \left( \frac{-G M_1 M_2}{r^2} \right) dr = G M_1 M_2 \int_\infty^r \frac{1}{r^2} dr
$$

Integrating this gives:

$$
P.E = G M_1 M_2 \left[ -\frac{1}{r} \right]_\infty^r = -\frac{G M_1 M_2}{r}
$$

So this tells us the total amount of energy we would need to add in order to completely separate the two objects. It is negative because we need to add energy in order to separate them.

### Escape velocity

The gravitational potential energy tells us how much energy is required for an object to escape the gravitational field of another. Therefore, if the kinetic energy of the object is larger than this then it will escape the gravitational potential of the other:

$$
\frac{1}{2} M_2 v^2 > \frac{G M_1 M_2}{r}
$$

Which we can rewrite to get the escape velocity:

$$
v_\mathrm{esc} > \sqrt{\frac{2 G M_1}{r}},
$$

where $M_1$ is the mass of the object that we are trying to escape from and $r$ is how far we are from the centre of it (the radius of the object if we are standing on its surface). This equation shows us that the escape velocity increases with mass and decreases with radius. So very massive and very small objects will have the largest escape velocities.

> **Question**: The near Earth asteroid 2022 OB$_5$ has been proposed as a target for asteroid mining, since it is rich in rare Earth metals. It has a diameter of just 10 m, a density of 3000 kg m$^{-3}$ and a rotational period of 1.54 minutes.
>
> 1. Assuming that 2022 OB$_5$ is spherical and has a uniform density, what is its total mass?
>
> Volume of a sphere:
>
> $$V = \frac{4}{3} \pi R^3 = \frac{4}{3} \pi 5^3 = 523.6\,\mathrm{m}^3$$
>
> $$M = \rho \times V = 3000 \times 523.6 = 1.57 \times 10^6\,\mathrm{kg}$$
>
> 2. What is the escape velocity of 2022 OB$_5$?
>
> $$v_\mathrm{esc} = \sqrt{\frac{2 G M}{R}} = \sqrt{\frac{2 \times (6.67 \times 10^{-11}) \times (1.57 \times 10^6)}{5}} = 0.006\,\mathrm{m}\,\mathrm{s}^{-1}$$
>
> 3. What is the velocity at the surface of 2022 OB$_5$?
>
> $P_\mathrm{rot} = 1.54\,\mathrm{min} = 92.4$ s
>
> $$v_\mathrm{surf} = \frac{2 \pi R}{P} = \frac{2 \times 3.14 \times 5}{92.4} = 0.340\,\mathrm{m}\,\mathrm{s}^{-1}$$
> 
> 4. Explain why this makes 2022 OB$_5$ a bad target to mine
>
> $$\frac{v_\mathrm{surf}}{v_\mathrm{esc}} = 52.5$$
>
> Objects on the surface are moving $>$50 times the escape velocity. Anything not tied down will fly off the surface into space!

## Newton’s shell theorem

The last bit of gravitational astrophysics that we need to cover is known as the shell theorem. Isaac Newton’s shell theorem states that:

1. A body inside a spherical shell of matter experiences no net gravitational force from that shell
2. The gravitational force on a body that lies outside a closed spherical shell of matter is the same as it would be if all the shell’s matter were concentrated into a point at it’s centre

While it may not seem obvious how this is useful, we will use this theorem next semester to prove the existence of dark matter! So while we won’t be using it much right now, trust that this will be useful soon.

### Newton’s shell theorem #1

1. **A body inside a spherical shell of matter experiences no net gravitational force from that shell**

```{figure} figures/Shell1.png
:name: figshell1
:align: center
:alt: Diagram of a point inside a shell
```

This turns out to be OK to derive. We imagine the shell to be thin, with a density of $\rho$ kg per unit surface area. We pick a point, $P$ inside the shell and draw two cones of the same (small) solid angle, $d\Omega$ radiating out from the point $P$, so that they includes two small areas of the shell on opposite sides: these two areas will exert gravitational attraction on a mass at $P$ in opposite directions. We will show that these forces exactly cancel out. The situation is shown in figure [2](#figshell1).

Take a look at figure [3](#figshell2) below. For a triangle on the left we know that if the angle is very small then we can use the small angle approximation to calculate the length of the opposite side is:

$$
\tan \left( \frac{d \theta}{2} \right) \approx \frac{d \theta}{2} = \frac{dA}{2r} \rightarrow dA = r d \theta
$$

We can use a similar argument for the 3D cone on the right hand side of figure [3](#figshell2). In this case we are calculating the area of the base given a small solid angle. The maths doesn't really add anything to our understanding here (although it is fairly straightforward and a nice exercise), so I will just state the answer:

$$
dA = r^2 d \Omega
$$

Note that this is actually the area of a spherical cap on the base of the cone, rather than a flat surface like the drawing shows, but this is exactly what we want for our shell theorem

```{figure} figures/Shell2.png
:name: figshell2
:align: center
:alt: Comparison between a triangle and a cone
```

Now we know the areas of the two regions, the masses will be:

$$\begin{eqnarray}
d M_1 &=& \rho dA_1 = \rho r_1^2 d \Omega \\
d M_2 &=& \rho dA_2 = \rho r_2^2 d \Omega
\end{eqnarray}$$

If we place a test mass, $m$ at the position $P$, then the gravitational force from these two regions of the shell will be:

$$\begin{eqnarray}
dF_1 &=& \frac{G m dM_1}{r_1^2} = \frac{G m \rho r_1^2 d \Omega}{r_1^2} = G m \rho d\Omega \\
dF_2 &=& \frac{G m dM_2}{r_2^2} = \frac{G m \rho r_2^2 d \Omega}{r_2^2} = G m \rho d\Omega
\end{eqnarray}$$

The forces are equal, but in opposite directions, so they cancel out! In fact, we can choose any point inside the shell and any direction for the cones, they will always cancel out. Therefore the net force on any particle inside this shell will be 0, as if the shell isn’t there at all! What if the shell is not thin? In this case we can consider it as an infinite number of thin shells nested inside each other. The force from each shell is zero, so the net force from all the surrounding shell is still zero. This result will be tremendously important when we look at measuring mass in galaxies.

### Newton’s shell theorem #2

2. **The gravitational force on a body that lies outside a closed spherical shell of matter is the same as it would be if all the shell’s matter were concentrated into a point at it’s centre**

We’ve already assumed that this theorem is true, when we derived Kepler’s 3rd law; we implicitly assumed we could treat the stars as point masses, even though they are spheres of finite size. There is a beautiful and elegant proof of this theorem, which can be written in about three lines, using a different way of writing the law of gravity known as Gauss’s theorem. Unfortunately the maths used is more advanced than you have learned to date. By contrast, Newton’s derivation took him several pages to write and years to figure out! Therefore we will take this theorem to be true without proof; the curious will find complete derivations using <a href="https://galileo.phys.virginia.edu/classes/152.mf1i.spring02/GravField.htm" target="_blank">Newton's method</a> or the <a href="https://en.wikipedia.org/wiki/Shell_theorem" target="_blank">Shell theorem</a>. Gauss’s theorem is really quite beautiful mathematics, and allows you to easily work out the gravity from complex objects.

> **Question**: A Dyson sphere is a theoretical megastructure that an advanced alien civilization might build around a star to completely capture all the energy emitted by the star. It is a shell that surrounds the star
>
> Assume that the star has a mass of $1.0 M_\odot$, the Dyson sphere has a mass of $5.0 M_\mathrm{Jup}$ and a radius of 1.0 AU. Two research stations orbit the star, station A orbits inside the sphere at 0.9 AU, while station B orbits outside the sphere at 1.1 AU.
>
> 1. Using the shell theorem and Newton’s laws, explain why such a structure is intrinsically unstable (hint: what happens if the star drifts from the centre?)
>
> By Newton's shell theorem the net gravitational force of the shell inside the sphere is zero everywhere, so the shell does not exert any force on the star. Likewise, Newton's law means that the star does not exert any force on the sphere. This means that there is no restoring force to push the star back to the centre, it will slowly drift and eventually collide with the sphere.
>
> 2. Calculate the orbital periods of the two stations. You can assume the masses of the stations are negligible
>
> $M_* = 1.0\,M_\odot = 1.99 \times 10^{30}$ kg
>
> $M_D = 5.0\,M_\mathrm{Jup} = 5 \times (1.90 \times 10^{27}) = 9.50 \times 10^{27}$ kg
>
> Station A: $a = 0.9\,\mathrm{au} = 1.35 \times 10^{11}$ m. It is inside the sphere, so we can ignore it. Can also assume $m_\mathrm{station} \ll M_*$ so:
>
> $$P_A^2 = \frac{4 \pi^2 a^3}{G M_*} = \frac{4 \times 3.14^2 \times (1.35 \times 10^{11})^3}{(6.67 \times 10^{-11}) \times (1.99 \times 10^{30})} = 7.26 \times 10^{14}$$
>
> $$P_A = \sqrt{7.26 \times 10^{14}} = 2.7 \times 10^7\,\mathrm{s} = 0.85\,\mathrm{years}$$
>
> Station B: $a = 1.1\,\mathrm{au} = 1.65 \times 10^{11}$ m. It is outside the sphere, so we need to include both the star and sphere $M_T = M_* + M_D = 1.99 \times 10^{30} + 9.50 \times 10^{27} = 2.00 \times 10^{30}$ kg
>
> $$P_B^2 = \frac{4 \pi^2 a^3}{G M_T} = \frac{4 \times 3.14^2 \times (1.65 \times 10^{11})^3}{(6.67 \times 10^{-11}) \times (2.00 \times 10^{30})} = 1.32 \times 10^{15}$$
>
> $$P_B = \sqrt{1.32 \times 10^{15}} = 3.6 \times 10^7\,\mathrm{s} = 1.15\,\mathrm{years}$$
>

## Summary

- Objects orbit around the centre of mass of the system. For two objects with similar masses Kepler’s third law is:

$$
P^2 = \frac{4 \pi^2 a^3}{G (M_A + M_B)}
$$

If one object is significantly more massive than the other ($M_A \gg M_B$) then this simplifies to Kepler’s original equation

- The gravitational potential energy of an object in orbit is:

$$
P.E = -\frac{G M_1 M_2}{r}
$$

- This leads to the concept of escape velocity, which is how fast something needs to move in order to escape the gravitational field of another object:

$$
v_\mathrm{esc} > \sqrt{\frac{2 G M}{r}}
$$

- Newton’s shell theorem states that:
    - A body inside a spherical shell of matter experiences no net gravitational force from that shell
    - The gravitational force on a body that lies outside a closed spherical shell of matter is the same as it would be if all the shell’s matter were concentrated into a point at it’s centre

The first point means that we can ignore any material uniformly distributed exterior to an orbit. The second point means that we can assume that any material interior to an orbit is a point mass when calculating the gravitational forces
