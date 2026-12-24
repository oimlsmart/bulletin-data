---
pubid: OIML Bulletin 1992-04-09
issue: 1992/04
seq: 9
title: JAPAN - Multicomponent continuous measurement of automotive emission using
  FTIR spectrophotometer
authors: []
lang: en
section: null
kind: article
era: image
pages:
  from: 43
  to: 54
figures:
- file: figures/fig-p015-01.png
  page: 15
  bbox:
  - 264.0
  - 1470.0
  - 1459.0
  - 2394.0
  width_px: 2113
  height_px: 1634
- file: figures/fig-p017-01.png
  page: 17
  bbox:
  - 483.0
  - 778.0
  - 1343.0
  - 1378.0
  width_px: 1521
  height_px: 1061
- file: figures/fig-p017-02.png
  page: 17
  bbox:
  - 443.0
  - 1996.0
  - 1431.0
  - 2375.0
  width_px: 1747
  height_px: 670
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 328.0
  - 1068.0
  - 1693.0
  - 2364.0
  width_px: 2413
  height_px: 2292
- file: figures/fig-p019-01.png
  page: 19
  bbox:
  - 384.0
  - 490.0
  - 1514.0
  - 1494.0
  width_px: 1998
  height_px: 1776
- file: figures/fig-p020-01.png
  page: 20
  bbox:
  - 313.0
  - 780.0
  - 1598.0
  - 2375.0
  width_px: 2272
  height_px: 2820
- file: figures/fig-p021-01.png
  page: 21
  bbox:
  - 320.0
  - 753.0
  - 1601.0
  - 1605.0
  width_px: 2265
  height_px: 1507
- file: figures/fig-p022-01.png
  page: 22
  bbox:
  - 317.0
  - 337.0
  - 1610.0
  - 1918.0
  width_px: 2286
  height_px: 2795
- file: figures/fig-p023-01.png
  page: 23
  bbox:
  - 331.0
  - 334.0
  - 1575.0
  - 805.0
  width_px: 2200
  height_px: 832
- file: figures/fig-p029-01.png
  page: 29
  bbox:
  - 1573.0
  - 2730.0
  - 1863.0
  - 2776.0
  width_px: 513
  height_px: 81
- file: figures/fig-p001-02.png
  page: 1
  bbox:
  - 1522.0
  - 10.0
  - 1841.0
  - 72.0
  width_px: 564
  height_px: 109
- file: figures/fig-p004-02.png
  page: 4
  bbox:
  - 125.0
  - 358.0
  - 355.0
  - 509.0
  width_px: 404
  height_px: 266
source_pdf: 1992-bulletin-129.pdf
series_continuation: false
---

by M. ADACHI HORIBA Limited, Kyoto, Japan

## Abstract

An automotive emission analyzer using Fourier transform infrared spectrophotometer (FTIR) has been developed. The technique, although recognized to have a potential to measure the unregulated pollutants, has been suffering from unacceptable features such as slow response, noise for some species, sample handling, and complex operations. In this study, several new concepts have been employed to the system in order to mature the utilization of the FTIR for practical emission measurement.

The system is demonstrated using three different fuel/engine systems. To complement these results, measurement of major pollutants such as $ CO_{2^{\prime}} $ CO, $ NO_{x} $ can be achieved using a nondispersed infrared analyzer and a chemiluminescent analyzer. The results show that (1) the FTIR system is well correlated with the conventional methods, (2) improved response time enables detailed discussion of transient nature, and (3) the species which have not been observed by the conventional analyzers can be analyzed with these improved features.

## 1 Introduction

Due to the worldwide movement of protecting the environment and the problem of fossil energy being one of the biggest source air pollution, the regulations for automotive emission are becoming more and more stringent. Hydrocarbon emission, in particular, is to be reduced in order to minimize the ozone formation in the atmosphere [1]. One of the solutions for the vehicle manufacturer is to use alternative fuel such as reformulated gasoline, methanol, or compressed natural gas.

However, vehicles utilizing the alternative fuel emit peculiar pollutant species.

This situation has generated the need for the emission measurements to sense more components, deal lower concentrations, and to take into account the transient nature. According to the recent proposal in California [1], non-oxygenated hydrocarbons containing 12 or fewer carbon atoms and oxygenated hydrocarbons containing five or fewer carbon atoms must be measured for the new regulation. These unregulated species have only been analyzed by chemical techniques which require highly-trained operators and which has no hope for real-time measurement. Vehicle fueled with methanol, for example, is thought to be one of the best candidates for the low emission vehicles. However, it emits unburned methanol and formaldehyde which are highly reactive in the air. Generally, these species are analyzed by high performance liquid chromatography (HPLC) or gas chromatography (GC) using a reaction with 2,4-dinitrophenylhydrazine (DNPH) and with water. However, due to the reasons mentioned above, it is extremely challenging to look at the transient nature of these species.

Since the FTIR method is based on infrared absorption, theoretically any gas component which absorbs infrared light can be analyzed. In addition, the method has the potential of being used for continuous measurements using only a few seconds for each scan. Moreover, the high resolution spectrum, quarter of a wavenumber in this study, has the possibility of analyzing large numbers of components simultaneously. Many investigators have been reporting the feasibility of FTIR utilization in measurement of automotive emission and have proved the capabilities of multicomponent analysis and continuous measurement [2,3,4,5,6,7,8]. Recently, improved sensitivity and real-time capability have been demonstrated using mlultivariate analysis and a gas sampling cell equipped with a flow conditioner [9].

The objectives of the present paper are to provide a description of the system's architecture, and correlations with conventional measurement techniques. As an example, the FTIR system is applied to three different fuel/engine systems: a gasoline engine, a Diesel engine, and a methanol engine. Continuous emission patterns for the three systems are shown and discussed.

## 2 Apparatus

The FTIR system consists of three major units: an optical unit, a sampling unit, and a computer. The optical unit is shown in Figure 1. Infrared light emitted from the broad band light source passes through the aperture and is collimated before reaching the interferometer. In this study, the interferometer is generating approximately a four centimeter optical retardation using three seconds per scan in order to obtain one quarter of a wavenumber spectra resolution. Also, the interferometer is equipped with an automatic aligner to find the optimum interference efficiency. The He-Ne laser (6328 $ \mathring{\mathrm{A}} $ ) is used to control the interferometer. The interfered light subsequently goes to the gas sampling cell. Normal operating conditions of the cell are twenty liter per minute flow rate, 80 $ ^{\circ} \mathrm{C} $ wall temperature, and 85kPa inside pressure.

![](../figures/fig-p015-01.png)

Fig. 1 - Analyzer Unit Configuration Diagram

The total optical path in the gas cell is ten meters having reflected 43 times, and the volume is 1.8 liter. Sample gas inlet and outlet ports are specially designed for quick gas replacement. Both ports gradually expand in diameter. Also, before flowing into the optical path, gas flow passes through the flow conditioner which decreases recirculations in the gas cell. As a result, ninety percent of the gas replacement time of the cell is seven seconds [9]. After the gas cell, the light passes through the aberrration compensator and finally reaches the mercury cadmium telluride (MCT) detector.

An interferogram collected at the detector is fed into an array processor. Then it is converted to a power and an absorption spectrum. The concentration calculation is also processed in the array processor using multivariate analysis [9]. Subsequently, the concentration data is transported to the computing system. Simple and easy operations are provided using window environment and additional operation console. The entire system's configuration permits concentration outputs to be updated every three seconds. Table 1 shows the components and those concentration ranges to be measured in this study. The noise RMS values have been measured using nitrogen gas as a sample, and are less than 0.5 percent of each full scale range for most of the components.

TABLE 1-COMPONENTS AND RANGES

<table><tr><td>Component</td><td>Range(ppm)</td></tr><tr><td>Carbon monoxide</td><td>0-200</td></tr><tr><td>Carbon monoxide</td><td>0-2000</td></tr><tr><td>Carbon monoxide</td><td>0-30000</td></tr><tr><td>Carbon dioxide</td><td>0-2%</td></tr><tr><td>Carbon dioxide</td><td>0-10%</td></tr><tr><td>Nitric oxide</td><td>0-400</td></tr><tr><td>Nitric oxide</td><td>0-2000</td></tr><tr><td>Nitrogen dioxide</td><td>0-100</td></tr><tr><td>Nitrous oxide</td><td>0-100</td></tr><tr><td>Water</td><td>0-15%</td></tr><tr><td>Ammonia</td><td>0-200</td></tr><tr><td>Sulfur dioxide</td><td>0-500</td></tr><tr><td>Formaldehyde</td><td>0-100</td></tr><tr><td>Formaldehyde</td><td>0-1000</td></tr><tr><td>Acetaldehyde</td><td>0-100</td></tr><tr><td>Methanol</td><td>0-200</td></tr><tr><td>Methanol</td><td>0-2000</td></tr><tr><td>Ethanol</td><td>0-100</td></tr><tr><td>Acetone</td><td>0-100</td></tr><tr><td>MTBE</td><td>0-100</td></tr><tr><td>Formic acid</td><td>0-50</td></tr><tr><td>Methane</td><td>0-500</td></tr><tr><td>Ethylene</td><td>0-100</td></tr><tr><td>Ethane</td><td>0-100</td></tr><tr><td>Propylene</td><td>0-100</td></tr><tr><td>1,3-Butadiene</td><td>0-100</td></tr><tr><td>Isobutylene</td><td>0-100</td></tr><tr><td>Benzene</td><td>0-500</td></tr><tr><td>Toluene</td><td>0-500</td></tr></table>

## 3 Experiment

## 3.1 Set up

The experiment was carried out using the set up shown in Figure 2. The emission from the tail pipe is supplied to a constant volume sampler (CVS). Dilution is done at the CVS using a flow rate of 9 000 liter per minute. Diluted emission is then flowing into several analyzing systems including FTIR, nondispersive infrared analyzer (NDIR), chemiluminescent analyzer (CLA), sampling bag, and impinger system. The impinger system consists of two bubbling pots and can impinge the emission at the two bubblers simultaneously. The sampling line from the tail pipe to CVS and the CVS to the FTIR system are heated to $ 1 1 3 \, ^ {\circ} \mathrm{C} $

![](../figures/fig-p017-01.png)

Fig. 2 - Exhaust Gas Analyzing System Schematic

## 3.2 Samples

A gasoline fueled vehicle, a methanol fueled vehicle, and a Diesel vehicle have been tested to collect multicomponent continuous data. The gasoline fueled spark ignited engine employed in the present study has a 1.5 liter displacement volume and a three way catalyst. The engine is operated using (1) commercially available gasoline and (2) a blend of gasoline, 85 % and methyl tertiary butyl ether (MTBE), 15 %, which is a well-known octane booster containing oxygen. The methanol fueled system has a 2.0 liter displacement volume and a removable three-way catalyst. The fuel used in this case is a blend of methanol, 85 % and gasoline, 15 % (M85).

The real-time measurement has been carried out using the FTP75 test mode. The FTP75 consists of a cold transient (CT) phase, a stabilized (CS) phase, and a hot transient (HT) phase. Figure 3 shows the velocity pattern for the CT phase (505 sec) of FTP75.

![](../figures/fig-p017-02.png)

Fig. 3 - Driving Cycle (LA-4, CT)

## 4 Results

## 4.1 Comparisons with other methods

The methanol fueled engine is used to observe the correlation with other methods. The comparisons with NDIR and CLA are shown in Figure 4 measuring carbon monoxide, carbon dioxide, and nitric oxide. The outputs for the FTIR system look smoother than that for the conventional analyzers. This is due to the time response difference between the FTIR and the conventionals, i.e. 7 seconds for FTIR and 1.5 to 3 seconds for the conventionals. However, the patterns are similar in appearance.

Absolute concentration values also appear to have good correlation for each component, if the slower relative response time of this FTIR system is considered.

![](../figures/fig-p018-01.png)

Fig. 4- Comparison of FTIR and Conventional Method

Bulletin OIML - N°129 - Décembre 1992

Figure 5 shows the comparisons of absolute concentrations of the components using the exhaust sample in the sampling bags (for each running phase of the FTP75). Satisfactory correlations with the methods can be seen here.

![](../figures/fig-p019-01.png)

Fig. 5 - Comparison of FTIR and Conventional Method

Table 2 indicates the comparisons with the DNPH method which measures formaldehyde in the emission. Two concentration data for DNPH-GC method correspond to the value obtained from the two bubblers in the impinger system. The values for the FTIR system are calculated by taking averages of realtime data.

TABLE 2-COMPARISON WITH DNPH METHOD

<table><tr><td></td><td>LA-4 CT</td><td>LA-4 HT</td></tr><tr><td>DNPH-GC(1)</td><td>3.2</td><td>0.1</td></tr><tr><td>DNPH-GC(2)</td><td>3.1</td><td>0.1</td></tr><tr><td>FTIR</td><td>3.8</td><td>0.2</td></tr></table>

## 4.2 Gasoline Fueled Vehicle

Comparisons of emissions using normal gasoline and MTBE doped gasoline are shown in Figure 6. It is observed that the amount of carbon monoxide is decreased by the use of MTBE.

This can be seen clearly at the first cycle and the beginning of the second cycle in the CT phase (see Figure 3). After approximately 200 seconds, the carbon monoxide concentration is suppressed because the catalyst is heated to its working temperature. On the other hand, the increase in nitric oxide emission can be seen at about 50 and 200 seconds. The unburned MTBE appears at the beginning of the first cycle with a maximum concentration of approximately 9 ppm. The plot for the ammonia concentration shows a gradual increase from 0 to 200 seconds and almost constant concentration from 300 seconds for both fuels. The plot also shows that ammonia emission is decreased by the doping of MTBE although the patterns behave similar to one another.

![](../figures/fig-p020-01.png)

Fig. 6 - Real time Emission from Gasoline Fueled Vehicle

## 4.3 Diesel Vehicle

Figure 7 presents the emission pattern for sulfur dioxide and nitrogen dioxide. Both of these components are characteristic emissions from the Diesel engine. The emission of sulfur dioxide shows its pattern clearly while nitrogen dioxide is barely observable.

![](../figures/fig-p021-01.png)

Fig. 7 - Real time Emission from Diesel Engine Vehicle

## 4.4 Methanol Fueled Vehicle

Figure 8 shows the emission pattern for methanol, formaldehyde, ammonia, and nitrous oxide from a methanol fueled vehicle. Data with and without the catalyst are plotted for each component. For the first 80 seconds, a high concentration of methanol emission is observed regardless of the existence of the catalyst. Then the concentration is decreased evidently at the second cycle since the engine is heated up. For the case without a catalyst, small peaks of methanol emission appear at the points corresponding to the accelerations of the last three cycles. Emission of formaldehyde has a similar behavior. Almost no emission appears after 200 seconds for the case with a catalyst. In contrast these components, ammonia and nitrous oxide emission appears only when the catalyst is installed. Ammonia is emitted after 200 seconds. This implies that somehow, ammonia is generated by the catalyst. In addition, the concentration remains constant after 300 seconds. Nitrous oxide also appears at about 100 seconds and 200 seconds but does not remain constant as in the case of ammonia.

![](../figures/fig-p022-01.png)

Fig. 8 - Real time Emission from Methanol Fueled Vehicle

A comparison of measured water vapor concentration and expected water vapor concentration is shown in Figure 9. The expected water vapor concentration is calculated as carbon dioxide concentration multiplied by two for this methanol fueled case. Diluted air for the CVS is heated to avoid sample condensation in the CVS. The plot shows that until 100 seconds, the measured concentration is evidently lower than the expected concentration. On the contrary, after about 180 seconds, measured concentration exceeds the expected concentration. This is because the water vapor is first condensed between the exhaust manifold and tail pipe. Then, when those parts are heated the condensed water evaporates again. After 400 seconds, both measured and expected concentrations show good accordance.

![](../figures/fig-p023-01.png)

Fig. 9 - Real time Emission from Methanol Fueled Vehicle

## 5 Summary

An emission analyzer using FTIR has been developed for providing multicomponent continuous measurement of automotive emission. The system has been demonstrated using gasoline, Diesel, and methanol vehicle. Correlations with other techniques have satisfactory results and improved response time, and introduces the discussion of the transient nature of the emissions. Overall, the result implies the system's capability for the practical use in the automotive industry.

## References

[1] California Air Resources Board, Proposed Regulations for Low Emission Vehicles and Clean Fuels, Aug 13, 1990

[2] Heller, B., et al., SAE Paper 900275

[3] Staab, J., et al., SAE Paper 851659

[4] Herget, W.F., et al., SAE Paper 840470

[5] Staab, J., et al., SAE Paper 840470

[6] Haak, L.P., et al., Anal. Chem. 1986, 58, 68-72

[7] Butler, J.W., et al., SAE Paper 851657

[8] Bianchi, D., et al., SAE Paper 910839

[9] Adachi, M., et al., SAE Paper 920723

## INFORMATIONS

## NOUVEAUX MEMBRES du COMITÉ - NEW CIML MEMBERS

DANEMARK/DENMARK - Mr P. Claudi JOHANSEN, Assistant Head, Secretariat for Metrology, National Agency of Industry and Trade.

INDE/INDIA - Mr N.S. PANGTNEY, Deputy Director, Weights and Measures.

JAPON/JAPAN - Mr Y. KURITA, Director General, National Research Laboratory of Metrology.

ROUMANIE/ROMANIA - Mr P.G. IORDACHESCU, General Director, Romanian Bureau of Legal Metrology.

## PUBLICATIONS DE L'OIML

La Neuvième Conférence Internationale de Métrologie Légale (voir rapport au début de ce Bulletin) a définitivement sanctionné les Recommandations R 60, 76 et 95 à 104, déjà publiées après leur approbation par le CIML.

La Conférence a également sanctionné cinq nouvelles Recommandations et une Recommandation révisée, qui seront publiées successivement au cours des mois à venir; il s'agit de textes sur les manomètres étalons, les réfractomètres, les ponts-bascules ferroviaires, les peseuses totalisatrices discontinues, les instruments de pesage électroniques (révision de R 74) et les ensembles de mesurage massiques directs de quantités de liquides. Les cinq nouvelles Recommandations, dont les numéros n'ont pas encore été attribués, figureront dans la liste des publications du prochain Bulletin.

## OIML PUBLICATIONS

The Ninth International Conference of Legal Metrology (see report in the first pages of this Bulletin) has sanctioned Recommendations R 60, 76 and 95-104 which had already been published after their approval by CIML.

The Conference also sanctioned five new Recommendations and a revised Recommendation, which will be successively published during the upcoming months; these include texts on standard manometers, refractometers, rail-weighbridges, discontinuous totalizing wheighing instruments, electronic weighing instruments (revision of R 74) and direct mass flow measuring systems for quantities of liquids. The new five Recommendations, whose numbering has not yet been allocated, will be incorporated in the list of publications in the next Bulletin.

## TRAINING COURSE IN THE VERIFICATION OF WEIGHING INSTRUMENTS Munich, 3-13 August 1993

In view of the success of the 1991 and 1992 training courses organized by PTB at the German Academy for Metrology (DAM) in Munich and co-sponsored by OIML, a similar course will be given in 1993 on the dates indicated above.

The course is intended to train employees of legal metrology services that are building up or improving verification activities in the field of electronic nonautomatic weighing instruments and in the testing of vehicle weighbridges (mechanical and electronic).

The training program will include lectures on theoretical principles as well as practical verification exercises. Particular attention will be given to explanations of the conformance tests to the requirements contained in OIML Recommendations.

As was the case for previous courses, a certain number of fellowships will be granted by German authorities in order to cover travel and hotel costs for participants from certain countries.

Due to the fact that the total number of trainees must be limited to 20, participation will be subject to a careful selection by the organizers; as a general rule, only one candidate from a country will be accepted.

The candidates must prove that they have an adequate knowledge of the English language and submit a report concerning the operation of legal metrology and verification in their country.

The detailed program, as well as application and questionnaire forms, will be sent to potential applicants. Please send all requests to

Mr H. Apel

Physikalisch-Technische Bundesanstalt

Bundesallee 100

Postfach 3345

BRAUNSCHWEIG

Germany

The completed applications must reach PTB before 15 February 1993.

## PUBLICATIONS

Edition

Vocabulaire de métrologie légale 1978

Vocabulary of legal metrology

Vocabulaire international des termes fondamentaux et généraux de métrologie en révision

International vocabulary of basic and general terms in metrology being revised

Dictionnaire des essais de dureté (français, anglais, allemand, russe) 1991

Hardness testing dictionary (French, English, German, Russian)

## RECOMMANDATIONS INTERNATIONALES INTERNATIONAL RECOMMENDATIONS

R 1 — Poids cylindriques de 1 g à 10 kg (de la classe de précision moyenne) 1973

Cylindrical weights from 1 g to 10 kg (medium accuracy class)

R 2 — Poids parallélépipédiques de 5 à 50 kg (de la classe de précision moyenne) 1973

Rectangular bar weights from 5 to 50 kg (medium accuracy class)

R 4 — Fioles jaugées (à un trait) en verre 1970

Volumetric flasks (one mark) in glass

R 5 — Compteurs de liquides autres que l'eau à chambres mesureuses 1981

Meters for liquids other than water with measuring chambers

R 6 — Dispositions générales pour les compteurs de volume de gaz 1989

General provisions for gas volume meters

R 7 — Thermomètres médicaux (à mercure, en verre, avec dispositif à maximum) 1978

Clinical thermometers (mercury-in-glass, with maximum device)

R 9 — Vérification et étalonnage des blocs de référence de dureté Brinell 1970

Verification and calibration of Brinell hardness standardized blocks

R 10 — Vérification et étalonnage des blocs de référence de dureté Vickers 1970

Verification and calibration of Vickers hardness standardized blocks

R 11 — Vérification et étalonnage des blocs de référence de dureté Rockwell B 1970

Verification and calibration of Rockwell B hardness standardized blocks

R 12 — Vérification et étalonnage des blocs de référence de dureté Rockwell C 1970

Verification and calibration of Rockwell C hardness standardized blocks

R 14 — Saccharimètres polarimétriques 1978

Polarimetric saccharimeters

R 15 — Instruments de mesure de la masse à l'hectolitre des céréales 1970

Instruments for measuring the hectolitre mass of cereals

R 16 — Manomètres des instruments de mesure de la tension artérielle (sphygmomano-

mètres)

Manometers for instruments for measuring blood pressure (sphygmomanometers)

R 18 — Pyromètres optiques à filament disparaissant 1989

Visual disappearing filament pyrometers

R 20 — Poids des classes de précision $E_1$ $E_2$ $F_1$ $F_2$ $M_1$ de 50 kg à 1 mg 1973

Weights of accuracy classes $E_1$ $E_2$ $F_1$ $F_2$ $M_1$ from 50 kg to 1 mg

R 21 — Taximètres 1973

Taximeters

R 22 — Tables alcoométriques internationales 1975

International alcoholometric tables

R 23 — Manomètres pour pneumatiques de véhicules automobiles 1973

Tyre pressure gauges for motor vehicles

R 24 — Mètre étalon rigide pour agents de vérification 1973

Standard one metre bar for verification officers

R 25 — Poids étalons pour agents de vérification 1977

Standard weights for verification officers

R 26 — Seringues médicales 1973

Medical syringes

R 27 — Compteurs de volume de liquides (autres que l'eau). Dispositifs complémentaires. 1973

Volume meters for liquids (other than water). Ancillary equipment

R 29 — Mesures de capacité de service 1973

Capacity serving measures

R 30 — Mesures de longueur à bouts plans (calibres à bouts plans ou cales-étalons) 1981

End standards of length (gauge blocks)

R 31 — Compteurs de volume de gaz à parois déformables 1989

Diaphragm gas meters

R 32 — Compteurs de volume de gaz à pistons rotatifs et compteurs de volume de gaz à turbine 1989

Rotary piston gas meters and turbine gas meters

R 33 — Valeur conventionnelle du résultat des pesées dans l'air 1973

Conventional value of the result of weighing in air

R 34 — Classes de précision des instruments de mesure 1974

Accuracy classes of measuring instruments

R 35 — Mesures matérialisées de longueur pour usages généraux 1985

Material measures of length for general use

R 36 — Vérification des pénétrateurs des machines d'essai de dureté 1977

Verification of indenters for hardness testing machines

R 37 — Vérification des machines d'essai de dureté (système Brinell) 1977

Verification of hardness testing machines (Brinell system)

R 38 — Vérification des machines d'essai de dureté (système Vickers) 1977

Verification of hardness testing machines (Vickers system)

R 39 — Vérification des machines d'essai de dureté (systèmes Rockwell B, F, T - C, A, N) 1977

Verification of hardness testing machines (Rockwell systems B, F, T - C, A, N)

R 40 — Pipettes graduées étalons pour agents de vérification 1977

Standard graduated pipettes for verification officers

R 41 — Burettes étalons pour agents de vérification 1977

Standard burettes for verification officers

R 42 — Poinçons de métal pour agents de vérification 1977

Metal stamps for verification officers

R 43 — Fioles étalons graduées en verre pour agents de vérification 1977

Standard graduated glass flasks for verification officers

R 44 — Alcoomètres et aréomètres pour alcool et thermomètres utilisés en alcoométrie 1985

Alcoholometers and alcohol hydrometers and thermometers for use in alcoholometry

R 45 — Tonneaux et futailles 1977

Casks and barrels

R 46 — Compteurs d'énergie électrique active à branchement direct (de la classe 2) 1978

Active electrical energy meters for direct connection (class 2)

R 47 — Poids étalons pour le contrôle des instruments de pesage de portée élevée 1978

Standard weights for testing of high capacity weighing machines

R 48 — Lampes à ruban de tungstène pour l'étalonnage des pyromètres optiques 1978

Tungsten ribbon lamps for calibration of optical pyrometers

R 49 — Compteurs d'eau (destinés au mesurage de l'eau froide) 1977

Water meters (intended for the metering of cold water)

R 50 — Instruments de pesage totalisateurs continus à fonctionnement automatique 1980

Continuous totalising automatic weighing machines

R 51 — Trieuses pondérales de contrôle et trieuses pondérales de classement 1985

Checkweighing and weight grading machines

R 52 — Poids hexagonaux. Classe de précision ordinaire de 100 g à 50 kg 1980

Hexagonal weights. Ordinary accuracy class, from 100 g to 50 kg

R 53 — Caractéristiques métrologiques des éléments récepteurs élastiques utilisés pour le mesurage de la pression. Méthodes de leur détermination 1982

Metrological characteristics of elastic sensing elements used for measurement of pressure. Determination methods

R 54 — Échelle de pH des solutions aqueuses 1981

pH scale for aqueous solutions

R 55 — Compteurs de vitesse, compteurs mécaniques de distance et chronotachygraphes des véhicules automobiles - Réglementation métrologique 1981

Speedometers, mechanical odometers and chronotachographs for motor vehicles. Metrological regulations

R 56 — Solutions-étalons reproduisant la conductivité des electrolytes 1981

Standard solutions reproducing the conductivity of electrolytes

R 57 — Ensembles de mesurage de liquides autres que l'eau équipés de compteurs de volumes. Dispositions générales 1982

Measuring assemblies for liquids other than water fitted with volume meters. General provisions

R 58 — Sonomètres 1984

Sound level meters

R 59 — Humidimètres pour grains de céréales et graines oléagineuses 1984

Moisture meters for cereal grains and oilseeds

R 60 — Réglementation métrologique des cellules de pesée 1991

Metrological regulations for load cells

R 61 — Doseuses pondérales à fonctionnement automatique 1985

Automatic gravimetric filling machines

R 62 — Caractéristiques de performance des extensomètres métalliques à résistance 1985

Performance characteristics of metallic resistance strain gauges

R 63 — Tables de mesure du pétrole 1985

Petroleum measurement tables

R 64 — Exigences générales pour les machines d'essai des matériaux 1985

General requirements for materials testing machines

R 65 — Exigences pour les machines d'essai des matériaux en traction et en compression 1985

Requirements for machines for tension and compression testing of materials

R 66 — Instruments mesureurs de longueurs 1985

Length measuring instruments

R 67 — Ensembles de mesurage de liquides autres que l'eau équipés de compteurs de volumes. Contrôles métrologiques 1985

Measuring assemblies for liquids other than water fitted with volume meters.

Metrological controls

R 68 — Méthode d'étalonnage des cellules de conductivité 1985

Calibration method for conductivity cells

R 69 — Viscosimètres à capillaire, en verre, pour la mesure de la viscosité cinématique 1985

Glass capillary viscometers for the measurement of kinematic viscosity

R 70 — Détermination des erreurs de base et d'hystérésis des analyseurs de gaz 1985

Determination of intrinsic and hysteresis errors of gas analysers

R 71 — Réservoirs de stockage fixes. Prescriptions générales 1985

Fixed storage tanks. General requirements

R 72 — Compteurs d'eau destinés au mesure de l'eau chaude 1985

Hot water meters

R 73 — Prescriptions pour les gaz purs CO, CO₂, CH₄, H₂, O₂, N₂ et Ar destinés à la préparation des mélanges de gaz de référence 1985

Requirements concerning pure gases, CO, CO₂, CH₄, H₂, O₂, N₂ and Ar intended for the preparation of reference gas mixtures

R 74 — Instruments de pesage électroniques en révision

Electronic weighing instruments being revised

R 75 — Compteurs d'énergie thermique 1988

Heat meters

![](../figures/fig-p029-01.png)

R 76 — Instruments de pesage à fonctionnement non automatique

Nonautomatic weighing instruments

Partie 1 : Exigences métrologiques et techniques - Essais 1992

Part 1 : Metrological and technical requirements - Tests

Partie 2 : Rapport d'essai de modèle (*)

Part 2 : Pattern evaluation report

R 77 — Ensembles de mesurage de liquides autres que l'eau équipés de compteurs de volumes. Dispositions particulières relatives à certains ensembles

Measuring assemblies for liquids other than water fitted with volume meters.

Provisions specific to particular assemblies

R 78 — Pipettes Westergren pour la mesure de la vitesse de sédimentation des hématies 1989

Westergren tubes for measurement of erythrocyte sedimentation rate

R 79 — Étiquetage des préemballages 1989

Information on package labels

R 80 — Camions et wagons-citernes 1989

Road and rail tankers

R 81 — Dispositifs et systèmes de mesure de liquides cryogéniques (comprend tables de masse volumique pour argon, hélium, hydrogène, azote et oxygène liquides)

Measuring devices and measuring systems for cryogenic liquids (including tables of density for liquid argon, helium, hydrogen, nitrogen and oxygen)

R 82 — Chromatographes en phase gazeuse pour la mesure des pollutions par pesticides et autres substances toxiques 1989

Gas chromatographs for measuring pollution from pesticides and other toxic substances

R 83 — Chromatographe en phase gazeuse équipé d'un spectromètre de masse et d'un système de traitement de données pour l'analyse des polluants organiques dans l'eau

Gas chromatograph/mass spectrometer/data system for analysis of organic pollutants in water

R 84 — Capteurs à résistance thermométrique de platine, de cuivre ou de nickel (à usages techniques et commerciales)

Resistance-thermometer sensors made of platinum, copper or nickel (for industrial and commercial use)

R 85 — Jaugeurs automatiques pour le mesurage des niveaux de liquide dans les réservoirs de stockage fixes 1989

Automatic level gauges for measuring the level of liquid in fixed storage tanks

R 86 — Compteurs à tambour pour alcool et leurs dispositifs complémentaires 1989

Drum meters for alcohol and their supplementary devices

R 87 — Contenu net des préemballages 1989

Net content in packages

R 88 — Sonomètres intégrateurs-moyenneurs 1989

Integrating-averaging sound level meters

R 89 — Électroencéphalographes - Caractéristiques métrologiques - Méthodes et moyens de vérification

Electroencephalographs - Metrological characteristics - Methods and equipment for verification

R 90 — Électrocardiographes - Caractéristiques métrologiques - Méthodes et moyens de vérification

Electrocardiographs - Metrological characteristics - Methods and equipment for verification

![](../figures/fig-p001-02.png)

R 91 — Cinémomètres radar pour la mesure de la vitesse des véhicules

Radar equipment for the measurement of the speed of vehicles

1990

R 92 — Humidimètres pour le bois - Méthodes et moyens de vérification: exigences générales

Wood-moisture meters - Verification methods and equipment: general provisions

1990

R 93 — Frontofocomètres

Focimeters

1990

R 95 — Bateaux-citernes - Prescriptions générales

Ships' tanks - General requirements

1990

R 96 — Bouteilles récipients-mesures

Measuring container bottles

1990

R 97 — Baromètres

Barometers

1990

R 98 — Mesures matérielisées de longueur à traits de haute précision

High-precision line measures of length

1991

R 99 — Instruments de mesure des gaz d'échappement des véhicules

Instruments for measuring vehicle exhaust emissions

1991

R 100 — Spectromètres à absorption atomique pour la mesure des polluants métalliques dans l'eau

Atomic absorption spectrometers for measuring metal pollutants in water

1991

R 101 — Manomètres, vacuomètres et manovacuomètres indicateurs et enregistreurs

Indicating and recording pressure gauges, vacuum gauges and pressure-vacuum gauges

1991

R 102 — Calibreurs acoustiques

Sound calibrators

1992

R 103 — Appareillage de mesure pour la réponse des individus aux vibrations

Measuring instrumentation for human response to vibration

1992

R 104 — Audiomètres à son pur

Pure-tone audiometers

1992

DOCUMENTS INTERNATIONAUX

INTERNATIONAL DOCUMENTS

D 1 — Loi de métrologie

Law on metrology

1975

D 2 — Unités de mesure légales

Legal units of measurement

en révision

being revised

D 3 — Qualification légale des instruments de mesure

Legal qualification of measuring instruments

1979

D 4 — Conditions d'installation et de stockage des compteurs d'eau froide

Installation and storage conditions for cold water meters

1981

D 5 — Principes pour l'établissement des schémas de hiérarchie des instruments de mesure

Principles for the establishment of hierarchy schemes for measuring instruments 1982

D 6 — Documentation pour les étalons et les dispositifs d'étalonnage

Documentation for measurement standards and calibration devices 1983

D 7 — Évaluation des étalons de débitmétrie et des dispositifs utilisés pour l'essai des compteurs d'eau

The evaluation of flow standards and facilities used for testing water meters 1984

D 8 — Principes concernant le choix, la reconnaissance officielle, l'utilisation et la conservation des étalons

Principles concerning choice, official recognition, use and conservation of measurement standards 1984

D 9 — Principes de la surveillance métrologique

Principles of metrological supervision 1984

D 10 — Conseils pour la détermination des intervalles de réetalonnage des équipements de mesure utilisés dans les laboratoires d'essais

Guidelines for the determination of recalibration intervals of measuring equipment used in testing laboratories 1984

D 11 — Exigences générales pour les instruments de mesure électroniques en révision

General requirements for electronic measuring instruments being revised 1986

D 12 — Domaines d'utilisation des instruments de mesure assujettis à la vérification

Fields of use of measuring instruments subject to verification 1986

D 13 — Conseils pour les arrangements bi- ou multilatéraux de reconnaissance des résultats d'essais, approbations de modèles et vérifications

Guidelines for bi- or multilateral arrangements on the recognition of test results, pattern approvals and verifications 1986

D 14 — Formation du personnel en métrologie légale - Qualification - Programmes d'étude

Training of legal metrology personnel - Qualification - Training programmes 1989

D 15 — Principes du choix des caractéristiques pour l'examen des instruments de mesure usuels

Principles of selection of characteristics for the examination of measuring instruments 1986

D 16 — Principes d'assurance du contrôle métrologique

Principles of assurance of metrological control 1986

D 17 — Schéma de hiérarchie des instruments de mesure de la viscosité des liquides

Hierarchy scheme for instruments measuring the viscosity of liquids 1987

D 18 — Principes générales d'utilisation des matériaux de référence certifiés dans les mesurages

General principles of the use of certified reference materials in measurements 1987

D 19 — Essai de modèle et approbation de modèle

Pattern evaluation and pattern approval 1988

D 20 — Vérifications primitive et ultérieure des instruments et processus de mesure

Initial and subsequent verification of measuring instruments and processes 1988

Bulletin OIML - N° 129 - Décembre 1992 61

D 21 — Laboratoires secondaires d'étalonnage en dosimétrie pour l'étalonnage des dosimètres utilisés en radiothérapie

Secondary standard dosimetry laboratories for the calibration of dosimeters used in radiotherapy

D 22 — Guide sur les instruments portatifs pour l'évaluation des polluants contenus dans l'air en provenance des sites de décharge de déchets dangereux

Guide to portable instruments for assessing airborne pollutants arising from hazardous wastes

D 23 — Principes du contrôle métrologique des dispositifs utilisés pour les vérifications

Principles for the metrological control of devices used for verification (*)

(*) Publication en cours d'impression/Publication being printed.

Note — Ces publications peuvent être acquises au / These publications may be purchased from Bureau International de Métrologie Légale, 11, rue Turgot, 75009 PARIS.

![](../figures/fig-p004-02.png)
