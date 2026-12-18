---
pubid: OIML Bulletin 1998-01-02
issue: 1998/01
seq: 2
title: Practical issues encountered in using simulation for EMS testing of fuel dispensers
authors:
- K. Brown
lang: en
section: technique
kind: article
era: image
pages:
  from: 5
  to: 10
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 1073.0
  - 1555.0
  - 1831.0
  - 2097.0
  width_px: 948
  height_px: 677
  extraction_method: scan_native_render
  pixel_width: 948
  pixel_height: 677
  effective_dpi: 300.0
  source_pixel_width: 948
  source_pixel_height: 678
  source_dpi: 300.0
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 161.0
  - 293.0
  - 916.0
  - 1216.0
  width_px: 944
  height_px: 1154
  extraction_method: scan_native_render
  pixel_width: 944
  pixel_height: 1154
  effective_dpi: 300.0
  source_pixel_width: 944
  source_pixel_height: 1154
  source_dpi: 300.0
- file: figures/fig-p008-02.png
  page: 8
  bbox:
  - 155.0
  - 1384.0
  - 769.0
  - 1633.0
  width_px: 767
  height_px: 311
  extraction_method: scan_native_render
  pixel_width: 767
  pixel_height: 311
  effective_dpi: 300.0
  source_pixel_width: 768
  source_pixel_height: 311
  source_dpi: 300.0
- file: figures/fig-p008-03.png
  page: 8
  bbox:
  - 307.0
  - 1735.0
  - 1576.0
  - 2484.0
  width_px: 1586
  height_px: 936
  extraction_method: scan_native_render
  pixel_width: 1586
  pixel_height: 936
  effective_dpi: 300.0
  source_pixel_width: 1586
  source_pixel_height: 936
  source_dpi: 300.0
- file: figures/fig-p009-01.png
  page: 9
  bbox:
  - 1140.0
  - 322.0
  - 1748.0
  - 2423.0
  width_px: 760
  height_px: 2626
  extraction_method: scan_native_render
  pixel_width: 760
  pixel_height: 2626
  effective_dpi: 300.0
  source_pixel_width: 760
  source_pixel_height: 2626
  source_dpi: 300.0
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 161.0
  - 302.0
  - 487.0
  - 715.0
  width_px: 408
  height_px: 516
  extraction_method: scan_native_render
  pixel_width: 408
  pixel_height: 516
  effective_dpi: 300.0
  source_pixel_width: 408
  source_pixel_height: 516
  source_dpi: 300.0
source_pdf: oiml-bulletin-jan-1998.pdf
series_continuation: false
---

# Practical issues encountered in using simulation for EMS testing of fuel dispensers

K. BROWN, National Standards Commission, Australia

## Abstract

Legal metrology refers to measurements performed for legal and trade purposes and includes a wide range of everyday measurements, such as for example petrol deliveries to motor vehicles. Inaccurate readings in instruments used for trade purposes can affect a large proportion of the population and can have significant economic consequences. A high level of accuracy and immunity to external influences such as temperature and electromagnetic interference (for example from mobile phones) is therefore necessary.

As a part of NSC's pattern approval testing (i.e. verification of an instrument's ability to retain calibration under various environmental influences) flowmetering devices can be tested for some patterns with flow simulation instead of their normal operation by fluid flow, in accordance with metrological requirements [1].

A number of recent publications have successfully addressed the need for manufacturers to have commonly accepted approved procedures and quality assurance systems for software used in measurement instruments [2,3].

Similar requirements are now needed for those laboratories implementing control and simulation systems as an OIML requirement, both at product and generic levels.

This paper discusses the main issues involved in using additional control instrumentation for pattern approval testing, with particular reference to NSC's flow simulation system based on Labview software, used during electrical disturbance tests. Issues discussed include accuracy, implementation and traceable calibration.

## 1 Introduction

- the need for guidelines for obtaining traceable calibration for the simulation system, and

The use of simulation test systems in pattern approval testing introduces a number of new issues, such as:

- the evaluation of whether the modification to the instrument affects the essential nature or the severity of the test.

An example of a typical application of a simulation system in pattern approval testing is the simulation of the flow of liquid through a fuel dispenser: a stepper motor is used to drive the pulsar (the part of the meter which transforms rotational motion from the meter into electrical signals for the computer/indicator).

This method is implemented for radiated electromagnetic susceptibility (EMS) testing of fuel dispensers as it is undesirable to use actual fuel in the anechoic test chamber facility due to its associated occupational health and safety issues.

NSC's flow simulation system is basically comprised of the following hardware:

- computer;

- multi-function input/output card (which provides timing information for the pulse train generation and other signals);

- signal conditioning hardware;

- a motor driver board (which controls the rotational direction of the motor and the torque status);

- a stepper motor.

The software used in the configuration and design of the system is Labview, a program development application supplied by National Instruments [4] which uses a graphical programming language, G, to create code in block diagram form. The main control parameters are the stepper motor's speed, acceleration and direction of rotation, and the torque status. The motor is made to turn the measuring transducer, which transmits signals to the processor: the latter is the part of the meter which receives output signals from the transducer(s) and, possibly, from associated measuring instruments, transforms them and, if appropriate, stores the results in memory until they are used.

The dispenser's indicating device continually displays the measurement result in units of volume. In order to ensure correct flow simulation, the number of transducer revolutions must be accurate and reliable. A document has recently been drafted addressing the issues of quality, reliability and usability of computer systems used in metrology [5]. The guidelines specified therein are applicable to NSC's flow simulation system, and to all commercially acquired and in-house developed computer systems; they cover automated equipment used for the processing, manipulation, storage and retrieval of calibration or test data. Computer systems and/or automated equipment which do not have a direct impact on quality or whose functions and/or data are validated during use, or report-generated programs which may extract or report data, and equipment whose software is not treated as a discrete component of the automated system, may be treated as hardware and are not required to meet these guidelines.

The document describes the need to qualify the software systems used in the performance of critical or quality laboratory activities. This can be done in one of two ways:

- by verification and validation of software using the software life cycle approach [5], which requires a software quality plan to be in existence at the beginning of the cycle, and qualification of software development methods prior to use in laboratory activities;

- by validation of the software not using the life-cycle approach. This is applicable to software which has not been developed using the guidelines previously mentioned, and where testing should be the primary method of software validation - as in NSC's case. Testing and evaluation of the software system's correct functioning ensures that the code complies with software requirements.

Validation of modifications should be subject to testing, in order to detect errors introduced during the modification of systems or system requirements.

Measurements of the number of motor turns produced by NSC's flow simulation system have been performed to ensure that the software not only correctly performs all intended functions, but also that it does not perform any unintended functions which could degrade the entire system, either by itself or in combination with any other function. Measurements are performed by individuals other than those who designed the software.

Other metrological controls for software used in metrological instruments under test discussed in [2] and [3] (such as software sealing) could also be applied to simulation systems.

## 2 Experimental

## 2.1 Test set-up

## 2.1.1 Anechoic chamber

The radiated electromagnetic susceptibility tests of fuel dispensers are performed in an anechoic chamber, which is a shielded enclosure lined with material which absorbs electromagnetic field reflections. A broad-band antenna is used to generate an electromagnetic field in the test area over the required test frequency range, and a CCTV system is used to observe the EUT during the test.

## 2.1.2 Equipment under test (EUT)

EMS tests are carried out on the complete measuring instrument where size permits (for example a fuel dispenser for motor vehicles) as shown in Fig.1, or otherwise a subsystem comprising at least the measuring transducer, calculator, indicating device, power supply devices and correction device (if applicable), as illustrated in Fig.2.

![](../figures/fig-p007-01.png)

Fig.1 Fuel dispenser

The instrument is tested in its final housing with or without the hydraulic devices.

When testing a subsystem, if all the devices are not in one housing, the electrical connections between the devices must be correctly made to ensure immunity from electromagnetic interference.

![](../figures/fig-p008-01.png)

Fig. 2 Subsystem of the fuel dispenser

![](../figures/fig-p008-02.png)

Fig. 3a System block diagram

A correction device is connected to (or incorporated in) the meter; this device automatically corrects the volume at metering conditions by taking into account the flow rate and/or characteristics of the liquids to be measured (viscosity, temperature) using associated measuring instruments, or stored in memory.

A conversion device automatically converts the volume at metering conditions into a volume at base conditions or into a mass [1].

## 2.2 Experimental design

## 2.2.1 Hardware

Figure 3 shows the main components of NSC's stepper motor system.

Two 82C53 16-bit counter timers on the I/O card are used (as well as the internal 2 MHz clock) to generate the required pulse train to the stepper motor. Some signal conditioning is applied between the motor driver and the computer.

The first counter timer (timer 0) is used to divide down the 2 MHz clock rate, and the second (timer 1) is used to keep count of the number of pulses applied.

The stepper motor/driver controls four main signals to the stepper motor, including the opto-isolator supply pulse input to the motor (square wave), direction input and torque. The stepper motor is rated at 200 pulses per revolution (full step) and can be operated between 10-600 rpm for testing purposes.

![](../figures/fig-p008-03.png)

Fig. 3b Stepper motor system in NSC's chamber

## 2.2.2 Software

The Labview software includes libraries for data acquisition, data analysis, GPIB and serial instrument control, etc. Programs in Labview are called virtual instruments (VI's) because their appearance and operation can emulate actual instruments.

The software control program uses an algorithm to accelerate the motor to the required constant speed and to control the required number of motor turns (or pulses delivered to the motor). Acceleration control of the stepper motor is used to obtain the best performance at different motor speeds. A number of different methods or techniques could have been employed to achieve the same programming result; Figure 4 summarizes the main stages (including delays) of the simulation algorithm.

## 3 Experimental results

## 3.1 Introduction

Validation of NSC's stepper motor system was achieved by testing the accuracy and repeatability of the number of turns of the motor's shaft for a variety of different test conditions including motor speeds and initial acceleration rates, with and without radiated electromagnetic field interference over the required frequency range. The number of motor turns was fixed at 500, (i.e. $ 5 0 0 \times 2 0 0=1 0 0 0 0 $ pulses, compatible with the measurement uncertainty) counted by a mechanical counter which was attached to the stepper motor shaft. Being a purely mechanical device, the counter did not contribute to electromagnetic interference effects. Each test was repeated at least three times, over a range of motor speeds from about 100-350 rpm (equivalent to flow rates typical of fuel dispensers at motor vehicle service stations).

The inclusion of the stepper motor changes the shielding characteristics of the EUT, which is of particular significance in the case where the front covers of the EUT are not replaceable. This situation may result in a more severe test of the EUT's susceptibility to radiated electromagnetic fields.

## 3.2 Test results

There are basically three main data samples of results each comprising 171 data measurements. One sample

![](../figures/fig-p009-01.png)

Fig. 4 Flow diagram of the stepper motor program

was collected for horizontal antenna polarization without the effect of radiated electromagnetic field interference and the other two samples were collected for vertical antenna polarization, with the effect. The worst case accuracy recorded was 1.5 turns of the mechanical counter (which has a 5:1 ratio) which corresponds to 0.3 turns of the stepper motor - this only occurred once out of the total of 513 measurements.

Generally the standard deviation (i.e. the spread in the number of motor turns for a given input number of turns) is higher for horizontal antenna polarization and globally more consistent for the vertical antenna polarization for the frequency range.

## 3.3 Uncertainty

The mean and the standard deviation of the percentage errors (normal distribution) were calculated with the aid of a Windows compatible software program (Uncertainty Calculator) [6]. The uncertainty of each data sample was calculated for a 95% confidence interval (CI) using the guidelines for evaluating measurement uncertainty [7] and a coverage factor of 2.

The method of measurement using a mechanical counter to determine the accuracy of the stepper motor system can be considered a primary method of measurement which was employed as described below [8].

A primary method of measurement is a method having the highest metrological qualities, whose operation can be completely described and understood, for which a complete uncertainty statement can be written down in terms of SI units, and whose results are therefore accepted without reference to a standard of the quantity being measured.

A primary method of measurement (such as counting with a mechanical counter) thus requires no additional calibration.

An initial experiment of the stepper motor's susceptibility to radiated electromagnetic fields showed an effect on the stepper motor's performance, i.e. the rotation speed varied at certain frequencies. Further shielding of the motor using techniques such as ferrite beads on control wires and shielded connectors eliminated these perturbations.

The calculated uncertainties of a motor turn for different antenna polarizations and with and without RFI did not exhibit significant statistical differences.

This means that the accuracy of the stepper motor system is slightly affected by the radiated electromagnetic field interference (EMI) but not significantly (the maximum deviation from the reference number of turns was not worse). This could possibly be due to EMI effects at the point of penetration of the motor

shaft in the enclosure. The uncertainty for the horizontal antenna polarization (HP) was slightly larger than that for the vertical antenna polarization (VP), which indicates that the antenna polarization may have an effect on the accuracy of the stepper motor system and which may have been a function of the orientation of the stepper motor when tested.

## 4 Discussion

Mechanical alignment between coupling components such as the stepper motor shaft and the mechanical counter affects the accuracy of the system's performance. Poor mechanical connections in the motor set-up can lead to friction, noise and vibrations which are sufficient to produce an incorrect number of motor turns.

The radiated electromagnetic field is applied only when the stepper motor has reached the required constant speed.

Further validation of NSC's stepper motor system could be performed using a 1:1 mechanical counter rather than the existing 1:5 mechanical counter used for this paper (the only one available at that time for NSC testing). Any variation due to random errors in the mechanical counter were taken into account in the uncertainty calculation.

The uncertainty was evaluated as a proportion of the number of reference turns, i.e. the assumption that the error is dependent on the total number of rotations; further measurements could be made to finalize this. Interference is not noticeable at particular frequencies or n bands of frequencies.

## 5 Conclusion

The stepper motor system is adequately immune to radiated electromagnetic fields and has good accuracy and repeatability.

The uncertainty of NSC's flow simulation system has been calculated to be 0.036 of a turn (worst case) which corresponds to approximately 13 degrees of a complete rotation.

## 6 Acknowledgments

The technical assistance of Dr. Mark Gross, School of Electrical Engineering, University of New South Wales in Labview implementation is greatly appreciated.

The experimental assistance from Henry Li, NSC's EMC technical officer is valued. Also, the encouragement and editing by NSC staff is acknowledged.

## 7 References

[1] National Standards Commission, NSC Doc. 101 Third Edition: Pattern approval specifications for measuring systems for liquids other than water, Sydney: National Standards Commission, December 1996

[2] R. Schartz, Physikalisch-Technische Bundesanstalt (PTB), Germany: Software interfaces and requirements for free-programmable nonautomatic weighing instruments, OIML Bulletin Volume XXXVII, Number 1, January 1996

[3] WELMEC: Guide for testing indicators (Nonautomatic weighing instruments), European cooperation in legal metrology, January 1995

[4] National Instruments, Australia: Suite 104 Eastwood Centre, 160 Rowe St Eastwood 2122

[5] Prepared by the National Conference of Standard Laboratories Utilities Committee (NCSL): Computer systems in metrology: Recommended practice RP-13, 1996

[6] Christopher L. Grachanen: Uncertainty calculator: a freeware tool for expressing measurement, Standards Engineering Manager, Corporate Metrology Compaq Computer Corporation, CAL LAB, The International Journal of Metrology, March/April 1997

[7] BIPM, IEC, IFCC, ISO, IUPAC, IUPAP, OIML: Guide to the expression of uncertainty in measurement (1995 edition)

[8] Bureau International des Poids et Mesures, Comité consultatif pour la quantité de matière, Sèvres, France: Report of the first meeting, 1995

[9] International Electrotechnical Commission, IEC 1000-4-3 Electromagnetic compatibility (EMC): Part 4: Testing and measurement techniques Section 3: Radiated, radio frequency, electromagnetic field immunity test, Geneva. IEC, First Edition, February 1995

[10] National Standards Commission, NSC Doc. 129 draft: Testing procedures and test report format for pattern approval evaluation of fuel dispensers for motor vehicles, Sydney, National Standards Commission, January 1997

[11] International Electrotechnical Commission (IEC): Electrical equipment for measurement, control and laboratory use - EMC requirements Part 1: General requirements, Ref. No. 65A/211/FDIS, Geneva, IEC, January 1997

[12] K. J. Brown, 381-OPE-100: General instruction manual for the operation of the EMS chamber, 1-AQM-010 Electromagnetic susceptibility (EMS) test chamber quality manual, Sydney, National Standards Commission, 1993

[13] K. J. Brown, 351-TST-315: Radiated susceptibility testing of flowmeters, Sydney, National Standards Commission, 1997

[14] U. Grottker, R. Hasuer, R. Ohl, N. Greif, H. Schrepf, PTB, Braunschweig and Berlin, D. Baksteen, Nederlands Meetinstituut (Nmi), Dordrecht, The Netherlands, T. Erdmann, B. Kramer, Fa. Wiege und Datensysteme GmbH WDS, Stemwede, Germany R. Patzke Fa. Meßtechnik und Fertigungstechnologie MFP, Wunstorf, Germany: Software verification for measuring instruments: a European approach, OIML Bulletin, Volume XXXVII Number 4, October 1996

![](../figures/fig-p012-01.png)
