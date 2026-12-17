---
pubid: OIML Bulletin 2012-04-02
issue: 2012/04
seq: 2
title: A comparison among the new residential smart static gas meters
authors:
- Furio Cascetta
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
  - 263.0
  - 302.0
  - 961.0
  - 641.0
  width_px: 582
  height_px: 282
- file: figures/fig-p007-02.png
  page: 7
  bbox:
  - 262.0
  - 853.0
  - 987.0
  - 1067.0
  width_px: 604
  height_px: 178
- file: figures/fig-p007-03.png
  page: 7
  bbox:
  - 261.0
  - 1230.0
  - 988.0
  - 1452.0
  width_px: 606
  height_px: 185
- file: figures/fig-p009-01.png
  page: 9
  bbox:
  - 262.0
  - 527.0
  - 1001.0
  - 895.0
  width_px: 616
  height_px: 307
- file: figures/fig-p009-02.png
  page: 9
  bbox:
  - 1135.0
  - 619.0
  - 1696.0
  - 982.0
  width_px: 467
  height_px: 302
- file: figures/fig-p009-03.png
  page: 9
  bbox:
  - 1136.0
  - 1206.0
  - 1698.0
  - 1576.0
  width_px: 468
  height_px: 308
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 961.0
  - 295.0
  - 1863.0
  - 864.0
  width_px: 751
  height_px: 474
- file: figures/fig-p010-02.png
  page: 10
  bbox:
  - 958.0
  - 1052.0
  - 1862.0
  - 1642.0
  width_px: 754
  height_px: 491
- file: figures/fig-p010-03.png
  page: 10
  bbox:
  - 959.0
  - 1851.0
  - 1861.0
  - 2428.0
  width_px: 752
  height_px: 481
source_pdf: oiml_bulletin_oct_2012.pdf
series_continuation: false
---

# A comparison among the new residential smart static gas meters

**Furio Cascetta**

## Abstract

This paper presents a comprehensive survey of the new emerging smart static gas measurement technologies that are available on the market today. New generations of thermal mass gas meters and ultrasonic gas meters for residential applications have been studied and calibrated, by means of a traceable and accredited metrological laboratory. The main results of an experimental intercomparison among three different static gas meters are illustrated.

## 1 Gas metering technologies

Gas meters for residential applications can be divided into two groups:

conventional meters: historically, the oldest measurement technology is the volumetric one;

volumetric meters, also called Positive Displacement meters (PD-meters), measure by internally passing isolated volumes of gas that successively fill and empty compartments with a fixed quantity of gas. For the residential and commercial sectors, the predominant meter is the so-called diaphragm gas meter. innovative meters: these are based on non-traditional measurement techniques, possibly fully electronic meters (also called smart meters) and operating with a static metering principle (with no moving mechanical parts). In the last 10–15 years, the smart static gas meters for residential applications available on the market can be classified into two main measurement technologies: the thermal mass flowmeters and the ultrasonic flowmeters.

Recently, in addition to their main metrological purpose, gas meters for residential applications should have additional functionalities (suitable for so-called added value services):

suitable for remote reading (AMR) of the meter (i.e. equipped with an electronic module for communication), suitable for the thermo-compensation of the volumetric gas measurement (i.e. equipped with a temperature sensor for the compensation of the volumetric measurement);

suitable for safety purposes (i.e. equipped with a shutoff valve for interrupting the gas flow in case of emergency).

Diaphragm gas meters have been used in residential applications for more than 150 years. Today, new emerging (static) gas metering technologies are available and these innovative, smart gas meters (thermal and ultrasonic technologies) open up a new age for residential/commercial gas metering, matching metrological reliability with remote meter reading and safety functionalities.

## 2 Thermal mass flowmeters

Thermal mass flowmeters have been successfully employed for gas flow detection since the 1990’s. R&D carried out in recent years in thermal mass-flow sensor technology has made possible the production of on-chip sensors with good performances for applications in natural gas.

The new generation micro-thermal mass flow sensors (such as CMOS: Complementary Metal-Oxide Semiconductor, or MEMS: micro-thermal calorimeters) are based on the cooling of a heated object (micro heater) placed in the flow. The measurement arrangement is composed of three basic elements: two temperature sensors and a central micro heater; both the temperature sensors and the micro heater are controlled by a suitable electronic module.

In order to reduce the power consumption of the micro heater and to achieve a large measurement range, the thermal mass flowmeter for residential gas application utilizes a special design type called “bypass capillary”. A bypass capillary type mass flowmeter is composed of four main elements (see Figure 1):

a bypass circuit, a flow sensor mounted in the bypass circuit, in which the basic elements of Figure 2 are miniaturized, thus realizing a measurement “chip”, an electronic circuit (microcontroller), a pressure dropper (laminar element), placed in the main pipe.

GAS METERS A comparison among the new residential smart static gas meters FURIO CASCETTA, Second University of Naples, Italy GIUSEPPE ROTONDO, University of Naples, Federico II, Italy, and MARCO VACCHINA, Italgas, Turin, Italy 5

6 asymmetry can be expressed as a temperature difference between the two temperature sensors (see Figure 2b). This temperature difference signal, which exists in the form of a voltage difference (thermopile), is processed in the analogue part of the sensor chip and then digitalized in the digital part. This measurement signal (voltage difference) is proportional to the mass flowrate of the gas flowed over the sensor-chip.

Basically, the micro-thermal mass flow sensor uses the thermal properties of the gas to directly measure the mass flowrate (considering the electric power supply, Qel , provided to the micro heater as being equal to the thermal power, Qth, generated by the Joule effect (R . I)2 and lost to the gas flow by means of forced convective heat transfer):

Qel = (R . I)2 = Qth = mccpDT (1) where:

Q is the heat power produced (and measured in terms of electrical power) by the micro heater lost to the gas flow [W] R is electrical resistance [W] I is current intensity [A] mc is the mass flow rate in the capillary bypass [kg/s] cp is the specific heat for a constant pressure [J/(kg K)] DT = T2 – T1 is the net difference in gas temperature [K] T1 is the temperature detected by the upstream sensor [K] T2 is the temperature detected by the downstream sensor [K] The sensor chip detects the mass flow rate in the capillary tube (mc): if the flow regime is laminar in both the circuit (the capillary one and the main one) there is a relationship between the mass flow rate in the capillary circuit and the mass flow rate in the main pipe. The sensor uses the basic principle that each gas molecule has the specific ability to pick up heat (forced convective heat transfer). This property, called the specific heat for a constant pressure (cp), directly relates to the mass and physical structure of the molecule and can be determined experimentally. The physical structure of molecules varies widely from gas to gas, as does the specific heat, cp, which varies depending on the gas composition and temperature (for a gas with a “real” behavior, not ideal gas). Changes in cp also imply changes in the thermal conductivity l of the gas, since the thermal diffusivity of the gas is a = l /(cp . r), where r is the gas density.

Therefore, the gas sensitivity (or gas identification) represents the main potential measurement limit, since the micro-electro-thermal procedure inevitably entails such dependence, and finally the measurement reliability. Additional parameters can be implicitly Gas enters the meter and is divided into two flow paths; in both the laminar flow regime is ensured: in the bypass capillary tube the laminar flow regime is ensured by the very small diameter of the capillary, and in the main tube by the pressure dropper/laminar flow element. Most of the flow goes through the main pipe with pressure dropper: the pressure drop (p1 – p2) forces a small fraction of flow through the bypass capillary tube.

At the maximum flowrate, the pressure dropper placed in the main gas flow generates a pressure drop typically &lt; 2 mbar. Less than 1 % (a very small amount) of the gas stream, i.e. the mass flow rate in the capillary circuit mc, is thereby forced to flow through the bypass capillary tube and over the sensor.

In the micro-thermal mass flow sensor, the temperature difference between two temperature sensors placed symmetrically upstream and downstream of the micro heater (see Figure 2) detects the passage of gas flow. If no gas is flowing over the sensor, the two thermoelements measure the same rise in temperature (see Figure 2a); if gas stream flows through the micro heater the temperature symmetry is disturbed, and the fow sensor capillary by-pass circuit pressure dropper gas flow p p mc 1 2

Figure 1 Basic elements of a by-pass capillary thermal mass flowmeter increasing temperature micro-heater isothermal profile no gas flow T1 flow symmetric temperature profiles a T sensor temperature (T =T ) 2 1 2

f increasing temperature m increasing temperature isothermal profile

T1 gas flow s asymmetric temperature profiles micro-heater T sensor temperature (T &lt; T ) 2 1 2

f Figure 2a Temperature profiles in a by-pass capillary thermal mass flowmeter, without flow Figure 2b Temperature profiles in a by-pass capillary thermal mass flowmeter, with flow

![](../figures/fig-p007-01.png)

![](../figures/fig-p007-02.png)

![](../figures/fig-p007-03.png)

7 the market. These devices use the same measurement principle (time of flight or transit time) as the standard industrial ultrasonic meters, but early production costs and some initial technical problems delayed their acceptance in the residential market sector.

From 2003, new concept generations of compact, smart ultrasonic residential gas meters were implemented, tested and progressively introduced onto the market, with the following characteristics:

good accuracy (including at low flow rates), bi-directional measurement (reverse gas flow detection), no mechanical moving parts to wear or stop, compact and lightweight, temperature compensation capability, built-in shut-off valve (for remote disconnection, leak detection, advanced safety function, pre-payment capability), digital communication functions, with interfaces for AMR (Automatic Meter Reading) or AMI (Advanced Metering Infrastructure): for example widespread standard digital interface is M-Bus type (wired or wireless).

The new generation meters are more compact in comparison with traditional diaphragm meters: for a G4 meter size, the dimensions and weight of an ultrasonic meter are reduced by 1/3 and 1/2 respectively. This means that they are easier to install.

The principal components of the meter include:

the flow measurement cell, with a pair of ultrasonic sensors, batteries (lithium type), controller module, shutoff valve (unusual gas flows, low pressure, gas leak detection), pressure sensor, seismic sensor, for safety functions (for example in the event of earthquakes).

The shutoff valve automatically interrupts the gas flow when it detects an abnormal gas flow rate, typically twice the maximum flow rate, (for example due to a pipe break), or in the event of an abnormal drop in gas supply pressure, or in the case of a strong earthquake.

Another improvement compared to traditional diaphragm meters is that the last generation ultrasonic gas meters are able to identify small leaks (in a shorter time), by utilizing the instantaneous flow rate and the pressure sensor.

Experimental tests have proven that the behavior of these last generation ultrasonic gas flowmeters is quite independent of the gas type (for example air vs. city gas) and gas temperature (for example from –25 °C to 60 °C). measured at the same time by the semiconductor sensor, in order to achieve sufficient identification of the gas composition (which is quite variable in natural gas) and to make possible an electronic correction applicable to all current natural gas compositions.

For most of the time, both the microcontroller and the sensor are in low power (or sleep) mode, only a timer and the LCD driver in the microcontroller being active. The internal timer signals the start of a measurement procedure and “wakes” the microcontroller from the sleep mode. There are three different measurement sequences:

(1) monitor measurement: in this case measurements with reduced resolution are performed only to see whether the flow rate changes; if a flow change is detected an accurate measurement sequence is activated;

(2) accurate measurement: in this case a full resolution measurement is carried out, taking the previous monitor measurement as a reference;

(3) thermal conductivity measurement: in this case the microcontroller begins a procedure to evaluate the actual thermal conductivity (l) of the metering gas, and therefore its specific heat at constant pressure (cp).

In order to reduce energy consumption, only one in 10 measurements (every 20 seconds) is carried out with full resolution (accurate mode).

In order to avoid energy-intensive precision measurements at constant flowrates, monitoring (lowresolution check) measurements are carried out; if a monitoring measurement detects a change in flow (or if after a specified number of measurements no further change in the flow is detected), an accurate measurement is carried out. In addition, the thermal conductivity (l) of the metering gas can be checked periodically (monitoring other physical parameters by the sensor chip), and a correction for the particular gas can be introduced.

Another, secondary, measurement limit consists in the fact that the gas flowing over the sensor chip in long term run “contaminates” the micro elements of the chip, changing the meter response. A suitable scrubber (or cyclone filter) can be used before the inlet of the capillary bypass conduit, in order to avoid the effect of the fine powder materials.

## 3 Smart ultrasonic gas meters

About 15 years ago some of the main manufacturing companies started to develop smart ultrasonic gas meters for residential applications, and to introduce these onto

8 There are two possible “path configurations”: (a) the “direct mode” (also called “Z-type”), in which the ultrasonic waves are transmitted directly from the two sensors (see Figure 4a) the reflection mode (also called “V-type”), in which the ultrasonic sensors are placed on the same side of the flow cell (see Figure 4b).

Both the above transducer arrangements should be studied and improved for application in residential gas metering, since the flow and the pipe diameter of the flow tube are quite small.

Since the fluid velocity U is an average flow velocity on the transmission path of the ultrasonic wave (inclination of the q angle), in order to obtain the volumetric flow rate Q it is necessary to introduce a flow coefficient c to convert the flow velocity U into the average flow velocity of the passage cross section (S): Q = U × c × S (5) The difference between the flow coefficient c for air and for city gas is extremely small (the two flow coefficients tend almost to overlap each other). For this reason, calibration of ultrasonic gas meters may be performed using the air at only one or two flow rate points, and the verification tolerance in city gas can be satisfied using the determined flow coefficient as it is. The measurement principle is based on the classic “time-of-flight” or “transit time” arrangement (see Figure 3): two ultrasonic piezoelectric sensors face each other across the gas flow path. Ultrasonic waves are sent in dual mode: downstream mode and upstream mode.

In the downstream mode, the ultrasonic waves travel across the fluid from the upstream sensor to the downstream sensor; in this case the ultrasonic velocity across the fluid C is implemented by the average fluid velocity (U) and consequently the transit time taken (tdw) by the wave from sensor 1 to sensor 2 is:

(2) where L is the ultrasonic path and q is the angle between the ultrasonic wave and the flow axis.

In the upstream mode (from sensor 2 towards sensor 1), the ultrasonic waves travel across the fluid in the opposition direction (i.e. from the downstream sensor to the upstream sensor) and therefore the transit time tup is now greater than in the previous case (tup &gt; tdw):

(3) The average fluid velocity of the gas flow (U) can be obtained from the difference between the two times (or better the frequencies: f dw=1/tdw , f up=1/tup) taken by the ultrasonic waves to arrive:

(4) In designing the meters, it is important in particular to optimize and set L (the length of the ultrasonic path) and q (the angle between the conduit axis and the ultrasonic path) appropriately.

dw (2) L t = (C + U cos ș up L t = (C - U cos ș Figure 3 Measurement principle of a time-of-flight ultrasonic flowmeter piezoeletric sensor-1 (upstream) piezoeletric sensor-2 (downstream) L T average fluid velocity U downstream ultrasonic path upstream ultrasonic path Figure 4a Ultrasonic gas flowmeter path configuration: direct mode Figure 4b Ultrasonic gas flowmeter path configuration: reflection mode 27046,4 m piezoelectric sensors inlet gas flow outlet gas flow shut-off valve temperature sensor pressure sensor ultrasonic path 3 30097,4 m inlet gas flow outlet gas flow piezoelectric sensor piezoelectric sensor shut-off valve temperature sensor pressure sensor 3 ultrasonic path

![](../figures/fig-p009-01.png)

![](../figures/fig-p009-02.png)

![](../figures/fig-p009-03.png)

9

## 4 Experimental results

In this paper the first calibration results are presented of tests carried out on three new static gas meters:

a) an ultrasonic flowmeter, operating in “direct mode” (indicated as US_A in the following), b) an ultrasonic flowmeter, operating in “reflection mode” (indicated as US_B in the following), c) a thermal mass flowmeter (indicated as TMF in the following).

Each type of the above new static smart gas meters is made by a different manufacturer. The type a) meters tested (US_A) are characterized by Qmin = 0.12 m3/h and Qmax = 6.0 m3/h.

Type b) (US_B) and type c) (TMF) meters, instead, are classified as G4 gas meter (Qmin = 0.040 m3/h;

Qmax = 6.0 m3/h).

Ultrasonic flowmeters (both type a and type b) were tested by means of a bell prover (primary calibration). In this case the Best Calibration Uncertainty (also called Minimum Laboratory Uncertainty) is equal to 0.30 % (with a coverage factor k = 2).

The thermal mass flowmeter was calibrated by means of a master-slave configuration (secondary calibration), in which an accurate rotary piston meter was used as master. In this case the Best Calibration Uncertainty is equal to 0.50 % (with a coverage factor k = 2).

Figure 5 shows the calibration results of five new meters of the same manufacturer of type a ultrasonic flowmeter (US_A). For each tested flow rate, the measurements were repeated three times: therefore the results in Figure 5 represent the “average percentage error”, e (%):

(6) where:

Vread is the gas volume measured by the meter under test (the difference between two meter readings at the beginning and at the end of the test), Vref is the reference gas volume provided by a traceable standard (bell prover or master meter).

Similarly, Figures 6 and 7 show respectively the calibration results of five type b ultrasonic flowmeters (US_B) and of five thermal mass flowmeters (TMF).

It is worth pointing out that the master-slave calibration rig (used to test the thermal mass flowmeters) does not allow calibrations to be performed in the lower flow range zone, i.e. between the minimum flow rate (Qmin) and the transitional flow rate (Qt ).

read ref ref (%) 100 (6) V -V e= V Figure 5 Experimental results of the calibration carried out on 5 different (new) ultrasonic meters operating in direct mode (type US_A) Figure 6 Experimental results of the calibration carried out on 5 different (new) ultrasonic meters operating in reflection mode (type US_B) Figure 7 Experimental results of the calibration carried out on 5 different (new) thermal mass flowmeters

![](../figures/fig-p010-01.png)

![](../figures/fig-p010-02.png)

![](../figures/fig-p010-03.png)

10

## 6 References

[1] Okano H., Koyanagi A.: “Strategy of the spread of automatic meter reading for 10 million customers”, 20th World Gas Conference, 1997.

[2] Matter D., Kramer B., Kleiner T., Sabbattini B., Suter T.: “Microelectronic domestic gas meter with new technology“, translation of the article in German published in Technisches Messen, 71, 2004.

[3] Fasoli L.: “A remote reading system for gas and water meters”, 23rd World Gas Conference, Amsterdam, 2006.

[4] Huijzer E.L.: “Infostroom-Automatic reading of the residential gas meter”, 23rd World Gas Conference, Amsterdam, 2006.

[5] James Y., Kwan C., Philip K., Siu S.: “Remotely metering one million customers in concrete jungle”, 23rd World Gas Conference, Amsterdam, 2006.

[6] Kono S., Nagai N., Yuasa K., Fujimoto T., Suzuki M., Fujii Y., Hiroyama T.: “Development of intelligent domestic ultrasonic gas meters”, 23rd World Gas Conference, Amsterdam, 2006.

[7] Kettner T., , Wolff J., Steiner K.: “Remote reading of roller counter displays“ 23rd World Gas Conference, Amsterdam, 2006.

[8] Yasui M., Ishikawa K., Fujiwara J., Ichihashi T.: “Radio-controlled automatic gas meter-reading system”, 23rd World Gas Conference, Amsterdam, 2006.

- * - Please address any correspondence to Giuseppe Rotondo: giuseppe.rotondo@unina.it

## 5 Conclusions

The new static smart meters tested show a satisfactory comprehensive metrological behavior.

For both the static measurement technologies, not enough information about the long-term reliability (durability) is available.

Ultrasonic smart metering technology appears more advanced (studied, tested and produced) with respect to thermal mass technology: for example for the ultrasonic gas meters a specific reference standard (EN 14236:2007 “Ultrasonic domestic gas meters”) is already available.

Ultrasonic flowmeters are practically unaffected by the gas composition; on the contrary, micro-thermal mass flowmeter performances are affected by gas composition (since this changes the gas conductivity): the item “gas recognition techniques” (or gas composition identification) is a matter still in progress around the world.

In ultrasonic flowmeters the average fluid velocity is calculated along the ultrasonic path, while in thermal mass flowmeters the flowrate is measured in the capillary tube and then processed and referred to the main pipe.

Thermal mass flowmeters seem to be more affected by contaminants in the gas stream with respect to ultrasonic flowmeters: for example dust or dirt may cause (partial) blockage of the bypass circuit and/or the pressure dropper, increasing the pressure loss of the meter (pressure absorption); also, dust and moisture (humidity) in the gas stream can modify the sensor chip behavior (response).

Low flow sensitivity: ultrasonic smart meters seem able to measure and register very low flow rates (about 3 L/h), while for micro-thermal mass flowmeters this parameter is not known or stated by the manufacturer.

The range of ultrasonic flowmeters appears larger (more than three times) than that of thermal mass flowmeters.

It is reasonable to expect that, in the near future, further models of improved static gas meters will appear on the market; in such new implemented meters some of the above limits will probably be overcome.
