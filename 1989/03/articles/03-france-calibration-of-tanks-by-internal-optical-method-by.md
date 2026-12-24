---
pubid: OIML Bulletin 1989-03-03
issue: 1989/03
seq: 3
title: FRANCE — Calibration of tanks by internal optical method, by P. CANAVAGGIO
  and P. DEMANY
authors: []
lang: en
section: null
kind: article
era: image
pages: null
figures:
- file: figures/fig-p024-01.png
  page: 24
  bbox:
  - 357.0
  - 328.0
  - 1537.0
  - 1571.0
  width_px: 1475
  height_px: 1554
- file: figures/fig-p025-01.png
  page: 25
  bbox:
  - 583.0
  - 311.0
  - 1549.0
  - 1506.0
  width_px: 1207
  height_px: 1494
- file: figures/fig-p025-02.png
  page: 25
  bbox:
  - 455.0
  - 1769.0
  - 1636.0
  - 2395.0
  width_px: 1476
  height_px: 783
- file: figures/fig-p029-01.png
  page: 29
  bbox:
  - 596.0
  - 328.0
  - 1544.0
  - 861.0
  width_px: 1185
  height_px: 666
- file: figures/fig-p029-02.png
  page: 29
  bbox:
  - 657.0
  - 914.0
  - 1442.0
  - 1226.0
  width_px: 981
  height_px: 390
- file: figures/fig-p000-01.png
  page: 0
  bbox:
  - 645.0
  - 1388.0
  - 1311.0
  - 2407.0
  width_px: 833
  height_px: 1274
source_pdf: 1989-bulletin-116.pdf
series_continuation: false
---

by P. CANAVAGGIO and P. DEMANY

Sous-direction de la métrologie, Paris

SUMMARY — This paper describes the new system now used by the French legal metrology service for gauging of reservoirs. Previously a system requiring two theodolites was used but not found convenient for gauging ship reservoirs due to the movement of the tank and the necessity of maintaining a fixed distance between the two instruments.

The new system uses one theodolite with electronic reading of horizontal and vertical angles on wich the sight tube is equipped with a direct distance measuring laser. The instrument when installed inside a tank has a repeatability of about 3 mm and does not require any reflector for measuring short distances.

This theodolite is connected to a computer and data system which with specially designed software, allow direct evaluation and recording of tank volume from a number of measurements taken on the various tank surfaces. For the purpose of computation these surfaces are divided into individual elements (plane, cylinder, annulus, spherical cap. etc.). The coordinates of the theoretical model of each surface element are computed from the actual measurements by using the method of least squares.

RESUME — Cet article décrit le nouveau système utilisé pour le jaugeage des réservoirs par le service français de métrologie.

Précédemment, une méthode utilisant deux théodolites était employée mais elle s'est avérée difficile à appliquer pour le jaugeage de réservoirs de bateaux à cause des mouvements de ceux-ci joints à la nécessité de maintenir une distance fixe entre les deux instruments.

Le nouveau système n'emploiie qu'un seul théodolite mais qui est équipé des systèmes de lecture électronique des angles horizontaux et verticaux, et sur lequel le tube de visée est pourvu d'un laser modulé permettant les mesures directes de distances. Lorsqu'il est utilisé à l'intérieur d'un réservoir, l'instrument permet d'obtenir une répétabilité de la mesure de l'ordre de 3 mm et ne nécessite pas l'emploi d'un réflecteur pour de courtes distances.

Le théodolite est relié à un micro-ordinateur qui permet à l'aide d'un logiciel spécialement élaboré, l'évaluation directe et l'impression du volume du réservoir (barème) à partir d'un certain nombre de pointés sur les différentes surfaces du réservoir.

Ces surfaces sont, pour les besoins du calcul, divisées en éléments individuels (plan, cylindre, virole, coupe sphérique, etc.). Le mode de calcul utilise la méthode des moindres carrés afin de déterminer à partir des mesures effectuées, les coordonnées du modèle théorique de chacun de ces éléments **.

## 1. The problem

The exact determination of the quantities of liquid (oil products, liquified gases, chemical products), purchased, stored, transported or sold has, owing to its obvious financial consequences, become a primary concern of the parties involved.

To a great extent this determination is made by measuring the large tanks which are designed to contain these products (storage tanks or ship tanks). These tanks, when a strict metrological control is made on them, referred to as calibration, can be used with tables which indicate the volumes contained depending firstly on the position of the level, and secondly on the value of certain influence quantities (temperature, density of the product). The relative error as to the capacities indicated in these documents should not exceed $ \pm 0.3\% $

The calculation of these numerical tables is based on the determination of the internal geometrical characteristics of the tanks calibrated, with a measurement uncertainty of a few millimetres.

In buried and heat insulated tanks, or those located in the hull of ships, this determination until recently made use of steel tapes graduated in millimetres and calibrated at a reference tension and temperature. This method, simple from the metrological point of view, nevertheless has two major drawbacks:

the installation of complete and very costly scaffolding, in view of reaching points on the wall distributed over the height of the tank and which could be up to 30 metres high

the accomplishment of dangerous acrobatics made necessary by the need to stretch the tape between special points the positions of which depend on the geometry of the tank.

These reasons have entailed seeking methods of calibration whereby, whilst preserving the necessary precision, the drawbacks described above could be remedied, and offering the possibility of making the measurements from the bottom of the tank. Quite naturally the optical methods were considered in view of meeting this concern.

## 2. Initial approach

The problem was as follows: as the tanks concerned are not of just any form but always composed, a priori, of theoretically well defined surface components such as planes, horizontal or vertical cylinders, spherical caps, portions of annulus, ellipsoids, etc., how can the real geometrical characteristics of these surfaces be grasped, which are always different from their theoretical characteristics?

The principle of the solution adopted consists in examining each element by "sowing" points on them whose coordinates can be determined in a space reference. Data processing of the points thus obtained indicates the elements required which characterize each surface. Finally by juxtaposing these latter the whole of the tank can be reconstituted.

In practice firstly a set of points was generated on the internal surface of the tanks, using a couple of precision theodolites (graduation step of the circles: 1/10th of a milligrade) $ ^{*} $ .

In this so-called triangulation method the measurements are facilitated by equipping one of the theodolites with a laser emitter whose beam constitutes the optical axis and creates on the tank wall an impact of sufficient definition to be sighted by the telescope of the other theodolite (see Figure 1). This luminous impact constituting the point observed, is defined by two sets of angular co-ordinates $ \left( \alpha_{1},\beta_{1} \right) $ and $ \left( \alpha_{2},\beta_{2} \right) $ . This method which, used in cylindrical and spherical tanks, still gives excellent results, nevertheless requires:

- conveying to the bottom of the tanks, a laser, two theodolites, two tripods, together with the equipment necessary to determine, by optical method, the value of the base "B" with sufficient accuracy,

![](../figures/fig-p024-01.png)

Fig.1 Measurement by optical triangulation with two theodolites on the same level : the position of the impact point of the laser beam on the tank wall defined by the distance B, the horizontal angles $ \alpha_{1} $ and $ \alpha_{2} $ and the vertical angles $ \beta_{1} $ and $ \beta_{2} $

marking very carefully, the respective position of each of the theodolites in the space reference linked to the other. This very delicate operation also requires perfect stationing of the apparatus and practically rules out the use of this method in the tanks of a ship afloat, even in still water, owing to the movements of the hull.

Although the development of digital processing theodolites capable of being linked, two by two, directly to a microcomputer during the measurements, has facilitated this reciprocal positioning, it has not reduced the number of apparatuses to be employed on the bottom of the tank, whose access is often very difficult. The targets to attain were thus firstly to simplify the implementation of the optical measuring system and secondly to be no longer constrained by the possible movements of the tank.

## 3. The solution

The use of a precision theodolite with a scale interval of the circles equal to or less than 1 milligrade, and which would also be capable of measuring the distance between any point sighted, would solve these problems by applying a system of spherical coordinates [see Figure 2] :

![](../figures/fig-p025-01.png)

Fig. 2 Measurements with the IMS theodolite: position of the impact point of the laser beam on the tank wall defined by the spherical coordinates R, $ \alpha $ $ \beta $

![](../figures/fig-p025-02.png)

Fig. 3 — Principle of distance measurement with the IMS theodolite

firstly by reducing to one the number of apparatuses employed on the site

- secondly by suppressing the problems of reciprocal positions of these apparatuses and movement of the tank.

The last constraint being that the apparatus remains set, no longer in relation to the true vertical, but in relation to the tank calibrated, the latter thus being free to oscillate.

The IMS theodolite manufactured by the GEOTRONICS company appearing to be capable of solving these problems, preliminary tests were made in June 1983:

on the calibration bench of a length metrology laboratory, as concerns accuracy of the distance measurements,

- in a vertical cylindrical tank already calibrated to determine the fitness of the apparatus for use on the site in this particular application.

As these first tests produced satisfactory results, it was decided to develop a complete calibration method using this type of apparatus.

## Principle of operation

The instrument IMS 500 combines two main functions: it measures the horizontal and vertical angles and the direct distance from the theodolite to the point on which it is sighted.

The angles are measured by two photoelectric systems comprising discs with optical tracks which provide pulses that are counted and interpolated by an electronic unit.

The instrument can thus be used as an electronic theodolite and displays horizontal angles in scale intervals of $ 5\cdot 10^{-4} $ gon and vertical angles in intervals of $ 1\cdot 10^{-3} $ gon.

Distances are measured by the use of a helium-neon laser beam which is merged with the optical axis of the telescope. The laser beam is amplitude modulated at a fixed frequency by the use of a Kerr cell. When the beam strikes an obstacle chosen by the operator a part of the light is reflected back to the photoelectric receiver of the apparatus which measures the phase shift of the reflected light pulses in relation to those emitted (see Figure 3).

The phase difference $ \Delta \varnothing $ will have identical values (or be zero) for every displacement of the target equal to UL. Generally we are:

$$
2 U L = \frac {c}{f}
$$

where f is the frequency of modulation and c the group velocity of electromagnetic waves in the surrounding air.

If the frequency of modulation is 29.97 MHz the unit length UL will be 5 m. The phase measuring technique allows interpolation down to a scale interval of 1 mm. The instrument is equipped with an automatic intensity regulation system which allows its use without special reflectors on most not completely black target surfaces up to a distance which may attain 100 m.

In geodetical surveying the same instrument can be applied for measuring distances of several kilometers by use of special reflectors. An additional much lower modulating frequency is provided for coarse distance measurements so as to produce automatically unambiguous results.

The simultaneous measurement of the horizontal and vertical angles and the distance thus directly determines, in one set of spherical coordinates, the position of the impact point of the laser beam.

## Tests

After the previously mentioned preliminary tests, full acceptance tests of the apparatus were made in June 1984 comprising:

- a comparison with a length standard reference [laser interferometer] in the metrology laboratory, calibration of the "distance" function and adjustments. The systematic errors liable to be corrected were found to be less than $ \pm 5 $ millimetres and the random errors (repeatability), less than $ \pm 3 $ millimetres

- tests in the real conditions of use, in a tank of a ship being built on a shipyard. The tank, firstly carefully measured by a conventional tape method, was then calibrated by the optical method. The geometrical parameters of the tank deduced from both of the methods were then strictly compared: the differences did not exceed 3 millimetres in one direction or in the other, on values comprised between 2 and 10 metres (cylinder radii, annular or spherical forms, lengths on axis); the results of the tests were considered to be compatible with the target to be attained. The method of measurement was then improved, with the aid of experience, resulting in the following operating procedure.

## Operating procedure

Each surface or surface element (plane, cylinder, annulus, spherical cap] forming the inner wall of the tank is dealt with separately: points are distributed on it with the IMS as homogeneously and as completely as possible. The spherical coordinates of each of these points $ ( R,\alpha,\beta) $ are converted into cartesian coordinates. Specially developed software then computes the characteristics of the theoretical surface of the same nature, passing through the points processed "as best as possible". The elements defining this surface are positioned via a space reference linked to the IMS, and stored in a memory in view of subsequent processing.

When all the surfaces have been processed, they can be assembled so as to reconstitute the whole of the tank and thus make the synthesis of its geometrical characteristics. These processing operations take place in situ via a portable microcomputer. The transfer required is made directly from the "geodat", data acquisition system, coupled to the IMS, in which the numerical values determined during the measurements are automatically stored.

## 4. Characteristics of tanks

The tanks are constituted by geometrical surfaces: planes, cylinders, spheres, ...

The most current types are :

- horizontal cylindrical tank with

cylindrical part

spherical or "basket handle" ends

secant (breakwater bulkheads) or parallel (biloop) planes

- vertical cylindrical tank with :

cylindrical shrouds

flat or tapered end.

Each geometrical element offers a certain number of degrees of freedom. They characterize the surface specifically (radius), or relatively (axis, position].

The assembly constraints have the effect of reducing the number:

## 5. Principle of the data processing

For each geometrical part of the tank, the mathematical surface is determined whose sum of the squares of the distances to the measurement points is minimum:

$$
\begin{array}{c} i = n \\ \sum \\ i = 1 \end{array} \Delta_ {i} ^ {2} \rightarrow \mathrm {m i n i m u m}
$$

$ \Delta_{i} $ is the Euclidian distance.

This surface [S] is characterized by a certain number $ n_{o} $ of parameters (degrees of freedom].

The standard deviation in the distance of the measurement points to the theoretical surface is estimated by:

$$
d t = \left( \begin{array}{c c c} 1 & i = n \\ \frac {1}{n - n _ {o}} & \Sigma & \Delta_ {i} ^ {2} \end{array} \right) ^ {1 / 2}
$$

This estimator is without bias. Its mathematical expectation is independent of the number n of points sampled whereby n &gt; n o. It represents the combination of the random measurement uncertainties and the surface deformations.

## 6. Uncertainty computation

The uncertainty computation is based on the assumption of homogeneous sampling: the points are considered as the centres of disjointed "influence surfaces", of the same area and whose sum is the geometrical surface element.

The distances between the measurement points and the theoretical surface unknown surface, slightly different from the one estimated are considered as being random, independent variables and with the same variances.

The uncertainty as to the volume is estimated by:

$$
i _ {\mathrm {v}} = \left(\Sigma S ^ {2} \left[ i _ {s} ^ {2} + \frac {[ k d t ] ^ {2}}{n} \right]\right) ^ {1 / 2}
$$

where

$ \Sigma $ covers the whole of the surfaces of the tank

S is the surface

$ i_{s} $ is an assigned systematic uncertainty

$$
k = 3.
$$

The assigned systematic uncertainty is assessed from the instrument's systematic distance uncertainty.

## 7. Results

The results are displayed on the screen of a portable microcomputer in two successive phases:

![](../figures/fig-p029-01.png)

![](../figures/fig-p029-02.png)

Fig. 4 Microcomputer printout of the global result of the measurements showing the form of the tank, the numerical characteristics and the uncertainties

each surface element is firstly processed separately to obtain :

its geometrical characteristics

its situation in relation to the system of axes used

the point sampling quality indicators

the distribution of the points over the surface elements

— when all the surface elements have been thus processed, the software recapitulates the tank. Thus a dimensional diagram is obtained covering all that is finally useful to know: numerical characteristics and uncertainties (see Figure 4).

## 8. Conclusion

The tank being calibrated and its real geometrical characteristics determined with the required accuracy, it is now necessary to establish the numerical tables whereby the quantity of liquid contained can be calculated contingent on the corresponding magnitudes: level, pressure, temperature, list, trim, density.

From the specific programs enabling these computations complete numerical tables are printed out which, formatted and bound, form the final documents sanctioning the calibration operations:

— table of volumes depending on the position of the level $ (20^{\circ}\mathrm{C}) $

- table of temperature corrections [tank steel]

- table of temperature corrections (level gauge system)

- table of corrections contingent on the density of the product contained :

immersion of the floating deck [if required]

immersion of the level gauge system float

swelling under the hydrostatic load (if required)

- tables of corrections contingent on the position of the tank:

list and trim [in the case of ships].

The calculation of the product quantities frequently made by depot officials or officers responsible for the cargo on ships, requires for obtaining accurate final results:

- a careful calibration of the tanks

accurate and precise instrumentation covering the levels, pressures and temperatures, [the maximum permissible errors vary depending on the country]

the availability of means for making a tedious numerical calculation, twice for each tank, in a minimum amount of time, on depots or ships often with about ten tanks.

The storage in a microcomputer located on board, or installed on the depot site, of all the numerical tables and presence of suitable processing software, fully automates the computation of the weights or volumes and practically eliminates the risks of error. This microcomputer, which can be connected by transmission to the instruments installed on the tanks, can then follow up, almost instantaneously, the evolution in the quantities of products received or delivered and finally supply, through a printing device, a synthesis document relating to the transaction performed.

The results of these computations can, on board ships, be associated to certain characteristics of the hull structure. The whole set of data thus formed, processed by suitable programs, allows to compute the expected stability of the ship at sea together with the stress to which it is subjected by its cargo.

![](../figures/fig-p000-01.png)

Fig. 5 The IMS theodolite set up for measurements inside a ship tank
