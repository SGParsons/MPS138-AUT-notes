# Lecture 16: Gravitational astrophysics 1
 
We have spent much of this module so far demonstrating how we can go from simple observations to fundamental parameters for celestial bodies. Indeed, you may have been struck by how much astronomy is a science of **remote sensing** - using our understanding of physics to interpret observations of the night’s sky and deduce facts about the objects we study. In no area of astrophysics is this more apparent than when we use Newton’s law of gravity to understand the motions of objects in gravitationally bound systems (for example, binary stars, galaxies, planetary systems). The application of gravity leads to some of the most subtle and elegant measurement techniques in astrophysics and we will spend the next couple of weeks studying these techniques.

## The evolving view of the Universe

The accepted view of our place in the Universe in the 16th Century remained the ancient geocentric model of Ptolomy, despite the heliocentric theory advocate by Copernicus. Towards the end of the century, the Danish nobleman Tycho Brahe was busy accumulating a huge collection of observations of the Solar System. As the official astronomer to the Holy Roman empire, Brahe had the best observatory in the world, and was credited with taking the most accurate astronomical observations of the time (telescopes had not yet been invented). As well as being famous for the painstaking accuracy of his work, Brahe is also famous for his nose. Having lost part of his nose in a duel, Brahe replaced it with a prosthetic nose made of copper. Tycho favoured a mixed geo-heliocentric model for the Solar System.

Brahe’s observations were put to good use by Johannes Kepler; a German mathematician and astronomer who was, for a time, Brahe’s assistant. Kepler wanted to deduce the rules which governed the Solar System; rules which he believed were created by God. He used Brahe’s observations to tease out 3 laws which all bodies in the Solar System obey, supporting the heliocentric model. Kepler’s laws were not a physical theory; there was no framework in place to understand them. Instead they were a tour-de-force of empirical deduction. Around the same time, Galileo Galilei developed telescopes which permitted the discovery of Jupiter’s largest moons, so also favoured the heliocentric model. Kepler’s laws are still used by astronomers today, and played a crucial role in the development of a theory of gravity.

## Kepler's laws

### The 1st law

**"The orbit of every planet is an ellipse with the Sun at a focus"**

```{figure} figures/K1.png
:name: figK1
:align: center
:alt: Schematic of an eccentric orbit
```

Derived from Brahe’s observations of the orbit of Mars, this observation is a very useful result in orbital theory. Although we won’t use them much in this course, where we will mostly consider circular orbits, a few properties of ellipses are summarised here. An ellipse has semi-major axis $a$, semi-minor axis $b$ and eccentricity $e$, which are related via

$$
b^2 = a^2 (1 - e^2)
$$

So a circle ($a=b$) is just an ellipse with an eccentricity of $e=0$.

An ellipse has two foci - each focus of an ellipse is a distance $ae$ from the centre. Although the equation of an ellipse can be written in Cartesian co-ordinates ($x,y$), it is more useful to use polar co-ordinates with a focus at the origin (as in figure [1](#figK1)). In this case, the equation of an ellipse is given by

$$
r = \frac{a(1-e^2)}{1 \pm e\cos\theta},
$$

where the $\pm$ depends on which focus is used as the origin.

There are several notable points in the orbit. The closest approach between the Sun and the planet is called the **perihelion** from the ancient greek ’peri’ (near) and ’helios’ (the Sun) and is given by:

$$
r_\mathrm{peri} = a(1-e)
$$

The furthest distance between the Sun and the planet is called the **aphelion** from the ancient greek ’apo’ (away) and is given by:

$$
r_\mathrm{aph} = a(1+e)
$$

Similar names are used for object orbiting the Earth (perigee and apogee), other stars (periastron and apastron), the Moon (perilune and apolune) etc. The general term for orbiting anything is periapsis and apoapsis

### The 2nd law

**"For any planet the radius vector sweeps out equal areas in equal times"**

```{figure} figures/K2.png
:name: figK2
:align: center
:alt: Schematic of an elliptical orbit demonstrating Kepler's second law
```

Kepler’s 2nd law is illustrated in figure [2](#figK2). The planet takes the same amount of time ($t$) to move from point $P_1$ to $P_2$ and from point $P_3$ to $P_4$. Kepler's 2nd law tells us that the area swept out by the radius vector in this time $t$ is equal in both cases (i.e. $A_1=A_2$). Since the planet travels further between $P_3$ and $P_4$ it must be travelling faster at this point in its orbit. In other words, **the planet travels faster when it is closer to the Sun**.

### The 3rd law

**"The cubes of the semi-major axes of the planetary orbits are proportional to the squares of the planetary periods"**

This law is a bit of a mouthful and is more succinctly expressed in equation form:

$$
a^3 \propto P^2
$$

Kepler’s 3rd law tells us that planets orbiting further from the Sun take longer to complete a full orbit. This is perhaps unsurprising (they have to go further), but the exact mathematical relationship between the two turns out to be incredibly powerful. Because of this we really want to know what the constant of proportionality is. But to determine this we need a full theory of gravity

## Newton’s law of gravity

On the 5th July 1687, Isaac Newton published his "Philosophi  Naturalis Principia Mathematica". In it he set himself the incredible task of writing down the laws which governed the behaviour of everything in the Universe, from the smallest mote of dust to the planets themselves. It took him just three sentences:

- A body continues in a state of rest or uniform motion in a straight line unless compelled by some external force to act otherwise;

- The net force on an object is equal to the mass of the object multiplied by its acceleration;

- When a first body exerts a force on a second body, the second body exerts a force on the first body which is equal in magnitude and opposite in direction.

In the Principia, Newton also produced a derivation of Kepler’s laws from first principles. Since the planets are not moving in a straight line, some force must act upon them. Newton was able to show that his force of gravity reproduced Kepler’s laws in full. Newton’s gravitation force was, of course

$$
F = \frac{G m_1 m_2}{r^2},
$$

where $m_1$ and $m_2$ are the masses of the two attracting bodies, and $r$ is the distance between them. $G = 6.673 \times 10^{-11}$ m$^3$ kg$^{-1}$ s$^{-2}$ is the gravitational constant.

It’s worth mentioning here that gravity is a tremendously weak force. The electrostatic repulsion between two protons is $e^2 / 4 \pi \varepsilon_0 r^2$, whilst the gravitational attraction between them is $G m_p^2 / r^2$. The ratio of these two quantities is $e^2 / 4 \pi \varepsilon_0 G m_p^2 = 10^{36}$. This expression is independent of radius, so the relative strengths of the forces is the same throughout all space. The electrostatic force is $10^{36}$ times stronger everywhere than the force of gravity, and yet it is gravity, not electromagnetism, that controls the motions of the stars and planets. This is because matter is mostly neutral. Large amounts of matter have negligible net charge, but very large masses; allowing gravity to become the dominant force.

An understanding of gravity is an incredibly versatile tool for an astrophysicist because it can be used to measure a basic property that, so far, we have no way of measuring: **mass**. By manipulating the laws of gravity we can make observations that allow us to measure the mass of astronomical objects as small as tiny satellites of Jupiter and as large as giant clusters of galaxies. To do so however, we need to spend a little bit of time developing some tools to use later in the module.

We’re now going to derive Kepler’s three laws using vector calculus. Note that this derivation is **non-examinable**. However, this exercise will help us understand the exact origin of these laws (it’s also great practice for your vector calculus skills!). Again, the truly math-phobic might want to skip to the next section.

## Proof of Kepler’s Laws

<div class="alert alert-block alert-info"> <b>NOTE:</b> Nothing in this section is examinable. </div>

### Setup

```{figure} figures/Kepler.png
:name: figKepler
:align: center
:alt: Schematic of an elliptical orbit with key elements noted
```

Before we prove Kepler's laws we need to do a bit of setup, which is illustrated in figure [3](#figKepler). For simplicity we are going to assume that the mass of the star ($M$) is much larger than the mass of the planet ($m$), so that we can consider the star to be at rest. We will take the position of the star as the origin.

Our planet is in orbit around the star, located at a position vector $\vec{r}(t)$ given by

$$
\vec{r} = r \hat{r}
$$

where $|r|$ is the distance between the star and planet and $\hat{r}$ is the unit vector pointing radially outwards from the star. Since velocity is just the change in position over time we can express it as

$$
\vec{v} = \dot{\vec{r}} = \frac{d \vec{r}}{dt}
$$

Note that $\vec{v}$ is not necessarily perpendicular to $\hat{r}$, except in the case of a perfectly circular orbit. We can use the same logic to express the acceleration of the planet (the rate of change of velocity) as

$$
\vec{a} = \ddot{\vec{r}} = \frac{d^2 \vec{r}}{dt^2}
$$

The acceleration vector points inwards towards the star (i.e. $-\hat{r}$).

The gravitational force on the planet is

$$
\vec{F} = - \frac{GMm}{r^2} \hat{r},
$$

and Newton's second law tell us

$$
\vec{F} = m \vec{a} = m \ddot{\vec{r}}
$$

Combining these two equations gives us

$$
\ddot{\vec{r}} = - \frac{GM}{r^2}  \hat{r}
$$

We can simplify this by defining a new term $\mu = GM$ hence

$$
\ddot{\vec{r}} = - \frac{\mu}{r^2}  \hat{r}
$$

Note how the acceleration term does indeed point radially inwards towards the star (i.e. it is parallel to $\hat{r}$).

### Conservation of angular momentum

In order to prove Kepler's laws, we first have to show that the angular momentum of the planet is conserved throughout its orbit. The angular momentum of the planet about the star is the vector product $\vec{L} = m \vec{r} \times \vec{v}$. We are going to define a new vector, the **specific angular momentum vector**, which is just the angular momentum per unit mass:

$$
\vec{h} = \frac{\vec{L}}{m}
$$

Therefore $\vec{h} = \vec{r} \times \vec{v}$. In order to see if this quantity is conserved we need to check if it changes with time, in other words we need to differentiate this equation with respect to time:

$$
\frac{d \vec{h}}{dt} = \frac{d}{dt} (\vec{r} \times \vec{v})
$$

To do this we use the product rule for cross products:

$$
\frac{d}{dt}(A \times B) = \left( \frac{dA}{dt} \times B \right) + \left(A \times \frac{dB}{dt} \right)
$$

This gives us

$$ \begin{eqnarray}
\frac{d \vec{h}}{dt} & = & \left( \frac{d\vec{r}}{dt} \times \vec{v} \right) + \left(\vec{r} \times \frac{d\vec{v}}{dt} \right) \\
 & = & (\vec{v} \times \vec{v}) + (\vec{r} \times \vec{a})
\end{eqnarray}$$

Recall that the cross product of any two parallel vectors is 0, so the first term $(\vec{v} \times \vec{v})$ is clearly zero. Also we know that $\vec{a}$ is parallel with $\vec{r}$, therefore the second term $(\vec{r} \times \vec{a})$ is also zero, therefore

$$
\frac{d \vec{h}}{dt} = 0
$$

So the angular momentum doesn't change with time. In other words, it is conserved! Also because $\vec{h} = \vec{r} \times \vec{v}$, $\vec{h}$ must be perpendicular to both $\vec{r}$ and $\vec{v}$, hence $\vec{h}$ must point upwards, out of the orbital plane (i.e. out of the screen from figure [3](#figKepler)). Since $\vec{h}$ is perpendicular to $\vec{r}$ this also means

$$
\vec{r}(t) . \vec{h} = 0
$$

In other words there is no movement in this direction and therefore all motion is restricted to the 2D orbital plane perpendicular to $\vec{h}$.

### Polar co-ordinates

We have one final bit of setup to complete. Since we are working in polar co-ordinates we need to convert our equations into this co-ordinate system (i.e. all vectors should point along either $\hat{r}$ - the radial co-ordinate vector - $\hat{\theta}$ - the angular co-ordinate vector - or $\hat{k}$ - the coordinate vector pointing out of the orbital plane).

The position vector is already in polar coordiantes $\vec{r} = r \hat{r}$ and so is the acceleration vector $\vec{a} = -\frac{\mu}{r^2} \hat{r}$, what about the velocity vector:

$$
\vec{v} = \frac{d \vec{r}}{dt} = \frac{d}{dt}(r \hat{r}),
$$

using the product rule

$$
\vec{v} = \left( \frac{dr}{dt} \hat{r} \right) + \left(r \frac{d \hat{r}}{dt} \right) = \dot{r} \hat{r} + r \frac{d \hat{r}}{dt}
$$

While the first term is in the correct co-ordinates, we need to convert the second term. In cartesian co-ordinates we know

$$
\hat{r} = \cos \theta \hat{i} + \sin \theta \hat{j}
$$

So, using the chain rule

$$ \begin{eqnarray}
\frac{d \hat{r}}{dt} & = & \frac{d}{dt} (\cos \theta \hat{i} + \sin \theta \hat{j}) \\
 & = & \left( - \sin \theta \frac{d \theta}{d t}\right) \hat{i} + \left( \cos \theta \frac{d \theta}{d t}\right) \hat{j} \\
 & = & \dot{\theta} (- \sin \theta \hat{i} + \cos \theta \hat{j})
\end{eqnarray}$$

The term in the brackets is just $\hat{\theta}$, the angular unit vector so

$$
\frac{d \hat{r}}{dt} = \dot{\theta} \hat{\theta}
$$

hence $\vec{v} = \dot{r}\hat{r} + r \dot{\theta}\hat{\theta}$, where the first term is the radial part and the second one is the angular part.

Finally, we need to write the angular momentum in polar co-ordinates

$$ \begin{eqnarray}
\vec{L} & = & m \vec{v} \times \vec{r} \\
 & = & m (\dot{r}\hat{r} + r \dot{\theta}\hat{\theta}) \times (r \hat{r}) \\
 & = & m [ (\dot{r}\hat{r} \times r \hat{r}) + (r \dot{\theta}\hat{\theta} \times r \hat{r}) ]
 \end{eqnarray}$$

we can see that the first term will again be zero, since we are taking the cross product of two parallel vectors, therefore

$$
\vec{L} = m (r \dot{\theta}\hat{\theta} \times r \hat{r}) = m r^2 \dot{\theta} (\hat{r} \times \hat{\theta}) = m r^2 \dot{\theta} \hat{k}
$$

and hence $\vec{h} = r^2 \dot{\theta} \hat{k}$.

### Proof of Kepler's 1st law

Phew! We are finally in a position to start proving Kepler's laws! Recall that the 1st law states "The orbit of every planet is an ellipse with the Sun at a focus". By definition we have set the star to the focus, so all we need to do now is prove that the movement of the planet follows an ellipse. Therefore we need to know how the position of the planet changes with time, or specifically, how the position changes with $\theta$, since the orbit will repeat itself over time.

To do this we need to think about how the force on the planet changes over time. We already know from Newton's law that $\vec{a} - \frac{\mu}{r^2} \hat{r}$. So to go from an acceleration to a velocity (or position) we need to integrate with respect to time:

$$
\int \vec{a} dt = \int - \frac{\mu}{r^2} \hat{r} dt
$$

The term on the left is easy, this is just the velocity, but integrating the right hand side is very hard because both $r$ and $\hat{r}$ change with time. Ideally we want to convert this into a simpler form which only has a single component that varies with time. Note that we have a $r^2$ term in the denominator. Recall that $\vec{h} = r^2 \dot{\theta} \hat{k}$, so if we combine these two terms we might be able to get something to cancel out:

$$
\vec{a} \times \vec{h} = \left( -\frac{\mu}{r^2} \hat{r} \right) \times (r^2 \dot{\theta} \hat{k})
$$

But to integrate this with respect to time we really want this in the form of $\frac{d}{dt}$(something). Lets look at the left hand side:

$$
LHS = \vec{a} \times \vec{h} = \frac{d \vec{v}}{dt} \times  \vec{h}
$$

But we know that $\frac{d \vec{h}}{dt} = 0$ (angular momentum is conserved). Therefore this is a constant and we can bring it inside the derivative for free

$$
LHS = \vec{a} \times \vec{h} = \frac{d}{dt}(\vec{v} \times  \vec{h})
$$
 Great! We have the left hand side in the correct format! Now let's do the same for the right hand side:

$$
RHS = \left( -\frac{\mu}{r^2} \hat{r} \right) \times (r^2 \dot{\theta} \hat{k}) = -\mu \dot{\theta}(\hat{r} \times \hat{k})
$$

From the right hand rule we know $\hat{r} \times \hat{k} = - \hat{\theta}$ so the right hand side is just $RHS = \mu \dot{\theta} \hat{\theta}$. Recall that $\frac{d\hat{r}}{dt} = \dot{\theta} \hat{\theta}$ so

$$
RHS = \frac{d}{dt} (\mu \hat{r})
$$

Therefore

$$
\frac{d}{dt}(\vec{v} \times  \vec{h}) = \frac{d}{dt} (\mu \hat{r})
$$

As you can see this is the equivalent of the equation we were trying to integrate in the first place, but with the cross product of $\vec{h}$ on both sides. But now the integration is trivial

$$
\vec{v} \times  \vec{h} = \mu \hat{r} + \vec{C}
$$

Where $\vec{C}$ is the constant of integration. Since it is just a constant we can write $\vec{C} = \mu \vec{e}$, where we define a new vector $\vec{e}$, the **eccentricity vector**, so this equation becomes

$$
\vec{v} \times  \vec{h} = \mu (\hat{r} + \hat{e})
$$

We're almost there! However, this is a vector equation, but we want a scalar equation for $r$ as a function of $\theta$, to prove that it is an ellipse. So we take the dot product of this equation with $\vec{r}$:

$$
\vec{r} . (\vec{v} \times  \vec{h}) = \vec{r} . \mu (\hat{r} + \hat{e})
$$

Using the triple product rule we can evaluate both sides

$$
LHS = (\vec{r} \times \vec{v}) . \vec{h} = \vec{h} . \vec{h} = h^2
$$

$$
RHS = \mu (\vec{r} . \hat{r} + \vec{r} . \vec{e}) = \mu (r + r e \cos \theta) = \mu r (1 + e \cos \theta)
$$

which gives us $h^2 = \mu r (1 + e \cos \theta)$ or

$$
r = \frac{h^2/\mu}{1 + e \cos \theta} =  \frac{p}{1 + e \cos \theta}
$$

Where we have defined the **semi latus rectum** as $p = h^2/\mu$. What exactly is $p$? We can get this by evaluating this equation at some known points in the orbit. For example we know that at perihelion $\theta = 0^\circ$ so

$$
r_\mathrm{peri} = \frac{p}{1 + e}
$$

and at aphelion $\theta = 180^\circ$

$$
r_\mathrm{aph} = \frac{p}{1 - e}
$$

Since $r_\mathrm{peri} + r_\mathrm{aph} = 2a$ we find that $p = a(1 + e^2)$. Therefore

$$
r(\theta) = \frac{a(1 + e^2)}{1 + e \cos \theta}
$$

Which is the equation of an ellipse! Finally proving Kepler's first law!

### Proof of Kepler's 2nd law

We need to prove that the area swept out by the radius vector $A$ doesn't change

$$
\frac{dA}{dt} = \mathrm{constant}
$$

Let's consider a tiny time interval $dt$, the planet will move by $d\vec{r} = \vec{v} dt$ in this time. The area swept out by the radius vector in this time is then just half of the area of the parallelogram formed by these two vectors:

```{figure} figures/Kepler_area.png
:name: figKarea
:align: center
:alt: Schematic of the area swept out by an orbiting planet in a small amount of time
```

Looking at figure [4](#figKarea) above we can see that this area is

$$
dA = \frac{1}{2} | \vec{r} \times d\vec{r}| = \frac{1}{2} | \vec{r} \times \vec{v} dt| = \frac{1}{2} | \vec{r} \times \vec{v}| dt = \frac{1}{2} | \vec{h} | dt
$$

So

$$
\frac{dA}{dt} = \frac{1}{2} h
$$

Since we know that $h$ is constant this means that $dA/dt$ must also be a constant. We've just proved the second law!

### Proof of Kepler's 3rd law

For this one we need to prove $a^3 \propto P^2$. We've just calculated the change in area over time $dA/dt$, but what is the total area ($A$) swept out over a full orbital period ($P$)? We just need to integrate this equation over a full orbit:

$$
A = \int_0^P \frac{dA}{dt} dt = \int_0^P \frac{h}{2} dt = \frac{h}{2} \int_0^P dt = \frac{h P}{2}
$$

Or in other words $P = 2A / h$. But we also know that the total area of an ellipse is $A = \pi a b$, where $a$ is the semi-major axis and $b$ is the semi-minor axis. Substituting this in and remembering the relationship between these ($b^2 = a^2(1-e^2)$) we get

$$
P = \frac{2 \pi a b}{h} = \frac{2 \pi a^2 \sqrt{1 - e^2}}{h}
$$

Let's get rid of the square root by squaring the whole equation

$$
P^2 = \frac{4 \pi^2 a^4(1-e^2)}{h^2}
$$

Recall that the semi latus rectum is

$$
p = \frac{h^2}{\mu} = a(1 - e^2) \rightarrow h^2 = \mu a(1-e^2) = GMa(1-e^2)
$$

Substituting this in gives us Kepler's third law, including the constant of proportionality:

$$
P^2 = \frac{4 \pi^2 a^3}{G M}
$$

<div class="alert alert-block alert-info"> <b>NOTE:</b> End of the non-examinable content. </div>

## Kepler's 3rd law simplified

We have now determined the constant of proportionality in Kepler’s third law:

$$
P^2 = \frac{4 \pi^2 a^3}{G M}
$$

This version of Kepler’s law is valid in any situation where the mass of the central object is much greater than the mass of the orbiting object (i.e. the Sun is much more massive than any of the planets in our solar system). In the next lecture we will derive a more general form of this equation for any masses.

However, there is a nice numerical trick we can use here. Since we know the Earth has a period of 1 year and is 1 AU from the Sun (which has a mass of 1 $M_\odot$). If we measure the mass in solar masses, the period in years and the semi-major axis in AU then this equation simplifies to:

$$
\left( \frac{P}{\mathrm{yr}} \right)^2 = \left( \frac{M}{M_\odot} \right)^{-1} \left( \frac{a}{\mathrm{AU}} \right)^3
$$

> **Question 1**: The Solar System object Sedna is on a highly eccentric ($e=0.84$) orbit around the Sun, with a semi-major axis of 506 AU. What is its orbital period?
>
> $$\left( \frac{P}{\mathrm{yr}} \right)^2 = \left( \frac{M}{M_\odot} \right)^{-1} \left( \frac{a}{\mathrm{AU}} \right)^3$$
>
>$$ P^2 = 1^{-1} \times 506^3 = 1.3 \times 10^8 \rightarrow P = 11,382\,\mathrm{years}$$
>
> Note that the eccentricity doesn't matter!
>
> **Question 2**: The asteroid belt spans from roughly 2.1 to 3.3 AU. What range of orbital periods will asteroids in the belt have?
>
> $a_\mathrm{min} = 2.1$ AU so $P_\mathrm{min}^2 = 1^{-1} \times 2.1^3 = 9.261$ so $P_\mathrm{min} = 3$ years
>
> $a_\mathrm{max} = 3.3$ AU so $P_\mathrm{max}^2 = 1^{-1} \times 3.3^3 = 35.94$ so $P_\mathrm{max} = 6$ years
>
> So the orbital periods range from 3 to 6 years

## Summary

- Kepler’s laws of planetary motion are:

1. **The orbit of every planet is an ellipse with the Sun at a focus**

The deviation from a circular orbit is given by the eccentricity ($0 \leq e < 1$, $e=0$ for a circle). The point of closest approach is the perihelion:

$$
r_\mathrm{peri} = a(1-e)
$$

The point of furthest approach is the aphelion:

$$
r_\mathrm{aph} = a(1+e)
$$

2. **For any planet the radius vector sweeps out equal areas in equal times**

This means that planets will move faster as they approach the Sun (perihelion) and slower when further away (aphelion)

3. **The cubes of the semi-major axes of the planetary orbits are proportional to the squares of the planetary periods**

This is better expressed in equation form:

$$
a^3 \propto P^2
$$

And states that planets further from the Sun take much longer to complete an orbit. Including the constant of proportionality, Kepler’s third law becomes:

$$
P^2 = \frac{4 \pi^2 a^3}{G M}
$$

Which is valid as long as the central object has a much greater mass than the orbiting object. If using solar system units this simplifies to:

$$
\left( \frac{P}{\mathrm{yr}} \right)^2 = \left( \frac{M}{M_\odot} \right)^{-1} \left( \frac{a}{\mathrm{AU}} \right)^3
$$
