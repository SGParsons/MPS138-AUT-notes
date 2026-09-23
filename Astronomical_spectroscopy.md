# Lecture 10: Astronomical spectroscopy
 
In the past few lectures we have focused on the thermal emission of astronomical objects and how we can use this radiation to measure the properties stars. However, as we’ve already hinted at a few times, the real spectra of stars is a lot more complex than just a black body.

To get a better understanding of what the real spectra of stars look like (and why) we are going to summarise the historical development of (astronomical) spectroscopy. A continuing theme will be the development of new technology that allowed multiple scientific breakthroughs.

Note that the exam can contain non-mathematical questions (such as the topic of this lecture), so being able to recall this information and explain it in your own words is important. As we progress with the module the material will start to become more descriptive, so it’s worth practising answering non-mathematical questions. This becomes even more common in astronomy modules in future years. For an example of the type of exam question you could be asked on this topic (and how to answer it) see the Week 5 example question.

## Isaac Newton and the nature of light

```{figure} figures/Newton_prism.jpg
:name: fignewton
:align: center
:alt: Sketch of Isaac Newton's prism experiment
```

Spectroscopy is measuring monochromatic flux as a function of wavelength. So we need something to split light up by its wavelength. **Prisms** had been known to split sunlight into different colours since ancient times. However, it was believed that white light had no colour and the prism itself caused the light to have colour. Newton showed that this wasn’t true with a very clever experimental setup (see figure  [1](#fignewton)).

In 1672, Newton shone window light through a prism and showed that the white light split into many colours. Then, he isolated the red light from this beam and passed this through a second prism. The red light remained unchanged. This proved that white light was made up of coloured light, and the prism merely split the white light up into it’s constituent colours. The prism was to remain the spectroscopic tool of choice for nearly 200 years.

## Wollaston and the dark bands in sunlight

Newton showed that sunlight was composed of many colours, but still believed that it was a perfectly continuous spectrum. By the 19th century the quality of prisms had improved, allowing the light to be dispersed more.

William Wollaston was a chemist principally, but he was also very interested in optics. He invented the first camera lens, and also the Wollaston prism, used for measuring the polarisation of light. In 1802 his higher quality equipment enabled him to see for the first time that sunlight was not continuous, but broken up by dark bands that he called "gaps" in the colours of the Sun. At the time he believed these represented the boundaries between primary colours, rather than being a physical phenomenon.

## Joseph von Fraunhofer - a forest of lines

Fraunhofer was a Bavarian, orphaned at the age of 11, when he went to work as an apprentice to a glassmaker. At the age of 14, Fraunhofer was involved in an accident when the workshop he was in collapsed. In a bizarre twist of fate, he was rescued by the Bavarian prince, Maximilian IV Joseph, who took an interest in Fraunhofer’s life, providing him with access to books, time to do research and glassmaking materials.

Fraunhofer became probably the best maker of optics in the world. He discovered the dark bands in the Sun’s spectrum, independently of Wollaston, in 1814. In total, he found 574 dark lines, which are named after him; the Fraunhofer lines:

```{figure} figures/Fraunhofer_lines.png
:name: figflines
:align: center
:alt: Solar spectrum with Fraunhofer lines indicated
```

Astronomers still use some of these names to this day.

Fraunhofer’s optics allowed him to see that the Fraunhofer lines were not "gaps" in the solar spectrum, as Wollaston thought, but were instead absorption lines; discrete wavelengths at which the Sun was fainter, but at which it still emitted light. Fraunhofer also took spectra of other stars and noticed that they too showed dark lines, but in different arrangements - thus founding the field of **stellar spectroscopy**. However, Fraunhofer was not really interested in these lines from a scientific point of view. Instead, he was looking for a way to calibrate his **spectroscope**, the precursor to the modern spectrograph. An example of a spectroscope is shown in figure  [3](#figkbspec); light from the object of study comes down a scope and is focussed on a prism, which disperses the light. Another scope then views the light which emerges from the prism; by moving this scope’s position you detect light of different wavelengths. Fraunhofer was using the Sun’s dark lines as fixed wavelength references, so he could calibrate the relationship between the spectroscope’s position and wavelength. He, nor anyone else at the time, had any understanding of where the dark lines came from.

## Kirchhoff & Bunsen - the origin of the lines

```{figure} figures/KB-Spectroscope.jpg
:name: figkbspec
:align: center
:alt: Sketch of the spectroscope used by Kirchhoff and Bunsen
```

A major breakthrough in the understanding of astronomical spectra came with the work of Kirchhoff and Bunsen, between 1859 and 1861. Using a spectroscope of a type designed by Fraunhofer (figure [3](#figkbspec)),they examined the spectra of the flames produced by burning various elements. What they observed was that each element produced numerous bright emission lines, and that the wavelengths of these lines were characteristic of each individual element, and could be used as a "fingerprint" for that element. Kirchhof and Bunsen also produced, by experiment, a series of rules for the type of spectrum observed from various types of light sources (figure  [4](#figkbrules)). They found that hot, dense gasses (or solids) produced continuous a spectrum (the Planck function that we've discussed previously). Hot gasses which were of low density produced a series of emission lines, characteristic to the composition of the gas. Also, they found that when a hot solid or dense gas was observed through a cooler, less dense gas the spectrum observed was a continuous spectrum, but with a series of absorption lines superimposed. The absorption lines were characteristic of the cool gas, and thus presumably produced by it.

```{figure} figures/KBrules.png
:name: figkbrules
:align: center
:alt: Illustration of the Kirchhoff-Bunsen rules
```

Kirchhoff and Bunsen’s work allowed an understanding of the origin of the Fraunhofer lines in the Sun’s spectrum. They showed that the Fraunhofer lines could be identified with lines emitted by known elements (Hydrogen, Calcium, Sodium, etc). The absorption line nature of the solar spectrum implied that we were observing the light from the hot, inner regions of the Sun, after it passed through the cooler surface layers.

> **Question**: The spectrum of the Ring Nebula is shown below. Using the Kirchhoff-Bunsen rules describe the conditions under which this light was emitted
>
>```{figure} figures/PN_spec.jpg
>:name: figrneb
>:align: center
>:alt: Spectrum of the ring nebula
>```
>
> Spectrum only shows emission lines, with no continuum. Therefore this must have been emitted by a hot, low density gas, composed of at least Hydrogen, Helium and Oxygen:
>
>```{figure} figures/ring-nebula.jpg
>:name: figring
>:align: center
>:alt: Image of the Ring Nebula
>```
>

## William and Margaret Higgins - star stuff

With the work of Kirchhoff and Bunsen, finally there was a framework for understanding astronomical spectroscopy. In the 1860s, British astronomers William and Margaret Higgins in particular took Kirchhoff and Bunsen’s results and put them to great use. Combining large telescopes with early precursors of the modern astronomical spectrograph they obtained many spectra of nearby stars and used the absorption lines in their spectra to work out their composition. In a result that startled many at the time, it turned out that stars were made out of the same material as the Sun, and by extension, from the common elements found on the Earth.

In his paper with Miller in 1864, William Huggins wrote "It is remarkable that the elements most widely diffused through the host of stars are some of those most closely connected with the living organisms of our globe, including hydrogen, sodium, magnesium and iron..."

William and Margaret Higgins also took some steps towards the understanding of **Nebulae**. These faint, diffuse, smudges of light were hotly debated at the time. Some claimed they were clouds of brightly glowing gas whilst others argued that they were distant collections of many stars. By taking spectra of the brightest nebulae they showed that they possessed emission line spectra. They used the same logic that we just used for the Ring Nebula and proved that the brightest nebulae were clouds of hot, sparse gas. Later on, many of the fainter nebulae were shown to have absorption line spectra. It was the work of Hubble and Leavitt in the 1920’s which showed that these nebulae, now called **galaxies** were very distant collections of stars, like our own Milky Way.

## Spectral classification of stars: Secchi

```{figure} figures/secchi.jpg
:name: figsecci
:align: center
:alt: Illustration of the Secchi classification scheme
```

Many people were by now acquiring large collections of stellar spectra. It wasn’t long before they noticed patterns emerge, and started to place stars into groups defined by their spectral appearance. This act of **spectral classification** was not motivated by an understanding of why stars shared similar properties, but instead was a purely empirical exercise, somewhat akin to the classifying of animals into species within Biology. Nevertheless, the eventual spectral sequence of stars would prove to be hugely important within astrophysics, and understanding the spectral sequence will form the next part of the module.

The first spectral classification scheme was devised by a Jesuit priest, Father Angelo Secchi, in 1866. He had acquired of the order of a thousand stellar spectra, and divided them into 4 main classes, based upon the types of absorption lines which appeared in their spectra. Secchi’s sequence is shown in figure [5](#figsecci). The basic idea of Secchi’s sequence; classifying stars by their absorption lines, remains with us today (no need to remember the finer details of this scheme). However, the development of the modern stellar spectral classification scheme required the analysis of a very large number of stellar spectra. In turn, this relied on two developments in astrophysics; one technological, and one social.

## The Harvard spectral classification sequence

```{figure} figures/Pickerings_Harem.jpg
:name: figpicker
:align: center
:alt: Photo of the Harvard astronomy group
```

The Harvard astronomer Edward Pickering was amongst the first to use **objective prism spectroscopy** to collect large numbers of stellar spectra. Objective prism spectroscopy uses a large prism to disperse the light from all the stars in the field of view of a telescope. Using the large photographic plates which were newly available, all of these spectra could be recorded in a single image. However, such a large amount of data was being produced, that Pickering and his colleagues could not keep up with it’s analysis. A perhaps apocryphal tale suggests that Pickering, exasperated with the rate of progress provided by his postdoctoral assistants, claimed that even his housemaid could be more productive. Whether or not this is true, Pickering certainly hired his housemaid, Williamina Fleming, and a sizeable staff of other women astronomers. Pickering’s staff was hardworking, dedicated, talented and (most importantly) cheap to employ. Because they were female, they were employed at very low wages, allowing Pickering to process a large amount of data, for very little money.

The large number of women on Pickering’s staff (figure [6](#figpicker)) created a stir at the time, and the Harvard group acquired several nicknames, from the slightly insulting "Harvard Computers", to the downright patronising "Pickering’s Harem". Despite this, the contribution of the Harvard group to astronomy was considerable. As well as the modern spectral classification scheme, we'll see next semester that one of the group (Henrietta Leavitt) also contributed to measuring astrophysical distances far beyond what is possible with the parallax method. The Harvard group was also the beginning of large-scale contribution to astronomy by women.

By processing many thousands of stellar spectra between 1886 and 1922, the Harvard group assembled a classification scheme which persists to this day (albeit with some slight alterations from the original one). The scheme is based upon the strengths of absorption lines in the stellar spectrum, and the requirement is that the absorption line strengths must vary smoothly and continuously along the spectral sequence. The Harvard scheme divides stars into seven spectral classes, each denoted by an upper case letter. The letters are **OBAFGKM**, and they can be remembered, in order, using the (terrible) mnemonic "**O**h, **B**e **A** **F**ine **G**irl/Guy, **K**iss **M**e”.

Each class is subdivided further by a number 0-9 depending on how close it is to the next class (e.g. a F0 star is almost an A star, while a F9 star is almost a G star). In this scheme **the Sun has a classification of G2**. Vega is classified as A0.

```{figure} figures/sequence_trends.jpg
:name: figspseq
:align: center
:alt: The relative line strengths as a function of spectral type
```

The details of how line strengths vary across the Harvard spectral classification sequence is shown in figure [7](#figspseq). By measuring the relative line strengths in the spectrum of any star it is a simple matter to assign it to a spectral class in the Harvard sequence. Note that in astronomy roman numerals are used to indicate the ionisation state. I is neutral, II means that one electron has been lost, III means 2 electrons lost etc. So for example, He II = He$^+$ (helium with one lost electron) and Si III = Si$^{2+}$ (silicon with 2 missing electrons).

It is worth remembering that, at the time, the spectral classification work was taxonomical. Although stars could be placed on a sequence on the basis of their line strengths, the physical meaning of this, and what properties of the star changed along the Harvard sequence, were unknown. This is because the classical physics of the time was completely unable to explain the reason why elements produced characteristic absorption and emission lines. If we wish to understand this, and by doing so understand what the Harvard spectral sequence actually represents, we must turn to the beginnings of quantum theory, which was being developed at the turn of the 20th century and will be the focus of the next couple of lectures.

## Summary

- A plot of monochromatic flux as a function of wavelength is a spectrum. Spectroscopy is the method used to obtain the spectrum of astronomical objects

- The history of spectroscopy has been driven by technological advances that allowed scientific breakthroughs

- Isaac Newton was the first to show that white light (sun/starlight) is composed of many colours (different wavelengths of light) from his prism experiment

- William Wollaston showed that sunlight is not a perfect continuum of light, but contains dark bands at specific wavelengths

- Joseph von Fraunhofer showed that these dark bands were not gaps in the spectrum, but wavelengths where the Sun is genuinely fainter. The Fraunhofer lines are named after him

- Gustav Kirchhoff and Robert Bunsen showed that flames produce bright emission lines, unique to their elemental composition

- They also created the **Kirchhoff-Bunsen rules**:
    - A hot, dense object emits a continuous (black body) spectrum
    - A hot, low density gas will emit emission lines at wavelengths given by its composition
    - When continuum light is shone through a cool, low density gas the resulting spectrum will have absorption lines at the wavelengths given by the composition of the gas

- Light emerges from the interior of the Sun as a black body spectrum, it then passes through the cooler, low density photosphere, creating absorption lines. If observed from the ground, the Earth’s atmosphere will add extra absorption lines to the spectrum

- William and Margaret Higgins used these rule to measure the composition of many stars, discovering that they are all similar and made from common elements found on Earth

- Angelo Secchi was the first person to try and classify stars based on their spectrum. He based his scheme on which absorption lines were visible in the spectrum

- The Harvard classification scheme expanded this work and used the relative strengths of absorption lines to classify stars.

- The original scheme was updated based on an improved understanding of the physics creating these lines, to the present day stellar spectral classification scheme: **OBAFGKM**

- Each class is subdivided by a number between 0-9, with the number depending on how close they are to the adjacent classes (e.g. K0 close to G type, K9 close to M type)

- The Sun has a Harvard classification of G2
