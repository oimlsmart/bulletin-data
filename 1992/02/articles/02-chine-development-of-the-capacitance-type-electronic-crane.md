---
pubid: OIML Bulletin 1992-02-02
issue: 1992/02
seq: 2
title: CHINE - Development of the capacitance type electronic crane scale, by XU PINGJUN
authors:
- Xu Pingjun
lang: en
section: null
kind: article
era: image
pages:
  from: 18
  to: 23
figures:
- file: figures/fig-p020-01.png
  page: 20
  bbox:
  - 286.0
  - 319.0
  - 1731.0
  - 1228.0
  width_px: 1806
  height_px: 1136
- file: figures/fig-p021-01.png
  page: 21
  bbox:
  - 629.0
  - 473.0
  - 1424.0
  - 1867.0
  width_px: 994
  height_px: 1743
- file: figures/fig-p023-01.png
  page: 23
  bbox:
  - 580.0
  - 871.0
  - 943.0
  - 2234.0
  width_px: 454
  height_px: 1703
- file: figures/fig-p023-02.png
  page: 23
  bbox:
  - 1159.0
  - 850.0
  - 1462.0
  - 2124.0
  width_px: 379
  height_px: 1593
source_pdf: 1992-bulletin-127.pdf
series_continuation: false
---

SUMMARY - The capacitance type electronic crane scale is characterized by the introduction of the capacitance type load cell and coding circuits, and the success in application of a microprocessor system.

Resolutions can be chosen conveniently to be 0.1, 0.2, 0.5, and 1, 2, 5 kg. The accuracy requirements of OIML class III scale can be met. Radio transmission makes operation of the scale convenient and flexible to satisfy entirely operation requirements under various conditions.

## 1. General description

The capacitance ORS type electronic crane scale was developed by China Zhengshou Electronic Crane Scale Factory and granted China national patent. The pattern of the scale has been approved by the metrology service of China, and its weighing accuracy can meet the requirements of OIML class III.

## 2. Structure and Composition

The ORS type electronic crane scale is composed of two parts: the scale body and the weighing indicator. Its system framechart is shown in Figure 1.

The scale body structure, showed in Figure 2, comprises hanging parts (such as hanging ring and hook), outer cover, capacitance type load cell, temperature sensor, coder, radio transmitter, power supply, etc.

The capacitance type load cell consists of a proving ring, a variable gap capacitance sensor, a LC oscillating circuit with stable features. The proving ring has the shape of an oblate with the plates of the capacitance sensor fixed in the internal cavity with the oscillating circuit board on one side. The effects of wire parametric variation upon the performance of the load cell was eliminated since the wire which connects he capacitance sensor with the oscillating circuit is very short. The load cell is incorporated in a sealed metal hood that is filled with dry nitrogen gas in order to maintain its long-term stability.

The load cell is mounted in the outer cylindrical cover through higher and lower joining parts. There are shear diaphragms fixed in the lower part of the outer cover to deliver side force and torque onto the outer cover. The sealed outer cover not only provides mechanical pro-

![](../figures/fig-p020-01.png)

Fig. 1 - Principle framechart.

tection, but also exempts the load cell from direct effects by adverse surroundings. The higher joining part is joined with a hanging ring by means of a hinge that has a needle bearing. The lower part is joined with the hanging hook using a universal joint with a needle bearing. The effects of interference force moment, torque and side force upon the load cell is abated to a negligible extent by such a structure.

The weighing indicator consists of a radio receiver, a microprocessor, a display device, a printer, a key-board, a calibration switch, etc. A RS-232c interface also can be provided if required. In essence, it is a small and exquisite microcomputer for special use with perfect functions and various supplementary devices.

## 3. Operation Principle

A certain deformation KP (K is the coefficient determined by the structure of the proving ring and the elastic modulus of material) will be generated when the load (i.e. weight) P of the object is applied. A corresponding air gap length $ \delta_{0}+K P $ will be formed between the two plates of the capacitor $ (\delta_{0} $ is the initial air gap length of the capacitance sensor). Then the capacity of the sensor will be:

$$
C = \frac {\varepsilon_ {0} \varepsilon A}{\delta_ {0} + K P}
$$

$ \varepsilon_{o} $ is the vacuum permittivity, $ \varepsilon_{o}=8. 8 5 \times1 0^{-1 2} \mathrm{~ F / m} $

$ \varepsilon $ is the relative permittivity and $ \varepsilon=1. 0 0 0 6 8 $ when the medium is dry nitrogen A is the effective area of the plates of the capacitance sensor.

![](../figures/fig-p021-01.png)

Fig. 2 - The scale body structure.

1 - hanging ring, 2 - axle, 3 - joining part, 4 - proving ring, 5 - capacitance sensor, 6 - outer cover, 7 - bearing diaphragm, 8 - joining part, 9 - universal joint, 10 - hanging hook.

The frequency generated in an LC oscillating circuit which is comprised by the capacitor C and inductor L will be

$$
f = \frac {1}{2 \pi \sqrt {L \left(C ^ {\prime} + C\right)}} = \frac {1}{2 \pi \sqrt {L \left(C ^ {\prime} + \frac {\varepsilon_ {0} \varepsilon A}{\delta_ {0} + K P}\right)}}
$$

where C' is the distributed capacity of the sensor.

The influence of electric field distortion around the capacitance sensor has been omitted here.

As P $ \geq0 $ f will obviously be a single-valued monotone function of P. The frequency signal and the scale body temperature signal from the temperature sensor are converted into binary and serial digital signals by a coder, then transferred into the microprocessor in the weighing indicator via the radio transmitter and receiver or the signal cable. The linearization for the weight signals, the compensation for the temperature according to the temperature signals, the offset and digital filtering for the creep of load cell and other mathematic treatment are done by the microprocessor. The output for actual and accurate weight value of the object will be processed by the weighing indicator on to the display, printer or RS-232c interface. The operation program flowchart of weighing indicator is shown in Figure 3.

## 4. Error Analysis of the Load Cell

The main error source of the ORS capacitance type electronic crane scale is concentrated in the load cell itself. Such errors are typically due to creep, hysteresis and non-repeatability.

The main external factor which can affect the characteristics of the capacitance type load cell of the ORS electronic crane scale is the environment temperature. The variations of the elastic modulus of the proving ring and of the distributive capacitance as well as the inductance caused by the temperature will be corrected by the microprocessor according to the temperature signal. Therefore, the long-term stability of ORS capacitance type electronic crane scale depends on the stability of all parameters in the oscillating circuit of the load cell.

To maintain the long-term stability of the load cell it is very important to manufacture stable inductors by all means of technology.

## 5. Summary of the features of the ORS crane scale

(1) Wide output range, high resolution and excellent repeatability of the capacitance type load cell. The scale has a resolution better than 1 part in 100 000. Its repeatability is better than 0.01 %. Software can be used to compensate the system errors that might be described by the mathematics.

(2) The LC signal conversion circuit allows frequency modulation and the signals of the load cell can be transmitted in frequency and digital form. The transmitted data are not influenced by the decay and the wave-form distortion of the signals.

(3) The ability of antijamming and the accuracy are improved as no linear operational amplifier or analog-digital converter are employed in the system.

(4) The system is easy to operate. The ORS type electronic crane scale can be connected to different types of weighing indicators to meet the users' requirements.

![](../figures/fig-p023-01.png)

![](../figures/fig-p023-02.png)

Fig. 3 - The flowchart of the meter's operational sequence.

The desk-top weighing indicator, AC powered, is applicable at fixed locations such as office or crane control-room, and a bright display using fluorescent digital tubes is normally adopted. Generally a liquid crystal display is used in the portable weighing indicator which is supplied by a cadium-nickel battery and can be operated continually for 15 hours after being charged. Both indicators are capable of recording 990 times weighing results for 10 kinds of goods, and the weighing results can be printed out at time by the micro-needle printer of 16 rows that is supplied in the indicator. The indicator has a negative-weighing function to display the weight of the object taken off from the hanging hook directly. It is very convenient to control the casting weight while casting. The resolution interval d or the verification interval e of the scale can be chosen by the weighing indicator automatically. The interval d can also be set to 0.1, 0.2, 0.5, 1, 2 and 5 kg by use of the keyboard conveniently in order to offer enough high resolution while weighing minor objects and retain measuring accuracy.

The weighing indicator with a RS-232c interface can communicate with a computer system to transfer weighing results into computer-aided control systems or to make it possible that the computer controls the electronic crane scale. The large-size display interface on the weighing indicator can be connected with a giant LED display with words being 200 mm high, which is applicable to large workshops. The pocket-size weighing indicator, weighing only 1 kg, has the dimensions of $ 2 0 0 \times8 0 \times4 0 $ mm, an 8-digit LCD display with accumulation possibility and is suitable for out-door operation.

The radio communication frequency of the ORS type electronic crane scale conforms to the stipulations formulated by National Radio Supervision Committee of China. The emission power is less than 0.5 W and allows a transmission distance of more than 300 metres.
