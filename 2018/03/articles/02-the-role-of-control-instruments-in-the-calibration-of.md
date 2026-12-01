---
pubid: OIML Bulletin 2018-03-03
issue: 2018/03
seq: 2
title: The role of control instruments in the calibration of automatic gravimetric
  filling instruments in dynamic mode
authors:
- Sevda Kaçmaz
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 11
  to: 15
pdf_pages:
  from: 12
  to: 16
figures: []
source_pdf: oiml_bulletin_july_2018.pdf
series_continuation: false
---

**AGFI**

# The role of control instruments in the calibration of automatic gravimetric filling instruments in dynamic mode

SEVDA KAÇMAZ
TübitakUME National Metrology Institute
Gebze-Kocaeli, Turkey

## Abstract

In order to determine the preset value error of an automatic gravimetric filling instrument, the reference value of the mass of the test fills needs to be known. This value can be determined in various ways at the time and place of calibration of the instrument in dynamic mode. This article describes the effect of the control instrument in three different methods used to determine the reference value of the mass of the test fills and the estimated measurement uncertainty to be attributed to the results.

## 1 Introduction

It is a well-known fact that a weighing instrument, which serves to determine the mass of a load by using the action of gravity on it, is classified as automatic or non-automatic according to the operation method [1].

With the development of weighing technology, the number of Automatic Weighing Instruments (AWIs), which carry out measurements in a dynamic mode has increased. Although AWIs generally cost more than Non-automatic Weighing Instruments (NAWIs), AWIs are more effective and efficient for their users in the long term. Improvements in the accuracy of AWIs mean that they are now used in an increasing number of applications from micro to macro weighing. Automatic catchweighers and automatic gravimetric filling instruments are by far the two most common groups of AWIs, and are used extensively in the preparation, production and quality assurance of pre-packed products and other products, where their content or composition is determined by weighing. Also concerned are automatic instruments for weighing road vehicles in motion, which are mostly used for weighing trucks for trade and law enforcement purposes.

While NAWIs are routinely calibrated by accredited calibration laboratories (based on the *Guidelines on the Calibration of Non-Automatic Weighing Instruments* – EURAMET/cg-18), the calibration of AWIs is not as well-defined and there is no standard approach for their calibration. At present automatic weighing systems are often only calibrated in a static way, rather than dynamically as they are used in practice. In practice the approximation is generally made that the measurement uncertainty of the AWI's calibration in dynamic mode is equal to the uncertainties determined for the static calibration. This is misleading for all parties concerned, since dynamic operation can introduce additional sources of errors and influences that may not be apparent when an instrument is calibrated statically. The same applies to the determination of the performance of automatic weighing instruments at varying operating speeds, as there are currently only limited reliable and traceable data for the relation between speed and weighing performance. Therefore, there is a need for validated reproducible calibration methods and measurement uncertainty evaluation models for different groups of AWIs operating in a dynamic measurement mode.

The calibration methods and the uncertainty evaluation models for the three selected categories of AWIs (i.e. automatic catchweighers, automatic instruments for weighing road vehicles in motion and automatic gravimetric filling instruments) have been developed and validated via on-site tests at end-users / manufacturers by the 14RPT02 AWICal Project “Traceable calibration of automatic weighing instruments operating in dynamic mode” [2].

In this study, the effect of the control instrument was investigated in three different methods developed by the AWI CAL Project to determine the reference value of the mass of the test fills and to estimate the measurement uncertainty for the calibration of automatic gravimetric filling instrument in dynamic mode. Also, the methods applied were compared.

## 2 Determination of the reference value of the mass of the test fills

An automatic gravimetric filling instrument (AGFI) is utilized to fill containers with a predetermined and virtually constant mass of product from bulk by

automatic weighing. In dynamic mode, the calibration consists of weighing the empty containers, applying the material tests to the instrument under specified conditions, weighing the filled containers, determining the reference value of the mass of the test fills, determining the preset value error at dynamic weighing, and estimating the uncertainty of measurement to be attributed to the results.

A control instrument used to determine the reference value of the mass of the test fills based on weighing filled and empty containers can be either separate (a weighing instrument other than the instrument being calibrated) or integral (when a static weighing mode is provided by the instrument being calibrated). In order to ensure the determination the reference value of the mass of the test fills, the control instrument's resolution should be equal to or less than one third of the maximum permissible error of the automatic gravimetric filling instrument to be calibrated at the calibration points agreed with the client.

The reference value of the mass of the test fills can be determined by one of the three different methods as given below [3].

### Method A - Test fills weighed on the continuously calibrated control instrument

The control instrument is calibrated at the time and place of the calibration of the AGFI in calibration points close to the preset values of fills before the test fills on the selected control instrument. The indication error of the control instrument at these calibration points is taken into account to determine the preset value error. The conventional mass of any test load $m_{cTL}$ is proportional to the weighing result of the control instrument $W_{CI}$:

$$m_{cTL} = W_{CI} \left[ 1 + (\rho_{aCI} - \rho_0) \left( \frac{1}{\rho_{TL}} - \frac{1}{\rho_{sCI}} \right) \right] \qquad (1)$$

$$W_{CI} = R_{CI} - E_{CI} \qquad (2)$$

$$R_{CI} = R_{LCI} - R_{0CI} \qquad (3)$$

$$E_{CI} = I_{CI} - m_{refCI} \qquad (4)$$

$$m_{refCI} = m_{cCalCI} + \delta m_{BCI} \qquad (5)$$

$$\delta m_{BCI} = -m_{cCalCI} \left[ (\rho_{aCalCI} - \rho_0) \left( \frac{1}{\rho_{CalCI}} - \frac{1}{\rho_{sCI}} \right) \right] \qquad (6)$$

where

- $\rho_{aCI}$ – air density at the time of weighing the test load on the control instrument,
- $\rho_{TL}$ – density of the test load,
- $\rho_{sCI}$ – density of the standard weights used for adjusting the control instrument,
- $\rho_0$ – reference air density, $\rho_0 = 1.2\text{ kg/m}^3$,
- $\rho_{aCalCI}$ – air density at the time of calibrating the control instrument,
- $R_{CI}$ – reading of the test load on the control instrument corrected for zero reading,
- $R_{LCI}$ – reading of the test load on the control instrument (loaded),
- $R_{0CI}$ – reading of the test load on the control instrument (unloaded),
- $E_{CI}$ – eror of the control instrument,
- $I_{CI}$ – indication of the standard weights on the control instrument corrected for zero indication,
- $m_{refCI}$ – reference value of the mass of the standard weights used for calibrating the control instrument,
- $m_{cCalCI}$ – conventional mass of the standard weights used for calibrating the control instrument,
- $\delta m_{BCI}$ – air buoyancy correction for the standard weights used for calibrating the control instrument.

For the conventional mass of the filled and empty container, $m_{cB}$ and $m_{cT}$,

$$m_{cB} = (R_{LCI,B} - R_{0CI,B}) - (I_{LCI,B} - I_{0CI,B}) + m_{cCalCI,B} (m_{N,F} + m_{N,T}) \left[ (\rho_{aCalCI} - \rho_0) \left( \frac{1}{\rho_{CalCI}} - \frac{1}{\rho_{sCI}} \right) \right] + (m_{N,F} + m_{N,T})(\rho_{aCI} - \rho_0) \left( \frac{1}{\rho_F} - \frac{1}{\rho_{sCI}} \right) \qquad (7)$$

$$m_{cT} = (R_{LCI,T} - R_{0CI,T}) - (I_{LCI,T} - I_{0CI,T}) + m_{cCalCI,T} - m_{N,T} \left[ (\rho_{aCalCI} - \rho_0) \left( \frac{1}{\rho_{CalCI}} - \frac{1}{\rho_{sCI}} \right) \right] + m_{N,T}(\rho_{aCI} - \rho_0) \left( \frac{1}{\rho_T} - \frac{1}{\rho_{sCI}} \right) \qquad (8)$$

where

- $m_{N,F}$ – nominal mass of the test fill,
- $m_{N,T}$ – nominal mass of the empty container.

As a result, the reference value of mass of the test fills $m_{ref}$ is determined by the formula given below as $\rho_{aCI} = \rho_{aCalCI} = \rho_a$.

$$m_{ref} = \left( (R_{LCI,B} - R_{0CI,B}) - (I_{LCI,B} - I_{0CI,B}) + m_{cCalCI,B} \right) - \left( (R_{LCI,T} - R_{0CI,T}) - (I_{LCI,T} - I_{0CI,T}) + m_{cCalCI,T} \right) - m_{N,F}(\rho_a - \rho_0) \left( \frac{1}{\rho_{CalCI}} - \frac{1}{\rho_s} \right) \qquad (9)$$

The air buoyancy correction factor can be neglected for the standard weights used for calibration of the control instrument.

### Method B - Test fills weighed on the previously calibrated control instrument

The test fills are weighed at the time and place of calibration of the AGFI, but the control instrument has been calibrated previously. If the values of the filled and empty containers are close to the calibration point of the control instrument, the error of the control instrument is taken into account in the weighing results $W_{CI}$.

$$W_{CI} = E_{CI} - E_{CI} \qquad (10)$$

If the value of the filled and empty containers are not close to the calibration point of the control instrument, the error of the control instrument is not applied to the weighing results $W_{CI}$ and also the air buoyancy correction factor $\delta m_{BTot}$ since both have a negligible effect on the results.

$$W_{CI} = R_{CI} \qquad (11)$$

The reference value of the mass of the test fills $m_{ref}$ is

$$m_{ref} = W_{CI,B} - W_{CI,T} + \delta m_{BTot} \qquad (12)$$

where

- $W_{CI,B}$ – weighing result for the filled container (gross),
- $W_{CI,T}$ – weighing result for the empty container (tare).

### Method C - Test fills weighed on the previously verified control instrument

The reference value of the mass of the test fills is determined by weighing the filled and empty containers on the previously verified control instrument and no correction is applied to the weighing results $W_{CI}$:

$$W_{CI} = R_{CI} \qquad (13)$$

## 3 Comparison of the applied methods in determining the reference value of the mass of the test fills in the dynamic mode and discussion

To determine the reference value of the mass of the test fills and the preset value error at the different preset values and also the repeatability of the results, the tests on the instrument were carried out on-site by TUBITAK (Turkey), MIRS (Slovenia), IMBiH (Bosnia Herzegovina) and DMDM (Serbia) in the context of the AWICAL Project according to the developed draft calibration guidelines. The metrological properties of the tested instruments and the control instruments are given in Tables 1 and 2.

**Table1** Metrological properties of the AGFIs utilized by the participants

| Participants | DMDM | IMBiH | MIRS | TUBITAK |
| --- | --- | --- | --- | --- |
| Accuracy class X(x) | - | assumed X(1) | X(1) | X(1) |
| Reference value Ref(x) | - | 1 | 1 | 1 |
| Max capacity | 30 kg | 10 kg | 21 /60 kg | 6 kg |
| Min capacity | 15 kg | 5 kg | 5/21 kg | 400 g |
| Maxfill | 30 kg | 10 kg | 21 /60 kg | 2000 g |
| Minfill | 15 kg | 5 kg | 5/21 kg | 400 g |
| Scale interval *d* | 20 g | 20 g | 10/20 g | 1 g |
| Tare | - | - | –30 kg | ≤ 100 % max |
| Average number of loads/fill | - | 30 | - | 30 |
| Maximum rate operation (loads/minute) | - | start/stop working mode | 1 | adjustable |
| Product(s) designation (i.e. material to be weighed) | flour | flouder | fruit syrup | distilled water |
| Pneumatic/hydraulic pressure (kPa) | - | - | 500–700 | 4.5 to 5.5 |

**Table2** Metrological properties of the utilized control instruments by the participants

| Participants | DMDM | IMBiH | MIRS | TUBITAK |
| --- | --- | --- | --- | --- |
| Max capacity | 30 kg | 6200 g | 150 kg | 5 kg |
| Scale interval *d* | 1 g | 0.1 g | 1 g | 0.1 g |
| Verification scale interval number *e* | - | 1 g | - | - |

**Table3** Preset value error and standard uncertainty of the weighing results of the AGFI for each nominal fill value and the method chosen in dynamic mode by the participants

| Participant | Nominal value of test fill 1 | Nominal value of test fill 2 | Nominal value of test fill 3 | Preset value error 1 | Preset value error 2 | Preset value error 3 | Method A | Method B | Method C | Standard uncertainty of nominal value of test fill (*k* = 2) 1 | Standard uncertainty of nominal value of test fill (*k* = 2) 2 | Standard uncertainty of nominal value of test fill (*k* = 2) 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DMDM | 15 kg | 30 kg | | -22.9 g | -10.2 g | | 1. | | | 17.3 g | 18.7 g | |
| IMBiH | 5 kg | | | -4.0 g | | | 2. | | | 28.94 g | | |
| MIRS | 10 kg | 20 kg | 50 kg | 19.4 g (A)&lt;br&gt;15.4 g (B) | -18.7 g (A)&lt;br&gt;-27.7 (B) | -27.3 g (A)&lt;br&gt;-48.3 g (B) | 3. | 4. | | 4.5 g (A)&lt;br&gt;7.7 g (B) | 4.1 g(A)&lt;br&gt;16.6 g (B) | 8.1 g (A)&lt;br&gt;44.8 g(B) |
| TUBITAK | 400 g | 1000 g | | -1.1 g (A, B, C) | -1.2 g (A, B, C) | | 5. | 6. | 7. | 0.78 g (A, B)&lt;br&gt;3.30 g(C) | 0.79 g (A, B)&lt;br&gt;3.30 g(C) | |

DMDM and IMBiH employed method A, MIRS employed methods A and B and TUBITAK used methods A, B and C in the comparison of the three methods. The results are given in Table 3.

The preset value error $E_{pj}$ for each nominal fill value $F_{pj}$ is calculated based on the measurement of $n$ test fills as follows:

$$E_{Pj} = \frac{1}{n} \sum_{i=1}^{n} m_{ref,ij} - F_{Pj} \qquad (14)$$

As shown in equation 14, the reference value of the mass of the test fills $m_{ref,ij}$ was determined in accordance with the method chosen and the preset value error and the standard uncertainty of the weighing results were calculated for each nominal fill value.

When the methods are compared, in method A the control instrument is calibrated at the same time and place as the instrument to be calibrated. The calibration points of the control instrument are close to the nominal fill values of the instrument to be calibrated. The indication errors of the control instrument are used to determine the mass of the reference mass value of the test fills at each nominal fill value. The contribution of the control instrument to the standard uncertainty of the weighing results is the standard indication uncertainty and the standard reading uncertainty and also the standard uncertainty of the weights used for calibration of the control instrument at each nominal value of the filled and empty containers.

In method B, the control instrument is calibrated previously. The contribution of the control instrument to the standard uncertainty of the weighing results is the standard reading uncertainty and the combined standard measurement uncertainty and indication error at each nominal value of the filled and empty containers.

In method C, the control instrument has a verification certificate. To estimate the contribution of the control instrument to the standard uncertainty of the weighing results the maximum permissible error of the control instrument at each nominal value of the filled and empty containers is used.

According to the information given above, method A is better than the other methods, as can be seen from the results in Table 3. The reason for the larger standard measurement uncertainty in method B is that the control instrument used has large indication errors. Method C also increases the uncertainty of the measurement because the maximum errors of the control instrument are used.

## 4 Recommendations

Based on the considerations in section 3, the Author proposes the following recommendations:

1. The resolution of the control instrument should be better than the resolution of the device to be calibrated.
2. If method B is to be used, the indication errors or the eccentricity error of the control instrument should be checked in the calibration certificate.
3. If the calibration laboratory uses its own control instrument for the measurements, it must be calibrated on site due to the explanations given in CG 18 [4], even if the instrument has a calibration certificate beforehand.

## 5 Acknowledgments

The work leading to some of the results described in this publication is part of the European Metrology Research Programme (EMRP), which is jointly funded by the EMRP participating countries within the European Association of National Metrology Institutes (EURAMET) and the European Union.

## 6 References

[1] OIML R 61-1: *Automatic gravimetric filling instruments. Part 1: Metrological and technical requirements – Tests*, Edition 2004 (E)

[2] JRP Protocol: 14RPT02 AWICAL: *Traceable calibration of automatic weighing instruments operating in dynamic mode*

[3] Draft Guidelines on the Calibration of Automatic Gravimetric Filling Instruments, 2017

[4] EURAMET Calibration Guide No. 18: *Guidelines on the Calibration of Non-Automatic Weighing Instruments*, Version 4.0 (1/2015)
