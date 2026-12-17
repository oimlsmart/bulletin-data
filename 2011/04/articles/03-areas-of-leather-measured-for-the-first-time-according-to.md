---
pubid: OIML Bulletin 2011-04-03
issue: 2011/04
seq: 3
title: Areas of leather measured for the first time according to OIML R 136 - Rudolf
  Mascherek, Ingo Lohse, Frank Püschel, Michael Krystek, and Jürgen Hirsch
authors: []
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 13
  to: 16
pdf_pages:
  from: 14
  to: 17
figures:
- file: figures/fig-p014-01.png
  page: 14
  bbox:
  - 215.0
  - 1601.0
  - 1762.0
  - 2494.0
  width_px: 1289
  height_px: 744
- file: figures/fig-p015-01.png
  page: 15
  bbox:
  - 492.0
  - 337.0
  - 1678.0
  - 968.0
  width_px: 988
  height_px: 526
- file: figures/fig-p015-02.png
  page: 15
  bbox:
  - 606.0
  - 1111.0
  - 1547.0
  - 1607.0
  width_px: 784
  height_px: 413
- file: figures/fig-p015-03.png
  page: 15
  bbox:
  - 543.0
  - 1756.0
  - 1631.0
  - 2507.0
  width_px: 907
  height_px: 626
- file: figures/fig-p017-01.png
  page: 17
  bbox:
  - 575.0
  - 336.0
  - 1646.0
  - 906.0
  width_px: 893
  height_px: 475
source_pdf: oiml_bulletin_oct_2011.pdf
series_continuation: false
---

# Areas of leather measured for the first time according to OIML R 136 - Rudolf Mascherek, Ingo Lohse, Frank Püschel, Michael Krystek, and Jürgen Hirsch

## Introduction

OIML R 136 [1] describes in detail the technical requirements for area measuring machines for the independent measurement of leather. Because leathers mainly comprise irregularly shaped areas, the technical and mathematical requirements for the exact determination of the area are very stringent. In addition, two types of leather are distinguished in the OIML Recommendation: hard and soft leather. Within the scope of the recommended tests, both leather types are to be tested at different ambient conditions, which partially deviates greatly from the conditions that usually prevail in test laboratories.

Detailed procedure The Society for the Promotion of Applied Computer Science (Gesellschaft für angewandte Informatik (GFaI)) has presented to the Physikalisch-Technische Bundesanstalt (PTB) an area measuring machine for leather which aims to meet these high requirements.

The machine of the type LQScan 1809 (see Fig. 1) allows areas of up to 162 dm² and material thicknesses of up to 5 mm to be measured, the leather type being of no importance for fully automated measurements.

The type LQScan 1809 leather measuring machine presented is scaleable, i.e. it is possible to use multiples of the system width (450 mm in this case). The model tested at the PTB contains two basic modules, allowing leather to be measured up to a width of 900 mm. The length of the area to be determined amounts to a maximum of 1800 mm. The leather measuring machine is based on a system composed of a transmitted light unit and cameras having a resolution of 1280 × 1024 pixels. With the transmitted light procedure, the contour of the leather is determined without contact, and the area is determined from the measurement values by means of special evaluation software (see Fig. 2). Up to 16 cameras detect the contour points of the leathers in the respective observation area. This technique allows leather types of any color with a translucence below 10 % in the spectrum of visible light to be measured. LEATHER MEASUREMENT Areas of leather measured for the first time according to OIML R 136 RUDOLF MASCHEREK, INGO LOHSE, FRANK PÜSCHEL, MICHAEL KRYSTEK, AND JÜRGEN HIRSCH, PTB, Germany 13 Fig. 1 Design of the area measuring machine, type LQScan 1809 Cameras Speed measurement Laserscanner Laserscanner Control Frequency Converter Printer Touchscreen Transmitted Light Conveyor PC

![](../figures/fig-p014-01.png)

14 Fig. 2 Schematic view of the measurement principle Fig. 3 Photo of the test object used “leather07”

Fig. 4 x-y coordinates of the reference leather area “leather07”

![](../figures/fig-p015-01.png)

![](../figures/fig-p015-02.png)

![](../figures/fig-p015-03.png)

15 reach the measurement uncertainties which are typical of CMMs in the micrometer or submicrometer range also for material measures of leather, parts of the CMM as well as the measuring strategy were adapted especially to the requirements.

In the second step, the x-y coordinates determined as above had to be evaluated by the coordinate measuring machine in such a way that an area could be calculated from these measurement values by integration.

For that purpose, all the x-y coordinates of the measured points were first classified according to the specification to form a closed circumference of the test body, based on the x-y coordinates (see Fig. 4).

The area was then calculated using the mathematical procedure “numerical calculation of the area of plane, closed contours” [2]. In addition, an in-house developed software evaluation (see Fig. 5) allowed the measurement uncertainty for the area to be determined in accordance with the GUM [3]. This uncertainty is mainly composed of the following contributions:

i) measurement uncertainty of the x-y coordinates furnished by the coordinate measuring machine, ii) measurement uncertainty due to the application of the evaluation algorithm.

The measurement uncertainties calculated for the 12 leather reference areas were each time below 0.15 dm². Thus, the essential part for the evaluation of the process capability of this test procedure in accordance with OIML R 136 was complied with.

To calculate the equations for the calculation of the respective area and its measurement uncertainty from the coordinates of the measured points and their measurement uncertainty, the following algorithm was implemented in C programming language [2] (see Fig. 5).

The call of the C routine in the main program is done by polyarea(n, x, y, &area, &unc), n being the number of data points whose x- or y- coordinates have to be transferred in the two arrays x and y. In addition, the uncertainty of the data points must be transferred in unc. After the calculation, the area and its uncertainty are available in area and unc (the contents of unc is overwritten by the C routine).

The first measurements of the 12 leather areas (see also Fig. 3) were carried out at a room temperature of 20 °C and a relative air humidity of 35 %. According to R 136, measurements must, however, be carried out at temperatures and humidities which deviate by far from the so-called standard conditions (20 °C and 50 % relative air humidity). This requirement made it necessary to check both the reference leather areas and the leather measuring machine in climatically adjustable environments. To meet this requirement, measurements were carried out in a suitable and sufficiently A system consisting of a camera, a laser curtain and a thickness measuring unit determines the thickness of the object to be measured.

To test a machine for measuring the areas of leather within the scope of R 136, high demands had to be made on the quality of the reference areas to determine them exactly by means of independent procedures. To meet these challenges, some processes in the field of metrology and software application had to be newly developed.

To determine as exact reference values as possible, in the first step the x-y coordinates (see Fig. 4) on the circumferences of the leather areas which clearly differ in their type, color, size and thickness, were measured (see also Fig. 3). The measurements were carried out under laboratory conditions (approx. 20 °C, 40 % relative air humidity) on a coordinate measuring machine (CMM) with optical probing. To approximately Fig. 5 Algorithm implemented in C programming language

16 leather types made in OIML R 136-1 does not exert any influence on the result and that the error limit of ± 1 % required according to R 136 is clearly understepped. Another metrological property is the thickness measurement of the leather areas, which R 136 does not cover. In addition, the high-resolution optics and the special evaluation software allow defects to be detected and localized - an important auxiliary means for quality assurance and the optimal cut-out of exclusive materials. Discussions and, possibly, additional tests on the basis of these additional properties, are needed by industrial companies.

## Acknowledgement

The authors wish to thank Mr. Olaf Heuer and Mr.

Holger Zimmermann for performing the measurements.

## References

[1] OIML R 136-1: 2004 Instruments for measuring the areas of leathers

[2] Krystek, M.: Numerische Berechnung des Flächeninhaltes ebener geschlossener Flächen.

tm - Technisches Messen 78 (2011) 2 / DOI 10.1524/teme. 2011.0059, Oldenbourg Wissenschaftsverlag

[3] Leitfaden zur Angabe der Unsicherheit beim Messen

- Deutsche Übersetzung des “Guide to the Expression of Uncertainty in Measurement”, Beuth Verlag, Berlin (1995) dimensioned climatic chamber. This allowed well reproducible climatic conditions to be achieved with an air relative humidity between 28 % and 80 % and air temperatures from 5 °C to 40 °C.

R 136 also provides tests for measurements carried out under the influence of extraneous light and under the influence of electromagnetic disturbances (EMC test). These measurements were carried out with the leather test objects at standard conditions (20 °C and 35 % air relative humidity).

A visualization of the measurement results for three different sized leather areas is to be used as an example of the evaluation of the OIML Recommendation (see Fig. 6): The chronological representation of the measurements performed shows a direct dependence of the area change on the total leather area. As expected, the large leather areas 07 and 10 showed the largest changes at the extreme conditions of temperature and relative humidity. The largest deviations were detected in the first third (measurements 0 to 120, temperature range 5 °C to 40 °C) and in the third third (measurements 195 to 285, temperature 40 °C and relative humidity 80 %). This influence also applies to leather area 05, where the area changes are, however, hardly measurable due to the small area.

## Conclusions

The type LQScan 1809 area measuring machine meets the specified technical requirements. The test procedures selected and this technical measurement principle allow both soft and hard leather to be measured in such a way that the differentiation of the Fig. 6 Deviation from the nominal value in the case of three representative test objects

![](../figures/fig-p017-01.png)
