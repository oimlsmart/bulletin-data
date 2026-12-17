---
pubid: OIML Bulletin 2018-04-03
issue: 2018/04
seq: 2
title: key stage of their proficiency testing
authors:
- Oleksandr Samoylenko and Volodymyr Zaets
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 4
  to: 11
pdf_pages:
  from: 6
  to: 13
figures:
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 537.0
  - 732.0
  - 919.0
  - 881.0
  width_px: 319
  height_px: 124
- file: figures/fig-p009-01.png
  page: 9
  bbox:
  - 80.0
  - 100.0
  - 462.0
  - 248.0
  width_px: 318
  height_px: 124
- file: figures/fig-p009-02.png
  page: 9
  bbox:
  - 489.0
  - 721.0
  - 871.0
  - 871.0
  width_px: 319
  height_px: 125
source_pdf: oiml_bulletin_october_2018.pdf
series_continuation: false
---

# Interlaboratory comparisons of tank capacity calculated by laboratories’ own software – key stage of their proficiency testing

**Oleksandr Samoylenko and Volodymyr Zaets**, Ukrmetrteststandard, Ukraine

## 1 Introduction

The problem of increasing the accuracy in the determination of the geometric parameters and interval capacity of vertical and horizontal cylindrical and spherical tanks and barge tanks during their verification or calibration while also increasing labor productivity, can be solved by applying modern laser scanning devices, as well as by improving methods and algorithms used for processing the measurement results.

Within a few minutes, a laser scanner measures the coordinates of several tens of millions of points on all directly visible surfaces with an uncertainty of 1 to 3 mm. It would seem, at first, that with the appearance of such devices, the problem of performing a quick and accurate determination of the capacity of tanks was solved, but our experience shows that there are many other problems associated with the correct processing of scan results.

Processing the results of tank scanning is a complex and laborious process that requires knowledge, experience and patience. Often, an individual approach to processing the results of a specific tank scan is required. There is no universal computer program for processing all occurring cases for all types of tanks. In other words, there is no program that can read the file with the coordinates and, with one or two keystrokes on a computer, produce the desired result and send a calibration table to a printer, and at the same time, have the interval capacity of the tank in the calibration table meeting all the necessary requirements for its uncertainty.

If the direct scanner measurement errors are not taken into account, then the main reasons for the appearance of significant systematic errors in calculating the capacity of tanks are:

- methodological inaccuracies of measurements made during scanning, for example the introduced error of binding the scan results to the point relative to which the liquid level in the tank is measured;
- imperfection of the software used for the preliminary preparation of the file of coordinates necessary for the calculation of the capacity of the tank;
- methodological inaccuracies made in the preliminary preparation of the file of coordinates used for the calculation of capacity;
- errors introduced by the program or its relevant part when calculating the capacity of the tank as a geometric figure, including the accumulation of rounding errors;
- errors introduced by the program or its relevant part when calculating corrections to the capacity of the tank, for example, when correcting the capacity to standard conditions;
- correct understanding and performance of measurement procedures by the personnel, preliminary processing of measurement results and capacity calculations.

The problem faced by laboratories in identifying the sources of the listed systematic errors can be solved if a permanent interlaboratory comparison of the capacity of tanks calculated by the laboratory’s own software is established. This will contribute to the establishment of mutual understanding between laboratories, to ongoing work on the analysis of measurement methods, the preliminary preparation of scan data for calculating capacity and outliers (3.5) [19], and detection of systematic errors in the capacity calculations.

It is problematic (although, in the future, it is possible) to organize the scanning of the same tank by different laboratories. It can be proposed to different laboratories to perform the capacity calculations for the same tank, the scanning and pre-processing of which was done by one organization.

In the authors’ opinion, the existing certification procedures required in [10, 11] or the certification of software used for calculating the capacity of tanks are not effective. In their view, these procedures are carried out based on some formal requirements within the limits allowed for this work, financial resources and time.

The authors of this publication, who have twenty years of experience in tank calibration, in the development of methodological documents [12–16] and the compilation of computer programs [1] in this area, believe that the improvement of measurement

procedures, pre-processing and capacity calculations is the daily hard work of each calibration laboratory. Interlaboratory comparisons of tank capacities calculated by their own software should help them in this.

## 2 Analysis of sources

Interstate standards GOST 8.570 [10] and GOST 8.346 [11] are very outdated in terms of verification by the geometric method, since they do not provide for the use of any modern high-performance instruments – scanners and electronic tachymeters. Also, mainly primitive manual methods for processing the results of geometric measurements are set there. The volumetric method of measuring the capacity is described in these standards quite fully and was used for programming calculations [1].

OIML R 71 [6] does not contain requirements for methods of calculating the capacity of tanks or for software used for this purpose. With regard to tank calibration, it refers to ISO 7507 [7, 8] and ISO 12917 [9], which provide for the use of the electron-optical measurement method.

However, the measurement schemes described in these standards are not in line with the capabilities of modern scanning devices. In reference to methods for calculating capacity, these standards are limited only to general guidelines. The methods of calculating the tank’s capacity by the point coordinates on the tank’s surface are absent in these standards. Some important corrections to the capacity are introduced and they are described in detail. The evaluation of uncertainty of the calculated capacity is not conclusive in these standards.

The method for the application of modern laser scanners, scanning and conventional electronic tachymeters (total stations) is described fully in Interstate Standards [12, 13, 14] developed by the authors of this publication on the basis of national standards of Ukraine and implemented in Azerbaijan, Armenia, Belarus, Kazakhstan, Kyrgyzstan and Uzbekistan.

From the point of view of the theory of the least squares method (LSM), strict formulas for the joint estimation of the geometric parameters of a tank using the coordinates of points on its surface are only described in [12, 13, 14]. For example, the average radius, degree and direction of inclination, the radial deviations of the real surface of the tank from the approximation (see section 7), etc. A rigorous estimation of the uncertainty of the geometric parameters of the tank and its interval capacities in accordance with the LSM has also been developed. The main ideas embodied in [12, 13, 14] are also presented in [15, 16].

## 3 Devices for scanning

Currently, laser scanners are produced by most leading manufacturers of geodetic instruments, such as Leica, Trimble, Topcon and FARO (the first three companies also produce scanning tachymeters). High speed laser scanners (from 10 000 to 1 million points per second) in automatic mode measure horizontal, vertical angles and distances to any visible point of the tank in non-reflective (non-contact) mode, and tachymeters – with a speed from 1 to 1000 per second.

According to the measurement results, the coordinates of the points on the surface with an uncertainty of 1 to 3 mm are immediately calculated and entered into a file in the device’s memory. At the same time, the systematic component of the error of length measurements should not exceed 0.1 to 0.5 mm for small tanks and 0.5 to 1 mm for large ones.

The systematic component of the error of length measurements and other systematic errors of measurements by scanners and tachymeters is subject to detailed metrological studies during the calibration of the devices. Measurements can be performed at a wide range of temperatures and in strong winds with modern scanning devices, and with some types of instruments, even in the rain.

The scanner scans everything that is around within its line of sight except for a small “dead” zone under the device, and when working “upside down”, above the device.

According to the results of scanning from one point where the device was installed, the coordinates of the points on the surface of the objects form a scan (see Fig. 1). Several scans can be “assembled” (“stitched”) into one, unprepared for capacity calculations, not corrected by corrections of the 3D model of the tank (see Fig. 2). The 3D model is created by the software bundled with the scanner.

If the tank was scanned from one point, then the scan is the unprepared and uncorrected 3D model. Thus, a 3D model of a tank is a file of spatial coordinates on its

![](../figures/fig-p008-01.png)

**Fig. 1** Visualization of a tank scan

![](../figures/fig-p009-01.png)

**Fig. 2** Visualization of an unprepared 3D model of a horizontal tank from 11 million points

surface accessible to visualization and editing by special software, as well as other calculations, such as approximation, triangulation or capacity calculation.

## 4 General description and purpose of interlaboratory comparisons

Software interlaboratory comparisons aim to verify the qualifications of participants when performing calculations of interval tank capacities with their own software according to the results of measurements by laser scanners and tachymeters during tank calibration in accordance with the requirements of ISO/IEC 17025 [18].

Interlaboratory comparisons should be carried out in accordance with the requirements of EA-2/14 M: 2008 [17], ISO/IEC 17043:2010 [19], and the processing of the results of comparisons should be carried out taking into account ISO 13528:2005 [20].

Given the specificity of interlaboratory comparisons of the results of calculations by software, this experience can also help clarify the provisions of standards [17], [19] and [20] regarding the results of calculations by software.

The purpose of interlaboratory comparisons is to increase the confidence of the subjects of commercial, tax and accounting operations to the results of measurements of the volume of liquids with the help of measuring tanks. A full description of the tasks of proficiency testing is given in ISO/IEC 17043:2010 [19]. The goal is achieved by increasing the reliability and accuracy of determining the capacity of tanks by finding and correcting by the laboratories of their mistakes and systematic errors according to the results of interlaboratory comparisons.

Successful participation in interlaboratory comparisons should be the basis for the relevant authorities (Accreditation Bodies (3.2) [17]) of the participating countries to make a positive decision regarding the accreditation of laboratories (organizations) in the scope of tank verification or calibration.

## 5 Preparation of a 3D model of a tank to calculate its capacity

### 5.1 Unprepared 3D model

The unprepared 3D model is called so because the points with coordinates are not only on the surface of the tank, but also on other surfaces, for example, on internal parts and structures (see Fig. 2). In addition, for a number of reasons, false points can be formed in the scan space (for example, points resulting from the reflection of a laser beam from wet surfaces and water). These points do not belong to any surfaces at all. Such a 3D model is often called a “point cloud” by specialists.

The “point cloud” is unsuitable for calculating the capacity of the tank by the corresponding software. Therefore, a 3D model of the tank is being prepared to calculate its capacity using the software bundled with the scanner or other software designed for this. The “point cloud” turns into a prepared 3D model.

### 5.2 Prepared 3D model

The prepared 3D model (see Fig. 3) can be obtained by performing, for example, the following procedures:

- the 3D model turns over if the scan was performed “head down” by the scanner;
- the zero of the Z axis (XY plane) is combined with the point from which the calibration table starts (dip-point is combined with reference point);

![](../figures/fig-p009-02.png)

**Fig. 3** Visualization of a prepared 3D model of a horizontal tank of 50 000 points

- the coincidence of the Z axis with the plumb line is verified;
- the geometrical dimensions of the internal parts, structures and equipment of the 3D model are measured on a scan, their absolute height is measured relative to the dip-point (point on the dip-plate which the dip-weight touches) for the introduction of appropriate corrections;
- the triangulation method is used (see section 7); all the points that do not belong to the tank walls (points on internal parts, structures and equipment, as well as false points) are removed from the 3D model;
- points on the sections of the tank walls that are not covered with points during scanning are artificially generated, as they were “in the shadow” of the internal parts and structures;
- the number of points on the walls of the tank is reduced so that they are from 40 000 to 100 000, but that they evenly cover the walls;
- the X axis is oriented in the right direction, if it is necessary for the correct operation of the program for calculating the capacity.

Points with known coordinates in a 3D model prepared in this way (see Fig. 3) form an almost completely closed proficiency test item (3.8) [19], ready to calculate its capacity. At the first stage, the participant in the comparison calculates the capacity of the tank, without changing anything in the coordinate file and without entering any corrections. When the participant successfully passes this proficiency testing round (3.10) [19] of comparisons of the capacity from the 3D model prepared by the provider, it will be possible to move to a more complex stage when the participant prepares the 3D model himself using the scans made by the proficiency testing provider (3.9) [19].

## 6 Uncorrected and corrected tank capacity

To ensure the necessary uncertainty when calculating the capacity of a tank during its operation, it is necessary to make corrections during the calibration – different corrections for different types of tanks.

However, calculating the capacity of tanks without entering corrections is also not a simple computational task. To verify the correctness of the calculations with and without corrections, two types of comparisons are introduced for the same tanks when calculated:

- **uncorrected** tank capacity (without corrections), which has already been mentioned in section 5;
- **corrected** tank capacity (with corrections).

At the first stage, the laboratories will be recommended to make comparisons of the uncorrected tank capacity, and then to calculate the corrected capacity for a similar tank. The calculation of the uncorrected capacity does not require any additional information and, accordingly, no calibration protocol.

The file to calculate the capacity by the participant’s software must be fully prepared by the provider. When calculating the corrected capacity, the participant is given a calibration protocol with the additional information necessary for the calculation of certain corrections.

The main corrections include corrections for:

- the relief of the real wall of the tank relative to the approximating surface;
- the hydrostatic pressure of the liquid on the walls or the pressure inside the tank for liquefied gas;
- the temperature of the walls of the tank during measurements;
- the presence of internal parts and structures (“deadwood”);
- the volume of liquid displaced by the floating cover or floating roof for vertical tanks;
- the volume of the lower part of the tank (volume of the bottom).

There is no need to distinguish the measurements taken from the outside or from the inside when calculating the uncorrected capacity. The calculation of the corrected capacity from the outside is methodologically somewhat different from the calculations of the corrected capacity from the inside. For example, it is necessary to enter the appropriate correction for the thickness of the tank wall and the thickness of its coating.

## 7 Strict and non-strict methods for calculating the capacity of tanks

There are only two strict methods for calculating the capacity of tanks, when a large number of points were coordinated by laser scanning on the surface of a tank.

In the authors’ opinion, strict methods can be considered when all the points left in the 3D model as a result of its preliminary preparation are used to mathematically and correctly calculate the capacity. Various software that can be used for preliminary preparation of the 3D model allows various geometric measurements to be made on it, for example, to measure

belt heights or the geometric dimensions of internal parts and structures.

It is also possible to repeatedly measure the diameter of the tank, the slope of its axis and the height of its bottoms using the 3D model and to use them to calculate capacity. But such methods cannot be called strict, since most of the information about the shape and dimensions of the tank will not be used. The uncertainty of the calculation of the capacity based on the results of processing by non-strict methods is poorly evaluated and is unlikely to be satisfactory.

The first strict method mentioned above is the **approximation** method by the least squares method, when according to the coordinates of all the points on the surface the geometric parameters of the tank – the average radius of the cylindrical part [13, 14, 15] or spheres [12, 16], heights of elliptical, conical and other similar bottoms, axle tilts – are calculated. The radial deviations of the real surface of the tank with respect to the approximation are also calculated. The geometrical parameters of the tank are used to calculate the capacity of the tank below this horizontal plane. Corrections for the relief according to calculated radial deviations are entered into this capacity.

The second strict method is the **triangulation** method, when triangles are constructed using a special algorithm using points on the surface of the tank. These triangles are intersected by horizontal planes. A closed polygon, the area of which is calculated by known formulas, is built according to the coordinates of points at the places of intersection. The capacity is calculated from the areas of two polygons and the increment of height between the planes.

Both strict methods have their advantages and disadvantages. So, the approximation method does not require uniform coverage by the points of the whole surface, there just has to be quite a lot of points. Some surfaces may not be covered with points at all. However, this method is not applicable for tanks of arbitrary geometry, for example, barge tanks.

The triangulation method allows the calculation of the capacity of tanks of any arbitrary shape, but the points on the surface of the tank must be located fairly evenly, otherwise the program will not connect them with the triangles. It is impossible to calculate the capacity of the tank with the “holes”. It is necessary to generate the points in the “holes” using a special program, which increases the uncertainty of the calculation of the capacity.

The advantages and disadvantages of these methods are not limited to those mentioned above, however, they have clear advantages over non-strict methods. Theoretically, the capacity of the same tank for which the same 3D model is used, processed by different programs based on strict methods, should coincide. However, in practice this is not the case.

## 8 Preliminary results of comparisons of tank capacity calculated by different software

As an example, tanks with a nominal capacity of 400 m³, 1000 m³, 3000 m³ were selected for comparisons of the capacity of vertical cylindrical tanks calculated by different programs. The scan results were fully prepared for processing by the authors of the article, as described in section 5. The corrections described in section 6 were not entered.

The following computer programs were used in the comparative tests:

- Vessel Graduation System “VGS” [1];
- Professionals for Tanks Calibration “ProTC” [1];
- Geodetic Software Package ARMIG [2];
- 3DReshaper [3] (short name – 3DR);
- Geomagic Wrap [4] (short name – GeoW).

Unfortunately, Trimble Real Works Advanced-Tank Edition [5] software is not publicly available as a demo for review and preliminary tests. Geomagic Wrap is not suitable for calculating calibration tables, but only for calculating the capacity to individual heights. However, it can be used to control the calculation of the capacity.

All of the above programs perform capacity calculations by strict methods, but in VGS, the approximation method is used, and in the rest of the software the triangulation method is used.

Therefore, a special 3D model was prepared for “VGS”. When in the manual mode, the bottom and the roof were removed and only the cylindrical part was left for approximation by the cylinder. Corrections for the relief of the surface of the tank wall were entered, as described in [13] and [15] when calculating the capacity. It was this 3D model that was taken as the basis for comparison.

Tests and comparisons of the new regime of the VGS program were also carried out. The task of this mode is to automatically remove points that do not belong to the approximated surface of the tank.

The result of testing of this mode is given in column 2 of Tables 1, 2 and 3 (see next page). The first value in the column corresponds to calculations with the roof removed in manual mode, and the bottom in automatic mode. The value in brackets corresponds to calculations with the bottom and the roof removed in automatic mode.

Analysis of the results of calculating the capacity of vertical cylindrical tanks, shown in Tables 1, 2 and 3, gives the following results.

### “ProTC” and Geomagic Wrap

The “ProTC” and Geomagic Wrap programs, based on the triangulation method, provide good convergence

**Table 1** Comparison of the uncorrected capacity of the PBC-400 tank calculated by different programs for its prepared 3D model

<table>
  <thead>
    <tr>
      <th rowspan="2">Height, m</th>
      <th colspan="5">Deviations from the basis adopted for comparison, l</th>
    </tr>
    <tr>
      <th>“VGS”</th>
      <th>ProTC</th>
      <th>GeoW</th>
      <th>3DR</th>
      <th>ARMIG</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>0 (0)</td>
      <td>1</td>
      <td>1</td>
      <td>7</td>
      <td>-85</td>
    </tr>
    <tr>
      <td>0.27</td>
      <td>–1 (–1)</td>
      <td>–32</td>
      <td>–31</td>
      <td>16</td>
      <td>–176</td>
    </tr>
    <tr>
      <td>1.7</td>
      <td>–16 (–15)</td>
      <td>–43</td>
      <td>–43</td>
      <td>19</td>
      <td>–190</td>
    </tr>
    <tr>
      <td>3.4</td>
      <td>–41 (–41)</td>
      <td>–32</td>
      <td>–31</td>
      <td>30</td>
      <td>–182</td>
    </tr>
    <tr>
      <td>5.1</td>
      <td>–46 (–49)</td>
      <td>–9</td>
      <td>–8</td>
      <td>61</td>
      <td>–166</td>
    </tr>
    <tr>
      <td>6.8</td>
      <td>–57 (–68)</td>
      <td>7</td>
      <td>8</td>
      <td>128</td>
      <td>–152</td>
    </tr>
  </tbody>
</table>

**Table 2** Comparison of the uncorrected capacity of the PBC-1000 tank, calculated by different programs for its prepared 3D model

<table>
  <thead>
    <tr>
      <th rowspan="2">Height, m</th>
      <th colspan="5">Deviations from the basis adopted for comparison, l</th>
    </tr>
    <tr>
      <th>“VGS”</th>
      <th>ProTC</th>
      <th>GeoW</th>
      <th>3DR</th>
      <th>ARMIG</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>0 (0)</td>
      <td>0</td>
      <td>0</td>
      <td>–128</td>
      <td>3808</td>
    </tr>
    <tr>
      <td>0.3</td>
      <td>0 (–2)</td>
      <td>–5</td>
      <td>–3</td>
      <td>–284</td>
      <td>3464</td>
    </tr>
    <tr>
      <td>2.0</td>
      <td>–1 (–5)</td>
      <td>–4</td>
      <td>–3</td>
      <td>–357</td>
      <td>3461</td>
    </tr>
    <tr>
      <td>4.0</td>
      <td>–7 (–14)</td>
      <td>–8</td>
      <td>–6</td>
      <td>–450</td>
      <td>3455</td>
    </tr>
    <tr>
      <td>6.0</td>
      <td>–11 (–26)</td>
      <td>–22</td>
      <td>–20</td>
      <td>–541</td>
      <td>3440</td>
    </tr>
    <tr>
      <td>8.0</td>
      <td>–14 (–34)</td>
      <td>–34</td>
      <td>–33</td>
      <td>–638</td>
      <td>3426</td>
    </tr>
    <tr>
      <td>8.5</td>
      <td>–14 (–36)</td>
      <td>–36</td>
      <td>–35</td>
      <td>–688</td>
      <td>3324</td>
    </tr>
  </tbody>
</table>

**Table 3** Comparison of the uncorrected capacity of the PBC-3000 tank, calculated by different programs for its prepared 3D model

<table>
  <thead>
    <tr>
      <th rowspan="2">Height, m</th>
      <th colspan="5">Deviations from the basis adopted for comparison, l</th>
    </tr>
    <tr>
      <th>“VGS”</th>
      <th>ProTC</th>
      <th>GeoW</th>
      <th>3DR</th>
      <th>ARMIG</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>0 (0)</td>
      <td>1</td>
      <td>0</td>
      <td>133</td>
      <td>9309</td>
    </tr>
    <tr>
      <td>0.3</td>
      <td>0 (0)</td>
      <td>–9</td>
      <td>–4</td>
      <td>437</td>
      <td>14585</td>
    </tr>
    <tr>
      <td>2.5</td>
      <td>–7 (0)</td>
      <td>–46</td>
      <td>–41</td>
      <td>516</td>
      <td>14545</td>
    </tr>
    <tr>
      <td>5.0</td>
      <td>–1 (36)</td>
      <td>–62</td>
      <td>–57</td>
      <td>517</td>
      <td>14525</td>
    </tr>
    <tr>
      <td>7.5</td>
      <td>8 (64)</td>
      <td>–147</td>
      <td>–142</td>
      <td>449</td>
      <td>14438</td>
    </tr>
    <tr>
      <td>10.0</td>
      <td>0 (76)</td>
      <td>–179</td>
      <td>–174</td>
      <td>426</td>
      <td>14403</td>
    </tr>
    <tr>
      <td>11.8</td>
      <td>30 (114)</td>
      <td>–154</td>
      <td>–149</td>
      <td>586</td>
      <td>14423</td>
    </tr>
  </tbody>
</table>

**Table 4** Corrections to the tank capacity PBC-400

<table>
  <thead>
    <tr>
      <th rowspan="2">Height, m</th>
      <th colspan="4">Capacity corrections, l, for</th>
    </tr>
    <tr>
      <th>Hydrostatics</th>
      <th>Temperature</th>
      <th>Internal parts</th>
      <th>Total</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <td>0.27</td>
      <td>0</td>
      <td>4</td>
      <td>0</td>
      <td>4</td>
    </tr>
    <tr>
      <td>0.78</td>
      <td>1</td>
      <td>11</td>
      <td>54</td>
      <td>66</td>
    </tr>
    <tr>
      <td>1.7</td>
      <td>4</td>
      <td>24</td>
      <td>51</td>
      <td>79</td>
    </tr>
    <tr>
      <td>3.4</td>
      <td>15</td>
      <td>47</td>
      <td>46</td>
      <td>108</td>
    </tr>
    <tr>
      <td>5.1</td>
      <td>47</td>
      <td>70</td>
      <td>40</td>
      <td>157</td>
    </tr>
    <tr>
      <td>6.8</td>
      <td>92</td>
      <td>93</td>
      <td>35</td>
      <td>220</td>
    </tr>
  </tbody>
</table>

with the “VGS” program, based on the approximation method.

A small systematic negative difference between these programs accumulates, apparently due to the fact that with the triangulation method the area of the polygon is calculated, and with the method of approximation the area of a smooth surface, for example, a circle, is calculated. The correction for relief also does not introduce such a systematic error.

The automatic mode for deleting points that do not belong to the tank’s cylindrical walls (bottom and roof, and, if necessary, points inside or outside the tank) with the “VGS” program gives good convergence with the “VGS” mode when these points are manually removed. At the same time, the result is better when in the automatic mode is used only to remove the bottom than when it is used to remove both the bottom and the roof (the result is in brackets in column 2).

### 3DReshaper

The test result of the 3DReshaper program is negative, since deviations from all other programs are too large, increase rapidly with height, and can have both a negative and a positive sign.

### ARMIG

The test result of the ARMIG program is negative. The ARMIG program has a big outlier in calculating the bottom capacity. If one subtracts the capacity at a height of 0.3 m from all capacities above 0.3 m, then the ARMIG program provides a good match of the results of the capacity calculations with the “ProTC” and Geomagic Wrap programs, since the same method of calculations is the basis.

To obtain the adjusted capacity, it is necessary to include some of the mandatory corrections described in section 6. The main corrections are shown in Table 4 for the PBC-400 tank. The hydrostatic correction was entered for a tank wall of thickness 4 mm and a density of stored liquid of 830 kg/m³. Temperature correction was entered for the deviation of –10 °C relative to the temperature 20 °C. Internal parts are a hatch and a pipe up to the gate in the tank wall, as well as a column supporting the roof.

The size of these corrections are commensurate with the errors in calculating the uncorrected capacity by different software, or even surpass them. The correctness of the corrections introduced by different software should also be evaluated.

All the tested programs, except Geomagic Wrap, have the ability to write a tank calibration table in a text or Excel file. This file is used to input the measurement of the volume and/or mass of fluid in a tank to an automated gauge or automated system. Only the “VGS” and “ProTC” software complies with ISO/IEC 17025 [18] requirements for calibration documentation.

The database of this software contains: issued certificates for tank calibration, information about customers, calibration sites, tank types, standards and calibration methods used, as well as calibration protocols and calibration tables for each tank. This allows calibration laboratories to integrate “VGS” and “ProTC” software into their quality management system.

In addition, “VGS” and “ProTC” software allow the output of a calibration certificate to be customized to almost any language in the world, as well as to calculate the calibration table not only in the SI system of units, but also in the Imperial system of units, which is important for international transportation of oil and oil products.

## 8 Conclusions

1. There is no alternative to the increasingly widespread use of laser scanning in the practice of calibrating various types of tanks due to:
   - unprecedented increase in labor productivity;
   - increased accuracy in determining their capacity;
   - reduction in tank downtime;
   - absence of the necessity to purify water, as when applying the volumetric method.

2. Only automated processing using special software based on strict mathematical methods gives reliable results for calculating the capacity of tanks and estimating their uncertainty from the results of scanning.

3. Software can make a significant contribution to the uncertainty of tank capacity calculations. This contribution is subject to evaluation based on the results of interlaboratory comparisons.

4. There is no other objective software testing method than comparing the results of capacity calculations obtained by different laboratories for the same 3D tank models.

5. The proposed interlaboratory comparisons are necessary for laboratories to identify not only errors embedded in a mathematical model of calculations and/or made in programming, but also to test the ability to correctly prepare a 3D model for calculations and correctly calculate the capacity of an existing program. The participation of laboratories in interlaboratory comparisons can be viewed as the process of validation of calculation methods and software. ■

## References

[1] Vessel Graduation System «VGS» http://faroukraine.com/katalog/programmnoe-obespechenie/vessel-graduation-system-»VGS»/

[2] Geodetic Software Package ARMIG http://www.armig.org/

[3] 3DReshaper https://www.3dreshaper.com/en/ https://www.3dreshaper.com/en/software-en/download-software/current-release-software#Demo

[4] Geomagic Wrap https://www.3dsystems.com/software/geomagic-wrap https://3dsystems.teamplatform.com/pages/66603?t=9dzwbud4ms3p

[5] Trimble Real Works Advanced-Tank Edition http://infogeospatial.trimble.com/storage-tanks-2.html

[6] OIML R 71:2008 *Fixed storage tanks. General requirements*

[7] ISO 7507-4:2010 *Petroleum and liquid petroleum products – Calibration of vertical cylindrical tanks – Part 4: Internal electro-optical distance-ranging method.*

[8] ISO 7507-5:2000 *Petroleum and liquid petroleum products – Calibration of vertical cylindrical tanks – Part 5: External electro-optical distance-ranging method.*

[9] ISO 12917-2:2002 *Petroleum and liquid petroleum products – Calibration of horizontal cylindrical tanks – Part 2: Internal electro-optical distance-ranging method.*

[10] GOST 8.570-2000 *Steel vertical cylindrical tanks. Method of verification.*

[11] GOST 8.346-2000 *Steel horizontal cylindrical tanks. Method of verification.*

[12] GOST 8.655-2016 *The reservoirs for fluid gas steel spherical. Methods of the verification (calibration) by geometrical method with the use of the geodetic instruments.*

[13] GOST 8.656-2016 *The vertical measurement reservoirs. Methods of the verification (calibration) by geometrical method with the use of the geodetic instruments.*

[14] GOST 8.659-2016 *The reservoirs steel cylindrical horizontal. Methods of the verification (calibration) by geometrical method with the use of the geodetic instruments.*

[15] O. Samoylenko, V. Zaets *Evaluation by least square method of geometrical parameters and capacity of all tank tapes by the results of laser scanning* – Paris.: OIML Bulletin, Volume LVI, Number 3, July 2015.

[16] O. Samoylenko, V. Zaets *Evaluation of the uncertainties of the geometrical parameters and capacity of spherical tanks* – Paris.: OIML Bulletin, Volume LVII, Number 4, October 2016.

[17] EA-2/14 M: 2008 *Procedure for Regional Calibration ILCs In Support of the EA MLA.*

[18] ISO/IEC 17025:2005 *General requirements for the competence of testing and calibration laboratories.*

[19] ISO/IEC 17043:2010 *Standard Application Document for accreditation of Proficiency Testing Scheme Providers.*

[20] ISO 13528:2005 *Statistical methods for use in proficiency testing by interlaboratory comparisons.*
