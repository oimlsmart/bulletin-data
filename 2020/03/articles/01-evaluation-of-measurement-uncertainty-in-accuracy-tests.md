---
pubid: OIML Bulletin 2020-03-01
issue: 2020/03
seq: 1
title: Evaluation of measurement uncertainty in accuracy tests for fuel dispensers
authors:
- Kunihiko Toda
- Yoshiya Terao
- Wataru Kaminaga
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 19
pdf_pages:
  from: 6
  to: 20
figures:
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 696.0
  - 285.0
  - 1378.0
  - 902.0
  width_px: 568
  height_px: 514
- file: figures/fig-p011-02.png
  page: 11
  bbox:
  - 464.0
  - 1047.0
  - 1605.0
  - 1659.0
  width_px: 951
  height_px: 510
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 1180.0
  - 1747.0
  - 1720.0
  - 2394.0
  width_px: 450
  height_px: 539
- file: figures/fig-p013-01.png
  page: 13
  bbox:
  - 546.0
  - 284.0
  - 1533.0
  - 852.0
  width_px: 823
  height_px: 473
- file: figures/fig-p013-02.png
  page: 13
  bbox:
  - 538.0
  - 932.0
  - 1533.0
  - 1494.0
  width_px: 830
  height_px: 468
- file: figures/fig-p014-01.png
  page: 14
  bbox:
  - 459.0
  - 1678.0
  - 1437.0
  - 2276.0
  width_px: 815
  height_px: 499
- file: figures/fig-p015-01.png
  page: 15
  bbox:
  - 590.0
  - 269.0
  - 1461.0
  - 828.0
  width_px: 726
  height_px: 466
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 158.0
  - 286.0
  - 916.0
  - 1061.0
  width_px: 631
  height_px: 646
- file: figures/fig-p018-02.png
  page: 18
  bbox:
  - 971.0
  - 281.0
  - 1728.0
  - 1220.0
  width_px: 631
  height_px: 783
source_pdf: oiml_bulletin_july_2020.pdf
series_continuation: false
---

The OIML Certification System (OIML-CS) is an international system for the mutual acceptance and utilization of test results among countries. It follows globally uniform rules for standardizing measuring instruments, which are subject to legal metrological control used in commercial transactions. To participate in the OIML-CS, the National Metrology Institute of Japan evaluated the uncertainty in the accuracy test for fuel dispensers. The uncertainty sources were systematically analyzed and the major sources were quantified experimentally during severe conditions in summer and winter. The results show that the major sources of uncertainty are the temperature difference between the liquid at the outlet of the dispenser nozzle and the liquid inside the standard tanks, the error of the standard tanks, and repeatability. It is confirmed that the expanded uncertainty in the accuracy test (Calibration and Measurement Capability) is less than 0.1 %, which meets the requirement of the relevant International Recommendation.

*National Metrology Institute of Japan (NMIJ), AIST*

## Abstract

## 1 Introduction

Approximately 115 000 fuel dispensers (petrol pumps) are installed in Japan. From the viewpoint of consumer protection, fuel dispensers are legally controlled under Japanese Measurement Law and are subject to type approval and verification. These regulations ensure the conformity of fuel dispensers to relevant technical standards, and thus highly reliable fuel dispensers are supplied to the public market. In particular, the guaranteed accuracy of their measurement results enables fair trade.

In Japan, the verification of individual fuel dispensers is performed every 7 years by local offices of each prefecture. The type approval test for each model is performed by the National Metrology Institute of Japan (NMIJ) because it includes tests such as endurance tests and electromagnetic tests for electronic devices and thus requires a long time. Both the verification and the type approval test are based on JIS B 8572-1:2008 Fuel oil flow meters, which is consistent with OIML R 117 Dynamic measuring systems for liquids other than water [1, 2].

Japanese manufacturers export fuel dispensers. To reduce technical barriers in international trade, OIML R 117 was formulated as an international technical standard in the field of legal metrology. NMIJ conducts conformity assessments based on R 117 and provides OIML certificates of conformity and test reports.

Regarding OIML certificates of conformity based on R 117, the OIML-CS was created. OIML certificates of conformity can be used in countries where a declaration has been signed by the national Issuing Authority or national responsible body from an OIML Member State or Corresponding Member. Test laboratories wishing to participate in this global mutual recognition system are required to provide evidence of their capability to test the relevant measuring instruments in compliance with ISO/IEC 17025 [3]. Participation is approved based on the evaluation results via third-party accreditation or peer assessment based on ISO/IEC 17025 [4].

At present, NMIJ participates in the OIML-CS as an OIML Issuing Authority and a Testing Laboratory for OIML R 60 Load cells and for R 76 Non-automatic weighing instruments. Furthermore, NMIJ is aiming to participate in the category of fuel dispensers in OIML R 117. One of the major requirements for laboratory performance in ISO/IEC 17025 is that a laboratory must identify and evaluate error sources that contribute to the measurement uncertainty in the testing of the measuring instrument.

In most of the tests for type approval stated in OIML R 117, the conformity to the requirements are judged based on whether the results of the accuracy tests under the specified condition satisfy the maximum permissible error (MPE). Thus, evaluating the uncertainty of an accuracy test is critical.

Some reports on the evaluation of measurement uncertainty in the accuracy test for fuel dispensers have been published by the Instituto Portugues da Qualidade (IPQ) in Portugal [5, 6]. However, the details of the uncertainty analysis were not provided and it is unclear whether their methods can be applied to the accuracy test at NMIJ.

In the present study, theoretical and experimental analyses are performed using devices that are used in the actual accuracy test. Summer and winter experiments are conducted to consider the effects of the seasonal temperature difference in Japan and the uncertainty of the accuracy test at NMIJ is evaluated.

This report describes the sources of measurement uncertainty in the accuracy test, the calculation methods, and the final evaluation results. A major part of this report is also being published in the AIST Bulletin of Metrology in the Japanese language [7].

## 2 Method of accuracy test at NMIJ

The evaluation of the conformity of fuel dispensers is performed in accordance with the test requirements specified in OIML R 117. The relative error of indication, which is the common evaluation parameter, is expressed as the ratio of the deviation of the indicated value from the true value to the true value of the fuel dispenser under standard conditions. The calculation of the relative error is referred to as the accuracy test. At NMIJ, this test is performed using a comparison method with a standard tank. The fuel oil discharged from a nozzle of the fuel dispenser under test is poured into a standard tank and the indicated value of the fuel dispenser is compared with the value of the standard tank. The liquid temperature in the standard tank is measured and the thermal expansion of the standard tank is corrected for.

For the accuracy test in R 117, it is specified that the relative errors of the fuel dispenser must be determined at a minimum of six flowrates distributed over the measurement range at regular intervals between the maximum and minimum flowrates. At each flowrate, the relative errors must be independently determined at least three times.

Minimum flowrate:

$$u_{\text{rep}} = \frac{s}{\sqrt{3}} = \frac{0.003\ 5}{\sqrt{3}} = 0.002\ 0\text{ L} \tag{34}$$

## 3 Measurement uncertainty

### 3.1 Symbols and units

In this report, the following symbols and units are used in the uncertainty analysis:

- $E_{V_{\text{i}}}$: Error of indicated volume at one measurement (relative value) (-)
- $V_{\text{i}}$: Indicated value of the Equipment Under Test (EUT) (L)
- $V_{\text{i,si}}$: Scale interval (resolution) of the EUT (L)
- $V_{\text{ref}}$: Reference value of volume (L)
- $R_\rho$: Density ratio of test liquid between the EUT and the standard tank
- $V_{\text{n}}$: Reading value of the standard tank (L)
- $V_{\text{n,si}}$: Scale interval of the standard tank (L)
- $C_{V_{\text{n}}}$: Error of the standard tank determined by calibration (L)
- $T_{\text{tank}}$: Indicated value of the thermometer of the standard tank (°C)
- $T_{\text{tank,si}}$: Scale interval of the thermometer of the standard tank (K)
- $T_{\text{base}}$: Base temperature; in this report, $T_{\text{base}} = 15\text{ °C}$
- $T_{\text{dis}}$: Difference between the average temperature of the test liquid in the standard tank and the temperature at the position where the thermometer is placed in the standard tank (K)
- $\Delta T$: Difference between the average temperature of the test liquid in the standard tank and the temperature of the test liquid at the outlet of the EUT nozzle (i.e., at the transfer point) (K)
- $C_{\text{T}}$: Error of the thermometer of the standard tank determined by calibration (K)
- $\alpha_{\text{L}}$: Thermal expansion coefficient of test liquid; for gasoline, $\alpha_{\text{L}} = 0.001\ 1\text{ K}^{-1}$
- $\beta$: Thermal expansion coefficient (coefficient of volume expansion) of the material constituting the standard tank; for stainless steel, $\beta = 0.000\ 048\text{ K}^{-1}$
- $\rho_{\text{tank}}, \rho_{\text{meter}}$: Average density of the test liquid in the standard tank and density of the test liquid at the outlet of the EUT nozzle (i.e., at the transfer point), respectively ($\text{kg/m}^3$)
- $u_{\text{rep}}$: Standard uncertainty due to repeatability (L)

### 3.2 Mathematical model for calculating the relative error

The measurement uncertainty is estimated according to the Guide to the Expression of Uncertainty in Measurement [8]. As described in Section 2, the test for the relative error is performed using a comparison method in which the fuel oil discharged from the fuel dispenser is poured into the standard tank. The indicated value for the fuel dispenser is then compared with the reading of the standard tank. The final result is obtained using equations (1), (2), (3), and (4) as the average value of three repeated measurements.

$$\bar{E} = \frac{1}{3} \sum_{j=1}^{3} E_{V_{\text{i}},j} \tag{1}$$

$$E_{V_{\text{i}}} = \frac{V_{\text{i}}}{V_{\text{ref}}} - 1 \tag{2}$$

$$V_{\text{ref}} = R_\rho [1 + \beta(T_{\text{tank}} - C_{\text{T}} - T_{\text{dis}} - T_{\text{base}})](V_{\text{n}} - C_{V_{\text{n}}}) \tag{3}$$

$$R_\rho = \frac{\rho_{\text{tank}}}{\rho_{\text{meter}}} = (1 - \alpha_{\text{L}} \Delta T) \tag{4}$$

Because the outlet of the EUT nozzle and the standard tank are open to the atmosphere, the compressibility of the test liquid is not considered. In addition, because the temperature at the outlet of the EUT nozzle is not measured during the test, it is assumed that $\Delta T = 0$ resulting in $R_\rho = 1$ and $\Delta T$ is considered to be a source of uncertainty. Furthermore, $T_{\text{dis}}$ cannot be measured during the test. It is assumed that $T_{\text{dis}} = 0$ and $T_{\text{dis}}$ is considered to be a source of uncertainty.

### 3.3 Uncertainty analysis

The uncertainty of the reported value $\bar{E}$ (instrument error) consists of the systematic effects of a single measurement $V_{\text{i}}$ and the standard uncertainty $u_{\text{rep}}$ caused by the repeated measurement of $V_{\text{i}}$. Therefore, the standard uncertainty of the reported value $u(\bar{E})$ can be expressed by equation (5).

$$u^2(\bar{E}) = u^2(E_{V_{\text{i}}}) + \left(\frac{\partial \bar{E}}{\partial V_{\text{i}}}\right)^2 u_{\text{rep}}^2 = u^2(E_{V_{\text{i}}}) + \left(\frac{1}{V_{\text{ref}}}\right)^2 u_{\text{rep}}^2 \tag{5}$$

Based on the mathematical model in Section 3.2, the combined standard uncertainty of relative error based on the sources excluding the uncertainty due to the repeatability of relative error is obtained as follows.

Equations (6), (7), and (8) are obtained from equation (2).

$$u^2(E_{V_{\text{i}}}) = \left(\frac{\partial E_{V_{\text{i}}}}{\partial V_{\text{i}}}\right)^2 u^2(V_{\text{i}}) + \left(\frac{\partial E_{V_{\text{i}}}}{\partial V_{\text{ref}}}\right)^2 u^2(V_{\text{ref}}) \tag{6}$$

$$\frac{\partial E_{V_{\text{i}}}}{\partial V_{\text{i}}} = \frac{1}{V_{\text{ref}}} \tag{7}$$

$$\frac{\partial E_{V_{\text{i}}}}{\partial V_{\text{ref}}} = -\frac{V_{\text{i}}}{V_{\text{ref}}^2} \simeq -\frac{1}{V_{\text{ref}}} \quad \left(\text{since } \frac{V_{\text{i}}}{V_{\text{ref}}} \simeq 1\right) \tag{8}$$

Equation (9) is obtained from equation (3).

$$u^2(V_{\text{ref}}) = \left(\frac{\partial V_{\text{ref}}}{\partial R_\rho}\right)^2 u^2(R_\rho) + \left(\frac{\partial V_{\text{ref}}}{\partial \beta}\right)^2 u^2(\beta) + \left(\frac{\partial V_{\text{ref}}}{\partial T_{\text{tank}}}\right)^2 u^2(T_{\text{tank}}) + \left(\frac{\partial V_{\text{ref}}}{\partial C_{\text{T}}}\right)^2 u^2(C_{\text{T}}) + \left(\frac{\partial V_{\text{ref}}}{\partial T_{\text{dis}}}\right)^2 u^2(T_{\text{dis}}) + \left(\frac{\partial V_{\text{ref}}}{\partial T_{\text{base}}}\right)^2 u^2(T_{\text{base}}) + \left(\frac{\partial V_{\text{ref}}}{\partial V_{\text{n}}}\right)^2 u^2(V_{\text{n}}) + \left(\frac{\partial V_{\text{ref}}}{\partial C_{V_{\text{n}}}}\right)^2 u^2(C_{V_{\text{n}}}) \tag{9}$$

Here, because the base temperature is defined as a fixed value, the uncertainty is zero, as shown in equation (10).

$$u(T_{\text{base}}) = 0 \tag{10}$$

Equations (11), (12), (13), (14), (15), and (16) are also obtained from equation (3).

$$\frac{\partial V_{\text{ref}}}{\partial R_\rho} = \frac{V_{\text{ref}}}{R_\rho} \simeq V_{\text{ref}} \quad (\text{since } R_\rho = 1) \tag{11}$$

$$\frac{\partial V_{\text{ref}}}{\partial \beta} = R_\rho (T_{\text{tank}} - C_{\text{T}} - T_{\text{dis}} - T_{\text{base}})(V_{\text{n}} - C_{V_{\text{n}}}) \simeq (T_{\text{tank}} - T_{\text{base}}) V_{\text{ref}} \quad \left(\text{since } \frac{T_{\text{tank}} - C_{\text{T}}}{T_{\text{tank}}} \simeq 1, \frac{V_{\text{n}} - C_{V_{\text{n}}}}{V_{\text{n}}} \simeq 1\right) \tag{12}$$

$$\frac{\partial V_{\text{ref}}}{\partial T_{\text{tank}}} = R_\rho \beta (V_{\text{n}} - C_{V_{\text{n}}}) \simeq \beta \cdot V_{\text{ref}} \tag{13}$$

$$\frac{\partial V_{\text{ref}}}{\partial C_{\text{T}}} = \frac{\partial V_{\text{ref}}}{\partial T_{\text{dis}}} = -R_\rho \beta (V_{\text{n}} - C_{V_{\text{n}}}) \simeq -\beta \cdot V_{\text{ref}} \tag{14}$$

$$\frac{\partial V_{\text{ref}}}{\partial V_{\text{n}}} \simeq \frac{V_{\text{ref}}}{V_{\text{n}}} \simeq 1 \tag{15}$$

$$\frac{\partial V_{\text{ref}}}{\partial C_{V_{\text{n}}}} \simeq -\frac{V_{\text{ref}}}{V_{\text{n}}} \simeq -1 \tag{16}$$

Equation (17) is obtained from equation (4).

$$u^2(R_\rho) = \left(\frac{\partial R_\rho}{\partial \alpha_{\text{L}}}\right)^2 u^2(\alpha_{\text{L}}) + \left(\frac{\partial R_\rho}{\partial \Delta T}\right)^2 u^2(\Delta T) \tag{17}$$

Here, the partial derivatives can be expressed as:

$$\frac{\partial R_\rho}{\partial \alpha_{\text{L}}} = \Delta T = 0 \tag{18}$$

$$\frac{\partial R_\rho}{\partial \Delta T} = -\alpha_{\text{L}} \tag{19}$$

Equation (20) is obtained by substituting equation (18) and equation (19) into equation (17).

$$u^2(R_\rho) = \alpha_{\text{L}}^2 \cdot u^2(\Delta T) \tag{20}$$

Substituting equations (11) to (16) and equation (20) into equation (9) yields:

$$u^2(V_{\text{ref}}) \simeq [V_{\text{ref}} \cdot \alpha_{\text{L}}]^2 \cdot u^2(\Delta T) + [(T_{\text{tank}} - T_{\text{base}}) V_{\text{ref}}]^2 \cdot u^2(\beta) + [\beta \cdot V_{\text{ref}}]^2 [u^2(T_{\text{tank}}) + u^2(C_{\text{T}}) + u^2(T_{\text{dis}})] + u^2(V_{\text{n}}) + u^2(C_{V_{\text{n}}}) \tag{21}$$

The uncertainty of the relative error is caused by the systematic effect and does not decrease with additional measurements. The standard uncertainty $u_{\text{rep}}$ due to the repeatability of $V_{\text{i}}$ included in equation (5) is experimentally evaluated in Section 3.4.9.

Finally, equation (22) is derived as the uncertainty of the relative error $u(E_{V_{\text{i}}})$ by substituting equations (7), (8), and (21) into equation (6). This equation is based on sources excluding the uncertainty due to the repeatability of the relative error ($E_{V_{\text{i}}}$).

$$u^2(E_{V_{\text{i}}}) = \left(\frac{1}{V_{\text{ref}}}\right)^2 u^2(V_{\text{i}}) + \alpha_{\text{L}}^2 \cdot u^2(\Delta T) + (T_{\text{tank}} - T_{\text{base}})^2 \cdot u^2(\beta) + \beta^2 \left[u^2(T_{\text{tank}}) + u^2(C_{\text{T}}) + u^2(T_{\text{dis}}) + \left[\left(\frac{1}{V_{\text{ref}}}\right)^2 u^2(V_{\text{n}})\right] + \left[\left(\frac{1}{V_{\text{ref}}}\right)^2 u^2(C_{V_{\text{n}}})\right]\right] \tag{22}$$

The effect of the observer on the readings of the standard tank liquid level is not included in the uncertainty sources because the analysis of variance of the summer experiment (see Section 3.4.9) indicated that this effect was insignificant compared with the repeatability of the measurements.

*¹ In principle, the uncertainty from the resolution of the indicated value of the EUT need not be taken into account because it should be included in the repeatability of the measurement. However, in this paper, the resolution is considered to be an uncertainty source in accordance with the requirement of OIML R 117.*

### 3.4 Calculation of uncertainty

#### 3.4.1 Uncertainty caused by the resolution (scale interval) of indicated value of EUT¹

There are two resolution values for the EUT, namely 0.01 L and 0.001 L. Here, $V_{\text{i,si}} = 0.001\text{ L}$ is adopted as the best existing device (BED). Because the error distribution is considered to be a rectangular distribution with a range of $\pm 1/2$ of the resolution, the standard uncertainty is obtained using equation (23).

$$u(V_{\text{i}}) = \frac{V_{\text{i,si}}}{2\sqrt{3}} = 0.000\ 29\text{ L} \tag{23}$$

Here, $\Delta T_{\max}$ is the maximum value of $\Delta T$. From the results of the experiment, the maximum difference in the liquid temperature in winter, namely 0.7 K, is adopted as $\Delta T_{\max}$. The distribution of $\Delta T$ is assumed to be a rectangular distribution with a range of $\pm 0.7\text{ K}$. The standard uncertainty is obtained using equation (24).

$$u(\Delta T) = \frac{\Delta T_{\max}}{2\sqrt{3}} = \frac{0.7}{2\sqrt{3}} = 0.202\text{ K} \tag{24}$$

In addition, because the standard value $V_{\text{ref}}$ of the volume corresponds to the nominal capacity of the standard tank, the sensitivity coefficient is the inverse of the nominal capacity of the standard tank.

The sensitivity coefficient is $\beta = 0.000\ 048\text{ K}^{-1}$. This value is used in Sections 3.4.5 to 3.4.7.

The sensitivity coefficient is the inverse of the nominal capacity of the standard tank, as shown in 3.4.1.

#### 3.4.2 Uncertainty caused by a temperature difference between the outlet of the EUT nozzle and the test liquid in the standard tank

In the actual test, only the liquid temperature inside the standard tank is measured to obtain the test result. However, it is considered that there is a temperature difference between the outlet of the EUT nozzle, which is the transfer point, and the liquid inside the standard tank. This temperature difference can be a significant error source and is affected by the external environmental conditions in the test of fuel dispensers. Therefore, experiments were conducted to evaluate the temperature difference for two days each in summer and winter, which are the most severe environmental conditions in Japan.

As shown in Figure 1, the liquid temperature at the outlet of the EUT nozzle and in the standard tank was measured in both summer and winter and its contribution to the uncertainty was estimated. The experiment was performed using a 200 L standard tank at a maximum flowrate of 45 L/min, which is generally used in fuel dispensers. The measurement results are shown in Figure 2. The equipment used for the experiments in this section and Sections 3.4.6 and 3.4.9 is specified in Section 3.5.

Maximum flowrate:

$$u_{\text{rep}} = \frac{s}{\sqrt{3}} = \frac{0.037\ 2}{\sqrt{3}} = 0.021\ 5\text{ L} \tag{32}$$

In this section, the standard uncertainties and the sensitivity coefficients in each term of equation (22) are evaluated.

The thermal expansion coefficient of the test liquid, which is the sensitivity coefficient, is taken as $\alpha_{\text{L}} = 0.001\ 1\text{ K}^{-1}$, i.e., the value for gasoline.

![](../figures/fig-p011-01.png)

*Figure 1 Schematic of the experiment used to evaluate the temperature difference of the test liquid between the outlet of the EUT nozzle and inside the standard tank*

![](../figures/fig-p011-02.png)

*Figure 2 Temperature difference of the test liquid between the outlet of the EUT nozzle and inside the standard tank*

#### 3.4.3 Uncertainty of the thermal expansion coefficient of the standard tank material

The standard uncertainty of the coefficient of thermal expansion of the stainless steel in the standard tank is unclear. A relative uncertainty of 10 % is a conservative value. The coefficient for stainless steel is $\beta = 0.000\ 048\text{ K}^{-1}$. Therefore, the standard uncertainty is obtained using equation (25).

$$u(\beta) = 0.000\ 048 \times 0.1 = 0.000\ 004\ 8\text{ K}^{-1} \tag{25}$$

The sensitivity coefficient, which is the difference between the base temperature (15 °C) and the value indicated by the standard tank thermometer, was estimated to be 17 K from the highest temperature (32 °C) in the summer experiment, which produced a larger temperature difference than the lowest temperature in the winter experiment. 17 K is expected to be the maximum value from this experiment.

#### 3.4.4 Uncertainty of reading of the standard tank thermometer

Because the thermometer used to measure the temperature of the test liquid in the standard tank is used after correcting for relative errors, the uncertainty of the reading is determined by the resolution of the thermometer. Because the resolution was 0.1 K, the error distribution is considered to be rectangular with a range of $\pm 1/2$ of the resolution. The standard uncertainty is calculated using equation (26).

$$u(T_{\text{tank}}) = \frac{T_{\text{tank,si}}}{2\sqrt{3}} = \frac{0.1}{2\sqrt{3}} = 0.029\text{ K} \tag{26}$$

#### 3.4.5 Uncertainty of error of thermometer for standard tank

The thermometer for the standard tank was calibrated at NMIJ. The standard uncertainty of the error is obtained by combining the standard uncertainty of this calibration result and the long-term stability of the thermometer. The long-term stability is considered to be 0.13 K per year based on the manufacturer’s specifications. Because the calibration cycle of the thermometer is 5 years, the error distribution is assumed to be rectangular with a range of $0.13 \times 5 = \pm 0.65\text{ K}$. This half width is divided by $\sqrt{3}$ to obtain 0.375 K. The standard uncertainty is estimated as shown in Table 1.

*Table 1 Uncertainty of the thermometer*

| Uncertainty source | Standard uncertainty |
| --- | --- |
| Calibration of thermometer | 0.024 K |
| Long-term stability of thermometer | 0.375 K |
| **Error of thermometer** | **0.38 K** |

The standard uncertainty of the error of the thermometer is therefore 0.38 K.

$$u(C_{\text{T}}) = 0.38\text{ K} \tag{27}$$

#### 3.4.6 Uncertainty due to the temperature distribution of the test liquid in the standard tank

The temperature of the test liquid collected in the standard tank during the test is measured only at the middle part of the standard tank. This temperature is used for relative error calculation. It is assumed that there is a temperature distribution in the standard tank. The distribution of the liquid temperature was examined through experiments using a 200 L standard tank, which is the largest tank and is supposed to have the largest temperature distribution, as shown in Figures 3 to 5.

In the experiment, the liquid temperatures at the upper part (A), middle part (B), and lower part (C) of the standard tank were measured as shown in Figure 3 under the extreme environmental conditions of winter and summer described in Section 3.4.2. The observed temperature distribution is shown in Figure 4 for winter and Figure 5 for summer, where the ordinates indicate the temperature deviation at each point from the upper part (A). Based on the results of the experiment, the maximum temperature deviation was 0.2 K. The distribution of $T_{\text{dis}}$ is assumed to be a rectangular distribution with a range of $\pm 0.2\text{ K}$. The standard uncertainty is obtained using equation (28).

$$u(T_{\text{dis}}) = \frac{0.2}{2\sqrt{3}} = 0.058\text{ K} \tag{28}$$

![](../figures/fig-p012-01.png)

*Figure 3 Measurement method of the temperature distribution of the test liquid in the standard tank*

![](../figures/fig-p013-01.png)

*Figure 4 Measurement results of the temperature distribution of the test liquid in the standard tank for winter*

![](../figures/fig-p013-02.png)

*Figure 5 Measurement results of the temperature distribution of the test liquid in the standard tank for summer*

#### 3.4.7 Uncertainty of reading of standard tanks

The scale interval of the gauge glass in the standard tanks is 0.01 L. In the reading of the gauge glass, 1/10 of the scale interval is read; consequently, 0.001 L is assumed to be the resolution. The error distribution is considered to be a rectangular distribution within $\pm 1/2$ of the resolution. The standard uncertainty is obtained using equation (29).

$$u(V_{\text{n}}) = \frac{V_{\text{n,si}}}{2\sqrt{3}} = \frac{0.001}{2\sqrt{3}} = 0.000\ 29\text{ L} \tag{29}$$

#### 3.4.8 Uncertainty of the error of standard tanks

The standard tanks are calibrated using the weighing method at NMIJ. Table 2 shows the calibration and measurement capability for the standard tanks.

*Table 2 Calibration and measurement capability of the standard tank*

| Nominal capacity of standard tank | Relative combined standard uncertainty |
| --- | --- |
| 10 L | 129 ppm |
| 50 - 100 L | 57 ppm |
| 100 - 200 L | 51 ppm |

| Nominal capacity of standard tank | Standard uncertainty |
| --- | --- |
| 200 L | 0.021 5 L |
| 100, 50 L | 0.004 3 L |
| 20, 10, 5 L | 0.002 0 L |

The uncertainty of the error of the standard tanks is obtained by combining the above-mentioned calibration and measurement capability of the standard tank, repeatability during calibration, and long-term stability within the calibration cycle. However, the latter two are negligibly small compared to the calibration and measurement capability. Here, the maximum value of 129 ppm in Table 2 is used as the representative value. Because the 5 L tank uses the same calibration equipment as the 10 L tank, the value for the latter is adopted for the former. Equation (30), which includes the sensitivity coefficient, is obtained.

$$\frac{u(C_{V_{\text{n}}})}{V_{\text{ref}}} = 129\text{ ppm} = 0.012\ 9\ \% \tag{30}$$

#### 3.4.9 Uncertainty due to repeatability of error of indication

In an actual accuracy test, the average value of repeated measurements is used as the final result of the test. Therefore, it is necessary to take the uncertainty due to repeatability into account. Generally, the uncertainty of the average value of the relative error should be determined from the standard deviation of repeated measurements. However, the number of repetitions in the regular accuracy test is three, which is insufficient for accurate estimation of the standard deviation. Thus, the uncertainty due to repeatability was evaluated based on the data from a larger number of repeated measurements performed in advance. To evaluate the effects of extreme changes in environmental conditions, as in Sections 3.4.2 and 3.4.6, the experiment for repeatability was performed in winter and summer. The experimental standard deviation $s$ is expressed by equation (31).

$$s = \sqrt{\frac{\sum_{j=1}^{n} (E_{V_{\text{i}},j} - \bar{E})^2}{n - 1}} \tag{31}$$

Here, $n$ is the number of repetitions ($n = 10$ in winter and $n = 12$ in summer), $E_{V_{\text{i}},j}$ is the $j$-th measured value (instrument error), and $\bar{E}$ is the arithmetic mean. The accuracy test (relative error measurement) was performed at the maximum flowrate (45 L/min, 200 L standard tank), middle flowrate (18 L/min, 50 L standard tank), and minimum flowrate (3 L/min, 5 L standard tank) for two days each in winter and summer. Figures 6 and 7 show the results for winter and summer, respectively, in terms of % of relative error measurements. Tables 3 and 4 show the results of detailed relative error measurements in terms of % and L in winter and summer, respectively. Table 5 shows the results of the experimental standard deviation of the relative error obtained from the repeated measurements.

![](../figures/fig-p014-01.png)

Middle flowrate:

$$u_{\text{rep}} = \frac{s}{\sqrt{3}} = \frac{0.007\ 5}{\sqrt{3}} = 0.004\ 3\text{ L} \tag{33}$$

*Figure 6 Relative error and experimental standard deviation of repeated measurements for winter. Note: The data in Table 3 are outliers and were excluded*

![](../figures/fig-p015-01.png)

*Figure 7 Relative error and experimental standard deviation of repeated measurements for summer*

*Table 3 Results of relative error measurement in winter*

| Flowrate (L/min) | Relative error of indication (%) — Feb. 13, 2018 | Relative error of indication (%) — Feb. 14, 2018 | Error of indication (L) — Feb. 13, 2018 | Error of indication (L) — Feb. 14, 2018 |
| --- | --- | --- | --- | --- |
| Maximum flowrate (45) | +0.04 | +0.05 | +0.081 | +0.109 |
| | +0.02 | +0.09 | +0.049 | +0.175 |
| | +0.04 | +0.03 | +0.084 | +0.052 |
| | +0.03 | +0.03 | +0.057 | +0.064 |
| | +0.04 | +0.04 | +0.078 | +0.072 |
| **Experimental standard deviation** | **0.018 6** | | **0.037 2** | |
| Middle flowrate (18) | +0.04 | +0.03 | +0.021 | +0.013 |
| | +0.07 | +0.04 | +0.036 | +0.020 |
| | +0.06 | +0.05 | +0.028 | +0.023 |
| | +0.05 | +0.02 | +0.026 | +0.011 |
| | +0.06 | +0.04 | +0.028 | +0.021 |
| **Experimental standard deviation** | **0.015 0** | | **0.007 5** | |
| Minimum flowrate (3) | +0.21 | +0.13 | +0.010 | +0.006 |
| | +0.29 | +0.41 | +0.014 | +0.020 |
| | +0.14 | +0.02 | +0.007 | +0.001 |
| | +0.28 | +0.42 | +0.014 | +0.021 |
| | +0.18 | +0.14 | +0.009 | +0.007 |
| **Experimental standard deviation** | **0.063 0** | **0.179 7** | **0.003 1** | **0.009 0** |

| Flowrate (L/min) | Relative error of indication (%) — Aug. 2, 2018 | Relative error of indication (%) — Aug. 3, 2018 | Error of indication (L) — Aug. 2, 2018 | Error of indication (L) — Aug. 3, 2018 |
| --- | --- | --- | --- | --- |
| Maximum flowrate (45) | 0.00 | 0.00 | +0.010 | −0.003 |
| | +0.01 | 0.00 | +0.016 | −0.006 |
| | +0.01 | 0.00 | +0.013 | +0.008 |
| | +0.01 | 0.00 | +0.015 | +0.009 |
| | 0.00 | +0.01 | +0.009 | +0.020 |
| | 0.00 | +0.01 | +0.004 | +0.017 |
| **Experimental standard deviation** | **0.003 9** | | **0.007 9** | |
| Middle flowrate (18) | +0.01 | +0.01 | +0.007 | +0.005 |
| | +0.01 | +0.03 | +0.006 | +0.015 |
| | +0.02 | +0.02 | +0.010 | +0.012 |
| | +0.01 | +0.03 | +0.005 | +0.017 |
| | +0.01 | +0.02 | +0.006 | +0.011 |
| | +0.02 | +0.02 | +0.011 | +0.012 |
| **Experimental standard deviation** | **0.008 0** | | **0.004 0** | |
| Minimum flowrate (3) | −0.05 | −0.20 | −0.002 | −0.010 |
| | −0.05 | −0.01 | −0.002 | 0.000 |
| | +0.05 | −0.03 | +0.002 | −0.002 |
| | −0.14 | −0.09 | −0.007 | −0.005 |
| | −0.02 | 0.00 | −0.001 | 0.000 |
| | −0.06 | −0.14 | −0.003 | −0.007 |
| **Experimental standard deviation** | **0.070 3** | | **0.003 5** | |

*Note to Table 3: From a statistical point of view, the standard deviation on the first and second days of winter for a flowrate of 3 L/min is inconsistent with the range of variation. Therefore, the measurement results on the second day in the highlighted columns were regarded as outliers and were not adopted.*

*Table 4 Results of relative error measurement in summer*

*Table 5 Summary of experimental standard deviation (bold values were used for uncertainty evaluation)*

| Flowrate (L/min) | Winter | Summer |
| --- | --- | --- |
| Maximum flowrate (45) | **0.037 2 L** | 0.007 9 L |
| Middle flowrate (18) | **0.007 5 L** | 0.004 0 L |
| Minimum flowrate (3) | 0.003 1 L | **0.003 5 L** |

As shown in Tables 3 and 4, the experimental standard deviation was larger in winter for all flowrates. A possible cause is the change in temperature of the liquid during measurement being larger in winter than in summer. In particular, for the minimum flowrate, the variation in repeatability on the second day of winter (February 14, 2018) was extremely large compared to that on the first day of winter. The experimental standard deviation on the second day was three times larger than that on the first day. The relative error on the second day was excluded from the evaluation because the measurement environment was possibly not sufficiently stable due to a sudden change in liquid temperature in the test of the minimum flowrate at that time. The standard uncertainty due to repeatability was evaluated using the larger value (highlighted in Table 5) of the experimental standard deviation at each flowrate in winter and summer obtained from the evaluation results. The standard uncertainty is obtained using equations (32), (33), and (34) for the maximum, middle, and minimum flowrates, respectively, because the regular test is performed using three repeated measurements. Moreover, the sensitivity coefficient is the inverse of the nominal capacity of the standard tank, as shown in Section 3.4.1.

The standard uncertainty of the relative error due to repeatability was estimated to be constant values, as shown in Table 6, which depend on the nominal capacity of the standard tank used.

*Table 6 Standard uncertainty of error of indication due to repeatability*

### 3.5 Equipment used for experiment

Table 7 shows the specifications of the standard tanks used in the experiment. Table 8 shows an overview of the fuel dispensers used in the experiment. Figures 8 and 9 show photographs of the standard tanks and the experiment being conducted, respectively.

*Table 7 Specifications of the standard tanks used in the experiment*

| Nominal capacity | 200 L (maximum flowrate) | 50 L (middle flowrate) | 5 L (minimum flowrate) |
| --- | --- | --- | --- |
| Scale range | 199.5 - 200.5 L | 49.5 - 50.5 L | 4.7 - 5.3 L |
| Scale interval | 0.01 L | 0.01 L | 0.01 L |
| Material | Stainless steel | Stainless steel | Stainless steel |

*Table 8 Overview of the fuel dispensers used in the experiment*

| Parameter | Winter | Summer |
| --- | --- | --- |
| Test dates | Feb. 13 to 14, 2018 (Winter) | Aug. 2 to 3, 2018 (Summer) |
| Test site | Company X | Company Y |
| Test liquid | Gasoline | Kerosene |
| Resolution | 0.01 L | 0.001 L |
| Test flowrate — Maximum flowrate | 45 L/min | 45 L/min |
| Test flowrate — Middle flowrate | 18 L/min | 18 L/min |
| Test flowrate — Minimum flowrate | 3 L/min | 3 L/min |

![](../figures/fig-p018-01.png)

*Figure 8 Standard tanks used in the experiment (from left to right: 200 L, 50 L and 5 L)*

![](../figures/fig-p018-02.png)

*Figure 9 The experiment being conducted. The test liquid delivered from the fuel dispenser under test is being poured into the standard tank.*

*Table 9 Uncertainty budget (maximum flowrate, 200 L standard tank)*

*Table 10 Uncertainty budget (middle flowrate, 50 L standard tank)*

| Uncertainty source | Type | Standard uncertainty $u$ | Sensitivity coefficient $c$ | $c \times u$ |
| --- | --- | --- | --- | --- |
| Resolution of EUT | B | 0.000 29 L | $1/V_{\text{ref}} = 0.005\text{ L}^{-1}$ | 0.000 1 % |
| Temperature difference between EUT nozzle outlet and test liquid in standard tank | B | 0.202 K | $\alpha = 0.001\ 1\text{ K}^{-1}$ | 0.022 2 % |
| Thermal expansion coefficient of standard tank material | B | $0.000\ 004\ 8\text{ K}^{-1}$ | $T_{\text{tank}} - T_{\text{base}} = 17\text{ K}$ | 0.008 2 % |
| Reading of standard tank thermometer | B | 0.029 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.000 1 % |
| Error of thermometer for standard tank | B | 0.38 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.001 8 % |
| Temperature distribution of test liquid in standard tank | B | 0.058 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.000 3 % |
| Reading of standard tank | B | 0.000 29 L | $1/V_{\text{ref}} = 0.005\text{ L}^{-1}$ | 0.000 1 % |
| Error of standard tank | B | 0.012 9 % | — | 0.012 9 % |
| Repeatability of error of indication | A | 0.021 5 L | $1/V_{\text{ref}} = 0.005\text{ L}^{-1}$ | 0.010 7 % |
| **Combined standard uncertainty** | | | | **0.029 1 %** |
| **Coverage factor $k$ (95 %)** | | | | **2** |
| **Expanded uncertainty** | | | | **0.058 %** |

| Uncertainty source | Type | Standard uncertainty $u$ | Sensitivity coefficient $c$ | $c \times u$ |
| --- | --- | --- | --- | --- |
| Resolution of EUT | B | 0.000 29 L | $1/V_{\text{ref}} = 0.02\text{ L}^{-1}$ | 0.000 6 % |
| Temperature difference between EUT nozzle outlet and test liquid in standard tank | B | 0.202 K | $\alpha = 0.001\ 1\text{ K}^{-1}$ | 0.022 2 % |
| Thermal expansion coefficient of standard tank material | B | $0.000\ 004\ 8\text{ K}^{-1}$ | $T_{\text{tank}} - T_{\text{base}} = 17\text{ K}$ | 0.008 2 % |
| Reading of standard tank thermometer | B | 0.029 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.000 1 % |
| Error of thermometer for standard tank | B | 0.38 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.001 8 % |
| Temperature distribution of test liquid in standard tank | B | 0.058 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.000 3 % |
| Reading of standard tank | B | 0.000 29 L | $1/V_{\text{ref}} = 0.02\text{ L}^{-1}$ | 0.000 6 % |
| Error of standard tank | B | 0.012 9 % | — | 0.012 9 % |
| Repeatability of error of indication | A | 0.004 3 L | $1/V_{\text{ref}} = 0.02\text{ L}^{-1}$ | 0.008 6 % |
| **Combined standard uncertainty** | | | | **0.028 4 %** |
| **Coverage factor $k$ (95 %)** | | | | **2** |
| **Expanded uncertainty** | | | | **0.057 %** |

| Uncertainty source | Type | Standard uncertainty $u$ | Sensitivity coefficient $c$ | $c \times u$ |
| --- | --- | --- | --- | --- |
| Resolution of EUT | B | 0.000 29 L | $1/V_{\text{ref}} = 0.2\text{ L}^{-1}$ | 0.005 8 % |
| Temperature difference between EUT nozzle outlet and test liquid in standard tank | B | 0.202 K | $\alpha = 0.001\ 1\text{ K}^{-1}$ | 0.022 2 % |
| Thermal expansion coefficient of standard tank material | B | $0.000\ 004\ 8\text{ K}^{-1}$ | $T_{\text{tank}} - T_{\text{base}} = 17\text{ K}$ | 0.008 2 % |
| Reading of standard tank thermometer | B | 0.029 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.000 1 % |
| Error of thermometer for standard tank | B | 0.38 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.001 8 % |
| Temperature distribution of test liquid in standard tank | B | 0.058 K | $\beta = 0.000\ 048\text{ K}^{-1}$ | 0.000 3 % |
| Reading of standard tank | B | 0.000 29 L | $1/V_{\text{ref}} = 0.2\text{ L}^{-1}$ | 0.005 8 % |
| Error of standard tank | B | 0.012 9 % | — | 0.012 9 % |
| Repeatability of error of indication | A | 0.002 0 L | $1/V_{\text{ref}} = 0.2\text{ L}^{-1}$ | 0.040 8 % |
| **Combined standard uncertainty** | | | | **0.049 6 %** |
| **Coverage factor $k$ (95 %)** | | | | **2** |
| **Expanded uncertainty** | | | | **0.099 %** |

*Table 11 Uncertainty budget (minimum flowrate, 5 L standard tank)*

## 4 Summary of uncertainty estimation and discussion

Tables 9 to 11 show the uncertainty budgets, which contain the standard uncertainties and sensitivity coefficients of each uncertainty source obtained in the previous sections.

Based on the results of the experiments at the maximum, middle, and minimum flowrates, which are commonly used in fuel dispensers, the relative expanded uncertainty is 0.057 % to 0.099 %. This confirms that the accuracy test of fuel dispensers at NMIJ can be performed with an expanded uncertainty of less than 0.10 % (coverage factor $k = 2$) over the entire flowrate range.

The main sources of uncertainty were the uncertainty due to the temperature difference between the test liquid at the outlet of the EUT nozzle and the test liquid in the standard tank, the error of the standard tanks, and repeatability. When the 5 L standard tank was used for the small flowrate, repeatability was the major error source, giving the minimum limit of uncertainty in the volume measurement with a standard tank, as shown in Table 11. The above result indicates that it is effective to increase the number of repeated measurements in a test using a small standard tank to reduce the uncertainty of the accuracy test. Furthermore, the temperature of the test liquid at the EUT outlet nozzle, which is the transfer point, is not measured in the regular accuracy test procedure. Therefore, the temperature difference between the liquid at the outlet of the EUT nozzle and the liquid in the standard tank is an uncertainty source. To solve this problem, the accuracy test procedure can be modified to include a measurement of the temperature of the test liquid at the outlet of the EUT nozzle. Fuel dispensers are installed outdoors, and thus the results of accuracy tests are supposed to be significantly affected by the external environmental conditions. In the present study, the experiments were conducted in summer and winter, which give the most severe conditions in terms of temperature stability. Thus, the collected experimental data contain sufficient information to make a precise evaluation. This supports the validity of the estimated uncertainty.

## 5 Conclusions

OIML R 117 specifies that the MPE for fuel dispensers is 0.5 %. In the accuracy test evaluated here, the expanded uncertainty was less than 1/5 of the MPE (0.1 %). It was confirmed that the accuracy test at NMIJ using standard tanks (5 L to 200 L) in the range of generally used maximum to minimum flowrates can achieve an expanded uncertainty of less than 0.1 %, as required in OIML R 117. The calibration and measurement capabilities of NMIJ were verified to satisfy the expanded uncertainty required by the OIML Recommendation.

## Acknowledgements

The authors would like to thank TATUNO Corporation and Tokico System Solutions, Ltd. for their contributions to the experiment. We would also like to express our deepest gratitude to Dr. Hideyuki Tanaka and Dr. Katsuhiro Shirono of AIST/NMIJ for providing valuable advice on the analysis of variance.

## References

[1] JIS B 8572-1:2008 Fuel oil flow meters – Measuring instruments used in transaction or certification – Part 1: Fuel dispensers for motor vehicles, Japanese Standards Association.

[2] OIML R 117:2019 Dynamic measuring systems for liquids other than water.

[3] ISO/IEC 17025:2017 General requirements for competence of testing and calibration laboratories.

[4] OIML-CS PD-04 Edition 2: Assessment and approval of Test Laboratories.

[5] A. Almeida, N. Almeida, E. Batista, E. Filipe and C. Reis, National comparison on verification of fuel dispensers, 16th International Congress of Metrology, 2013.

[6] E. Batista, M. Condeco, A. Almeida, J. Alves e Sousa and I. Godinho, Performance study in fuel dispensers in the field of volume measurements, OIML Bulletin, Vol. 60, No. 2, pp. 5-8, 2019.

[7] K. Toda, Y. Terao and W. Kaminaga, Evaluation of Measurement Uncertainty in Accuracy Test for Fuel Dispensers, AIST Bulletin of Metrology, in print (in Japanese).

[8] Evaluation of measurement data – Guide to the expression of uncertainty in measurement, OIML G 1-100:2008.
