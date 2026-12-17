---
pubid: OIML Bulletin 2022-02-02
issue: 2022/02
seq: 1
title: Measurement comparison between the national road vehicle speed standards of
  Germany, Austria and Switzerland
authors:
- T. Beckmann, W. Siemann, F. Märtens, R. Wynands, E. Chatagny, S. Farron, D. Sprecher,
  F. Assi
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 11
pdf_pages:
  from: 6
  to: 12
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 418.0
  - 293.0
  - 1672.0
  - 1038.0
  width_px: 1045
  height_px: 621
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 319.0
  - 285.0
  - 1557.0
  - 1037.0
  width_px: 1031
  height_px: 626
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 469.0
  - 291.0
  - 1342.0
  - 1063.0
  width_px: 727
  height_px: 644
source_pdf: oiml_bulletin_april_2022.pdf
series_continuation: false
---

# Measurement comparison between the national road vehicle speed standards of Germany, Austria and Switzerland

**T. Beckmann, W. Siemann, F. Märtens, R. Wynands, E. Chatagny, S. Farron, D. Sprecher, F. Assi**

## Abstract

In this paper we report on a measurement comparison between different reference installations for the measurement of road vehicle speed. The mobile reference systems of the Federal Institute of Metrology (METAS) in a first step and of the Federal Office of Metrology and Surveying (BEV) in a second step were installed in parallel along each of the two fixed reference systems of the Physikalisch-Technische Bundesanstalt (PTB), one on a rural road, another on a motorway. All the devices were found to be fully in pairwise agreement with each other, with offsets much smaller than the combined measurement uncertainty of the devices.

## 1 Introduction

In view of the fact that there are more than 1.25 million road deaths worldwide per year [1, 2] it is an important task for public authorities to implement suitable measures for traffic safety. To save lives, several fields of action are involved: inherently safe construction of roads and roadsides, safer cars (to avoid accidents and to reduce the severity of injuries), better emergency assistance infrastructures, effective education of drivers about proper behavior, and enforcement of traffic rules by the police or other authorities [3–5]. A particularly prominent role is played by speed enforcement because about one third of all road deaths are due to inappropriate or excessive speed [2, 6, 7].

Each country has its own rules for traffic enforcement. In general, speed measuring instruments must fulfill formal and metrological requirements, for instance inspired by OIML R 91:1990 Radar equipment for the measurement of the speed of vehicles [8]. An obvious requirement for a speed measuring instrument is the correctness of the speed value that is displayed. This can be tested by setting up the device under test next to a reference speed measuring instrument and comparing the outputs. Performing this test on a public road offers the advantage that the full spectrum of vehicle types (cars, trucks, motorcycles, etc.) and vehicle makes is present.

Implicit in this strategy is the fact that the reference instrument has a sufficiently small measurement uncertainty and that it is metrologically traceable to the International System of Units (SI). An important component of a traceability strategy is a measurement comparison with a reference instrument of a different institution [9]. Here we report on a metrological comparison of reference instruments for vehicle speed, performed between the mobile system of METAS, the mobile system of BEV, and the fixed systems of the PTB.

## 2 The reference installations

### 2.1 The PTB fixed reference installations

PTB operates two fixed reference installations for measuring vehicle speed. One is installed on a rural road (one lane in each direction, speed limit 70 km/h), the other one is on a motorway. Up to 2018, a section of the A39 motorway was used (two lanes in the same direction, no speed limit). When the A39 sensors were lost due to roadworks, a new site was chosen on the A2 motorway (three lanes in the same direction, dynamically changing speed limits, sometimes no limit at all).

On the rural road and on the A39, the system consists of two sets of four piezoelectric sensors mounted flush with the road surface; one set each on neighboring lanes. Within each set the sensors are TRAFFIC Measurement comparison between the national road vehicle speed standards of Germany, Austria and Switzerland T. BECKMANN, W. SIEMANN, F. MÄRTENS, R. WYNANDS* Physikalisch-Technische Bundesanstalt (PTB), Bundesallee 100, 38116 Braunschweig, Germany E. CHATAGNY, S. FARRON, D. SPRECHER*, F. ASSI Federal Institute of Metrology (METAS), Lindenweg 50, 3003 Bern-Wabern, Switzerland P. ROSENKRANZ, B. SAHLENDER Federal Office of Metrology and Surveying (BEV), Arltgasse 35, 1160 Vienna, Austria 5

* ORCID numbers of certain authors (https://orcid.org): Robert Wynands: 0000-0002-4518-9703 Daniel Sprecher: 0000-0003-2739-6431

6 the comparison with BEV, a sensor pair with a 5 m separation was chosen, so that here the PTB uncertainty on the A2 motorway site is correspondingly larger than on the rural site or on the A39 motorway site.

The uncertainty of the PTB fixed installations has been formally evaluated according to the GUM rules [10, 11]. It is inversely proportional to the distance between the two sensors and roughly proportional to speed. For the section length of 6 m an uncertainty of 0.056 m/s (0.20 km/h) has been determined for a speed of 30 m/s (108 km/h) (coverage factor k = 2). For a section length of 5 m, the uncertainty increases to 0.068 m/s (0.24 km/h). The systems have been validated against a high-performance GNSS/inertial-sensor combination installed in a PTB test vehicle that was repeatedly driven across the sensor fields with speeds of up to 280 km/h [11].

### 2.2 The METAS mobile reference system

For the comparison the METAS mobile reference called “ESO 4” was used. It is a commercial device of the type “ES 7.0” manufactured by eso GmbH (now Kistler Instrumente AG). It was used as delivered by the manufacturer, without any modifications, and its velocity output values were used directly. The device consists of three differential-illumination sensors separated by 25 cm each and aligned at 90° to the nominal driving direction. The sensor outputs are crossseparated by 6 m from each other (see Fig. 1). When the tyres on one axle of a passing car apply pressure on a sensor, an electrical signal is generated. When this signal passes a threshold a time stamp is registered. A passing car triggers the sensors in sequence. From the time difference between successive events for the same axle of the car its velocity can be computed. Using the four sensors one can generate six velocity measurements for each axle of a passing car, which gives an indication of whether the speed of the car was constant during its passage across the sensor field. However, in the measurements reported here, only the two innermost sensors were used for the detection of speed, i.e. a measurement base of length 6 m, because this gives the highest possible spatial overlap over the measurement regions of the METAS and BEV mobile devices.

In principle, the system is capable of eliminating those measurements where the vehicle accelerated strongly, as indicated by adjacent pairs of sensors giving different velocities. However, for the measurements discussed here, no such automatic discrimination was applied because the METAS and BEV devices were set up in the center between the innermost sensors so that any velocity changes during the measurement show up in a very similar way for all the devices.

On the new A2 motorway site the system is similar, but contains more than 20 sensors (some piezoelectric, some fiber-optic) distributed over the three lanes, with mutual separations ranging from 0.5 m to 45 m, so that for each commercial speed-enforcement device a suitable reference sensor separation can be chosen. For Figure 1: Setup of a stationary PTB reference facility for the measurement of road vehicle speed (not to scale). In each of two lanes a set of four piezoelectric sensors is mounted flush with the road surface, with a nominal spacing of 6 m between the sensors within each group of four. Ampl. A/D PC 6 m

![](../figures/fig-p007-01.png)

7 differential-illumination sensors and a laser distance measuring unit. As in the “ESO 4” device used by METAS, three of the five optical sensors are aligned in parallel and are used for the speed determination while the other two determine the distance between the vehicle and the sensor unit, i.e. they facilitate a discrimination between the lanes. The laser supports the triggering of the measurement, the distance determination, and the cancellation of measurements in unclear situations.

The mobile reference device was calibrated at BEV’s fixed reference installation, based on piezoelectric sensors buried in the road surface, by placing it in the emergency stopping lane next to the central piezo sensor in lane 1 (Fig. 2). For each lane, two velocity measurement values are obtained: from the first and second sensors, and from the second and third sensors. Calibration is obtained by comparing the velocity of passing vehicles as measured by both devices.

The uncertainty us of the distance s of the piezo sensors of the stationary reference installation is estimated as us = 0.0620 %, the timing uncertainty is ut = 0.0014 %. During calibration of the mobile reference device the type A uncertainty [10] sr of the difference between v12 and v23 is sr = 0.0250 %.

The mean offset of the mobile device from the stationary device was not corrected, which results in a contribution of ucorr = 0.0358 % to the measurement uncertainty. During the calibration of the mobile reference device the type A uncertainty s of the difference of the velocity values measured by the correlated with respect to time to determine the speed of vehicles passing in front of the device. Two more sensors, aligned at 89.6° and 90.4°, serve to determine the distance of the vehicle to the sensor unit, thus allowing discrimination between lanes.

The mobile reference is subject to a yearly measurement comparison with the METAS stationary reference installation. For details about the METAS piezo-based stationary reference installation, we refer to [12]. Each comparison includes about 400 measurements of vehicles with speeds in the range from 75 km/h to 135 km/h. In the five measurement comparisons carried out since August 2016, the mean differences were in the range from −0.09 % to 0.05 % and the standard deviations were in the range from 0.13 % to 0.24 %.

A complete evaluation of the measurement uncertainty is not available. For the comparison described here, the following expanded uncertainty (k = 2) was estimated: .

### 2.3 The BEV mobile reference system

The BEV mobile reference system is a commercial ES 8.0 device manufactured by eso GmbH (now Kistler Instrumente AG). It consists of a sensing unit with five Figure 2: Sketch of the BEV stationary reference installation on a motorway near Vienna

![](../figures/fig-p008-01.png)

8 vehicles separately when they pass the sensor at the same time, unlike the PTB fixed sensors.

Data processing was carried out offline and separately for each of the mobile devices in combination with the PTB stationary device. In a first step, an automated routine matched the data records of the PTB device with that of the respective METAS or BEV device, based on the time stamps that each device stored together with the velocity data. In dense traffic, and particularly in multi-lane traffic, it can happen that the automated routine cannot decide which of two successive vehicles should be matched to the time stamp of the other device. The matching routine indicates such a possible mismatch by flagging the respective measurement. These cases are then examined manually by checking the video recording of the traffic scene. Only the correctly matched pair is retained.

In the next step, for each matched pair of speed data the difference of the measured velocities is computed. The series of velocity differences of a measurement run is examined for obvious outliers, defined as a velocity difference exceeding the expanded uncertainty in section 2.4. For each of those outlier cases, the video recording is examined. The data point is excluded from further analysis when one of the following conditions is true:

the devices have measured vehicles in different lanes; two vehicles in the same lane are present at the same time in the space between the two innermost sensors of the PTB device;

a vehicle changes lane while within the PTB measurement section. We are aware that in principle one should check every pair of velocities for the presence of one of these annulment criteria, to exclude data points where an accidental cancellation of error conditions leads to a velocity difference that is too small to be noticed as an outlier. However, this check was not performed because of the huge effort this would require for thousands of vehicle passes, given that the calculation of the average velocity difference would not be affected much by such a rare and hypothetical event.

### 2.6 Results

Table 1 and Figure 3 present the key data of the various data runs. The terms “near” and “far” refer to the lane of interest. On the rural road, speeds and traffic composition are in principle the same in both lanes whereas on the motorway sites the “far” lane is the fast lane (lane 2 on the A39 and lane 3 on the A2) and the near lane is used mostly by heavy goods vehicles.

stationary and the mobile device was s = 0.2465 %. This results in a total calibration uncertainty uBEV of the mobile reference device of uBEV = 0.2580 %. The expanded uncertainty is UBEV = 2 ⋅ uBEV = 0.52 %.

This measurement uncertainty was determined using speeds greater than 80 km/h. In analogy to the two regimes defined for the permissible validation errors of speed measuring devices [13] this results in the following (conservative) estimate for the expanded uncertainty (k = 2) of the mobile reference device, rounded up to the next 0.1 km/h:

.

### 2.4 Uncertainty of the comparison measurements

In the measurement comparisons described here, the uncertainties of the two devices that are compared are considered to be statistically independent, giving a combined expanded uncertainty (k = 2) of for the PTB-BEV comparison, and similarly for the PTB-METAS comparison.

In the experimental results, it is therefore to be expected that about 5 % of all values fall outside the limits of the combined k = 2 uncertainty.

### 2.5 Comparison measurements

The measurements were performed in two sets of two measurement days each. In May 2017 the METAS ES4 device was set up at PTB’s rural road site and the next day at PTB’s A39 site.

In November 2019 the BEV ES 8.0 device was set up at the rural road site and the next day at the new A2 site. Each time, the mobile device was placed on the grassy shoulder of the road, facing perpendicularly to the travel direction. Data was recorded for a period of 1–2 hours each, with both devices recording their own data.

Each system aimed to measure the speed of each car passing in the targeted lane within the normal flow of public traffic. No discrimination was made in the data with regard to vehicle type. Not all vehicles could be measured by all the systems. For instance, while the two mobile systems can measure the velocity of cars in either of the two lanes, they cannot measure both

9 Table 1: Results of the comparisons Data run METAS @ rural near METAS @ rural far METAS @ A39 near METAS @ A39 far BEV @ rural near BEV @ rural far BEV @ A2 near BEV @ A2 far No. of vehicles 1316 571 1577 1189 756 814 1178 1119 vmin / (km/h) 27 24 52 65 26 21 51 86 vmax / (km/h) 88 88 187 232 104 88 132 191 mean of differences / (km/h) 0.019 –0.027 0.107 0.086 0.015 –0.049 –0.015 –0.003 standard deviation of differences / (km/h) 0.16 0.18 0.23 0.36 0.14 0.17 0.16 0.32 minimum deviation / (km/h) –0.83 –1.47 –1.47 –1.45 –0.71 –0.69 –0.80 –1.25 maximum deviation / (km/h) 1.09 0.90 1.07 1.36 0.73 0.73 0.80 1.58 combined uncertainty range / (km/h) 0.70 to 0.72 0.70 to 0.72 0.70 to 1.37 0.71 to 1.70 0.60 to 0.66 0.60 to 0.62 0.61 to 0.85 0.63 to 1.24 Fraction outside combined uncertainty 0.2 % 0.5 % 1.0 % 2.0 % 0.4 % 1.2 % 0.4 % 1.7 % Gcrit 4.11 3.90 4.15 4.08 3.97 3.99 4.08 4.07 max(|G|) 3.04 2.73 3.63 3.95 2.36 2.55 2.57 3.93 In each case, the mean value of the velocity differences Dv is negligibly small compared to the combined measurement uncertainty. The fraction of values outside the interval of the combined uncertainty, however, is substantially smaller than 5 %.

In a second step, it was examined whether the data is compatible with the assumption of a Gaussian distribution of the Dv and whether there are statistical outliers.

The test statistics according to Grubbs [14, 15] were used. The value G(Dv) is calculated as .

Its absolute value must not exceed the critical value, as determined from a t distribution. Otherwise, a statistical outlier is identified. In the 8520 measurements, no such statistical outlier was found.

10

[3] M. Koonstra, D. Lynam, G. Nilsson, P. Noordzij, H.-E. Petterson, F. Wegman, and P. Wouters, SUNflower: A comparative study of the development of road safety in Sweden, the United Kingdom, and the Netherlands (Technical Report, SWOV Institute for Road Safety Research, The Netherlands, TRL Transport Research Laboratory, United Kingdom, VTI National Road Transport Research Institute, Sweden, 2002).

[4] W. G. Rozendal, Traffic supervision in the Netherlands (15. EVU-Jahrestagung, Dresden, Bureau Verkeershandhaving Openbaar Ministerie, Soesterberg (NL), 2006).

[5] R. Elvik, A. Høye, T. Vaa, and M. Sørensen, The Handbook of road safety measures (Second Edition, Emerald Group Publishing Limited, 2009).

[6] Organization for Economic Co-Operation and Development (OECD), Speed Management (OECD Publishing, 2006).

[7] Bericht der Bundesregierung über Maßnahmen auf dem Gebiet der Unfallverhütung im Straßenverkehr 2018 und 2019 (Unfallverhütungsbericht Straßenverkehr 2018/2019) (Unterrichtung durch die Bundesregierung, Drucksache 19/26135, 2021).

## 3 Conclusion

At all measurement sites and for all devices a very good agreement of the measured vehicle speeds was found.

The results therefore cross-validated the stationary and mobile reference installations and devices for road vehicle speed in the national metrology institutes of Germany, Austria, and Switzerland (D-A-CH).

## 4 Acknowledgement

The PTB authors wish to express their thanks to A. Borchers for experimental assistance with the A39 measurements. -

## 5 References

[1] World Health Organization, Global Status Report on Road Safety 2018 (Geneva: World Health Organization, 2018).

[2] OECD International Transport Forum, Road Safety Annual Report 2020 (OECD/ITF 2020).

Figure 3: Box plot of the eight data runs, in the same order as the columns of Table 1. The lower and upper edges of the box correspond to the lower and upper quartiles, the horizontal bar in the box is the median, and the small and large circles are the close (&lt; 3 times the inter-quartile range) and far outliers.

−2 −1 0 1 2 Data run V elo city differe n c e s / (k m/h)

![](../figures/fig-p011-01.png)

11

[13] Verordnung des Bundesamtes für Eich- und Vermessungswesen über Eichvorschriften für Verkehrsgeschwindigkeitsmessgeräte, Amtsblatt für das Eichwesen 2014/4, 2-12, BEV - Bundesamt für Eich- und Vermessungswesen, https://www.metrologie.at/wpcontent/uploads/downloads/amtsblatt/amtsblattfuerdaseichwesen_2014_4.pdf.

[14] Frank E. Grubbs (1969) Procedures for Detecting Outlying Observations in Samples, Technometrics 11:1, 1-21.

[15] ISO 5725-2:2019, Accuracy (trueness and precision) of measurement methods and results — Part 2: Basic method for the determination of repeatability and reproducibility of a standard measurement method.

[8] International Organization of Legal Metrology (OIML), OIML R 91:1990 Radar equipment for the measurement of the speed of vehicles.

[9] Bundesamt für Eich- und Vermessungswesen, Leistungsbericht 2011, p. 47-48 (BEV, 2011).

[10] Joint Committee on Guides in Metrology (JCGM), Evaluation of measurement data — Guide to the expression of uncertainty in measurement (JCGM 100:2008) (JCGM, 2008).

[11] R. Wynands, J. Kupper, A. Borchers, W. Siemann, T. Beckmann, and F. Märtens, Metrologia 57, 025012 (2020), https://doi.org/10.1088/1681- 7575/ab73b2.

[12] D. Sprecher, E. Chatagny, S. Farron, and F. Assi, “Validation of the METAS reference speed meter using a GPS-based speed sensor”.
