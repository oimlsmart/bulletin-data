---
pubid: OIML Bulletin 1991-02-04
issue: 1991/02
seq: 4
title: Air humidity and air density determinations in metrology laboratories, by S.A.
  THULIN
authors:
- S.A. Thulin
lang: en
section: null
kind: article
era: image
pages:
  from: 32
  to: 39
figures:
- file: figures/fig-p004-01.png
  page: 4
  bbox:
  - 668.0
  - 329.0
  - 1291.0
  - 1517.0
  width_px: 1102
  height_px: 2100
- file: figures/fig-p013-01.png
  page: 13
  bbox:
  - 439.0
  - 915.0
  - 1532.0
  - 1464.0
  width_px: 1933
  height_px: 971
- file: figures/fig-p013-02.png
  page: 13
  bbox:
  - 419.0
  - 1507.0
  - 1530.0
  - 1844.0
  width_px: 1964
  height_px: 595
source_pdf: 1991-bulletin-123.pdf
series_continuation: false
---

SUMMARY - In a number of metrology and testing laboratories not involved in the most exacting scientific work, there is anyway frequently need for determining the relative humidity to an accuracy approaching one percent and sometimes the density of air to about a tenth of a percent.

This can be done quickly by very simple formulas and instruments such as a wet and dry bulb hygrometer using a small table of saturation vapour pressures of water and a pocket calculator.

This article, mainly addressed to laboratory technicians, discusses the influences of the psychrometric coefficient, the pressure and temperature measurements on the accuracy of such determinations.

## 1. Measuring instruments

The most commonly used precision instrument for measuring the humidity of ambient air is the wet and dry bulb hygrometer (psychrometer) of the Assman design (Fig. 1). This type of instrument supplied by a number of firms manufacturing meteorological instruments is very economic and requires simply that the two mercury thermometers used are identical and calibrated to 0.1 $ ^{\circ} \mathrm{C} $ or better. The air speed of the incorporated ventilator should be at least 2.5 m/s. Furthermore the wet bulb must be kept clean from grease or oil film. The cotton sleeve which surrounds the wet bulb must thus have been adequately cleaned by washing and uniformly wetted by pure (or distilled) water. Instructions for the appropriate use of psychrometers are given in the Guide WMO No.8 edited by the World Meteorological Organization [1].

The other instrument required for air humidity measurements and especially for air density measurements is a good barometer. The most convenient instrument then is an aneroid barometer with high resolution (two turns of pointer or digital) and an accuracy of 0.1 % such as supplied by firms manufacturing instruments for aviation. This barometer should, however, be regularly calibrated or simply checked to a reference mercury barometer.

Finally for the air density measurements the ambient air temperature should be measured to 0.1 $ ^{\circ} \mathrm{C} $ using one or more calibrated thermometers, each having its bulb or sensor duly protected from radiation by one or two shields thermally insulated from the bulb but allowing free circulation of the air.

![](../figures/fig-p004-01.png)

Fig. 1 - The Assman hygrometer

## 2. Computation of air humidity

The most commonly used empirical formula for computing the relative humidity of air using wet and dry bulb hygrometers can be written

$$
U = \frac {e _ {w} - A P \left(t - t _ {w}\right)}{e _ {t}} \times 1 0 0
$$

where :

U = relative humidity (RH) in %

t = dry bulb temperature in $ ^{\circ} \mathrm{C} $

$ t_{w} $ = wet bulb temperature in $ ^{\circ} \mathrm{C} $

$ e_{w} $ = saturation vapour pressure of water at temperature $ t_{w} $

$ e_{t} $ = saturation vapour pressure of water at temperature $ t $

P = ambient pressure in Pa

$ A=\mathrm{psychrometric\ coefficient\ in\ K^{-1}} $ (WMO reference value: $ 6. 2 \cdot 1 0^{-4} \mathrm{~ K}^{-1} $)

## 2.1. Saturation vapour pressures

The values of the saturation vapour pressures $ e_{w} $ and $ e_{t} $ can be found from Table 3 which is an abridged version of a table published in 1976 by Wexler [2] where we have for reasons of simplification omitted the decimals without rounding. The temperatures used are those of the IPTS-68 scale. This table can however also be used with thermometers calibrated in terms of the new temperature scale ITS-90 as the differences between ITS-90 and IPTS-68 attain only 0.01 $ ^{\circ} \mathrm{C} $ at 40 $ ^{\circ} \mathrm{C} $ . Air temperatures can in fact hardly be measured to that accuracy.

It is more important to note that the values in the table, in order to be independent of the ambient pressure, refer to the pure phase i.e. to the equilibrium pressure over a surface of pure water.

The effective saturation vapour pressure in moist air is however higher as the air-water vapour mixture is not a perfect gas. The resulting relative humidity content will thus be higher and pressure dependent. At the usual ambient laboratory pressures and temperatures the multiplier, or so-called enhancement factor, is approximately f=1.004 which generally leads to an increase in relative humidity less than 0.2 % and therefore can be ignored for current relative humidity determinations of ambient air but is appropriate to take into account in accurate determinations of the air density.

## 2.2. The psychrometric coefficient A

The psychrometric coefficient A depends basically on the construction of the psychrometer i.e. on bulb diameter, air speed, properties of radiation shields, means of wetting, etc.

For Assman psychrometers, and also for whirling psychrometers, this coefficient was for a long time chosen to be 6.6 or $ 6. 7 \cdot 1 0^{-4} \mathrm{~ K}^{-1} $ and several psychrometric tables for meteorological purposes were based on these values.

The World Meteorological Organization advises in its Guide [1] that the much lower value of $ 6. 2 \cdot1 0^{-4} \mathrm{~ K}^{-1} $ represents a better compromise for well ventilated psychrometers. This coefficient deduced from work by Wylie and Lalas [3] [4] on the WMO reference psychrometer may typically apply to psychrometers with bulb diameters of about 5 mm equipped with suitable radiation shields and submitted to air speeds of 3 m/s or more.

It remains that there is always some uncertainty about which value to apply for the particular psychrometer used taking into account its practical operating conditions.

The influence of variations in the coefficient A is fortunately small and affects mainly the low relative humidity values. If for instance the coefficient A = 6.5 $ \cdot10^{-4} $ K $ ^{-1} $ applies, which is about 5 % higher than the reference value A = 6.2 $ \cdot10^{-4} $ K $ ^{-1} $ , this will correspond to a difference in the computed value of relative humidity which for the level of U = 10 % is - 2.1 % at 10 $ ^{\circ} $ C, - 1.6 % at 20 $ ^{\circ} $ C and - 1.0 % at 40 $ ^{\circ} $ C. For the level of U = 50 % these variations are reduced to approximately the half (see Table 1).

The use of the old psychrometric tables based on $ A=6. 7 \cdot 1 0^{-4} \mathrm{~ K}^{-1} $ should however be avoided unless there is experimental evidence that this coefficient really applies such as could possibly be the case for poorly ventilated psychrometers.

The presence and polish of the radiation shields usually have a rather important effect on the value of A. It is important to note [4] that organic surface layers on the wet bulb simply formed by contact with the hands can increase the psychrometric coefficient by up to 10 %. As previously mentioned it is thus necessary that clean materials are used for the sleeve and that the thermometer bulbs are suitably cleaned.

Table 1 - Differences of the computed values in percent relative humidity for various psychrometric coefficients with respect to the WMO reference value $ A=6. 2 \cdot 1 0^{-4} \mathrm{~ K}^{-1} $

<table><tr><td rowspan="2">U%</td><td colspan="4">t=10℃</td><td colspan="4">t=20℃</td><td colspan="4">t=40℃</td></tr><tr><td>6.2</td><td>6.35</td><td>6.5</td><td>6.7x10-4K</td><td>6.2</td><td>6.35</td><td>6.5</td><td>6.7x10-4K</td><td>6.2</td><td>6.35</td><td>6.5</td><td>6.7x10-4K</td></tr><tr><td>10</td><td>0</td><td>-1.1</td><td>-2.1</td><td>-3.5</td><td>0</td><td>-0.8</td><td>-1.6</td><td>-2.3</td><td>0</td><td>-0.4</td><td>-1.0</td><td>-1.7</td></tr><tr><td>50</td><td>0</td><td>-0.6</td><td>-1.1</td><td>-1.8</td><td>0</td><td>-0.4</td><td>-0.8</td><td>-1.4</td><td>0</td><td>-0.2</td><td>-0.4</td><td>-0.7</td></tr><tr><td>90</td><td>0</td><td>-0.1</td><td>-0.2</td><td>-0.4</td><td>0</td><td>-&lt;0.1</td><td>-0.1</td><td>-0.2</td><td>0</td><td>-&lt;0.1</td><td>-0.1</td><td>-0.1</td></tr></table>

## 2.3. Influence of the barometric pressure

The formula shows that the barometric pressure P has the same relative influence on U as variations in A. Its measurement is therefore also not so critical.

Variations in the mean pressure of up to 5 % will in fact not create differences in the computed relative humidity of more than 1 % at the level of U=50 %.

It is however extremely rare that the barometric pressure varies with such a high amount as $ \pm5\% $ at a given location.

The determination of relative humidity at meteorological stations is therefore frequently done by applying a mean value of P for the determination of relative humidity. In metrology laboratories the measurement of P to 1 % permits however to eliminate the uncertainty component of pressure origin in the computation of the relative humidity.

## 2.4. Influence of errors in temperature measurements

The influence of errors in the measurement of the temperatures t and $ t_{w} $ are summarized in Table 2 for an increase of 0.1 $ ^{\circ} \mathrm{C} $ in t and $ t_{w} $ respectively.

Table 2 - Differences in percent relative humidity for an increase of $ 0. 1 \, \mathrm{^o C} $ in t and $ t_{w} $

<table><tr><td rowspan="2">U%</td><td colspan="2">t=10℃</td><td colspan="2">t=20℃</td><td colspan="2">t=40℃</td></tr><tr><td>t+0.1</td><td>tw+0.1</td><td>t+0.1</td><td>tw+0.1</td><td>t+0.1</td><td>tw+0.1</td></tr><tr><td>10</td><td>-0.6</td><td>+0.9</td><td>-0.3</td><td>+0.6</td><td>-0.1</td><td>+0.3</td></tr><tr><td>50</td><td>-0.8</td><td>+1</td><td>-0.6</td><td>+0.7</td><td>-0.3</td><td>+0.4</td></tr><tr><td>90</td><td>-1.2</td><td>+1.2</td><td>-0.8</td><td>+0.8</td><td>-0.6</td><td>+0.6</td></tr></table>

If the calibration or observation errors of both thermometers are the same in magnitude and sign, the effect on U will be negligible.

Even if the thermometers have been accurately calibrated, we may anyway suppose that random errors of observation typically attain 0.1 $ ^{\circ} \mathrm{C} $ for each thermometer corresponding to $ 0.14 \,^{\circ} \mathrm{C} $ in the standard deviation of the temperature uncertainty component which by comparison with the values in Table 2 leads to a corresponding uncertainty in relative humidity of about $ \Delta U_{T}=1\% $ at t=20 $ ^{\circ} \mathrm{C}. $

## 2.5. Estimation of the global uncertainty of measurements with the Assman psychrometer

It is somewhat hazardous to make an estimate of the resulting uncertainty of relative humidity measurements made by a psychrometer as it depends both on the effective value of the psychrometric coefficient and on the practical accuracy of the wet and dry bulb temperature measurements. Some uncertainty may also originate from the simplified formula itself. The psychrometric coefficient is in fact slightly dependent on the ambient temperature though this effect may be neglected at room temperatures.

A well cleaned and well ventilated Assman psychrometer should however, according to the survey in section 2.2 and Table 1, generally allow measurements with an intrinsic uncertainty of $ \Delta U_{j}=1\% $ at a relative humidity of U=50 %.

If the ambient pressure has been measured to an accuracy of 1 % we may neglect the pressure uncertainty component in U. The global uncertainty including the temperature measurements could then for the level of U= 50 % and temperatures between +10 and + 40 $ ^{\circ} \mathrm{C} $ be estimated to

$$
\sqrt {\Delta U _ {i} ^ {2} + \Delta U _ {T} ^ {2}} = \sqrt {1 ^ {2} + 1 ^ {2}} = 1. 4 \%
$$

This value should preferably be considered as a standard deviation applicable only to very good temperature observations with commercial Assman psychrometers comprising duly verified thermometers.

## 3. Computation of the density of air

In some metrology work where it is necessary to take into account air buoyancy it may not be satisfactory simply to use the standardized value of 1.2 kg/m $ ^{3} $ estimated to represent fairly closely the mean value of air density at sea level and $ 20^{\circ} \mathrm{C} $

This is in particular the case at elevated laboratories where the mean air pressure may be much lower than at sea level. The variation with altitude is in fact on the mean about-12 Pa/m up to 1000 m and about-11 Pa/m between 1000 and 2000 m.

The reference pressure at a laboratory located at an altitude of 1 500 m would thus be around 84 500 Pa instead of 101 325 Pa which is the standardized reference pressure originally meant to represent the mean value at sea level.

If we want to determine the density of air with reasonable accuracy we must anyway measure the barometric pressure at the time of the experiment.

The difficulties of applying appropriate buoyancy corrections in comparisons of platinumiridium kilogram standards with stainless steel standards or more generally with weights having a density close to the standardized value of 8000 kg/m $ ^{3} $ , induced BIPM and the great national laboratories to adopt, upon suggestion by Jones [5], a standardized procedure for the computation of the density of air [6].

The formula used is based on a supposed standard composition of the air, the respective molar mass of these constituants, the adopted value of the general gas constant, the water vapour contribution, the gas compressibility factor, the enhancement factor etc. The practical reproducibility of this so-called BIPM formula is estimated to about 0.01 %.

The procedure for determining the various factors to be used in this formula may at a first sight look somewhat lengthy. As already proposed by Jones [5], one may however under defined laboratory conditions simplify by using fixed values for the gas compressibility factor and the enhancement factor. Furthermore, as it may not be possible to appreciate the amount of carbon dioxide in the air one may with some lack of accuracy neglect the corresponding correction term and suppose that the molar content of $ \mathrm{C O_{2}} $ is 0.0004 or 0.04 %, which is the mean value used in the composition of the standard air on which the original formula is based.

These simplifications may typically be used in the range of temperatures from 15 to 30 $ ^{\circ} \mathrm{C} $ and barometric pressures between 80 000 and 110 000 Pa (800 to 1 100 mbar) whereby the mean compressibility factor can be taken as Z=0.9996 and the mean enhancement factor $ f=1.004 $ . The use of these mean values reduces the formula for the air density simply to

$$
\rho = \frac {3 . 4 8 4 9 2 \cdot 1 0 ^ {- 3}}{2 7 3 . 1 5 + t} \left(P - 0. 3 7 9 5 e _ {t} \frac {U}{1 0 0}\right)
$$

where as before

t = ambient temperature in $ ^{\circ} \mathrm{C} $

P = barometric pressure in Pa

$ e_{t}= $ water vapour saturation pressure in Pa

U = relative humidity in %.

Table 3 - Saturation vapor pressure over water (IPTS-68)

<table><tr><td rowspan="2">Temp.℃</td><td>.0</td><td>.1</td><td>.2</td><td>.3</td><td>.4</td><td>.5</td><td>.6</td><td>.7</td><td>.8</td><td>.9</td></tr><tr><td>Pa</td><td>0.3℃</td></tr><tr><td>pressure</td><td>100Pa(1mbar)</td></tr><tr><td>relative humidity</td><td>10%</td></tr></table>

The temperature of the air can usually be measured and maintained to about 0.1 $ ^{\circ} \mathrm{C} $ for a certain period of time and the relative humidity measured and controlled to about 3 %.

The pressure component of the formula is in practice more difficult to manage. Though a precision barometer easily allows pressure measurements to better than 1 mbar, the main difficulty is to maintain the pressure constant to this accuracy during the time of an experiment.

Air density determinations to 0.1 % or better therefore usually have no practical meaning in air-conditioned rooms and precision mass comparators or similar equipment involving accurate air density corrections usually have to be protected from draught and installed in special constant pressure cabinets or containers.

## References

[1] Guide to meteorological instruments and methods of observation, WMO Guide No.8, Fifth edition 1983 published by the Secretariat of the World Meteorological Organization, Avenue Giuseppe-Motta, 1211 Geneva, Switzerland.

[2] Wexler A. : Vapor pressure formulation for water in range 0 to $ 1 0 0 \, ^ {\circ} \mathrm{C} $ , a revision. Journal of Research of the NBS, Vol. 80A p. 775-785, 1976.

[3] Wylie R.G. and Lalas T.: The WMO Psychrometer Division of Applied Physics Technical Paper No.3, C.S.I.R.O. Australia, 1981.

[4] Wylie R.G. and Lalas T. : Detailed determination of the psychrometer coefficient for the wet cylinder in a transverse air stream and an analysis of its accuracy Division of Applied Physics Technical Paper No.7, C.S.I.R.O. Australia, 1981.

[5] Jones F.E. : The air density equation and the transfer of the mass unit Journal of Research of the NBS, Vol. 83 p. 419-428, 1978.

[6] Giacomo P. : Equation for the determination of the density of moist air (1981). Metrologia 18, p. 33-40, 1982.

# LITERATURE

Temperature measurements

T.J. QUINN: Temperature, 2nd edition 1990, 495 pages, published by Academic Press, London and San Diego.

This important book is written by the Director of BIPM, an eminent specialist on the subject. The first edition published in 1983 is now updated to include a full description on the new International Temperature Scale (ITS-90) which came into effect on 1 January 1990, replacing the still commonly used International Practical Temperature Scale of 1968 (IPTS-68).

The new scale intended to imitate more closely the thermodynamic scale is characterized by a greater number of temperature ranges which are overlapping thus requiring a greater number of interpolation formulae. The ambition to get closer to the "scientific truth" involves some complications which may be a reason why the word "practical" was dropped in the new designation. The details of the temperature ranges, defining fixed points, means of interpolation and remaining inconsistancies and uncertainties are largely dealt with in the chapter on Temperature Scales of the book.

A long chapter is devoted to the Measurement of Thermodynamic Temperature, experiments which provide us with the temperature values of the fixed points which thus are basically identical in the two scales. The various methods of gas thermometry, acoustic thermometry, magnetic thermometry, dielectric constant and refractive-index gas thermometry and total radiation thermometry are explained for the scientists interested in research on these subjects.

The practical metrologist is however not forgotten. About fifty pages describe the construction and operation of Fixed Points and Comparison Baths. The chapter on Resistance Thermometry and the one on Thermocouples both include information and references concerning sensors used in industry. The chapter on Radiation Thermometry, based largely on the author's own research, deals extensively with the properties of radiation sources including cavities and tungsten ribbon lamps used for calibration of radiation thermometers.

Finally the classical Mercury-in-Glass Thermometry is also briefly dealt with in the last chapter of the book. Each chapter contains a very large bibliography. Details of ITS-90 and tables of differences between this scale and previous temperature scales are given in an appendix. Other appendices include standardized tables of EMF for thermocouples and the mathematics for constructing such tables.

The metrologist concerned with calibration of precision thermometers will certainly greatly appreciate this book which helps him to better understand and apply the rather complicated ITS-90.

BIPM: Supplementary information for the International Temperature Scale of 1990, published December 1990, 177 pages, available from Bureau International des Poids et Mesures, 92312 Sèvres, France.

This document replaces an earlier version concerning the previous temperature scales IPTS-68 and EPT-76 and is mainly addressed to scientists who attempt to construct the most rigorous version of ITS-90 in their laboratories. It deals for instance with the realization of the triple point of water, the triple point of mercury, melting points of gallium, freezing points of indium, tin, zinc, aluminium, silver, gold, copper and the cryogenic fixed points. The correct use and the properties of standard platinum resistance thermometers are discussed and information relative to helium vapour pressure scales, gas thermometry and radiation thermometry as applied to ITS-90 is also included.

The introductory chapter explains the historical background of the various temperature scales. The new ITS-90 is illustrated schematically for easy understanding, see Figure 1 below. This chapter gives estimates of uncertainty which show that for the fixed points the reproducibility of ITS-90 in the ranges of 0 to 600 $ ^{\circ} \mathrm{C} $ is on the mean fifty times better than that of the thermodynamic determinations. The official corrected text describing ITS-90 is reproduced in an appendix.

BIPM: Techniques for approximating the International Temperature Scale of 1990, 1st edition, published July 1990, 205 pages.

This monograph which like the one above has been compiled by the Comité Consultatif de Thermométrie, states in its foreword "The approximations to the International Temperature Scale of 1990 described here provides levels of accuracy that are quite adequate for the great majority of thermometric requirements, and in general do so with greater convenience or at lower cost than would be the case in realising the ITS-90 itself".

In order words this publication should be more useful to the practical metrologist then the Supplementary Information for ITS-90 summarized above. It thus gives details about the properties and construction of simplified fixed points, uniform-temperature enclosures, resistance thermometers, thermocouples and gives advice about the appropriate handling of these instruments.

The chapter on resistance thermometers gives however a somewhat negative picture of the stability of industrial platinum resistance sensors which may not be justified for all types of construction especially at temperatures below 300 $ ^{\circ} \mathrm{C} $ . The various international standards for such sensors are summarized, including OIML R 84.

## Advice to the laboratory technician

All the above literature on thermometry constitutes with its references a very valuable library for the metrologist working in a calibration laboratory. It is however appropriate to say a word of caution: do not confuse reproducibility with uncertainty in its most rigorous meaning i.e. the approach to the truth or true temperature. Temperature measurements in the field are influenced by so many other factors than the accuracy and calibration of the thermometer itself. A common mistake is simply to consider that it is only necessary to ensure good thermal contact of the sensor with the medium, the temperature of which shall be determined. It is in practice

equally important to prevent, or at least to take into account, thermal conduction through the leads or the protective tube of the sensor as well as other convection and radiation effects. The considerable time constant of some industrial thermometers may be another source of error.

When applying radiation thermometry in industry the problems of reflexions from other heat sources and the selection of sensors with appropriate spectral absorption bands are also frequently not sufficiently considered.

Laboratory calibration of thermometers under the same environmental conditions as in their practical use would be a goal which however rarely can be realised.

![](../figures/fig-p013-01.png)

![](../figures/fig-p013-02.png)

Fig. 1 - Schematic representation of the ranges, sub-ranges and interpolation instruments of ITS-90
