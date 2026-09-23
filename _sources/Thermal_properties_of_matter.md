# Lecture 8: Thermal properties of matter
 
So far we’ve been focusing on the properties of radiation. We’ve seen that for an object where the radiation is in thermal equilibrium with the matter (a so-called black body), the spectrum of the radiation is given by the Planck curve, and we’ve looked at a few important properties of the Planck curve that allow us to obtain estimates of the temperature of stars.

In today's lecture we will look at some of the properties of matter. In particular, we’re going to continue to study our idealised object in which thermal equilibrium between the matter and radiation is maintained. Combining this assumption with statistical physics will allow us to derive some important physical laws

## Statistical physics

We’re going to keep assuming that the matter and radiation are in thermal equilibrium. This has two key consequences:
- The radiation field and matter have a well defined temperature and, since they are in thermal equilibrium with each other, **the same temperature describes the matter and radiation field**
- Since the matter is in thermal equilibrium, **its properties are described by the laws of statistical physics**

Statistical physics is a way of studying large systems, comprised of many particles. For example, in a lecture theatre there are roughly $10^{27}$ gas particles! It is not practically possible to measure the properties of a single particle (let alone all of them), but statistical physics gives us a way of determining the overall properties of the gas and the probability of particles having particular properties

Note that most of the maths for statistical physics is still beyond us at this point (you’ll have to wait until your 3rd year to cover this stuff properly), so there are some things you’ll just have to trust me on!

The idea behind statistical physics is although we cannot predict a single particle’s energy, or speed, what we can do is calculate the **probability** that it will have a given energy or speed. One of the most important results in statistical physics is that the probability of a particle having an energy, $E$ depends upon the energy and temperature, like so

$$
P(E) \propto e^{-E/kT}.
$$

This is known as the **Boltzmann distribution**. The behaviour it predicts makes intuitive sense. The probability that a particle has energy, $E$ depends on the energy and the temperature. At a given temperature, a particle is not likely to have energies much higher than $kT$. Also, as the temperature increases, it becomes more likely that particles will have higher energies.

Again, deriving this equation is beyond us at the moment, but everything we will discuss today follows directly on from this result.

### Maxwell-Boltzmann distribution

The Boltzmann distribution is hugely important and is widely used across many areas of physics. In our case, it is particularly useful for describing the behaviour of particles inside a star. While it’s useful to talk about energy (and we’ll return to this when we talk about atoms), it is more useful to talk about the **velocity** of particles within stars, since this will also tell us about the pressure and density of the interiors of stars and allow us to create models of their structure.

To do this we need to go from the Boltzmann distribution (which tells us the probability of finding particles with a particular energy) to the Maxwell-Boltzmann distribution (which tell us how many particles have a particular speed). The details of the derivation involve some difficult maths, so I’m just going to cover the important steps (that I would expect you to know) below.

Since the gas in in thermal equilibrium, the Boltzmann distribution states that the probability that a gas particle has energy $E$ is proportional to $e^{-E/kT}$. But for a gas particle with speed $v$ and mass $m$, the energy is just the kinetic energy - $E= \frac{1}{2} m v^2$. So the probability that a particle has a speed $v$, is given by

$$
P(v) \propto e^{-\frac{mv^2}{2kT}}.
$$

Like when we talked about flux, no particle will have exactly a speed of $v$, so really we want to know how many particles will have a speed between $v$ and $v+dv$. Note here that we are specifically talking about **speed** rather than velocity. We don't care which direction a particle is moving in, only the total speed. Since a particle can move in any direction $v$ effectively traces out the surface of a sphere around the particle, where $v^2 = v_x^2 + v_y^2 + v_z^2$, i.e. a sphere with a radius of $v$.

If $v$ maps out the surface of a sphere, then the region between $v$ and $v+dv$ will form a spherical shell, with a thickness of $dv$:

```{figure} figures/box2.png
:name: figshell
:align: center
:alt: Diagram of a thin shell of points with the same velocity
```

The volume of the shell shown in figure [1](#figshell) is just the surface area, $4 \pi v^2$ multiplied by the thickness, $dv$

$$
\text{Volume of shell} = 4 \pi v^2 dv
$$

So if the probability of a particle having a speed of $v$ is just $P(v)$, then to calculate the probability of a particle having a speed between $v$ and $v+dv$ we just multiply this probability by the volume of the shell:

$$
P(v) dv \propto 4 \pi v^2 e^{-\frac{mv^2}{2kT}} dv
$$

We can convert from probabilities to number of particles by simply multiplying by the total number of particles, $n$. So the **number of particles** with a speed between $v$ and $v+dv$ is

$$
n(v) dv \propto 4 \pi n v^2 e^{-\frac{mv^2}{2kT}} dv
$$

Let's get rid of the proportionality:

$$
n(v) dv =  4 \pi C n v^2 e^{-\frac{mv^2}{2kT}} dv
$$

where $C$ is our constant of proportionality. We can calculate $C$ by realising that if we integrate this equation over all speeds, the answer must equal the total number of particles:

$$
\int_0^\infty n(v) dv = 4 \pi C n \int_0^\infty v^2 e^{-\frac{mv^2}{2kT}} dv = n
$$

The $n$ terms cancel out, but we are still left with a tricky integration. Fortunately it can again be looked up in a table of standard integrals:

$$
\int_0^\infty x^2 e^{-ax^2} dx = \frac{1}{4} \sqrt{\frac{\pi}{a^3}}
$$

in our case $a = m / 2 k T$. So we are left with

$$
4 \pi C \left(  \frac{1}{4} \sqrt{\frac{\pi(2 k T)^3}{m^3}}  \right) = 1.
$$

Rearranging and simplifying gives

$$
C = \left( \frac{m}{2 \pi k T} \right)^{3/2}
$$

Substituting this back in gives us the **Maxwell-Boltzmann distribution**, which tells us the distribution of speeds within a gas:

$$
n(v) dv =  4 \pi n \left( \frac{m}{2 \pi k T} \right)^{3/2}  v^2 e^{-\frac{mv^2}{2kT}} dv
$$

This result gives the distribution of speeds in a gas which is in thermal equilibrium. The speeds of **individual** gas particles will change constantly as particles collide with each other, but the **distribution** of speeds within the gas as a whole does not change.

## Properties of the Maxwell-Boltzmann distribution

```{figure} figures/MBdist.gif
:name: figMBdist
:align: center
:alt: Animation of the Maxwell-Boltzmann distribution for different temperatures
```

The animation above shows the actual shape of the shape of Maxwell-Boltzmann distribution and how it changes with temperature. We can see that, on average, at higher temperatures particles will be moving faster than at lower temperatures.

At low speeds the $v^2$ term in the Maxwell-Boltzmann distribution dominates. Note that because of this there are **no** particles with zero speed, regardless of temperature! At high speeds, the exponential term dominates, which makes very high speeds (where $mv^2 \gg 2kT$) unlikely. In between there is a maximum of the Maxwell-Boltzmann distribution, which defines the **most probable (mode) speed**. This can be found by differentiating this curve and finding where this equals zero. The maths is awkward and adds nothing to our physical understanding, so I will just give the result:

$$
v_p = \sqrt{ \frac{2 k T}{m} }
$$

The **mean speed** is much trickier to obtain, so again I will just give the result:

$$
\bar{v} = \sqrt{ \frac{8 k T}{\pi m} }
$$

### Mean energy

```{figure} figures/MBspeeds.png
:name: figMBspd
:align: center
:alt: Maxwell-Boltzmann distribution for 6000K. Different speeds are indicated
```

We've just seen that the mean of the Maxwell-Boltzmann distribution is different to the mode (unlike a normal - Gaussian - distribution, where these are the same value). The reason for this can bee seen in figure [3](#figMBspd) and is because the Maxwell-Boltzmann distribution is not symmetric around the most probable speed (mode). Instead, there is a tail extending towards higher velocities.

This high energy tail also means than neither the mean nor the mode are truly representative of the typical speeds of the particles. To calculate a more representative value we would like to know what the average **energy** of a particle is and hence what is the speed of a particle with this energy. The mean energy is defined by

$$
\bar{E} = \frac{\int_0^{\infty} n(E) E dE}{n}.
$$

This should hopefully make sense, since to calculate the mean we add up all the values ($\int_0^{\infty} n(E) E dE$) and divide by the total number ($n$). While the maths is a bit more straightforward in this case, again it adds nothing, so I'll just give the result:

$$
\bar{E}  = \frac{3}{2} kT.
$$

We can calculate the corresponding speed using $E = \frac{1}{2}mv^2$, which is known as the **root mean square (RMS) speed**:

$$
v_\mathrm{rms} = \sqrt{ \frac{3 k T}{m} }
$$

This value is a better representation of the speeds of the particles, since it accounts for the high velocity tail of the distribution. If a question simply asks for the speed of particles then this is the value to quote (unless a specific value is asked for in the question)

> **Question 1**: The air in a lecture theatre is roughly $20^\circ$ C. The mean mass of an air molecule is about $4.8 \times 10^{-26}$ kg. What is the speed of gas particles in this room in km s$^{-1}$?
>
> $20^\circ$ C is 293 K, so speed is:
>
> $$ v_\mathrm{rms} = \sqrt{ \frac{3 k T}{m} } = \sqrt{ \frac{3 \times (1.4 \times 10^{-23}) \times 293}{4.8 \times 10^{-26}} } = 500\,\mathrm{m}\,\mathrm{s}^{-1} = 0.5\,\mathrm{km}\,\mathrm{s}^{-1} $$
>
> **Question 2**: The outer layer of the Sun has a temperature of 5800 K. If it is composed entirely of hydrogen ($m_H = 1.7 \times 10^{-27}$ kg), how much faster are these atoms moving compared to the molecules in this room?
>
> $$ v_\mathrm{rms} = \sqrt{ \frac{3 k T}{m} } = \sqrt{ \frac{3 \times (1.4 \times 10^{-23}) \times 5800}{1.7 \times 10^{-27}} } = 12000\,\mathrm{m}\,\mathrm{s}^{-1} = 12\,\mathrm{km}\,\mathrm{s}^{-1} $$
>
> So the atoms in the outer layers of the Sun are moving 24 times faster than the molecules in a lecture theatre
>
> **Question 3**: State any assumptions that you’ve made
>
> 1. Assumed thermal equilibrium in the room and the Sun's outer layers
> 2. Assumed the outer layers of the Sun are composed entirely of hydrogen

### Equipartition

Before we move on to discuss the pressure of our gas, let’s take a quick look at our result for the mean energy. Our particles have a mean (kinetic) energy of $\frac{3}{2}kT$. Of course, our particles are free to move in three dimensions, so their speed $v$ has components directed along each axis ($v_x,v_y,v_z$). Each of these components has a corresponding kinetic energy, ($\frac{1}{2}mv_x^2,\frac{1}{2}mv_y^2,\frac{1}{2}mv_z^2$), and since there is no reason to think that any one component will be larger than any other, we must conclude that all of these components share, **on average**, an equal part of the total energy!

This means that each direction of motion (**degree of freedom**) has, on average, an energy $\frac{1}{2}kT$ associated with it. This is known as the **equipartition theorem** and should be true for any system in equilibrium. This may seem obvious, but this theorem turns out to be extremely useful throughout astrophysics (or any physical system involving many particles) and we’ll come back to it several times throughout the module

## Pressure

### Gas pressure

```{figure} figures/pressure1.png
:name: figpbox
:align: center
:alt: Illustration of a cube with particles inside
```

We can use the Maxwell-Boltzmann distribution and equipartition to derive the pressure caused by a gas in thermal equilibrium. Why do we care about this? Recall that the interiors of stars can be described as a gas in thermal equilibrium. The pressure caused by this gas is what counters gravity (which is trying to crush the star down to nothing). Therefore, the balance between gas pressure and gravity will determine the structure of a star (e.g. its size, temperature, density etc.)

We need to make a simplifying assumption; we are going to assume our gas consists of randomly moving, non-interacting particles. Such a gas is called an **ideal gas**. Because our ideal gas is in thermal equilibrium, the speeds of the particles follow the Maxwell-Boltzmann distribution and all the results we calculated for average energy, speed etc. apply.

We’re going to think about a cubic box of gas, shown in figure  [4](#figpbox). The force on the walls of our box is caused by the collisions of gas particles with the walls. During a collision the particles momentum is changed. The force felt by the wall is equal in size to the rate of change of momentum of the particles. Let’s look at just one wall of the box. Symmetry tells us the pressure must be the same on all walls of the box, so we can pick any wall we choose.

Let’s look at the right-hand wall. All of our gas particles are moving in three dimensions, but it is only the x-component of their velocity, $v_x$, which causes them to hit this wall. When the particle hits the wall we assume the collision is **elastic**. This means that no kinetic energy is lost. Therefore, before the collision, the x-component of the particle’s velocity was $v_x$; after the collision it is $-v_x$. The change in momentum of the particle is

$$
\Delta p = 2m v_x.
$$

On average, the time taken between collisions with the right-hand wall will be the time it takes a particle with a x-velocity $v_x$ to travel to the opposite wall, rebound and collide with the right-hand wall again. If our box has sides of length $L$, this time is $\Delta t = 2L/v_x$. The rate of change of momentum is thus

$$
\frac{\Delta p}{\Delta t} = (2mv_x) \times \left( \frac{v_x}{2L} \right) = \frac{mv_x^2}{L}.
$$

Since force is equal to the rate of change of momentum the force on the wall of the box is also $\frac{mv_x^2}{L}$. The pressure on the box wall is the force per unit area. The area of the box wall is $L^2$ and so the pressure due to a single particle (labelled $i$), is

$$
P_i = \frac{mv_{x,i}^2}{L^3} = \frac{mv_{x,i}^2}{V},
$$

where $V$ is the volume of the box. If we have $N$ particles in the box, then we find the total pressure by adding up the contribution from all particles

$$
P = \sum_0^N P_i = \frac{m}{V}\sum_0^N v_{x,i}^2 = \frac{m}{V} (v_{x,1}^2 + v_{x,2}^2 + \ldots + v_{x,N}^2).
$$

Since $(v_{x,1}^2 + v_{x,2}^2 + \ldots + v_{x,N}^2) = N \bar{v_x^2}$, we can write

$$
P = \frac{Nm\bar{v_x^2}}{V}.
$$

Our equation gives the pressure in terms of the x-component of the particle velocities. It would be more interesting to re-write it terms of the particle speed. We know that the speed, $v$ obeys $v^2 + v_x^2 +v_y^2 + v_z^2$. Also, since there is no preferred direction of motion for our particles the **average** velocities in the x, y, and z directions should all be equal, so $v_x^2 = v_y^2 = v_z^2$. Therefore we can write

$$
\bar{v_x^2} = \frac{1}{3} \bar{v^2}.
$$

Substituting this into our previous equation we obtain

$$
P = \frac{1}{3} \frac{N m}{V} \bar{v^2}.
$$

The reason we have gone to all this trouble to write pressure in terms of the particle speed is that $m\bar{v^2}$ is just twice the mean energy of the gas particles. But since the gas in in thermal equilibrium, the speed distribution is the Maxwell-Boltzmann distribution, and we worked out earlier that the mean energy of the gas particles was $\frac{3}{2}kT$. So we substitute in $m\bar{v^2} = 3kT$ to obtain

$$
P = \frac{N}{V} kT = \rho kT,
$$

where $\rho$ is the number of particles per unit volume (particle density). This is the **ideal gas law**, which may be familiar to you.

The ideal gas law is an **equation of state** for an ideal gas. An equation of state relates pressure, density and temperature. We made a starting assumption in our derivation; that the gas particles do not interact with each other. This is not true of real atoms and molecules, so we can expect the ideal gas law to be an approximation to the behaviour of real gasses. In fact, it is a good approximation up to very high densities and the ideal gas law is used widely in astrophysics. It is used, for example to describe the state of matter in the interiors of stars. Only when the gas density becomes extremely high can we no longer safely ignore the interactions between gas particles. For very compact objects (e.g white dwarfs and neutron stars) the ideal gas law breaks down and we need to derive new equations of state.

We can use the ideal gas law to determine the pressure at sea level here on Earth. Assuming a temperature of $20^\circ$ C (293 K) and the typical density of air ($2.5 \times 10^{25}$ particles per cubic meter) we get a pressure of

$$
P = \rho kT = (2.5 \times 10^{25}) \times (1.4 \times 10^{-23}) \times 293 = 101000\,\mathrm{Pa} = 1\,\mathrm{atm}
$$

Unsurprisingly the answer is one atmosphere!

### Radiation pressure

Photons also have momentum ($p=E/c$) and therefore they can also exert a pressure, known as radiation pressure. To calculate this we could go through the derivation of the ideal gas law again, and replace our gas particles (with momentum $mv$) with photons (with momentum $E/c$). But rather than go through all the steps again, I shall just state the result

$$
P_\mathrm{Rad} = \frac{1}{3} aT^4,
$$

Where $a=4 \sigma / c$ (where $\sigma$ is the Stefan-Boltzmann constant), so $a = 7.6 \times 10^{-16}$ J m$^{-3}$ K$^{-4}$. Radiation pressure is generally a very small effect. Note however that it is strongly temperature dependent; radiation pressure is a significant effect for the hottest stars. Radiation pressure is also the reason why solar sails could be used for long distance space travel. The radiation pressure on a solar sail is tiny, but over time it could accelerate a spacecraft to a reasonable speed. The great advantage is that no fuel need be carried, so the range of a solar sail spacecraft is unlimited!

## Summary

- Matter in thermal equilibrium is composed of particles that have a probability of having an energy given by the **Boltzmann distribution**:

$$
P(E) \propto e^{-E/kT}
$$

As the temperature increases it is more likely that a particle has a higher energy

- Within this matter, the number of particles of a given speed is given by the **Maxwell-Boltzmann distribution**:

$$
n(v) dv =  4 \pi n \left( \frac{m}{2 \pi k T} \right)^{3/2}  v^2 e^{-\frac{mv^2}{2kT}} dv
$$

- This distribution has a sharp rise to a peak, then an exponential drop off to higher speeds. Key values from this distribution include the most probable (mode), mean and RMS speeds:

$$
v_p = \sqrt{ \frac{2 k T}{m} }
$$

$$
\bar{v} = \sqrt{ \frac{8 k T}{\pi m} }
$$

$$
v_\mathrm{rms} = \sqrt{ \frac{3 k T}{m} }
$$

The RMS speed is the most representative of the particle speeds, quote this one if asked

- The mean energy is given by:

$$
\bar{E}  = \frac{3}{2} kT.
$$

-The **equipartition theorem** tells us that this energy will be shared out equally in all directions (degrees of freedom)

- The pressure exerted by an ideal gas is given by the ideal gas law:

$$
P = \rho kT
$$

This pressure is used to counter gravity inside a star and therefore tells us about the conditions inside a star

Photons can also create a pressure (radiation pressure) although this is much weaker and only important for the very hottest stars:

$$
P_\mathrm{Rad} = \frac{1}{3} aT^4
$$

