---
pubid: OIML Bulletin 2021-04-02
issue: 2021/04
seq: 1
title: Influential factors on the calibration accuracy of ventilators
authors:
- Jie Sun, Xiang Ding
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
  - 971.0
  - 1933.0
  - 1726.0
  - 2462.0
  width_px: 629
  height_px: 441
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 250.0
  - 776.0
  - 1009.0
  - 1110.0
  width_px: 633
  height_px: 278
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 417.0
  - 1771.0
  - 1459.0
  - 2464.0
  width_px: 868
  height_px: 577
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 970.0
  - 285.0
  - 1830.0
  - 746.0
  width_px: 717
  height_px: 384
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 91.0
  - 286.0
  - 1008.0
  - 675.0
  width_px: 764
  height_px: 324
source_pdf: oiml_bulletin_october_2021.pdf
series_continuation: false
---

# Influential factors on the calibration accuracy of ventilators

**Jie Sun, Xiang Ding**

## Abstract

Ventilators are important life supporting machines and they are widely used in the treatment of COVID-19.

Inaccurate output of ventilators may be fatal to patients. It is necessary and useful to periodically calibrate ventilators to ensure their accuracy and reduce the medical risk. The principle of the flow sensor and the oxygen sensor is introduced, and the influential factors on the calibration accuracy are analyzed. Experimental results show that the correction mode and the gas type should be strictly set when calibrating the tidal volume of a ventilator. It is also important to select a test lung with the appropriate compliance parameter and a filter with adequate ventilation performance. It is necessary to pay close attention to a possible performance change of the oxygen sensor and calibrate it with standard gases if necessary.

Key words: ventilator; ventilator tester; tidal volume; oxygen concentration

## 1 Introduction

A ventilator is a mechanical ventilation machine used to treat respiratory insufficiency or failure in emergency treatment, surgery and rehabilitation [1]. Since the COVID-19 pandemic broke out, ventilators have been widely used in the treatment of severely ill patients. The clinical risk of ventilators is determined by the application scenario, the disease type, the severity level (whether there is autonomous respiration), the ventilation modes (invasive or non-invasive), etc. According to the international standard ISO 14971:2007 Medical devices - Application of risk management to medical devices [2], the risk index of the ventilator can reach 12, indicating a high medical risk. The accuracy of many parameters such as the tidal volume and the oxygen concentration has a strong impact on the therapeutic effect and even life safety [3,4]. Due to the diversity of ventilators and their different application scenario, it is not possible to use the same criterion to evaluate each type. In China, there are calibration guidelines for different types of ventilators. They are calibrated according to guidelines and users’ requirements rather than verified compulsively. It has been a consensus that periodical calibration is necessary to ensure the accuracy of ventilators and reduce the medical risk, especially when they are massively used in the global COVID-19 pandemic.

Many factors influence the calibration accuracy of ventilators: the ventilator tester, the test lung, and the filter are all possible error sources. Their influences on the tidal volume and the oxygen concentration are investigated by experiments. Conclusions and suggestions are given to guide the calibration practice of ventilators.

## 2 Influence of the ventilator tester

### 2.1 Principle of ventilator testers

Ventilator testers are used to test the metrological performance of ventilators by manufacturers, hospitals and metrological laboratories. There are a number of commercial options, such as the Fluke VT-PLUS, or the Imtmedical PF-300. The National Institute of Metrology of China has also developed a ventilator tester (NIM-HC-03), which is intended for the calibration of critical care ventilators, emergency and transport ventilators, and non-invasive ventilators, which are traceable to national measurement standards, shown in Figure 1.

HEALTH Influential factors on the calibration accuracy of ventilators JIE SUN, XIANG DING, WENLI LIU Center for Medical Metrology, National Institute of Metrology, P.R. China 5 Figure 1: NIM-HC-03 ventilator tester

![](../figures/fig-p006-01.png)

6

### 2.2.1 Correction mode

According to the equation of state for an ideal gas, the volume of a fixed mass of gas is related to its pressure and temperature. The environmental temperature, humidity, and atmospheric pressure all influence the measurement result of the tidal volume. Usually, there are different options of correction modes in ventilator testers which can be used to minimize the error caused by environmental factors:

ATP: Automatic temperature and pressure correction mode. The measurement result of the tidal volume is corrected in line with the conditions of environmental temperature and atmospheric pressure. There are also ATPD mode (dry air) and ATPS mode (saturated moist air).

BTPS: The result is corrected in line with the conditions of environmental atmospheric pressure, standard human body temperature 37 °C and saturated moist air. STPD0: The result is corrected to 0 °C, standard atmospheric pressure and dry air, also referred to as the “0/1013” mode in some testers, such as the PF-300.

The results at different modes can be derived from each other:

(2) (3) (4) where QBTPS, QATPS, QSTPD0 and QATPD are the tidal volumes at the BTPS mode, ATPS mode, STPD0 mode and ATPD mode respectively, p is the atmospheric pressure, pH2O is the saturated vapor pressure, t is the environmental temperature, 310.15 is the normal body temperature in K, 273.15 is the conversion from C to K, 760 standard atmospheric pressure in mmHg, and 47 is the partial pressure of water in mmHg in saturated air at 37 °C.

In order to investigate the influence of different correction modes on the result of the tidal volume, four ventilator testers were used to measure the tidal volume of the same active servo lung (ASL5000) under A differential pressure sensor is usually used to measure the gas flow rate, which is used by the VT PLUS and PF-300 ventilator testers. The gas flow rate is approximately proportional to the pressure difference between the two sides of the restrictor (pore plate) of the sensor over a certain range of flow rate. The gas flow rate value is obtained by measuring the pressure difference at points upstream and downstream of the restrictor while the gas is flowing [5]. The principle is shown in Figure 2.

Theoretically, the pressure difference Dp can be calculated as:

(1) where c1 and c2 are constants determined by the geometric structure of the restrictor, η is the gas dynamic viscosity, Q, is the gas flow rate, and r is the gas density.

The pressure difference depends on the geometric structure of the restrictor, the value of the gas viscosity, the gas flow rate, and the gas density, while the gas viscosity coefficient and the gas density are determined by the gas type, the environmental temperature, and humidity. Thus, the gas type and the environmental parameters should be set and measured accurately to reduce the error while using a ventilator tester to calibrate the gas flow rate.

### 2.2 Influence on the tidal volume

The settings of the gas type and the correction mode have an obvious influence on the measurement result of the flow rate. The tidal volume is derived by integrating or accumulating the flow rate over time. Thus, the result of the tidal volume is also influenced by the gas type and the correction mode.

Figure 2: Principle of the differential pressure sensor

![](../figures/fig-p007-01.png)

7 conditions of room temperature, standard atmospheric pressure, and dry air. The results are shown in Table 1. The software interface of the ASL5000 is shown in Figure 3 and the device was operated in ATP mode.

It can be observed from Table 1 that the results of the tidal volume obtained by four ventilator testers are strongly dependent on the correction mode. If the Table 1: Results of tidal volume at different correction modes (Unit: mL) Figure 3: Software interface of the ASL5000 at a tidal volume of 500 mL ventilator testers are set to the same mode as the ASL5000, the testers give similar results to the test lung. Otherwise, there is a large error in the measurement of tidal volume and it increases as the tidal volume increases. It is indicated that the correction mode of the ventilator testers should be set to be the same mode as the ventilator under calibration.

![](../figures/fig-p008-01.png)

8

### 2.3 The influence on the oxygen concentration

Electrochemical sensors (oxygen batteries) are used to measure the oxygen concentration in ventilator testers. The concentration value is obtained by measuring the electric current generated by the chemical reaction between the electrochemical material in the sensor and the oxygen molecule in the air. Since the reaction is irreversible, the sensitivity of the sensor will continue to decrease as the electrochemical material is consumed in daily use, leading to a larger and larger measurement error in the oxygen concentration. Usually, the life span of the sensors in ventilator testers is 1 year.

A PF-300 ventilator tester was used to measure the standard gases whose oxygen concentration is 21 % and 99 % (volume by volume concentration) in 6 successive months. The results are shown in Table 3.

It can be observed from Table 3 that the measured result of the oxygen concentration obviously decreases with time. It suggests that the sensors should be calibrated with standard gases before they are used to calibrate a ventilator, even within their lifetime. Expired sensors should be replaced with new ones and also calibrated with standard gases before use.

### 2.2.2 The gas type

Equation (1) shows that the measurement result of the flow rate is also influenced by the gas viscosity and the gas density, which are determined by the gas type [6]. Commercial ventilator testers have options for gas type settings,, including nitrogen, oxygen, air, carbon dioxide, etc.

In order to investigate the influence of the gas type on the result of the tidal volume, a VT PLUS ventilator tester and a PF-300 ventilator tester were used to measure the tidal volume of the ASL5000 at room temperature, standard atmospheric pressure, and dry air. The results are shown in Table 2. The oxygen concentration in the air is 21 % (volume by volume concentration).

It can be observed from Table 2 that the gas type has a strong impact on the measurement results. If the gas type is not correctly set in the ventilator testers, there will be a significant error in the result of the tidal volume. The measurement error is related to the density and the viscosity coefficient. It is required that the gas type of ventilator testers should be set according to the real gas type used for the calibration.

Table 2: Results of tidal volume vs. different gas type (Unit: mL) Table 3: Measurement results of oxygen concentration

9 airway resistance R is defined as the pressure generated in per unit flow rate.

The compliance and the elastic resistance are reciprocal. A larger elastic resistance means that the elastic tissue is harder to expand and corresponds to lower compliance, and vice versa.

### 3.2 Influence of the compliance on the tidal

volume

### 3.2.1 Testing conditions

The testing conditions for calibrating the tidal volume of ventilators are recommended in IEC 60601.2.12:2009 Medical Electrical Equipment - Part 2-12: Particular Requirements for the Safety of Lung Ventilators - Critical Care Ventilators [8]. The compliance and the airway resistance should be adjusted according to the requirements listed in Table 4. Vt denotes the tidal volume.

It should be noted that some test lungs do not allow the airway resistance to be adjusted and the compliance, or their specifications cannot meet the requirement for the testing conditions recommended in IEC 60601.2.12:2009.

## 3 Influence of the test lung

### 3.1 Principle of test lungs

Test lungs are designed to simulate the breathing of human lungs, used as auxiliary equipment in the calibration of ventilators. Test lungs can be classified as being either passive test lungs or active test lungs. The former can only work with ventilators or external dynamic sources and simulate certain types of respiration, while the latter can actively simulate more types of respiration.

Passive test lungs (shown in Fig 4) are frequently used in the calibration of ventilators. They usually adopt the structure of a clamp and an air bag. The air bag is replaceable to simulate different tidal volumes. The flexibility of the clamp is adjustable to simulate different compliance conditions. Passive test lungs are cheaper and simpler in structure than active test lungs, but they cannot simulate autonomous respiration of patients and cannot be used to evaluate the synchronization performance of ventilators.

Compliance and airway resistance are two major parameters of test lungs.

The lung and the thoracic cage are elastic. The compliance is used to characterize the elastic resistance [7], defined as the gas volume contained in per unit pressure:

C =DV/DP (5) where C is the compliance, V is the volume change caused by pressure change, and P is the pressure change.

The gas has to overcome the ventilation resistance to enter or exit the pulmonary alveolus. Pulmonary ventilation resistance can be divided into elastic resistance and non-elastic resistance. The former includes the elastic resistance of the lung and the thorax, and the latter includes the airway resistance, the inertial resistance, and the viscous resistance of tissue. The Table 4: Testing conditions recommended in IEC 60601.2.12:2009 Note: The accuracy of the airway resistance and compliance applies to the full measurement range. Figure 4: Typical passive test lungs

![](../figures/fig-p010-01.png)

10 compliance at each calibration point. The larger the tidal volume is, the greater is the impact of the compliance on the result.

### 3.2.2 Calibration results of different ventilators at

different compliances A PF-300 ventilator tester was used to calibrate three ventilators, with a QuickLung used as the load. The ventilator was set to work in the VCV mode. The respiratory frequency was 20 per minute. I:E = 1:2;

PEEP = 0.2 kPa; FiO2 = 40 %. The ventilator tester was set to work in the BTPS mode, and the gas type was set as Ari/O2-Auto mode. The airway resistance of the test lung was 2 kPa/(L·s-1). The compliance was set to be 100 mL/kPa, 200 mL/kPa, and 500 mL/kPa. The tidal volume of 500 mL was calibrated and the results are shown in Table 7, from which it can be observed that the measurement result of the tidal volume increases with the compliance at the calibration point of 500 mL for all ventilators.

## 4 Filter

The filter is used to reduce particles and condensed water. The filter is usually required to be installed between the ventilator and the inlet of the ventilator tester in order to protect internal sensors. As a consumable device, its ventilation performance varies with time and the purity of passing gas flow. Thus, the calibration result of the tidal volume is also influenced by the filter. It is recommended that filters with adequate ventilation performance should be installed in the airway when calibrating ventilators.

### 3.2.2 Calibration results of the same ventilator at

different compliances A PF-300 ventilator tester was used to calibrate a Fabius plus XL ventilator. A QuickLung was used as the load with adjustable compliance. The ventilator tester, the ventilator, and the test lung were connected in the way shown in Figure 5.

The ventilator was set to work in the VCV (volumecontrolled ventilation) mode. The respiratory frequency is 20 per minute. I:E = 1:2; PEEP = 0.2 kPa; FiO2 = 40 %. The ventilator tester was set to work in the BTPS mode, and the gas type was set as Ari/O2-Auto mode. The airway resistance of the test lung was 2 kPa/(L·s-1). The compliance was set to 100 mL/kPa, 200 mL/kPa, and 500 mL/kPa. The tidal volumes of 400 mL, 500 mL, and 600 mL were calibrated. The results are shown in Table 5. In order to investigate the stability of the measurement results, the measurement was repeated over 4 successive weeks using the same instruments, methods, and conditions The calibration point of the tidal volume was fixed at 500 mL. The results are shown in Table 6. It can be observed from Table 5 and Table 6 that the measured values of the tidal volume increase with the Figure 5: Connection of the ventilator calibration system Table 5: Results of tidal volume of the same ventilator

![](../figures/fig-p011-01.png)

11 Ventilators are high risk medical devices and the accuracy of the output parameters is crucial to patients’ life safety. Periodical calibration is a necessary and useful method to ensure their quality within the life span. Considering the high risk level, it is suggested that the OIML may consider drafting a Recommendation or Document to serve as a guideline for quality management of ventilators.

## References

[1] Hajed Al-Otaibi, Khalid Ansari, Faraz Farooqi.

Evaluation of mechanical ventilators’ accuracy in clinical settings: A quality control study.[J] Saudi Critical Care Journal, 2019, 3(4): p123-128

[2] ISO 14971: 2007 Medical devices - Application of risk management to medical devices[S].

International Organization for Standardization, 2007

## 5 Conclusions

It is necessary to calibrate ventilators periodically to ensure the accuracy of their output parameters such as the tidal volume and the oxygen concentration. The influence of ventilator testers and test lungs on the calibration results of the tidal volume and the oxygen concentration were investigated by experiments. In order to reduce the measurement error, it is recommended that:

1) The correction mode should be set to be the same as the ventilator. The gas type should also be set correctly;

2) The compliance of the test lung should be set according to the recommendation in IEC 60601.2.12:2009;

3) The oxygen sensor should be within its life span and calibrated with standard gases before use;

4) The filter should be in good condition and have adequate ventilation performance.

Table 6: Calibration results of three ventilators at a calibration point of 500 mL Table 7: Results of tidal volume of different ventilators

12

[6] Hopster Klaus, Bertone Cristina, Driessen Bernd. Evaluation of the effects of gas volume and composition on accuracy of volume measurement by two flow sensors and delivery by a piston-driven large-animal ventilator.[J] American Journal of Veterinary Research, 2019, 80(2): p135-143

[7] Dale R. Bergren. Modeling rapidly adapting pulmonary stretch receptor activity to step-wise and constant pressure inflation of the lungs.[J] Respiratory Physiology & Neurobiology, 2020, 276

[8] IEC 60601.2.12 Medical Electrical Equipment - Part 2-12: Particular Requirements for the Safety of Lung Ventilators - Critical Care Ventilators[S].

International Electrotechnical Commission, 2009.

[3] Leonardo Govoni Raffaele L Dellaca Oscar Peñuelas, et al. Actual performance of mechanical ventilators in ICU: a multicentric quality control study.[J] Medical Devices: Evidence and Research, 2012, 2012: p111-119

[4] Ottaviani Valeria; Veneroni Chiara; Dell’Orto Valentina. Accuracy of volume and pressure delivery by mechanical ventilators in use in neonatal intensive care units: A quality control study.[J] Pediatric Pulmonology, 2020, 55(8):

p1955-1962

[5] Koichi Igarashi, Kenji Kawashima, Toshiharu Kagawa. Development of simultaneous measurement system for instantaneous density, viscosity and flow rate of gases.[J] Sensors and Actuators A: Physical, 2007, 140(1): p1-7
