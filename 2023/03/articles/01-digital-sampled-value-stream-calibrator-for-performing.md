---
pubid: OIML Bulletin 2023-03-01
issue: 2023/03
seq: 1
title: Digital sampled value stream calibrator for performing metrological work at
  digital substations Kiselev V.V., Kutsobin A.A., Dubrovskaya T.A.
authors: []
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 9
pdf_pages:
  from: 8
  to: 12
figures:
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 451.0
  - 785.0
  - 1425.0
  - 1980.0
  width_px: 812
  height_px: 996
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 655.0
  - 1618.0
  - 1417.0
  - 2470.0
  width_px: 635
  height_px: 710
source_pdf: 2023-03_oiml_bulletin_july_2023_part1.pdf
series_continuation: false
---

# Digital sampled value stream calibrator for performing metrological work at digital substations Kiselev V.V., Kutsobin A.A., Dubrovskaya T.A.

## Abstract

The present article describes a digital sampled value (SV) stream calibrator. The instrument is designed to generate signals transmitted according to the IEC 61850-9-2 [2] standard communication protocol in order to perform verification of measuring instruments and commissioning of digital substations (DS). Its principle of operation, scope of application, and the metrological and technical characteristics are described, and a study of the calibrator was carried out and its characteristics determined. The results are relevant for the assessment of the metrological characteristics of digital intelligent measuring devices, metering devices, and for the quality control of the electrical energy used in the power industry.

## 1 Introduction

Recently, the overall pace of innovation at the global level has been increasing, while the introduction of innovations in the energy sector has become a complex, long-term task. This is important from the point of view of legal metrology. The concept of digitalization of the electric power industry in the Russian Federation became widespread after the “Digital Economy of the Russian Federation” program was approved in 2017, revealing the policy of transition to a digital economy. Digital technologies are a new tool for increasing efficiency, reducing capital requirements and operating costs. Ultimately, digitalization will help industrial companies to reduce production costs and reduce the negative impact on the environment.

The absolute core of digitalization of the electrical power industry is a digital substation. To date, measuring complexes using a technological bus based on [1], as well as intelligent electronic devices equipped with a “digital” interface, are one of the priority directions for the development of the electric power industry to a new generation of power objects – the DS. According to the standards developed by the “Federal Grid Company of Unified Energy System”, a Public Joint Stock Company (hereinafter referred to as FGC UES), this term means a substation of an electric power system with a high level of automation, in which the processes of information exchange between the components of a substation, as well as the management of a substation are carried out digitally based on [1] series of standards. These technologies have great technical and economic potential. To compare the previously implemented and new technologies, it is possible to give approximate calculations for the equipment of a “traditional” substation and a similar one for the tasks of the DS. In the first case, a copper cable will be required that is 10 times the length of the fiber-optic cable required for DS, about 30 times more automatic control cabinets vs protection and control cabinets (taking into account double server redundancy), six times more area, and, finally, the total equipment and installation costs for a “traditional” substation will exceed the cost of the DS option by 2.5 times.

Besides, taking into account the fact that one operator with a tablet can remotely manage and monitor everything at the DS, it is not difficult to imagine the overall benefit of the capital and operational investments. Thus, the use of digital technologies is advantageous in the new construction of a central data center not only in terms of reducing maintenance and electricity costs, but also by saving resources.

In addition, there will be the ability for systems to adapt quickly to changing conditions, and there will be an increase in reliability and security by ensuring the transparency of the algorithms implemented. In addition, the effect of introducing innovations in the form of digitalization will be cost reduction, improving the quality of energy supply to consumers, creating new intelligent ecosystems as close as possible to subscribers, and building a solid foundation for the further development of the domestic fuel and energy (and related) sectors of the economy.

Currently, various companies continue to develop and implement various solutions, prototypes of devices, and experimental models. The application of information technology in the electrical power industry is a rapidly developing field, and there are many opportunities for further research and development. The commissioning of DSs as a consequence raises the question of metrological support for SV-stream measurements of electric power quantities. VNIIMS was assigned a VERIFICATION Digital sampled value stream calibrator for performing metrological work at digital substations KISELEV V.V., KUTSOBIN A.A., DUBROVSKAYA T.A.

VNIIMS, Russian Federation 5

6 calibrator accuracy class for active and reactive energy: 0.03;

generation of calibrated values of active and reactive electric energy of forward and reverse directions and four-quadrant reactive energy;

assignment of timestamps with an accuracy of no more than 1 µs;

control of phase alternation, availability of load current and power direction;

emergency alarm and self-diagnosis;

built-in real-time clock;

time synchronization via the Precision Time Protocol (PTP);

maintaining and displaying event logs;

ability to print data from the device;

generation of calibrated values of electrical energy quality parameters and generation of reports;

calibrated values of electric power quality parameters (hereinafter referred to as PQP) according to the Russian National Standard GOST 30804.4.30–2013, class A;

calibrated values of harmonics and inter-harmonics according to GOST 30804.4.7–2013.

An important requirement for the calibrator was the availability of an automated calibration (verification) mode of measuring instruments with the ability to create a library of streams with various parameters that can be selected later when creating a test scenario. The main metrological characteristics of the SV-stream calibrator are represented in Table 1, and the technical characteristics are represented in Table 2. number of tasks in this field of measurement, among which was the development of a digital SV-stream calibrator.

The present article describes a digital SV-stream calibrator, designed to generate signals transmitted according to the [2] protocol in order to perform the verification of measuring instruments and commissioning of DS, developed and manufactured in the Russian Federation. This SV-stream calibrator is designed to generate signals, i.e. electric power quantities transmitted according to the [2] protocol, and is necessary for metrological and commissioning work during the manufacture of measuring instruments for DS and in the process of their operation. This is important for legal metrology.

## 2 Main technical characteristics

For the direct verification, calibration and testing of measuring instruments with a digital input, the digital SV-stream calibrator has the following functions and characteristics:

generation of calibrated values of three main and three backup SV-streams according to the [2] profile and the corporate profile of FGC UES IEC 61850 with different nominal sampling rates of the digital output; generation of SV-streams of calibrated values of the electrical parameters of a three-phase four-wire network;

Table 1: Main metrological characteristics of the SV-stream calibrator

7 Interface module;

Manufacturing Message Specification (MMS)-Client;

Comparison module.

The software sets instantaneous current and voltage values for an external generation module, which generates a data stream according to [2].

There are three possible generation modes: Counter, PQP and Telemechanics.

## 3 Technical implementation of the

SV-stream calibrator When creating the calibrator, special software was developed called the “Module for automatic test start and comparison module” based on “MMS”, which consists of three main modules, according to the software block diagram shown in Figure 1:

Table 2: Technical characteristics of the SV-stream calibrator Figure 1: Software block diagram

![](../figures/fig-p010-01.png)

8 parameters of the stream and interfaces for which the stream is issued;

signal parameters, depending on the generation mode.

The calibrator itself is an industrial computer with an LCD screen and touch function buttons. The picture of the device is represented in Figure 2. Local control of the digital calibrator is carried out using a virtual keyboard.

The digital calibrator implements an automated calibration (verification) mode of the measuring instruments. To start it, it is possible to create a library of generated signals, with the assignment of current, voltage and power factor parameters for each signal. Also, the calibrator is capable of saving streams with various parameters that can be selected later when generating a signal.

When creating a typical scenario for calibration (verification), it is necessary to select from the library the signals that will be included into the scenario, specifying the duration of the data stream in seconds. When all the calibrations are included in the test program, the device must be selected and automatic playback of the script started.

The calibrator allows tracking of which signal is currently being played in the scenario by counting the remaining playback time. The script itself can be edited and calibrations can be removed from the list. The number of scenarios created is unlimited, allowing the creation of an extensive database of scenarios for the calibration (verification) of measuring instruments. From the tested intelligent device, the software “Module for automatic test start and comparison module” based on “MMS” receives the calculated RMS values of currents, voltages, capacities, and frequencies, as well as the electric energy values according to the IEC 61850-8-1 (MMS) protocol. Based on the data received, the software compares the generated data and the data from the device. When the device is turned on, the software checksum and the license key of the external generation module are checked. Upon successful launch, the interface module is triggered.

The interface module is a user interaction module which is responsible for the control of the generation of: selection of the generation operation mode;

setting parameters for stream and interfaces;

setting parameters for stream generation;

stream generation control;

management of communication channels;

indication of flow generation.

The interface module is capable of representing reference information about the software version and error information for incorrectly set control parameters. The external generation module calculates the parameters, generates a frame according to the selected mode, and at a certain time corresponding to the last sample in the frame, the generated frame is sent to the specified network interface (or several interfaces). All the parameters that are set in the interface module can be divided into two groups:

Figure 2: The SV-stream calibrator

![](../figures/fig-p011-01.png)

9

## 5 Bibliography

[1] IEC 61850 Communication Networks and Systems in Substations

[2] IEC 61850-9-2 Communication Networks and Systems in Substations – Part 9-2: Specific Communication Service Mapping (SCSM) – Sampled values over ISO/IEC 8802-3

## 4 Practical application

For the onsite metrological practical application of the DS equipment, a mobile reference complex was developed and manufactured, shown in Figure 3.

The SV-stream calibrator is installed inside the trailer next to the operator’s workplace and is connected to the IEC 61850 DS bus via a switchboard (Figure 4). First the SV data stream parameters are entered into the calibrator, then a calibrated signal from the script library is sent to the digital measuring instrument under test.

For verification (calibration) of the backup measuring instruments at the DS, it is possible to carry out work both inside the trailer and directly inside the laboratory, since the reference equipment is portable. - Figure 3: Mobile reference complex (external view) Figure 4: Operator’s workplace (interior view)
