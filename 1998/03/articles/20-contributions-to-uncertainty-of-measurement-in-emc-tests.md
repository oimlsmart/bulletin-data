---
pubid: OIML Bulletin 1998-03-20
issue: 1998/03
seq: 20
title: Contributions to uncertainty of measurement in EMC tests using radiated fields
authors:
- T. Schrader
- M. Spitzer
lang: en
section: null
kind: article
era: image
pages: null
figures: []
source_pdf: oiml-bulletin-jul-1998.pdf
series_continuation: false
---

T. SCHRADER, M. SPITZER, K. MUNTER and J. GLIMM, Physikalisch-Technische Bundesanstalt (PTB), Germany

## Abstract

In electromagnetic compatibility (EMC) susceptibility tests using high frequency rf-fields, for the selection of test severity (here: electrical field strength), the actual test standard EN 61000-4-3 admits interpretations which might lead to a much increased (but avoidable) uncertainty of measurement. Isotropic field sensors with a large measurement uncertainty could be used to determine the field strength distribution on the surface under test. On the other hand, according to the measurement instructions, measuring points with extreme field strength values can be neglected, including even those in which the test object is placed for the test. As a result, the correlation between the test severity to be applied and the actual severity is only slight. In addition, EN 61000-4-3 does not provide testing of the effect of tertiary waves, which is caused by a wave scattered at the device under test and its reflection at the field generator. With the measurement and simulation methods presented in this paper, these deviations are quantitatively determined for a concrete test object, and their influence on the uncertainty of measurement is stated.

## 1 Introduction

Since January 1, 1996, it has been mandatory for all electric and electronic instruments to be submitted to an EMC test pursuant to an EU Outline Directive [1]. This test serves to investigate whether and with which amplitude the instruments radiate rf-fields; furthermore, it is to be tested whether the instrument function is influenced by radiated rf- or conducted interferences. For measuring instruments subject to mandatory verification it is, for example, to be investigated whether

errors of indication due to high-frequency interferences lie within a defined error-limit range.

As early as 1983, performance of the emission tests was required for measuring instruments subject to mandatory verification by the PTB Testing Instructions No.17[2] which provide methods to investigate the behavior of instruments with respect to rf-fields.

Standard EN 61000-4-3 describes the method by which electromagnetic compatibility is to be tested and how the test severity for each field generator is to be determined. Despite these provisions, tests of the same instruments in different field generators (anechoic chambers) lead to different results, because the standard allows different interpretations as regards the selection of the test severity and as uncertainty estimations are not required.

In 1991, the PTB Electromagnetic Fields Laboratory launched a research project supported by the Deutsche Forschungsgemeinschaft (DFG) aimed at determining the quantities which essentially influence the uncertainty of measurement of electromagnetic compatibility tests in high-frequency rf-fields, and at developing methods of measurement allowing the individual uncertainty contributions to be quantitatively determined.

## 2 Comparison measurement of the electromagnetic compatibility of an instrument in different field generators

It has been shown in preliminary investigations that in different field generators, different interference effects may occur in the electronic instrument investigated, even though the electric empty test-field strength is the same. To reduce the large number of test parameters right from the start, a special instrument was developed for these investigations which, owing to battery current supply and optical data transmission, can be operated without a mains cable and other metallic connecting

lines. The electronic circuit, consisting of measuring transducer, measuring amplifier, A/D converter and micro-computer, is made of standard components. This instrument was exposed in different field generators to a high-frequency field of known field strength, and the response of the instrument was recorded between 20 MHz and 1 GHz [4], depending on the frequency range in which the field generator was used. As field generators a TEM cell, a GTEM cell, a stripline and different antennae in an anechoic chamber were used. Each time, rf-power was adjusted in such a way that a defined empty field strength of 15 V/m could be measured with an isotropic, i.e. omnidirectional sensitive field sensor.

In some cases, the test series evaluated showed resonances of the instrument's electromagnetic susceptibility, with a considerable frequency shift, in different field generators. A comparison of the field strengths, which in different field generators caused the same interference effect on the instrument (for example, a deviation of the value displayed from the uninfluenced displayed value by a defined amount) exhibits rather different necessary empty field strengths. The empty field strength set with an isotropic field sensor thus does not appropriately describe the test severity in a field generator required for obtaining reproducible results. This requires additional and more profound knowledge of the field structure in the field generators used.

## 3 Reference field generators

The requirements to be met by an ideal field generator in which reproducible results are obtained can be formulated on the basis of theoretical considerations. If the characteristics of the field generator differ from those of the theoretical reference, and if they are not corrected or appropriately taken into account when the test severity is set, they contribute to the uncertainty balance for electromagnetic compatibility tests. To metrologically determine errors which occur, appropriate measuring methods and instruments must be available.

Electromagnetic waves propagating in the free space without reflecting components form plane phase fronts of defined polarization with identical field strength. Electric and magnetic fields are perpendicular to one another and form a TEM (transversely electromagnetic) wave and are perpendicular to the direction of propagation of the wave; together with the direction of the wave vector k, they form an orthogonal spatial coordinate system. A metallic object scatters the energy of the incident field into a wide space. The scattered

wave thus generated propagates in the free space into infinity without further reflections. An empty, infinite space having the characteristics mentioned is regarded as a reference field generator [5] and is referred to as free space. As it is generally not permitted to perform susceptibility tests outside shielded rooms, the ideal field generator is to be theoretically investigated, for example, by numerical methods of calculation.

Taking these considerations as a starting point, two additional objectives were pursued within the scope of the research project:

- to determine the empty field structure in the field generators available as exactly as possible;

- to investigate the interaction between the equipment under test (EUT) inserted and the field generators.

To reach these objectives, an adequate measuring technique had to be developed, which would allow measurement of amplitude and phase data in a narrow frequency grid at high speed and with sufficient dynamics. This allows complete information on a three-dimensional field structure to be obtained.

## 4 Measuring technique

As a part of the DFG project, the measuring system "probe head with optical data transmission" was developed [5]. This system is based on analog-optical data transmission and transmits information from the frequency range from 500 kHz through 1 GHz both on the magnitude and the phase of the signal to be measured. An electronic circuit compensates for any position-dependent attenuations in the optical fiber so that a constant total attenuation is maintained in the transmission link. For this measuring system, different floating measuring heads with suitable impedance converters are available so that electric and magnetic fields as well as surface current densities on metallic test objects can be measured. In connection with a vector network analyzer, this system allows the measurement values to be rapidly determined, offering at the same time high frequency resolution and good dynamics better than 40 dB).

## 5 Analysis of the empty field

The measuring system described was used to determine the amplitudes and phase relations for three orthogonal field components in the electric and magnetic field, on the basis of which the spatial definition of the field structure (polarization) and the energy flux density

(Poynting vector) can be calculated. Polarization is represented by the geometrical figure described by the peak of the field vectors during a phase cycle. A distinction is made between linear, elliptical and circular polarization.

No tangential electric and no vertical magnetic field components exist on the surface of an object of infinite electric conductivity inserted in the field space; continuity of the fields is ensured by charges and currents on the surface of the conducting object. The orientation of the field vectors and the polarization of the electric and magnetic fields therefore determine the current distribution on the surface of the test object. Different current distributions on the same test object can firstly be attributed to differences in the empty field structures in different field generators; as will be shown later, the surface charge and current distribution also depend on the interaction between test object and field generator.

The current distributions and directions which can be measured on a closed part in the case of elliptical polarization differ from those measured for linear polarization. If the test object has slot apertures, the true load of the test object depends on the direction and amplitude of the current, because slot-shaped openings which act as polarization- and frequency-dependent filters couple in more strongly under transverse flow conditions than in the presence of currents flowing parallel to the slot. This is why elliptically polarized fields can produce a charge differing from that of linearly polarized fields.

Elliptical polarization is found in the near field of radiating rf antennae and when various field components with different propagation times, i.e. phase relations, are superimposed. Waves with different phase relations occur when the primary wave radiated by the antenna is reflected inside the field generator and thus forms a secondary wave. An antenna with a dipole radiation pattern generates, in the free space and at a sufficient distance, a linear polarization in the direction defined by the orientation of the antenna. In the field generator used, deviations of the polarizations are caused by:

- insufficient attenuation of the reflection of the absorber in shielded chambers at low frequencies;

- too short a distance between the measuring point and the radiating rf antenna;

- standing waves on the antenna feed cable which are due to unbalanced or non-symmetrically loaded symmetrical antennae;

- unsuitable cable arrangement, i.e. a cable running parallel to the electric field vector; and

In principle, such an elliptical polarization cannot be identified by isotropic field sensors, because a value for the equivalent field strength

- tripods, cameras and other necessary auxiliary items which, by reflecting the incident fields, may generate a secondary wave.

$$
E _ {e q u i v} = \sqrt {E _ {x} ^ {2} + E _ {y} ^ {2} + E _ {z} ^ {2}}
$$

is already formed in the measuring head by adding the amounts of the field components and because the information on the spatial definition is thus lost. Moreover, calibrations have shown that faulty construction can lead to the sensors being affected by anisotropies of up to 6 dB which cannot be compensated by calibration. If a field sensor is optimized for the smallest anisotropy, about 0.6 dB can be obtained.

Compensation for this anisotropy would be possible if all three field components were separately measured, transmitted and stored in a computer. After correction of the individual measured values according to the calibration data, the equivalent field strength would then only be calculated in the computer on the basis of the three components. In this case, only the uncertainty of the realization of the absolute field strength in the calibration apparatus (10 %) and the uncertainty of another power measurement (1 %) would have to be taken into account for the calibration of the probe.

The Poynting vector S describes the direction and temporal behavior of the power flux density in the highfrequency field [6]. Calculation of this vector requires measurement values of the complex amplitudes in three coordinate directions for the electric and magnetic field.

$$
\overrightarrow {S} = \overrightarrow {E} \times \overrightarrow {H}
$$

The Poynting vector can be separated into a timeinvariant effective component plus an oscillating reactive component. Together they generate differently shaped geometrical structures, depending on the field structure as, for example, lines, fans and cones. With a suitable field structure, the Poynting vector can generate a cone, two opposite tangents to the cone (or fan) passing through the origin describing an apex angle. The maximum apex angle of the cone generated by the Poynting vector describes the kind of energy transport in the high-frequency field and can be compared with the power factor cos $ \varphi $ in power engineering.

In free space and far away from the field source, an electromagnetic wave only transports effective power; the maximum cone apex angle is $ 0^{\circ} $ . If the wave, however, vertically strikes a reflector, it is reflected in itself. The fraction of the transported effective power is zero, resulting in a maximum apex angle of the Poynting vector of $ 180^{\circ} $ . An apex angle other than zero is found, for example, when the absorber wall in front of an antenna shows insufficient attenuation of the reflection.

Depending on the location on the antenna axis extended into space, frequency-dependent minima and maxima of the field strength occur instead of a monotonic decrease of the field strength ~1/r.

In unfavorable cases, this field structure can lead to an incorrectly weighted rated test field strength, because the field sensor and a test object introduced later differently screen the field space behind them. If the sensor is located in a field space point coinciding with a wave node, a low field strength will be measured. If the sensor is replaced by a large test object which due to its dimensions (comparable to or greater than the wavelength) is capable of screening the rear wall of the chamber, despite the small empty field strength, high currents flow on the surface of the test object which can couple into the latter and thus produce a disturbing effect. If the sensor was positioned in the place of an antinode, only small currents would flow on the test object despite high empty-field strengths. As the minima and maxima of the field strength shift along the extended antenna axis with $ \lambda/4 $ as a function of frequency, both too high and too small loads of the test object can occur during the emission tests. The determination of the Poynting vector prevents such a false assessment of the field quality, as in the case of standing waves a noticeable maximum apex angle of the Poynting vector results.

In accordance with the standard [3], the field strength distribution (field inhomogeneity) in a vertical test plane of size 1.5 m x 1.5 m is measured in 16 points selected at a distance of 0.5 m from one another. Neglecting up to four points having extreme field strength values, the minimum field strength forms the rated test load; the remaining maximum field strength values may exceed the rated value by 6 dB at most. As the four measurement values of arbitrary space points can be dispensed with (including those closest to the subsequent position of the test object) an enormous contribution to the uncertainty of measurement is produced here. At a vertical difference of 1 m, the field strength can change only to a limited extent; this is why the uncertainty contribution remains finite when measurement results are left out. From experience this contribution is estimated at 6 dB. If the test surface is reasonably reduced by, for example, doing without measuring points at the upper edge, the uncertainty can be stated in the representation of the empty field strength considering all other measurement values. In good fully anechoic chambers and in TEM wave-guides, field strength variations smaller than 3 dB are thus measured in the empty field.

When the phase information obtained in the 16 measuring points for the electric and the magnetic fields is evaluated, the wave-fronts and the wave impedance can be stated. In a fully anechoic room with ferrite absorbers, at 490 MHz, at a distance of 3 m from

the antenna, a slightly spherical wave-front was determined, which approximately corresponds to a plane wave-front. The characteristic wave impedance in the 16 points varied between 340 $ \Omega $ and 410 $ \Omega $ and the field inhomogeneity was 2 dB.

## 6 Analysis of the field with the test object

Besides the empty field structure, the propagation of the scattered waves generated on the test object determine the load of the test object in a susceptibility test. If the absorbers incorporated in the field generator attenuate the reflection only insufficiently or if they are mounted only on the rear wall as, for example, in the GETM cell, the scattered wave is reflected from the metallic surfaces and is superimposed as a tertiary wave to the primary/secondary field (tertiary wave effect) [5]. This modified field structure, which occurs only in the presence of the test object and therefore can never be seen in the empty field generator, in turn influences the current distribution on the test object so that - despite nominally equal empty field strength for linear polarization and equal direction - the test object can be differently loaded. The tertiary wave effect can lead to resonance-like field enhancement between the test object and, for example, the chamber floor. Furthermore, it is to be taken into account that the field distribution and thus the test load are influenced by accessories at different locations such as tripods, cameras, etc.

The method of the field factor [5] allows the tertiary wave effect to be investigated. The frequency-dependent field factor $ E^{*} $ is the quotient of the magnitudes of two field strengths which are determined in the same space point with (field strength E) and without test object (field strength $ E_{0} $ ) at the same transmitter power.

$$
E ^ {*} = \left| E / E _ {0} \right|
$$

This field factor $ E^{*} $ is a measure of the change in the field strength in the location close to the test object with regard to the uninfluenced empty field strength and depends - for a certain test object and a space point only on the properties of the field generator. As a result, this factor can be used for comparing different field generators. Basically, this field factor can be determined for any location close to the test object, the individual frequency responses being characteristic of a space point. For comparisons, this is therefore to be specified in a suitable way.

It is to be taken into consideration that maximum coupling into a housing takes place when the slotted front plate of the otherwise closed housing faces the

antenna. This is why the field factor is determined in front of the test object. Furthermore, the change in the frequency response due to the introduction of the test object should contain at least one minimum and a maximum. The frequency position of the minimum allows the exact distance of the sensor from the housing to be determined. For a cubic test object with an edge length of 30 cm, a distance of 15 cm was selected. At frequencies below 100 MHz, a larger housing is to be used, and a greater distance between sensor and test object is to be set.

As there is no tertiary wave effect, the calculated free space field factor $ E_{F R}^{*} $ constitutes the curve of limiting values. The weaker the dependence of the field factor of a field generator on the curve of limiting values of the field factor in the free space, the better the reproduction of the free space by the field factor.

$$
E / E _ {\mathrm {F R}} ^ {*}
$$

The theoretical limiting value curve was numerically calculated by the moments method ("CONCEPT II" program [7]) and a finite integration technique method ("MAFIA" program [8]) and the curve obtained was compared with the values determined in a free-spacelike measuring environment. For this purpose, a test apparatus was set up at the antenna test assembly of the Technology Centre of the Telekom at Brück (near Berlin). The cubic test object with an edge length of 30 cm and the field sensor were arranged on a wooden tower at a height of 10 m, and the radiating rf antenna was operated in horizontal polarization, arranged on a vehicle-mounted mast pointing upwards at an angle of $ 3 0^{\circ} $ . The distance of the sensor from the test object was selected at 15 cm and also allowed for in the numerical calculations.

The field factor was determined not only in this low-reflection test set-up but also in 21 field generators operated by industry and public authorities. Anechoic chambers of different sizes and with different absorber designs were investigated, the test apparatus and the test set-up being, however, always the same. While the measurements carried out in the free space test assembly and numerical calculations yielded comparable results, the comparison between the curve of limiting values and the results of the comparison measurements in part exhibits considerable differences. Though the standard criteria for a measuring environment are complied with, the field factors determined differ from the ideal curve by up to 10 dB.

The different non-ideal properties of field structure and field generators such as, for example, elliptical polarization and tertiary wave effect, lead to loading of the test object different from that of the free space; this difference can be demonstrated by the field factor of a housing. The field factor essentially depends on the

reflectivity of the environment r and the reflectivity of the test object $ \gamma_{rcs} $ , r being a function of the location considered, the frequency and the angle of incidence of the wave and $ \gamma_{rcs} $ on the size, conductivity and shape of the test object investigated.

The field strength $ E_{m} $ which can be measured in front of a test object is composed of several field components, each consisting of three components of the electric and three components of the magnetic field strength with complex amplitude. The wave $ E_{in} $ incident in the measuring point consists of the primary wave $ E_{p} $ and the secondary wave $ E_{s} $ . The component $ E_{s} $ results also in the empty field generator from reflection of the primary wave, for example, at the reflecting floor and can be described by $ r\cdot E_{p} $ . It can be seen that all side walls as well as the floor and ceiling of the field generator should attenuate reflections as strongly as possible to reduce this component of the field load.

The incident wave is reflected at the test object and gives rise to a scattered wave $ \gamma_{rcs}\cdot E_{in} $ . This scattered wave propagates in the field generator and can be reflected at the metallic walls of the field generator and give rise to the tertiary wave $ r\cdot\gamma_{rcs}\cdot E_{in} $ if the reflection is not sufficiently attenuated or if absorbers do not exist at all. This tertiary wave in turn propagates in the field generator and changes the field distribution. As a result of the reflection at the test object, the partial wave $ r\cdot\gamma_{rcs}^{2}\cdot E_{in} $ is formed.

The phenomena shown above can be quantitatively described in an equation assuming that the sensor itself does not reflect. The influence of the sensor which practically is only small was determined with a very small transfer sensor. In the general form this equation reads as follows:

$$
\vec {E} _ {m} = \left[ 1 + \underline {{r}} + \underline {{r}} \cdot \gamma_ {r c s} + \sum_ {i = 1} ^ {\infty} \sum_ {j = i - 1} ^ {\infty} \underline {{r}} ^ {j} \cdot \underline {{\gamma}} ^ {i} \right] \cdot \vec {E} _ {p} (f, g)
$$

where:

$$
\begin{array}{l} r = \mathrm {r e f l e c t i v i t y} \mathrm {o f t h e e n v i r o n m e n t}, \mathrm {a n d} \\ \gamma_ {r c s} = \mathrm {r e f l e c t i v i t y} \mathrm {o f t h e t e s t o b j e c t}. \\ \end{array}
$$

This equation takes all likely field components into account, for example also all multiple reflections of the incident wave (waveguide). As, unlike the amplitude of the tertiary wave, the amplitudes of the higher-order waves decrease due to losses caused by multiple reflections, the series is terminated after the second term neglecting all with an exponent greater than two.

In this case, equation (6) describes the field strength which can be measured in front of the test object more clearly, in particular when equation (7) which is valid for the free space is considered for comparison. The influence of the tertiary wave effect is described, for example, by the sum in equation (6).

$$
\vec {E} _ {m} = \left[ 1 + \gamma_ {r c s} + \sum_ {i = 1} ^ {2} \underline {{r}} ^ {i} \left(\underline {{\gamma}} _ {r c s} ^ {i} + \underline {{\gamma}} _ {r c s} ^ {i + 1}\right) \right]. \left[ (1 + r) \cdot \vec {E} _ {p} (f, g) \right]
$$

In the case of an ideal test environment, the field strength which can be measured in front of the test object is formed only by the superposed fractions of the primary wave and the scattered wave generated by the test object. Equation (6) is simplified as follows:

$$
\overrightarrow {E} _ {m} = \left(1 + \underline {{\gamma}} _ {r c s}\right) \cdot \overrightarrow {E} _ {p} (f, g) ]
$$

## 7 Surface current densities

The scattered waves emanating from the test object during susceptibility tests are caused by the current and charge distributions occurring on the surface of the test object. In the case of metallic housings preventing field penetration or direct field incidence, the surface currents and charges couple the energy into the shielded housing. As the coupling which takes place through openings of different shapes and sizes can be calculated and is thus known, the comparability of emission measurements can be investigated through the current density or the charge distribution on the surface of closed bodies.

The current distribution on conducting bodies can be determined according to the following formula from the tangential magnetic fields:

$$
\overrightarrow {J} = \overrightarrow {n} \times \overrightarrow {H} _ {\tan}
$$

When a suitable half-loop-shaped magnetic field sensor with optical data transmission is permanently mounted on a sphere, the current distribution can be measured in any space point and in any direction due to the invariance of the reflection characteristics with respect to incident fields when the sphere is rotated [5]. For the free space, in the case of a plane incident wave, the current distribution on a sphere can be calculated analytically [7] or numerically, for example by the moments method [8] or the finite integration technique [9]. The test load can be indicated for any space point on the sphere from the data obtained when the current distribution measured in a field generator is compared with the current distribution calculated for the same test object. For a cubic test object, comparisons between surface current densities - normalized to the empty field strength - measured in a stripline and numerically calculated for a free field basically show the same frequency response, but in detail a much more strongly rippled frequency response is measured due to the tertiary wave effect in the stripline [10].

## 8 Measurement of parasitic currents on cables

Another contribution to the uncertainty of measurement is caused by a scarcely reproducible arrangement

of test object cables and leads in field regions whose strength is almost unknown. The unknown orientation of the cables relative to the field vectors, different cable lengths and a non-defined system impedance lead to differences in the frequencies and qualities of resonance locations on the cables connected to the test object. Small changes in the position of cables in the HF field result already in deviations of the coupled-in conduction current of several dB.

The influence of the test environment on the HF current coupled onto test object cables was also investigated with the aid of the ToM system. A mains cable 0.5 m in length was inserted into a metallic cube via a coupler for non-heating appliances. Inside the test object the cable was connected to the metallic housing with a short-circuiting link. A current probe arranged on the link with optical data transmission measures the HF current in the frequency range up to 400 MHz. On the mains side, the cable was operated in open circuit and defined for different directions, and the change of the HF current was recorded at unchanged emitted power.

Tests in the small anechoic chamber of the PTB and in the GTEM cell 1500 show, for example, different amplitudes of the current at the resonant frequency of 125 MHz on the vertically oriented cable although the same empty field strength was set with an isotropic field sensor. Owing to vertical polarization of the electric field in the GTEM cell with only small secondary components, a higher amplitude of the conduction current is achieved than in the anechoic chamber with longitudinal field components in the direction of propagation. Thus a field sensor indicating a field strength according to equation (1) would not be suitable for setting the test load for magnetic compatibility tests even if it were isotropic.

## 9 Uncertainty budget for radiated electromagnetic compatibility tests

Thus the essential parameters limiting the reliability of EMC susceptibility tests are known. A phase-sensitive optical-analog transmission system was used to develop measuring procedures for the frequency range up to 1 GHz, allowing the individual contributions to the uncertainty in the representation of quantities disturbing the tests to be determined. To limit the influencing parameters, only the uncertainty in the representation of a surface current density on the front plate of a cubic test object with an edge length of 30 cm due to radiated fields is investigated. The test object is electrically isolated, i.e. the influence of connected cables on the uncertainty is therefore not taken into account. All

individual contributions of the additional influence quantities $ X_{i} $ to the overall uncertainty are to be determined in order that the uncertainty in the representation of a result quantity might be stated [11]. In this case, the uncertainty analysis for a disturbing quantity to be produced in electromagnetic compatibility tests is carried out. As the current density distribution J on the surface of test objects is a measure of the rf fields stressing of a test object in different field generators, which can be easily compared, the surface current density is investigated as the quantity to be realized. The factors influencing the field generator, the calibration of the sensor and the empty field are considered as sources of the uncertainty of measurement with respect to the reference surface current density $ J_{FR} $ determined in free space:

$$
J = J _ {F R} + \sum_ {i = 1} ^ {1 1} X _ {i}
$$

All input quantities are considered to be uncorrelated, as they were determined in different test set-ups.

## 10 Conclusions

Due to tolerances in the interpretation of the measurement instructions, emission tests according to the standard admit a simple uncertainty in the representation of the quantity disturbing the tests "surface current density" of $ \pm 93\% $ . This clearly shows that an uncertainty consideration is necessary in any case and that the uncertainty should be stated as an essential part of the test result.

When the knowledge acquired is taken into account, test results of substantially enhanced reliability can be achieved even with the existing standard and without considerably changing the field generators (see Table 1).

Table 1 Influence quantities

<table><tr><td>$x_{1}$</td><td>representation of the absolute field strength</td></tr><tr><td>$x_{2}$</td><td>anisotropy of the field strength sensors, if assumed to be isotropic</td></tr><tr><td>$x_{3}$</td><td>neglecting of values measured in the calibration of the empty field according to the standard</td></tr><tr><td>$x_{4}$</td><td>permissible tolerance of the empty field</td></tr><tr><td>$x_{5}$</td><td>influence of elliptical polarization on the field strength measurement</td></tr><tr><td>$x_{6}$</td><td>influence of elliptical polarization on the surface current distribution</td></tr><tr><td>$x_{7}$</td><td>tertiary wave effect (considered for a cubic test object with 30cm edge length)</td></tr><tr><td>$x_{8}$</td><td>power measurement</td></tr><tr><td>$x_{9}$</td><td>uncertainty of measurement for the optical measuring system with network analyzer and power amplifier[4]</td></tr><tr><td>$x_{10}$</td><td>reproducibility of the spatial arrangement of the test set-up</td></tr><tr><td>$x_{11}$</td><td>influence of auxiliary measuring instruments, e.g. camera, tripods, etc.</td></tr></table>

Table 2 Measurement uncertainty budget

<table><tr><td></td><td>Standard uncertainty $u(x_{i})$</td><td>Interval limits $DX_{j}$</td><td>Distribution</td><td>Uncertainty contribution $u_{i}(y)$ in % before</td><td>Uncertainty contribution $u_{i}(y)$ in % afterwards</td></tr><tr><td>$x_{1}$</td><td>5%</td><td></td><td>Gaussian</td><td>5</td><td>5</td></tr><tr><td>$x_{2}$</td><td></td><td>1 dB</td><td>rectangular</td><td>7</td><td>0</td></tr><tr><td>$x_{3}$</td><td></td><td>6 dB</td><td>rectangular</td><td>58</td><td>0</td></tr><tr><td>$x_{4}$</td><td></td><td>6 dB</td><td>rectangular</td><td>58</td><td>24</td></tr><tr><td>$x_{5}$</td><td></td><td>41%</td><td>rectangular</td><td>24</td><td>0</td></tr><tr><td>$x_{6}$</td><td></td><td>41%</td><td>rectangular</td><td>24</td><td>12</td></tr><tr><td>$x_{7}$</td><td></td><td>2 dB</td><td>rectangular</td><td>15</td><td>7.5</td></tr><tr><td>$x_{8}$</td><td>1%</td><td></td><td>Gaussian</td><td>1</td><td>1</td></tr><tr><td>$x_{9}$</td><td></td><td>6%</td><td>rectangular</td><td>3.5</td><td>3.5</td></tr><tr><td>$x_{10}$</td><td></td><td>2 dB</td><td>rectangular</td><td>15</td><td>7.5</td></tr><tr><td>$x_{11}$</td><td></td><td>2 dB</td><td>rectangular</td><td>15</td><td>7.5</td></tr></table>

Table 3 Extended measurement uncertainty

<table><tr><td></td><td></td><td>Before</td><td>Afterwards</td></tr><tr><td>u(J)</td><td>k=1</td><td>93</td><td>30</td></tr><tr><td>U(J)</td><td>k=2</td><td>186</td><td>60</td></tr></table>

The improvements are achieved by the following means:

1 use of a traceably calibrated field sensor

2 use of a linear instead of an isotropic field sensor

3 reduction of the test surface, inclusion of all points

4 voluntary reduction of the tolerance to 3 dB

5 avoiding elliptical polarization by improving the field generator

6 reduction of the tertiary wave effect by improving the field generator

7 use of a power meter calibrated in the whole dynamic range and inclusion of its characteristics in the presence of a modulated rf signal

8 inclusion of the uncertainty of all measuring instruments used

9 clear documentation of the test set-up

10 use of auxiliary measuring instruments in fixed positions, also during calibration.

The uncertainty that can be achieved in EMC susceptibility tests of small test objects without cables (if these means are observed) is given in Tables 2 and 3 (last column).

## References

[1] EMC Directive of the Council of Ministers of the EU to Harmonize the Legal Regulations of the Member States, 89/336/EEC, 1989

[2] PTB Testing Instructions, vol.17: Störfestigkeit 1983

[3] Standard EN 61000-4-3, 1996, Electromagnetic compatibility (EMC)- Part 4: Testing and measurement techniques - Section 3: Radiated, radiofrequency, electromagnetic field immunity test

[4] Schrader, Th.; Münter, K.; Spitzer, M.; Glimm, J.: Vergleichende Untersuchungen zur Erzeugung von HF-Feldern, Wiss. Kurzberichte im Jahresbericht der PTB (Scientific Reports in the Annual Report of the PTB), 1992

[5] Schrader, Th.: Vergleich von Feldgeneratoren für EMV-Prüfungen, Doctoral Thesis, Braunschweig Technical University, 1997

[6] Standard DIN 1324, May 1988, Electromagnetic Field

[7] Harrison, Jr., Ch.W.: Missile Circumferential Current Density for Plane Wave Electromagnetic Field Illumination, IEEE Trans.EMC, Vol. EMC 13, No.2 (May 1971)

[8] Bruns, H.-D. et al.: Handbuch "CONCEPT II", Hamburg-Harburg Technical University, Section for Theory of Electrical Engineering

[9] The MAFIA Collaboration: User's Guide "MAFIA" Version 3.22, CST GmbH, Darmstadt

[10] Braun, Ch; Graf, W.; Guidi, P.; Schmidt, H.U.: Beeinflussung der Stromverteilung auf Testobjekten in TEM-Wellenleitern bei Variation des Füllfaktors, Kleinheubacher Berichte, Darmstadt 1996 (Report of German Telekom Congress)

[11] EAL, European Cooperation for Accreditation of Laboratories: Expression of the Uncertainty of Measurements, Publication R-2 (February 1997)
