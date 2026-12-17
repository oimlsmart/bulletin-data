---
pubid: OIML Bulletin 2015-02-02
issue: 2015/02
seq: 2
title: Monte Carlo simulations of the susceptometer method
authors:
- Frank Scholz
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 12
pdf_pages:
  from: 6
  to: 13
figures:
- file: figures/fig-p006-01.png
  page: 6
  bbox:
  - 1114.0
  - 1438.0
  - 1638.0
  - 2119.0
  width_px: 437
  height_px: 568
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 310.0
  - 277.0
  - 772.0
  - 958.0
  width_px: 385
  height_px: 567
- file: figures/fig-p008-02.png
  page: 8
  bbox:
  - 215.0
  - 1373.0
  - 432.0
  - 1727.0
  width_px: 181
  height_px: 295
- file: figures/fig-p008-03.png
  page: 8
  bbox:
  - 498.0
  - 1373.0
  - 720.0
  - 1726.0
  width_px: 185
  height_px: 294
- file: figures/fig-p008-04.png
  page: 8
  bbox:
  - 783.0
  - 1373.0
  - 1004.0
  - 1728.0
  width_px: 185
  height_px: 296
- file: figures/fig-p008-05.png
  page: 8
  bbox:
  - 1067.0
  - 1374.0
  - 1289.0
  - 1727.0
  width_px: 185
  height_px: 294
- file: figures/fig-p008-06.png
  page: 8
  bbox:
  - 1352.0
  - 1374.0
  - 1519.0
  - 1682.0
  width_px: 139
  height_px: 257
- file: figures/fig-p008-07.png
  page: 8
  bbox:
  - 173.0
  - 1982.0
  - 391.0
  - 2328.0
  width_px: 182
  height_px: 288
- file: figures/fig-p008-08.png
  page: 8
  bbox:
  - 453.0
  - 1987.0
  - 679.0
  - 2330.0
  width_px: 188
  height_px: 286
- file: figures/fig-p008-09.png
  page: 8
  bbox:
  - 739.0
  - 1986.0
  - 962.0
  - 2330.0
  width_px: 186
  height_px: 287
- file: figures/fig-p008-10.png
  page: 8
  bbox:
  - 1026.0
  - 1982.0
  - 1247.0
  - 2330.0
  width_px: 184
  height_px: 290
- file: figures/fig-p008-11.png
  page: 8
  bbox:
  - 1313.0
  - 1982.0
  - 1469.0
  - 2290.0
  width_px: 130
  height_px: 256
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 954.0
  - 1392.0
  - 1741.0
  - 1965.0
  width_px: 656
  height_px: 478
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 239.0
  - 260.0
  - 1019.0
  - 812.0
  width_px: 650
  height_px: 460
- file: figures/fig-p011-02.png
  page: 11
  bbox:
  - 1054.0
  - 276.0
  - 1835.0
  - 825.0
  width_px: 651
  height_px: 458
- file: figures/fig-p011-03.png
  page: 11
  bbox:
  - 239.0
  - 1032.0
  - 1019.0
  - 1594.0
  width_px: 650
  height_px: 468
- file: figures/fig-p011-04.png
  page: 11
  bbox:
  - 239.0
  - 1837.0
  - 1025.0
  - 2381.0
  width_px: 655
  height_px: 453
- file: figures/fig-p011-05.png
  page: 11
  bbox:
  - 1057.0
  - 1004.0
  - 1833.0
  - 1538.0
  width_px: 646
  height_px: 445
- file: figures/fig-p011-06.png
  page: 11
  bbox:
  - 1058.0
  - 1767.0
  - 1827.0
  - 2342.0
  width_px: 640
  height_px: 480
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 152.0
  - 255.0
  - 928.0
  - 807.0
  width_px: 646
  height_px: 460
- file: figures/fig-p012-02.png
  page: 12
  bbox:
  - 943.0
  - 248.0
  - 1729.0
  - 818.0
  width_px: 655
  height_px: 475
source_pdf: oiml_bulletin_april_2015.pdf
series_continuation: false
---

# Monte Carlo simulations of the susceptometer method

**Frank Scholz**

## 1 Introduction

Magnetic interactions between weights and magnetic fields originating from outside or inside a balance may influence the results of high-precision mass determinations leading to systematic or non-systematic weighing errors [1, 2]. For this reason, upper limits for the volume magnetic susceptibility and the permanent magnetic polarization of a weight are laid down in OIML R 111 [3]. Within those limits the magnetic forces exerted on the weight cause an apparent change of the conventional mass of less than 10 % of the maximum permissible error [1, 3]. Consequently, the uncertainty components due to the magnetism of the weight are negligibly small if its volume magnetic susceptibility χ and permanent magnetic polarization pz are lower than the specified maximum values given in Tables 1 and 2 [3].

OIML R 111 [3] recommends, inter alia, the so-called susceptometer developed by Davis [4, 5] for determining the magnetic properties of weights with volume magnetic susceptibilities χ &lt;1 and nominal values between 2 g and 50 kg. However, up to now the uncertainties resulting from the susceptometer method have been calculated only for a special comparison measurement technique [6, 7] or evaluated with the help of extensive error tables [8]. In this paper we will present a more general uncertainty analysis in accordance with the “Guide to the expression of uncertainty in measurement” (GUM) [9] using Monte Carlo simulations [10].

## 2 Experimental setup

The schematic experimental setup of a susceptometer is shown in Figure 1 [3-5]. On the load receptor (E) of a high-resolution balance (F) a small cylindrical SmCo or NdFeB permanent magnet (C) rests on a tubular pedestal (D) made of non-magnetic material. A nonmagnetic bridge (B) spans the magnet and the weighing instrument. The vertical spacing Z0 between the middle of the permanent magnet and the upper side of the span can be changed by using suitable gauge blocks (G) under each column of the bridge.

MONTE CARLO METHOD Monte Carlo simulations of the susceptometer method FRANK SCHOLZ Physikalisch-Technische Bundesanstalt (PTB), Braunschweig 5 Table 1: Upper limits of the volume magnetic susceptibility χ recommended for the weight classes E1 to F2 depending on the nominal value m of the test weight [3] Figure 1: Schematic experimental setup of a susceptometer according to Davis [3-5] Table 2: Maximum absolute values of the permanent magnetic polarization pz in µT recommended for the weight classes E1 to M3 [3] The north pole of the permanent magnet points downwards, the balance is tared and the weight under test (A) is positioned on top of the span centrally above the magnet. Due to the magnetic interactions between the weight and the permanent magnet, a force is exerted

![](../figures/fig-p006-01.png)

6

## 4 Geometrical approximation of weights

The geometrical correction factors Ia and Ib used in equations (1) and (2) consider the magnetically sensitive volume of the test weight and can be computed by numerical integration [4, 5] or by the superposition of a number of cone frustums [8, 12]. However, in the following Ia and Ib are estimated by approximating the external shape of a weight with the signed superposition of N cylinders with P different diameters D1, ... DP (P ≤ N) and Q different heights H1, ... HQ (Q ≤ N) as is often done in practice and was originally proposed by Davis [4 ,5]:

(3) and (4) The geometry factors ξa,i and ψb,i of the i-th single cylinder (i = 1, ..., N) with diameter δi ∈ {D1, …, DP} and height ηi ∈ {H1, …, HQ} are given by [3-5, 11]:

(5) and (6) Hereby, the term (−1)ai, where ai = 1 or ai = 2 is always valid, indicates the sign of the i-th cylinder within the approximation.

on the magnet causing a small balance indication m1. The weight is removed from the bridge, the permanent magnet is turned upside down (north pole upwards), the balance is tared again and the weight is repositioned on the bridge leading to a second balance indication m2. Usually m1 and m2 are smaller than zero due to the attraction forces between the permanent magnet and the test object.

Special care has to be taken in order to ensure that the weight under investigation is not permanently magnetized during the measurements. Therefore, the maximum magnetic field strength at the top of the span should not exceed 2000 A m−1, 800 A m−1 and 200 A m−1 when testing weights of class E1, E2 and of all other classes, respectively [3]. If a permanent magnet with a magnetic moment of typically Md = 0.1 A m2 is used, the maximum magnetic field strengths correspond to vertical spacings Z0 of 20.0 mm, 27.1 mm and 43.1 mm [3-5]. These distance levels should be fallen below only if the balance indications m1 and m2 are too weak [3].

## 3 Model equations

The volume magnetic susceptibility χ and the (vertical component of the) permanent magnetic polarization pz of the weight are calculated as follows [3−5, 11]:

(1) and (2) Here m1 and m2 are the balance indications with the north pole of the magnet pointing downwards and upwards, respectively, g is the gravitational acceleration at the place of measurement, Md is the magnetic moment of the permanent magnet, Z0 is the vertical distance between the mid-height of the magnet and the upper side of the span, BEZ is the vertical component of the magnetic induction in the environment of the susceptometer and μ0 = 4π ⋅ 10−7 N A−2 is the magnetic constant.

7 As an example Figure 2 shows the schematic cross section of a cylindrical weight with a recessed base according to OIML R 111 [3]. The most characteristic dimensions are the diameter D1 and the height H1 of the cylindrical weight body, the diameter D1

* of the cylindrical part without rounded edges, the diameter D2 of the knob, the diameter D2

* of the weight’s neck, the total height H2 and the diameter D3 and the depth H3 of the cylindrical recess.

Figure 3 and Figure 4 illustrate how the external shape of such an OIML weight in an upright position (which is the usual experimental orientation) can be approximated by the signed superposition of the socalled “outer” and “inner” cylinders as proposed by Davis [5]. The approximation with the outer cylinders (see Figure 3) yields an upper limit for the geometrical correction factors Ia and Ib and ensures that the entire weight is contained by the final superposition. On the other hand, the approximation with the inner cylinders (see Figure 4) leads to an underestimation of Ia and Ib and to a superposition that is completely covered up by the test weight. It is important to note that the base area of each single cylinder must always coincide with the top of the span independent of the concrete approximation method [5]. In order to create a better overview, Figure 2: Schematic cross section of a cylindrical weight with a recessed base according to OIML R 111 [3] Figure 3: Illustration of the geometrical approximation of an OIML weight in an upright position with “outer” cylinders. a) – d) single cylinders used for the superposition, whereby the dashed cylinders c) and d) have a negative sign; e) schematic cross section of the external shape of an OIML weight after the approximation with outer cylinders [5] Figure 4: Illustration of the geometrical approximation of an OIML weight in an upright position with “inner” cylinders. a) – d) single cylinders used for the superposition, whereby the dashed cylinders c) and d) have a negative sign; e) schematic cross section of the external shape of an OIML weight after the approximation with inner cylinders [5]

![](../figures/fig-p008-01.png)

![](../figures/fig-p008-02.png)

![](../figures/fig-p008-03.png)

![](../figures/fig-p008-04.png)

![](../figures/fig-p008-05.png)

![](../figures/fig-p008-06.png)

![](../figures/fig-p008-07.png)

![](../figures/fig-p008-08.png)

![](../figures/fig-p008-09.png)

![](../figures/fig-p008-10.png)

![](../figures/fig-p008-11.png)

8 upper side of the span when no gauge blocks are in operation. Note that Z0 min should not be smaller than approx. 15 mm, so that the spherical approximation of the cylindrical permanent magnet still holds [5].

For the evaluation of the vertical spacing Z0 min all gauge blocks are removed, a cylindrical susceptibility standard with known volume magnetic susceptibility χS is placed on the span and the balance indications mS 1 and mS 2 are recorded as described in section 2. The distance Z0 min is then calculated from the following equation which was derived from equation (1):

(8) However, the geometrical correction factor IS a of the cylindrical susceptibility standard depends on its diameter DS and height HS as well as on the spacing Z0 min (see Equations (3) and (5)), so that Equation (8) cannot be written in a closed form. For this reason, Equation

(8) is solved using an iteration algorithm already described by Davis [5].

## 6 Monte Carlo simulations

In summary, the volume magnetic susceptibility χ is calculated from a total of 24 input quantities X1, ..., X24, namely the balance indications m1 and m2, the gravitational acceleration g, the magnetic moment Md of the permanent magnet, the height ZB of the gauge blocks, the balance indications mS 1 and mS 2 evaluated from the measurements with the susceptibility standard, the diameter DS and the height HS of the susceptibility standard, the volume magnetic susceptibility χS of the susceptibility standard, the diameters D1, ..., D3 and the heights H1, ..., H3 of the four cylinders used for the geometrical approximation of the test weight (see Equations (1), (3), (5), (7) and (8)). For the computation of the permanent magnetic polarization Pz , an extra input quantity X25 (that is the vertical component of the permanent induction BEZ in the environment of the susceptometer) is needed (see Equations (2), (4) and (6),

(7) and (8)). Please note that for all geometric measures two input quantities are used: one considers the statistical part (determined from repeated observations of a calibrated vernier caliper) and the other one takes the systematic errors of the caliper into account. For simplicity purposes, the uncertainty components due to the resolution of a measuring device are assumed to be negligibly small in all cases.

Based on susceptometer measurements of a 2 g OIML weight in an upright position, Table 4 lists the Table 3 lists the diameters, heights and signs of the single cylinders used for the corresponding superposition. In summary, the external shape of a cylindrical OIML weight is approximated by the signed superposition of in total N = 4 cylinders with P = 3 different diameters and Q = 3 different heights. The difference between the two approximation methods results from the formation of the first three cylinders: for the approximation with outer cylinders the diameters D1 and D2 are used, while the inner cylinders are calculated with the diameters D1

* and D2

* (see Figure 3, Figure 4 and Table 3). The approximation of weights with a flat bottom is straightforward, since in this case D3 = H3 = 0 holds and ξa,4 and ψb,4 = 0 is valid (see Equations (5) and (6)).

It must be emphasized that the geometrical approximation can be much more extensive than shown here, e.g. if the number N of single cylinders used is increased, if the weight is turned upside down or for weights with adjusting cavities [3, 5, 7, 8]. Yet this neither changes the principle of the uncertainty evaluation presented in the following nor is it necessary in most cases. Because of a lack of space, however, only weights with a recessed base in an upright position consisting of a single piece of material will be considered throughout this paper.

## 5 The vertical distance Z0

Sophisticated procedures for the evaluation of the magnetic moment Md and the vertical spacing Z0 can be found in the literature [5, 7]. At the PTB, however, we use a calibrated permanent magnet, while the determination of Z0 is based on the following submodel: (7) Here ZB is the height of the gauge blocks being used during the measurements (see Figure 1) and Z0 min is the distance between the mid-height of the magnet and the Table 3: Diameters, heights and signs of single cylinders used for the approximation of the external shape of an OIML weight in an upright position (see Figures 3 and 4)

9 best estimates X1, ..., X25, the associated standard uncertainties u(x1), ..., u(x25) and the probability distribution functions (PDFs) assigned to the input quantities X1, ..., X25. With these data, adaptive Monte Carlo simulations according to the GUM [10] were performed using Microsoft Excel. The correlations between the systematic components of the geometric measures were considered by means of a multivariate Gaussian distribution [10].

Figure 5 shows the scaled frequency distribution of the vertical spacing Zmin 0 obtained from 105 trials of the Monte Carlo simulation. Hereby, each single sample of Zmin 0 was calculated in accordance with equation (8) following the iteration procedure given by Davis [5]. The Monte Carlo simulation leads to the best estimate Zmin 0 = 18.350 mm with an associated standard uncertainty u(Zmin 0 ) = 0.038 mm (see Table 5). Although the gravitational acceleration g was estimated rather conservatively (see Table 4), the correlation coefficient r(Zmin 0 , g) between Zmin 0 and g is negligibly small (r(Zmin 0 , g) ≈ − 0.07). On the other hand, the correlation coefficient r(Zmin 0 , Md) between the magnetic moment Md of the permanent magnet and Zmin 0 is r(Zmin 0 , Md) ≈ 0.57 and should be taken into account if further samplings are desired.

Figure 5: Scaled frequency distribution of the vertical distance Z0 min Table 4: Best estimates , associated standard uncertainties and probability distribution functions (PDFs) assigned to the input quantities . The index “stat” specifies the statistical part of an input quantity, which was determined from repeated observations. The index “syst” on the other hand considers the systematic errors of that input.

For the meaning of the abbreviations in the last column, refer to [10] In Figures 6 to 9 scaled frequency histograms of the geometrical correction factors Ia and Ib are shown for the approximation with the outer (Figures 6 and 7) and inner cylinders (Figures 8 and 9), respectively. The results are summarized in Table 5.

The scaled frequency distributions of the volume magnetic susceptibility χ and the permanent magnetic polarization pZ are shown in Figures 10 to 13 for the approximation with the outer (Figures 10 and 11) and

![](../figures/fig-p010-01.png)

10 Figure 6: Scaled frequency distribution of the geometrical approximation factor Ia after the approximation with the outer cylinders Figure 7: Scaled frequency distribution of the geometrical approximation factor Ib after the approximation with the outer cylinders Figure 8: Scaled frequency distribution of the geometrical approximation factor Ia after the approximation with the inner cylinders Figure 9: Scaled frequency distribution of the geometrical approximation factor Ib after the approximation with the inner cylinders Figure 10: Scaled frequency distribution of the volume magnetic susceptibility χ after the approximation with the outer cylinders. The dashed vertical lines give the endpoints of the probabilistically symmetric 95.45 % coverage interval [10] Figure 11: Scaled frequency distribution of the permanent magnetic polarization pZ after the approximation with the outer cylinders. The dashed vertical lines give the endpoints of the probabilistically symmetric 95.45 % coverage interval [10]

![](../figures/fig-p011-01.png)

![](../figures/fig-p011-02.png)

![](../figures/fig-p011-03.png)

![](../figures/fig-p011-04.png)

![](../figures/fig-p011-05.png)

![](../figures/fig-p011-06.png)

11 Finally, the most important results of the Monte Carlo method (MCM) are summarized and compared with the uncertainty determination based on the GUM uncertainty framework (GUF) [9]1 in Table 5. As can easily be seen, the outcome of the Monte Carlo procedure agrees very well with the “classical”

uncertainty analysis according to the GUM [9] within a negligibly small numerical tolerance for the volume χ and the permanent magnetic polarization pZ.

inner cylinders (Figures 12 and 13). Hereby, the dashed lines give the endpoints of the probabilistically symmetric 95.45 % coverage interval [10]. The results are summarized in Table 5. The volume magnetic susceptibility and the permanent magnetic polarization of the weight are correlated with a negligibly small correlation coefficient r(χ, pZ)&lt; 0.1. Although the geometric approximation with inner cylinders leads to an overestimation of the magnetic properties (especially for weights with lower nominal values), it can be concluded that the magnetic properties of the 2 g OIML weight fulfil the requirements laid down in OIML R 111 [3] for a weight of class E1 (see Tables 1 and 2).

Table 5: Comparison of the results obtained from the Monte Carlo method (MCM) and the GUM uncertainty framework (GUF) [11, 13] Figure 12: Scaled frequency distribution of the volume magnetic susceptibility χ after the approximation with the inner cylinders. The dashed vertical lines give the endpoints of the probabilistically symmetric 95.45 % coverage interval [10] Figure 13: Scaled frequency distribution of the permanent magnetic polarization pZ after the approximation with the inner cylinders. The dashed vertical lines give the endpoints of the probabilistically symmetric 95.45 % coverage interval [10]

## 1 The basic concept of this uncertainty evaluation is described in [11]

and a more detailed description will be presented elsewhere [13].

![](../figures/fig-p012-01.png)

![](../figures/fig-p012-02.png)

12

[6] Chung, J. W.; Ryu K. S.; Davis, R. S.: Uncertainty analysis of the BIPM susceptometer. Metrologia 38

(2001) pp. 535-541

[7] Oblak, M.; Grum, M.: Improved methods for determining the susceptibility of weights. Meas. Sci. Technol. 17 (2006) pp. 901-907

[8] Lietz, S. (2004): Untersuchungen am Suszeptometer. Ilmenau: Technical University of Ilmenau

[9] JCGM (BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML) (2008): Evaluation of the measurement data – Guide to the expression of uncertainty in measurement. Sèvres: International Bureau of Weights and Measures (BIPM).

Published by the OIML as OIML G 1-100:2008

[10] JCGM (BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML) (2008): Evaluation of the measurement data – Supplement 1 to the “Guide to the expression of uncertainty in measurement” – Propagation of distributions using a Monte Carlo method. Sèvres: International Bureau of Weights and Measures (BIPM). Published by the OIML as OIML G 1-101:2008

[11] Scholz, F.; Borys, M. (2006): PTB-Bericht (PTB-MA-78) Vergleichmessungen zur Bestimmung der magnetischen Eigenschaften von Massenormalen mit einem Suszeptometer. Bremerhaven: Wirtschaftsverlag NW – Verlag für neue Wissenschaft GmbH

[12] Fröhlich, T.; Fehling, T.; Heydenbluth, D. (2003): Sartorius susceptometer for precise measurement of susceptibility and magnetization of weights. South Yorkshire Int. Weighing Conf.

[13] In preparation

## Summary

The susceptometer developed by Davis is a very suitable instrument for determining the magnetic properties of stainless steel weights. The uncertainties resulting from the susceptometer method were evaluated using Monte Carlo simulations. Hereby, the external shape of the test object was approximated with outer and inner cylinders, respectively. The results obtained from the Monte Carlo simulations agree very well with the uncertainty analysis based on the classical GUM uncertainty framework.

## References

[1] Gläser, M.: Magnetic interactions between weights and weighing instruments. Meas. Sci. Technol. 12 (2001), pp. 709-715

[2] Davis, R.; Gläser, M.: Magnetic properties of weights, their measurements and magnetic interactions between weights and balances.

Metrologia 40 (2003) pp. 339-355

[3] OIML R 111 (2004): Weights of classes E1, E2, F1, F2, M1, M1-2, M2, M2-3, M3. Part 1: metrological and technical requirements. Paris: International Organization of Legal Metrology (OIML)

[4] Davis, R. S.: New method to measure magnetic susceptibility. Meas. Sci. Technol. 4 (1993) pp. 141-147

[5] Davis, R. S.: Determining the magnetic properties of 1 kg mass standards. J. Res. Natl. Inst. Stand.

Technol. 100 (1995) pp. 209-225; Davis, R. S.:

Erratum: determining the magnetic properties of 1 kg mass standards. J. Res. Natl. Inst. Stand.

Technol. 109 (2004) p. 303
