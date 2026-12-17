---
pubid: OIML Bulletin 2018-03-02
issue: 2018/03
seq: 1
title: Traceable calibration of automatic weighing instruments operating in dynamic
  mode
authors:
- Matej Grum
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 10
pdf_pages:
  from: 6
  to: 11
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 131.0
  - 426.0
  - 506.0
  - 681.0
  width_px: 1302
  height_px: 1260
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 550.0
  - 98.0
  - 815.0
  - 402.0
  width_px: 963
  height_px: 1602
source_pdf: oiml_bulletin_july_2018.pdf
series_continuation: false
---

AWI

# Traceable calibration of automatic weighing instruments operating in dynamic mode

**Matej Grum**
Metrology Institute of the Republic of Slovenia

## Abstract

This article presents the progress made in the development of methods for calibrating automatic weighing instruments (AWIs) operating in dynamic mode. The calibration specificities are highlighted. For automatic catchweighing instruments and automatic gravimetric filling instruments, basic information about the measurement method, error model and measurement uncertainty contributions are given. Several approaches are presented for determining the reference mass of the test loads on the control weighing instrument, including the related analysis of the air buoyancy correction and the influence of the density of the test loads. The use of harmonized and validated methods will, when finalised, enable traceable calibration of the AWIs to be carried out in dynamic operation mode.

## 1 Introduction

Automatic weighing instruments, which perform measurements in dynamic mode, are extensively used in the preparation, production and quality assurance of prepackaged products as well as for products whose content or composition is determined by weighing.

While non-automatic weighing instruments (NAWIs) are routinely calibrated by accredited calibration laboratories according to EURAMET Calibration Guide for NAWIs [1], the calibration of AWIs is not as well defined, because there is a significant difference between the static measurement mode of operation of NAWIs and the dynamic measurement mode of operation which is typical for the majority of AWI applications.

The growing dissemination of AWIs emphasises the need to confirm their metrological quality by calibrations and the reliable estimation of the measurement uncertainty in order to judge the accuracy of the weighing result. Thus, the development of calibration methods for dynamic measurements with AWIs is the scope of the EMPIR project 14RPT02 “Traceable calibration of dynamic weighing instruments operating in the dynamic mode” (AWICal), funded by EURAMET [2]. This project will develop harmonised calibration methods and uncertainty evaluation models for the three selected categories of AWIs, i.e. automatic catchweighers, automatic instruments for weighing road vehicles in motion, and automatic gravimetric filling instruments, selected to represent the most commonly used instruments.

## 2 Calibration method

The first step in the process is the establishment of the measurement model, which is the mathematical relationship between the measurand and all the quantities involved in the measurement. The actual value of the weighing is affected by various dynamic effects of the instrument operation, the load type and its properties, and the rate of operation of the instrument. Due to the dynamic behaviour of their operation, the functional relationship between the weighing result, the operational parameters such as the rate of operation, the type of material and the nominal value of the test load is very complex and currently out of the scope of the calibration procedure.

Because of the dynamic behaviour, it will usually not be possible to calibrate a measurement range for such instruments. The calibration will deliver a measurement error of the instrument in comparison to a reference mass value under the conditions of the calibration such as the speed of the load transport system and the load properties.

In agreement with the client, the calibration is performed at individual nominal values defined by the mass of the test loads, and is only valid for the specified test loads (with a small bandwidth for mass, volume and shape).

Calibration is performed at the location at which the instrument is being installed. Test loads are made of the type of product, which is normally weighed on the calibrated instrument. A calibration is performed at the rate of operation requested and specified in advance by the client. Normally these conditions are the same as the conditions during the actual weighing process.

The documents for the calibration of automatic instruments should include at least guidance on:

- determination of the mass of the test loads,
- measurements to be performed,
- calculation of the measuring results,
- evaluation of the uncertainty of measurement, and
- contents of the calibration certificates.

In the following two subsections, basic details are given concerning the calibration procedures for automatic catchweighing instruments and automatic gravimetric filling instruments.

### 2.1 Automatic catchweighing instruments

The object of the calibration for the automatic catchweighing instrument, which is symbolically shown in Figure 1, is the indication of the instrument $I$ in response to an applied load with a reference value of the mass of the test load, $m_{ref}$. The error of indication $E$ is:

$$E = I - m_{ref} \tag{1}$$

![](../figures/fig-p007-01.png)

**Fig. 1** Automatic catchweighing instrument

Due to the effects of air buoyancy and other effects such as convection, drift and others which may lead to minor corrections in the term $m_x$, $m_{ref}$ is not exactly equal to $m_{cTL}$, and so the conventional mass value of the load is:

$$m_{ref} = m_{cTL} + \delta m_B + \delta_m \dots \tag{2}$$

$\delta m_\mathrm{B}$ is the air buoyancy correction for the test load used for calibration, and $\delta m$ represents further corrections that it may be necessary to apply under special conditions.

Tests are performed to determine the errors of indications, repeatability of indications, and the effect of eccentric application of a load on the indication.

#### 2.1.1 Test for errors and repeatability of indication

The test consists of repeatedly passing the same load over the middle of the load receptor, under identical conditions of handling the load and the instrument, and under constant test conditions. The purpose of this test is to appraise the accuracy and repeatability of the instrument at least at the points of usual application of the instrument. Each test point is characterized by its own repeatability.

For the test load $L_T$, the mean error of indication $E$ is calculated as follows:

$$E = \bar{I} - m_{ref} \tag{3}$$

where $\bar{I}$ is the mean of several indications. Section 3 provides further information on how $m_{ref}$ can be obtained.

From the $n$ indications $I_i$ for a given test load, the standard deviation $s(I_i)$ is calculated as:

$$s(I) = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (I_i - \bar{I}_{TL})^2} \tag{4}$$

with

$$\bar{I}_{TL} = \frac{1}{n} \sum_{i=1}^{n} I_i \tag{5}$$

#### 2.1.2 Test for effect of eccentric loading

The effect of the eccentric application of the load on the indication is tested when applicable. The effect of eccentric loading shall be determined using the selected test load $L_{ecc}$ using the middle of the load transport system, the portion of the load transport system that is halfway between the centre and the back, and repeated with the same test load using the portion of the load transport system that is halfway between the centre and the front.

For each tested band $k$ of the load transport system, the average difference $\Delta_{ecc,k}$ is calculated as follows:

$$\Delta I_{ecc,k} = \bar{I}_k - \bar{I}_m \tag{6}$$

### 2.1.3 Standard uncertainty of the error of indication

To account for any sources of variability of the indication, i.e. the effect of the resolution of the indication, the repeatability of the instrument and the error due to an off-centre position of the test load, is amended by correction terms as follows:

$$\bar{I} = \bar{I}_{TL} + \delta I_{digTL} + \delta I_{rep} + \delta I_{ecc} \qquad (7)$$

The standard uncertainty of the indication of the catchweigher $u(\bar{I})$ then equals:

$$u^2(\bar{I}) = \frac{d^2}{12} + \frac{s^2(I)}{n} + \frac{|\Delta I_{ecc,k}|_{max}}{2L_{ecc}\sqrt{3}} I^2 \qquad (8)$$

Where $d$ is the resolution of the instrument.

The standard uncertainty of the indication and the standard uncertainty of the reference value of the mass $u(m_{ref})$ contribute to the standard uncertainty of the error of indication $u(E)$:

$$u(E) = \sqrt{u^2(\bar{I}) + u^2(m_{ref})} \qquad (9)$$

Section 3 provides further information about the standard uncertainty of the reference value of the mass.

## 2.2 Automatic gravimetric filling instruments

The object of the calibration of automatic gravimetric filling instruments, which is symbolically shown in Figure 2, is the preset value error of the instrument, $E_P$, determined at different preset values, $F_P$, i.e. values, expressed in units of mass, preset by the operator, in order to define the nominal value of the fills. The preset value error for the i-th test fill equals:

$$E_{P,i} = m_{ref,i} - F_P \qquad (10)$$

Due to the effects of air buoyancy and other effects, which may lead to minor corrections of the term $m_x$, the reference values of the mass of the test fill, $m_{ref,i}$ are not exactly equal to $m_{cFi}$, the conventional mass of the test fill. The conventional mass of the test fill cannot be determined directly, but by determining the conventional mass of the filled container $m_{cB}$ (gross value) and the conventional mass of the empty container $m_{cT}$ (tare value):

$$m_{ref,i} = m_{cB,i} - m_{cT,i} + \delta m_{B,F} + \delta m\ldots \qquad (11)$$

![](../figures/fig-p008-01.png)

**Fig. 2** Automatic gravimetric filling instrument

$\delta m_B$ is the air buoyancy correction for the test fill (refers to the net value of the test fill), and $\delta m$ are further corrections that it may be necessary to apply under special conditions.

### 2.2.1 Test for preset value error and repeatability

The test consists of repeatedly filling the fills with the same nominal value, and under constant test conditions. The purpose of this test is to evaluate the accuracy and repeatability of the instrument at least at the points of usual application of the instrument. Each test point is characterized by its own repeatability.

For the preset value $F_P$, the preset value error $E_P$ is calculated based on measurement of $n$ test fills as follows:

$$E_P = \frac{1}{n} \sum_{i=1}^{n} m_{ref,i} - F_P \qquad (12)$$

When the test fills are weighed on the calibrated control instrument (cf. section 3), equation (12) can be modified by introducing the mass of a single fill $F_i$ in the equation, which is determined based on the weighing results for filled and empty containers $W_B$ and $W_T$, respectively:

$$F_i = W_{Bi} - W_{Ti} \qquad (13)$$

Finally:

$$E_P = \bar{F} + \delta m_{BTot} - F_P \qquad (14)$$

where $\bar{F}$ is the average mass of the fills:

$$\bar{F} = \frac{1}{n} \sum_{i=1}^{n} F_i \qquad (15)$$

and $m_{BTot}$ is the total contribution of the air buoyancy correction. Section 3 provides more information on how $m_{BTot}$ is obtained.

From the $n$ fills $F_i$ for a given preset value, the standard deviation $s(F)$ is calculated:

$$s(F) = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (F_i - \bar{F})^2} \qquad (16)$$

### 2.2.3 Standard uncertainty of the preset value error

To account for the sources of variability of the preset value error, i.e. the repeatability of the instrument and the air buoyancy correction, equation (14) is amended by the correction terms as follows:

$$E_P = \bar{F} + \delta F_{rep} + \delta m_{BTot} - F_P \qquad (17)$$

The standard uncertainty of the preset error $u(E_P)$ equals:

$$u(E_P) = \sqrt{u^2(W_B) + u^2(W_T) + u^2(\delta F_{rep}) + u^2(\delta m_{BTot})} \qquad (18)$$

where $u(W_B)$ and $u(W_T)$ account respectively for the standard uncertainty of the weighing result for the filled and the empty container, $u(\delta m_{BTot})$ for the air buoyancy correction, and $u(\delta F_{rep})$ accounts for the repeatability of the test fills, which is estimated as:

$$u(\delta F\_rep) = s(F)/\sqrt{n} \qquad (19)$$

Further information about the standard uncertainty of the air buoyancy correction is provided in Section 3.

## 3 Test loads, control instrument and air buoyancy correction

The calibration of AWIs in dynamic operation mode cannot be performed directly with standard weights. To determine the errors of an instrument, test loads are applied. The test loads should preferably be the type of articles which are normally weighed on the calibrated instrument. For the purpose of calibration, the traceability of the test loads to the SI unit of mass shall be demonstrated using a control weighing instrument. The control instrument may be either separate (i.e. a weighing instrument other than the instrument being calibrated) or integral (i.e. when a static weighing mode is provided by the instrument being calibrated). The control instrument should ensure the determination of the mass of each test load to an accuracy which is appropriate to the expected uncertainty of calibration of the calibrated instrument.

The process of determining the reference mass value of the test load and its associated measurement uncertainty is one part of the whole process of AWI calibration. An appropriate method of determining the test load reference mass value needs to be selected bearing in mind the required measurement uncertainty and complexity of the method. Some of possible approaches are summarised below:

A. The test load is calibrated prior to calibration of the AWI. Its conventional mass is reported together with the uncertainty, e.g. in a calibration certificate.
B. The mass of the test load is determined by comparison with a standard weight at the time and place of calibration of the AWI on a weighing instrument, which is used as a mass comparator.
C. The mass of the test load is determined by weighing on a control weighing instrument at the time and place of calibration of the AWI and the control instrument is also calibrated at the same time as the calibrated AWI.
D. The mass of the test load is determined at the time and place of calibration of the AWI by weighing on a control weighing instrument, which was calibrated prior to the calibration of the AWI. The results of the calibration of the control instrument were reported in the certificate.
E. The mass of the test load is determined at the time and place of the calibration of the AWI by weighing on the calibrated control instrument, which satisfies a given specification, e.g. tolerances of [3].

The conventional value of the mass of the test load $m_{cTL}$ is *a priori* not known, its density $\rho_{TL}$ normally differs significantly from the conventional value 8000 kg/m³ and the air density $\rho_a$ at the time of calibration is normally different from $\rho_0$ (1.2 kg/m³). The reference value of the mass of the test load $m_{ref}$ therefore depends on the air buoyancy correction $\delta m_B$ and $\delta m_{BTot}$, respectively:

$$m_{ref} = m_{cTL} + \delta m_B = W_{CI} + \delta m_{BTot} \qquad (20)$$

where $W_{CI}$ is the result of weighing of the test load on the control instrument and

$$\delta m_{BTot} = -m_c \left[ (\rho_a - \rho_0) \left( \frac{1}{\rho_{CI}} - \frac{1}{\rho_s} \right) \right] \qquad (21)$$

$\rho_s$ and $\rho_{CI}$ are the densities of the standard weights used for adjusting the control and calibrated instruments, respectively.

It can be seen that the correction is very small and that usually it is not necessary to apply the correction, i.e. $\delta m_{BTot} = 0$. If the conformity of the standard weights used for adjustment of the AWI and calibration of the test load to [4] is established and if the AWI is not adjusted before the calibration, the relative uncertainty is evaluated as [1]:

$$u_{rel}(\delta m_{BTot}) \approx (0,1\,\rho_0/\rho_c + mpe/(4m_N))/\sqrt{3} \qquad (22)$$

Case A could be applicable only in a case when comparable dynamic behaviour of pre-prepared test loads with loads normally weighed on the instruments is achieved. In this case a drift mass of the test load within a time is relevant. The density of the test load needs to be known. Since it is expected that the density considerably differs from 8000 kg/m³, air buoyancy correction is not negligible.

In Cases B to E the mass of the test loads is determined at the time and place of calibration of the AWI. Consequently, no significant drift of the test load is expected. The density of the test load does not need to be known. The air buoyancy correction is very small or negligible and does not depend on the density of the test load.

A critical point of Cases D and E is the evaluation of the uncertainty of the control instrument in use.

In general, if the same control instrument is used, the uncertainty of the reference mass value increases from Case B to Case E.

## 4 Validation

Validation of the measurement methods, error models and measurement uncertainty budgets developed is necessary, both experimentally and on-site. It is also necessary to check the reproducibility of the proposed calibration methods and uncertainty budgets developed for the calibration of the selected categories of AWIs with the interlaboratory comparisons.

For this purpose, validation plans were prepared for each group of AWI concerned. The plans take into account instrument selection, test loads selection, determination of the test load mass, preparation and execution of measurements, monitoring of the environmental conditions, calculation of the measurement results, and reporting.

The results obtained using the calibration methods developed for automatic instruments operating in dynamic mode will be compared with the reference values obtained by static measurements of test loads on a non-automatic weighing instrument and with the measurements obtained using an automatic instrument calibrated in the static operation mode, each case taking into account the uncertainty of measurement.

## 5 Conclusion

The expected impacts of the EMPIR AWICal project are to provide a basis for traceable dynamic measurements for three groups of AWIs based on the draft guides submitted to EURAMET and improved weighing process control in different industries such as production prepackaged products and transport. Consequently, calibration laboratories for the calibration of AWIs could be accredited by accreditation bodies based on the harmonised guidance. Supporting information on measurement uncertainty will be available to conformity assessment bodies for AWIs.

For AWIs the uncertainty of measurement depends significantly on the properties of the calibrated instrument itself, the characteristics of the test loads, the control instrument, and not only on other capabilities of the calibration laboratory. The reference mass of the test load is usually determined in-situ. Several methods for determining the reference mass are available, however it is necessary to look for a suitable compromise between the accuracy and simplicity of the selected method. Additionally, the density of the test load does not need to be known without significant influence on the measurement uncertainty.

Finally, the capabilities developed in emerging EURAMET members during the project will support their local industry and the weighing sector, and will also help to develop the conformity assessment competence of these members in order to support the implementation of the MID and Prepackages Directives. ■

## References

1 EURAMET Calibration Guide No. 18, “Guidelines on the Calibration of Non-Automatic Weighing Instruments”, version 4.0 (2015)

2 Publishable Summary Traceable calibration of automatic weighing instruments operating in the dynamic mode (14RPT02), https://www.euramet.org/
3 OIML Recommendation R 76:2006 *Non-automatic weighing instruments*
4 OIML Recommendation R 111:1994 *Weights of classes $E_1$, $E_2$, $F_1$, $F_2$, $M_1$, $M_2$, $M_3$*

**Author contact details**

**Matej Grum**
Metrology Institute of the Republic of Slovenia
Grudnovo nabrežje 17
1000 – Ljubljana
Slovenia
matej.grum@gov.si

*This work was part-funded through the European Metrology Programme for Innovation and Research (EMPIR) Project 14RPT02 (AWICal). The EMPIR is jointly funded by the EMPIR participating countries within EURAMET and the European Union.*

*The content of this paper was presented at the 18th International Metrology Congress which took place in Paris in September 2017.*
