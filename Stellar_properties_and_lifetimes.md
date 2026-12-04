# Lecture 21: Stellar properties and lifetimes

We have spent almost all of this semester learning about how we measure the properties of stars, both theoretically and observationally. We also saw that binaries give us an excellent opportunity to directly measure the properties of stars across the HR diagram.

In this lecture we are going to bring these topics together and look in detail at how the mass of a star affects its properties. We are going to focus on main sequence stars in this lecture, since these are by far the most common and hence are the ones we know the most about. So everything we talk about in today's lecture is only valid on the main sequence.

## Empirical relationships

We will now look at some of the empirically measured relationships between the mass of a star and its various other properties.

### The mass-radius relationship

Observations from eclipsing binaries show that *on the main sequence* there is a strong relationship between the mass and radius of a star:

$$
\frac{R}{R_\odot} \approx \left( \frac{M}{M_\odot} \right)^{0.7}
$$

The exact value of the exponent changes slightly, from around 0.8 at the lowest masses to 0.6 at the highest masses. The fact that stars of the same mass do not have random radii but a specific value shows that these stars must be in equilibrium, which will be set by how much energy they are generating. In general this isn’t a particularly useful relationship and we won’t really be using it much. But it can be useful for estimating the mass/radius of a main sequence star

### The mass-spectral type relationship

Unsurprisingly, *on the main sequence* there is a strong relationship between the mass of a star and its spectral type, with the OBAFGKM sequence running from high to low mass

| Spectral type | Mass range ($M_\odot$) |
|---------------|------------------------|
| O             | $> 20$                 |
| B             | $2.5 \rightarrow 20$   |
| A             | $1.6 \rightarrow 2.5$  |
| F             | $1.1 \rightarrow 1.6$  |
| G             | $0.8 \rightarrow 1.1$  |
| K             | $0.5 \rightarrow 0.8$  |
| M             | $< 0.5$                |

It might seem like the boundaries are a complete mess! But remember that spectral type is a function of temperature. When these classifications were created we had very little idea of the masses of stars. It is remarkable how just a small change in mass can result in a significantly different spectrum at the lowest mass end. On the other hand, all stars with masses $>20\,M_\odot$ will have broadly similar (O type) spectra. 

> **Question 1**: Procyon A is an F5V star
>
> 1.Estimate its mass
>
> F type covers $1.1\,M_\odot$ to $1.6\,M_\odot$. F5 is in the middle, so roughly $1.3\,M_\odot$
>
> 2.Estimate its radius
>
> $$R = M^{0.7} = 1.3^{0.7} = 1.2\,R_\odot$$
>
> 3.Estimate its temperature
>
> F stars cover 6000 K to 7500 K (see lecture 12). F5 is in the middle, so roughly 6800 K
>
> 4.Describe the features that we would expect to see the spectrum of Procyon A
>
> F stars have strong Balmer absorption lines, ionised calcium absorption lines and neutral metal absorption lines
>
> **Question 2**: Pollux is a K0 star, with a radius of $9.0\,R_\odot$. Is Pollux a main sequence star? Explain your answer.
>
> Assume it is a main sequence star, what is its mass:
>
> $$R = M^{0.7} \rightarrow M = R^{1/0.7} = 9^{1/0.7} = 23\,M_\odot$$
>
> However, the mass-spectral type relationship would imply a $23\,M_\odot$ star is an O type star, not a K type star. So no, Pollux is not a main sequence star.
>

### The mass-luminosity relationship

A key empirical relationship found from eclipsing binaries is that *on the main sequence* there is an extremely strong relationship between the mass and luminosity of a star:

$$
\frac{L}{L_\odot} = \left( \frac{M}{M_\odot} \right)^4
$$

This is true for roughly solar mass stars and the exponent decreases to around 3 at the highest ($\ge 5\,M_\odot$) and lowest ($\le 0.5\,M_\odot$) masses. This is an extremely important relationship and we’ll shortly see that the large value of this exponent means that stars with different masses will live very different lives.

Why are some stars so much more luminous than others? To be more luminous means that these stars are producing more energy per unit time (recall that luminosity has units of W = J s$^{-1}$). A $1\,M_\odot$ star has an energy output of $1\,L_\odot$, but a $10\,M_\odot$ star has an energy output of $10,000\,L_\odot$! To understand this huge difference, we need to know how this energy is generated in the first place

## What powers the Sun?

We need a form of energy generation that creates huge amounts of energy ($1\,L_\odot = 4 \times 10^{26}$ W) over a long period of time (radiometric dating ages the Earth - and hence the Sun - to about 4.5 Gyr) - that’s a total energy output so far of $5 \times 10^{43}$ J! What could do this? A good way to figure this out is to calculate the timescale for maintaining the Sun’s current luminosity for a given process:

$$
\tau = \frac{M_\odot c^2}{L_\odot} \epsilon f
$$

Where $M_\odot c^2$ is the theoretical maximum energy output of the Sun (by converting its entire mass into energy via $E=mc^2$). In reality no energy generation mechanism will convert 100% of the mass into energy, instead it will convert a fraction of the mass into energy ($0 < \epsilon < 1$). Also, in reality not all of the Sun is actually generating energy, but just some fraction of it ($0<f<1$).

### Chemical reactions?

When scientists in the 19th century tried to determine the energy source of the Sun they considered chemical reactions similar to what we use on Earth (e.g. from fossil fuels). Chemical reactions involve transitioning electrons between various bound states of atoms. If you recall our discussion of the Bohr atom, these energies are typically of the order of 1 eV. In contrast, the rest-mass energy of all the protons and neutrons that make up these atoms is around 1 GeV (i.e. $10^9$ times higher), so in this case $\epsilon = 10^{-9}$. Let’s be generous and assume that these chemical reactions take place throughout the entire Sun ($f=1$). What is the timescale:

$$
\tau_\mathrm{chem} = \frac{M_\odot c^2}{L_\odot} \epsilon f = \frac{(2 \times 10^{30}) \times (3 \times 10^8)^2}{4 \times 10^{26}} \times 10^{-9} \times 1.0 = 4.5 \times 10^{11}\,\mathrm{s} = 15,000\,\mathrm{years}
$$

Even in the 19th century it was clear that the Earth was much older than this, so clearly chemical reactions cannot be the Sun’s power source.

### Gravitational contraction?

What if the Sun is very slowly shrinking, over billions of years? This contraction would release a lot of gravitational potential energy, can this power the Sun? For example, Jupiter currently emits more energy than it receives from the Sun, due to its slow contraction (roughly 1 mm/yr!). Of the energy released from gravitational contraction, half goes into heating the star, the other half powers the luminosity (this is known as the **virial theorem**, which is related to the **equipartition theorem**).

Recalling that gravitational potential energy is negative (since the material is bound to the star) the timescale for energy generated via this mechanism is:

$$
\tau_\mathrm{grav} = - \frac{1}{2} \frac{U}{L_\odot}
$$

$\tau_\mathrm{grav}$ is also known as the **Kelvin-Helmholtz timescale**. The gravitational potential energy of the entire Sun is:

$$
-U = \int_0^{M_\odot} \frac{Gm}{r} dm
$$

For simplicity, let’s assume the Sun is a perfect sphere with a uniform, constant density throughout, i.e.:

$$
\rho = \frac{M_\odot}{\frac{4}{3} \pi R_\odot^3}
$$

**Newton’s shell theorem** tells us that the gravity at any radius $r$ inside the Sun depend only on the mass inside that radius:

$$
m = \frac{4}{3} \rho \pi r^3
$$

Therefore the mass of an infinitesimal shell is:

$$
dm = 4 \rho \pi r^2 dr
$$

So the gravitational potential energy is:

$$
-U = \int_0^{M_\odot} \frac{Gm}{r} dm = \frac{16}{3} G \rho^2 \pi^2 \int_0^{R_\odot} r^4 dr
$$

Integrating this gives:

$$
-U = \frac{16}{15} G \rho^2 \pi^2 R_\odot^5
$$

Substituting in the equation for density:

$$
-U = \frac{3 G M_\odot^2}{5 R_\odot}
$$

And putting this back into our timescale equation gives:

$$
\tau_\mathrm{grav} = \frac{3 G M_\odot^2}{10 R_\odot L_\odot} = 9.4\,\mathrm{Myr}
$$

This is much longer than the chemical reaction timescale, but still much shorter than the lifetime of the Earth (by more than a factor of 100), so this also can’t be the energy source of the Sun.

### Nuclear fusion?

With a 75% hydrogen composition and high temperatures and pressures, nuclear fusion could occur at the centre of the Sun. Does it? And can it provide the required energy over the lifetime of the Sun?

To fuse two nuclei we need to overcome the the ‘Coulomb barrier’.  As both nuclei have positive charge they will be repelled by the electromagnetic force unless they can get close enough (around $10^{-15}$ m) for the strong nuclear force to become dominant and bind them together.

**High temperature and pressure** are vital for successful hydrogen fusion. High temperature means the nuclei have a lot of energy and are moving fast, so they can overcome the Coulomb barrier. High pressure means the nuclei are closer together and so are more likely to encounter each other and successfully fuse.

At masses less than $\sim 0.1\,M_\odot$ the central temperature and pressure are too low to enable hydrogen fusion and the object will fail to become a star. This sets the limit of what a star is: it has to be massive enough to fuse H (or will do, or has done).

Between $0.013\,M_\odot$ and $0.1\,M_\odot$ objects can briefly fuse deuterium ($^2H$): this defines a **brown dwarf**.

Below $0.013\,M_\odot$ (13 Jupiter masses) objects can’t even fuse deuterium so are classed as **planets**.

Note that the term "hydrogen burning" is commonly used when referring to hydrogen fusion (even though nothing is actually burning!)

## The proton-proton chain

The way most stars fuse H to He is via the proton-proton (pp)-chain. The first step in the pp-chain is to make deuterium (a proton+neutron):

$$
^{1}\mathrm{H} +\, ^{1}\mathrm{H} \rightarrow\, ^{2}\mathrm{H} +\, \mathrm{e}^+ + \nu + \mathrm{energy}
$$

where e$^+$ is a positron and $\nu$ is a neutrino (the positron then annihilates with an electron and makes more energy). The energy is released in the form of a photon. Note that in this step a proton is transformed into a neutron via the weak nuclear force. This is relatively hard to do, it takes some time and at low temperatures and pressures the two protons can break apart before this happens.

Once deuterium is created the next step in the pp-chain is to add another $^1$H (a proton) to make $^3$He:

$$
^{2}\mathrm{H} +\, ^{1}\mathrm{H} \rightarrow\, ^{3}\mathrm{He} + \mathrm{energy}
$$

Note that in this case no proton needs to be transformed into a neutron hence this step (deuterium fusion) is actually easier than the first step and is what occurs in brown dwarfs until they use up all the deuterium they were born with (they can't make any more by the first step because their cores have too low temperatures and pressures).

The final step in the pp-chain is to fuse together two $^3$He nuclei to make $^4$He, which will also result in the ejection of 2 protons:

$$
^{3}\mathrm{He} +\, ^{3}\mathrm{He} \rightarrow\, ^{4}\mathrm{He} +\, 2^{1}\mathrm{H} + \mathrm{energy}
$$

There are slightly different ways of going from 4H to 1He, but this is the most common route in the Sun. In stars with masses greater than 1.3 $M_{\odot}$ there is the CNO cycle that involves C, N and O in the fusion process, but we’ll ignore this process in this module.

Hydrogen nuclei have an atomic mass of 1.0078 u. So 4 hydrogen nuclei = $4 \times 1.0078 = 4.0312$ u. But a helium nucleus has an atomic mass of 4.0026 u. So there is a mass difference of 4.0026 - 4.0312 = -0.0286 u = $-4.75 \times 10^{-29}$ kg. This 0.7% "missing mass" is converted to energy via $E=mc^2$:

$$
E = (4.75 \times 10^{-29}) \times (3.00 \times 10^8)^2 = 4.27 \times 10^{-12}\,\mathrm{J}
$$

So for every He nuclei that we create we generate $4.27 \times 10^{-12}$ J of energy. Therefore, to make the $4 \times 10^{26}$ J the Sun releases every second needs about $10^{38}$ reactions per second!

### Can fusion power the Sun?

Let’s return to our time scale question:

$$
\tau = \frac{M_\odot c^2}{L_\odot} \epsilon f
$$

Can fusion power the Sun for at least the roughly 4.5 Gyr that it has existed? We just saw that when 4 hydrogen nuclei are fused into a helium nucleus the mass difference is 0.7% lower, so this tells us that $\epsilon=0.007$. For a typical main sequence star only around 10% of the star will ever be hot and dense enough for fusion to occur (i.e. the core), so $f=0.1$. Therefore:

$$
\tau_\mathrm{nuc} = \frac{(2 \times 10^{30}) \times (3 \times 10^8)^2}{4 \times 10^{26}} \times 0.007 \times 0.1 = 3.15 \times 10^{17}\,\mathrm{s} = 10\,\mathrm{Gyr}
$$

Which is larger than the age of the Sun, so fusion can comfortably power the Sun over its lifetime. This also tells us that the Sun is roughly halfway through its main sequence lifetime.

### Solar neutrinos

So we’ve just proved that nuclear fusion *can* power the Sun over its lifetime, but is there evidence that it actually *does* power the Sun?

Recall that the first step in the pp-chain produces a neutrino and that this step must happen twice to form a single helium nucleus. If there are $10^{38}$ reactions happening per second in the core of the Sun, then roughly $2 \times 10^{38}$ neutrinos are being created by the Sun per second.

Neutrinos hardly interact with anything – most pass right through the Sun and Earth and we never notice them (unlike the photons produced by fusion, which are quickly scattered and absorbed within the Sun).  But a tiny fraction do interact with large underground detectors in exactly the right number! **So the Sun (indeed all main sequence stars) are powered by hydrogen fusion**.

## The lifetimes of stars

Let’s return to the mass-luminosity relationship:

$$
\frac{L}{L_\odot} = \left( \frac{M}{M_\odot} \right)^4
$$

The large value of the exponent tells us that more massive stars produce way more energy per unit time ($L$) than they have extra fuel ($M$). For example, a $2\,M_\odot$ star has twice the fuel of the Sun, but produces $2^4 = 16$ times more energy per second than the Sun, so it will burn through its fuel supply much faster than the Sun:

$$
\tau = \frac{2 M_\odot c^2}{16 L_\odot} \epsilon f = 1.2\,\mathrm{Gyr}
$$

We can combine the nuclear fusion timescale with the mass-luminosity relationship to create a mass-lifetime relationship:

$$
\tau_\mathrm{MS} \approx 10\,\mathrm{Gyr} \times \left( \frac{M}{M_\odot} \right)^{-3}
$$

Remembering that the exponent will decrease to roughly -2 for masses $\ge 5\,M_\odot$ and $\le 0.5\,M_\odot$.

We've just calculated how long stars of different masses can generate energy via hydrogen fusion. So by definition this is their main sequence lifetimes, rather than their full lifetimes. However, we saw from the HR diagram that most stars sit on the main sequence, therefore this must be where they spend most of their lives. We will see next semester that stars are able to fuse different elements to support themselves after they evolve off the main sequence into giant stars. But this phase is much, much shorter than the main sequence. Therefore, the main sequence lifetimes that we’ve calculated here are an excellent approximation for the full lifetime of a star

> **Question**: What are the main sequence lifetimes of the following stars:
>
> 1. A $1.5\,M_\odot$ star?
>
> $$\tau_\mathrm{MS} = 10 \times 1.5^{-3} = 3\,\mathrm{Gyr}$$
>
> 2. A $10\,M_\odot$ star?
>
> Mass is $\ge 5\,M_\odot$ so need to change exponent to -2:
>
> $$\tau_\mathrm{MS} = 10 \times 10^{-2} = 0.1\,\mathrm{Gyr}$$
>
> 3. A $0.1\,M_\odot$ star?
>
> Mass is $\le 0.5\,M_\odot$ so need to change exponent to -2:
>
> $$\tau_\mathrm{MS} = 10 \times 0.1^{-2} = 1000\,\mathrm{Gyr}$$
>

## Summary

- On the main sequence there is a strong relationship between the mass and radius of a star:

$$
\frac{R}{R_\odot} \approx \left( \frac{M}{M_\odot} \right)^{0.7}
$$

- On the main sequence there is also a strong relationship between the mass and spectral type of a star (with the hottest spectral types being the most massive stars)

- On the main sequence there is a very strong relationship between the mass and luminosity of a star:

$$
\frac{L}{L_\odot} = \left( \frac{M}{M_\odot} \right)^4
$$

Which is valid for masses between roughly $0.5\,M_\odot$ and $5\,M_\odot$. Above and below this range the exponent changes to 3

- Both chemical reactions and gravitational contraction are unable to generate energy for a timescale comparable to the known age of the Sun

- Hydrogen fusion can generate enough energy over long timescales to power the Sun at its current luminosity for 10 Gyr

- Hydrogen fusion requires high temperatures and pressures, which are only achieved in the cores of objects more massive than $0.1\,M_\odot$. Anything with a mass below this is not a star but either a brown dwarf or planet

- Most stars fuse hydrogen via the pp-chain:

$$
^{1}\mathrm{H} +\, ^{1}\mathrm{H} \rightarrow\, ^{2}\mathrm{H} +\, \mathrm{e}^+ + \nu + \mathrm{energy}
$$

$$
^{2}\mathrm{H} +\, ^{1}\mathrm{H} \rightarrow\, ^{3}\mathrm{He} + \mathrm{energy}
$$

$$
^{3}\mathrm{He} +\, ^{3}\mathrm{He} \rightarrow\, ^{4}\mathrm{He} +\, 2^{1}\mathrm{H} + \mathrm{energy}
$$

- The 0.7% difference between the mass of a helium nucleus and 4 hydrogen nuclei is converted into energy ($E=mc^2$), producing around $4 \times 10^{-12}$ J of energy per He nucleus created. This happens $10^38$ times per second in the core of the Sun

- Because of large exponent in the mass-luminosity relationship, higher mass stars produce much more energy per second than the Sun. Even though they have more fuel available, they burn through it much quicker and hence have shorter lifetimes:

$$
\tau_\mathrm{MS} \approx 10\,\mathrm{Gyr} \times \left( \frac{M}{M_\odot} \right)^{-3}
$$

Again, the exponent changes to -2 for masses $<0.5\,M_\odot$ and $>5\,M_\odot$.
