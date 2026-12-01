---
pubid: OIML Bulletin 2004-04-02
issue: 2004/04
seq: 2
title: Liquid flow measuring systems on pipelines
authors:
- Detlev Mencke
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 16
pdf_pages:
  from: 6
  to: 17
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 253.0
  - 1413.0
  - 1823.0
  - 2447.0
  width_px: 1308
  height_px: 861
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 158.0
  - 280.0
  - 914.0
  - 933.0
  width_px: 630
  height_px: 544
- file: figures/fig-p008-02.png
  page: 8
  bbox:
  - 160.0
  - 1078.0
  - 911.0
  - 1723.0
  width_px: 626
  height_px: 538
- file: figures/fig-p008-03.png
  page: 8
  bbox:
  - 988.0
  - 289.0
  - 1726.0
  - 1048.0
  width_px: 615
  height_px: 632
- file: figures/fig-p009-01.png
  page: 9
  bbox:
  - 1067.0
  - 280.0
  - 1821.0
  - 660.0
  width_px: 628
  height_px: 317
- file: figures/fig-p009-02.png
  page: 9
  bbox:
  - 1066.0
  - 771.0
  - 1823.0
  - 1216.0
  width_px: 631
  height_px: 371
- file: figures/fig-p009-03.png
  page: 9
  bbox:
  - 1066.0
  - 1355.0
  - 1822.0
  - 1742.0
  width_px: 630
  height_px: 323
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 256.0
  - 248.0
  - 996.0
  - 1297.0
  width_px: 617
  height_px: 874
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 172.0
  - 286.0
  - 1725.0
  - 797.0
  width_px: 1295
  height_px: 426
- file: figures/fig-p016-01.png
  page: 16
  bbox:
  - 777.0
  - 1552.0
  - 1111.0
  - 1976.0
  width_px: 278
  height_px: 354
source_pdf: oiml_bulletin_oct_2004.pdf
series_continuation: false
---

Foreword
A measuring system on a pipeline for crude oil is a
complex system. The measured quantities are very large,
the liquid contains different types of hydrocarbons
(from light liquefied petroleum gas to heavy bitumen),
the measurements cannot be repeated, and the flow
cannot easily be interrupted. In addition, nearly all types
of measurement signals (analog and digital) and
processing devices are used, and testing the measuring
instruments is not easy.
On the basis of such a measuring system, the author
wishes to present some of his ideas concerning
construction and testing, measurement signals and
checking facilities, and the holistic and atomistic
principles of liquid flow measuring systems.
1 Liquid flow measuring system
1.1 Types of liquid flow measuring systems
For a long time, in the English language the “system” of
a liquid meter together with gas elimination device,
filter, pump, and valves, was called a “measuring
assembly”, a translation of the French term “ensemble
de mesurage”.
During a meeting of the responsible OIML Subcommittee (formerly SP5D/SR1, now TC 8/SC 3) in April
1989, the English-speaking members of the Subcommittee decided that in the future the term
“measuring system” would be used.
According to OIML R 117 “Measuring systems for
liquids other than water” [1] there exist many different
types of “liquid flow measuring systems”, for instance:
J Fuel dispensers intended for refueling motor
vehicles;
J Measuring systems for loading trucks;
J Measuring systems on a road tanker;
J Measuring systems on a pipeline for crude oil; and
J Measuring systems for loading and unloading ships,
etc.
OIML R 117 is under revision; a new version will
likely be available during 2005. Because some definitions in the existing version dated 1995 are not as clear
as desired, the following definitions are taken from the
2nd Committee Draft version of R 117-1 [2] (partial
quotations):
T.1.1 The measuring system is a system which
comprises a meter for quantities (volume or
mass) of liquids and its ancillary devices and
additional devices.
T.1.2 The meter for quantities of liquids is an instrument intended to measure continuously and
display the quantity of liquid passing through the
measuring device at metering conditions.
T.1.3 The measuring device is a part of the meter
converting the flow, the volume or the mass of the
liquid to be measured into signals, representing
volume or mass, aimed for the calculator. It
consists of a meter sensor and a transducer.
T.1.4 The calculator is a part of the meter that receives
the output signals from the measuring device(s)
and, possibly, from associated measuring devices,
processes them and, if appropriate, stores in
memory the results until they are used. In addition, the calculator may be capable of communicating both ways with ancillary devices.
T.1.5 The indicating device is a part of the meter which
displays continuously the measurement results.
T.1.6 Examples of ancillary devices are a printing
device and conversion device.
T.1.7 Examples of additional devices are a gas elimination device, filter, pump, and valves.
1.2 Measuring system on a pipeline for crude oil
This example of a measuring system is installed at the
end of a long pipeline from Marseille (France) to
Karlsruhe (Germany) with a length of about 760 km, a
nominal diameter of 600 mm and a maximum flowrate
of 6000 m3/h. The system consists of:
J Two measuring devices (parts of turbine meters in
parallel);
J One associated measuring device for the temperature;
J One associated measuring device for the density;
OIML R 117: APPLICATION
Liquid flow measuring
systems on pipelines
DR. DETLEV MENCKE
5
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004

6
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
depending on the density and pressure;
J Checking of the functioning of all these calculation
procedures;
J Transfer of the results to a video monitor as
indicating device and to two printers; and
J Storage of all relevant values of the last deliveries.
These tasks are performed several times during the
delivery. For instance, each time after a volume
difference (at metering conditions) of 10 m3, the
temperature, density and pressure are measured. Then
the differences of the volume at base conditions and of
the mass are calculated depending on the measured
values, and added to the previous values.
The large quantities to be measured are divided into
batches, which belong to different customers. Each time
a new batch begins, the valves to the large storage tanks
are automatically closed and respectively opened, the
last values are stored in a memory and printed, and the
counting devices are set to zero. On the video monitor
the following values together with their designation (for
example “Volume at 15 °C”), the unit and the decimal
sign are indicated:
J Actual date and time;
J Time since the last setting to zero;
J Name of the customer;
J One associated measuring device for the pressure;
and
J Two associated measuring devices for the viscosity.
In order to minimize the influence of the flow
disturbances each turbine measuring device is installed
between a straightener and a straight pipe with a length
of twelve times the diameter upstream and a straight
pipe with a length of five times the diameter downstream of the device. All associated measuring devices
are installed in a special controlled bypass downstream
of the meters branch.
Figure 1 shows the installation of these devices
installed outdoors at the end of the pipeline. The compartment with the associated measuring devices is
shown on the right. Figure 2 shows the interior of this
compartment.
The tasks of the electronic calculator are as follows:
J Checking of all signals emanating from the
measuring devices;
J Control of the equilibrium of the flowrates passing
through the two turbines;
J Correction of the volume values depending on the
flowrate and the viscosity;
J Conversion of the volume at metering conditions to
the volume at base conditions (15 ºC) and to the mass
Fig. 1 Installation of the pipeline measuring system
Upstream branch
Downstream branch
12D-pipe
Straightener Special bypass with
associated measuring devices
Turbine A
Turbine B
5D-pipe

![](../figures/fig-p007-01.png)

7
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
The structure of this pipeline measuring system is
shown in Fig. 4. From left to right, first the sensors are
described, followed by the transducers, the calculator,
and the indicating devices. The function of the so-called
checking devices and the vertical partition in “holistic
principle” and “atomistic principle” will be discussed
later.
Abbrev. Element of the system Technical realization
Vol.Se.A...........Volume sensor A....................Turbine meter wheel
Temp.Se. .........Temperature sensor...............Platinum resistance
Dens.Se. ..........Density sensor........................Vibrating tube instrument
Press.Se...........Pressure sensor......................Piezoelectric sensor
Visc.Se.A .........Viscosity sensor A..................Falling ball viscosimeter
Vol.Pu.A1 ........Volume pulser A1 ..................Electronic pulser
Pu.Cou.A1.......Pulse counter A1....................Part of the calculator
Pu.ChD.A ........Pulse checking device A ........Checking of pulse conformity
Temp.ChD.......Temp. checking device ..........Checking of electr. resistance
Dens.ChD........Density checking device ........Checking of frequency
Press.ChD. ......Pressure checking device ......Checking of current
Visc.ChD. ........Viscosity checking device......Checking of time interval
1.3 Testing of the measuring system
The way of testing a measuring system of this size is
different from the test procedure of smaller systems. For
instance a fuel dispenser intended for the refueling of
motor vehicles is usually tested by filling a standard
capacity measure of 10 litres using the nozzle of the
dispenser, and at the end of the test the indicated volume
at the dispenser (dynamic measurement) will be
J Total volume at metering conditions;
J Total volume at 15 ºC;
J Total mass;
J Total weight in air;
J Actual volume flowrate;
J Actual temperature;
J Actual pressure;
J Actual density at metering conditions;
J Actual density at 15 °C;
J Actual dynamic viscosity;
J Actual kinematic viscosity.
Figure 3 shows the calculator, the video monitor and
the printer. In addition to the indicating device, nonresettable mechanical registers are used to verify the
measured quantities in case of a power failure.
Fig. 2 Interior of the compartment with the associated
measuring devices
Fig. 3 Calculator, indicating device and ancillary devices
Measuring device for
the measurement of:
Non-resettable registers
Printer Electronic
calculator
Type approval
sign and number
Indicating device
J Pressure
J Temperature
J Viscosity A
J Viscosity B
J Density
Fig. 4 Structure of the pipeline measuring system

![](../figures/fig-p008-01.png)

![](../figures/fig-p008-02.png)

![](../figures/fig-p008-03.png)

8
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
The “true value” for this special measurement was
calculated from the manually measured values of the
large storage tank (including the displacement of the
floating roof) and from the values for temperature and
density of the samples taken together with all necessary
corrections.
The “measured value” was the total mass indicated
on the video monitor.
The real “overall deviation”, i.e. the “measured value”
minus the “true value” divided by the “true value”, was
0.051 %. This is an excellent value, but it is a random
deviation which is only valid for this unique measurement. It is very small in relation to the MPE (maximum
permissible error) of 0.3 % valid for measuring systems
on pipelines as laid down in OIML R 117 for accuracy
compared with the level indication of the measure
(static measurement).
In the case of pipeline measuring systems, OIML
R 117 allows the separate verification of the meters used
on a control test station. The whole measuring system
shall be subjected to a qualitative function check and its
installation in situ. From the author’s knowledge the test
described here was performed only once and is the sole
realistic test of a pipeline measuring system (in the same
way as fuel dispensers) on the occasion of a type
approval procedure.
First, the two turbine meters were tested with five
different petroleum products on the test bench at Fossur-Mer near Marseille, France. In addition, each
associated measuring device was tested with at least two
different liquids.
Experts from the German Verification Office in the
Federal State Rhineland-Palatinate (and under the
author’s responsibility) tested the measuring system on
a pipeline for crude oil in the following way. The test
measure was a large storage tank with a floating roof
and with a diameter ca. 68 m, as shown in Fig. 5. The
difference in height between the start and the end of the
test was about 4.05 m. All measurements of the gauging
and immersion of the roof were made manually using
graduated tapes. Figure 6 shows the measurement of the
liquid level with a graduated tape. Because the atmosphere above the roof of the tank is hazardous depending
on the gaseous parts of the crude oil, breathing
apparatus had to be used when measuring the immersion of the roof, as shown in Fig. 7. During the test
several samples of the liquid were taken and tested later
in the laboratory.
1.4 Results of the measurement
At the start of the test and after a measuring time of
about 4.5 h the following values were indicated on the
video monitor:
Start End
Time 10:49 h 15:21 h
Volume at meter. cond. 0 14744 m3
Mass 0 12420 t
Flowrate 0 3400 m3/h
Temperature 16.1 ºC 16.2 ºC
Density at 15 ºC 843.7 kg/m3 843.1 kg/m3
Pressure 2.9 bar 3.1 bar
Kinematic viscosity 6.0 mm2/s 6.0 mm2/s
As can be seen, the values of the temperature,
density, pressure and viscosity remain very stable during
the whole measurement operation.
Fig. 5 View of the large storage tank used as test measure
Fig. 6 Manual measurement of the liquid level using
graduated tape
Fig. 7 Manual measurement of the immersion of the roof

![](../figures/fig-p009-01.png)

![](../figures/fig-p009-02.png)

![](../figures/fig-p009-03.png)

9
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
For example, interruptible measuring systems are
fuel dispensers and measuring systems for the loading of
trucks, and non-interruptible measuring systems are
measuring systems on a pipeline for crude oil.
In the sense of legal metrology, state 5 is a nonpermissible state and must be transformed into one of
the other permissible states.
In the common understanding of “reliability” all
states except state 1 are non-permissible states. If a
measuring instrument does not indicate any value
(state 2), makes an alarm (state 3) or shows a wrong
value (states 4 or 5), it is called an “unreliable instrument”.
2.2 Types of measurement signals
The measurement signals between parts of the
measuring instruments, related data processing devices
and ancillary devices can be divided into the following
five groups:
Group A Voltages, currents, resistances
Group B Frequencies
Group C Times and time intervals
Group D Incremental pulses
Group E Coded signals
Voltage, current, and resistance are generally analog
measurement signals; the signal parameter is the
amplitude.
In the classification of analog and digital, the
frequency has a special (hybrid) position. It is in
continuous relationship with the density ρ of the liquid,
it is produced as an analog measured signal. It can be
checked in an analog way and be determined by means
of the inductive reactance ωL. Generally, however, its
value is determined by counting the zero passages
within a specified time interval; thus it assumes an
apparently digital function.
The behavior of the pulses and binary and ternary
signals can be explained with the aid of Fig. 8. The term
“ternary signal” designates a signal for which the two
class 0.3. But it is not an “error of measurement”,
because no uncertainties were taken into consideration.
On the other hand, the accuracy class 0.3 valid for
measuring systems on pipelines seems to be a realistic
value, which can be accomplished in practice.
2 Measurement signals and
checking facilities
2.1 Correct and incorrect states of a
measuring instrument
In the field of industrial measurements with a
measuring instrument and in the field of related data
processing, there exist five different states as follows:
1 The measuring instrument is working correctly;
all measured values are within the MPE
Permissible state
2 The measuring instrument has a complete failure
and does not indicate any value
Unwanted, but permissible state *)
3 The measuring instrument detects a significant
fault (using a checking facility):
3a Either: The indication of the measured value
is inhibited and the measurement
interrupted, if possible (stopping the flow)
Permissible state for interruptible
measuring system
3b Or: The displayed value is clearly indicated as
being wrong (visible or audible alarm for
the attention of the operator)
Permissible state for non-interruptible
measuring system
4 The measuring instrument does not detect the
fault, but the indication cannot be interpreted,
memorized or transmitted as a measurement
result
Permissible state
5 Neither the measuring instrument nor the operator
detects a significant fault; a wrong value (outside of
MPE) is indicated and leads to a falsification of the
measured data
Non-permissible state
*) That is the author’s opinion, but valid only for industrial
measurements. If no measurement can be made, then no
error is made in the sense of MPE.

10
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
meter and the coupled calculator and indicating device.
Each pulse represents a constant increment ∆V of
volume. To determine the total volume V, these pulses
must be counted during the measuring operation.
Loss of individual pulses during measurement and
transmission will lead to an error of the measurement
result, which is in a certain relation to the MPE of the
liquid meter.
Signal E is the usual type of transmission of digital
data between two electrical devices such as calculator
and printer. In Fig. 8 the example of the transmission
pattern of a simple sequence of binary signals is used
(only with the logical states “yes” and “no”, the so-called
BCD “binary coded decimal number”):
S - 80 - 40 - 20 - 10 - P - E - S - 8 - 4 - 2 - 1 - P - E
with S start bit (always “yes”);
P parity bit (for odd parity);
E stop bit (always “no”).
Loss of individual pulses during measurement and
transmission will in this case lead to an error of the
measurement result which is not in a certain relation to
the MPE of the liquid meter; any error is possible
(maximum 50 %).
2.3 Operational fault perceptibility
Nearly 40 years ago, the author introduced the term
“operational fault perceptibility” (in German
“Funktionsfehler-Erkennbarkeit”) as a principle valid for
type approvals of liquid meters with electronic devices.
At this time the first positive displacement meter with an
electronic pulser came on the market. The pulser was
connected with a so-called remote counter, which
counted the pulses and indicated the total value at a
central place. The author’s idea was that the measuring
system including the remote counter should “perceive”
malfunctions or “faults” during the “operation” of the
system (generation and transportation of the pulses),
and sound an alarm in the case of a malfunction.
Special requirements for pulse driven remote
counters were laid down in Germany at that time, based
on comprehensive tests made with piston meters and
oval gear meters. An example of such a realistic test is
shown in Fig. 9, which shows the diagram of pulse
sequences determined on the PTB’s test bench. The
manual operation of the main valve of the test bench
enabled a transition time during the opening and closing
procedure of about 1/10 second.
The test was made with an oval gear meter with a
magnetic clutch between the measuring chamber (wet
room) and the gear (dry room). The pulser was not
equipped with an anti-backlash clutch.
logical states “yes” and “no” are represented by signals
differing from zero, e.g. + 24 V and – 24 V so that the
value 0 V can be used for fault detection (breaking of
cables).
In Fig. 8 each of the signal types identified by the
letters C to E (in conformity with the table above) is
represented twice:
J In the upper line as an undisturbed signal; and
J In the lower line as a signal disturbed by lacking
pulses.
For signal C, the time interval τ between the first and
the second pulse (in relation to the time interval
between the first and the third pulse) represents the
analog signal parameter. With this type of signal,
difficulties arise when one pulse is lost. Therefore either
the time intervals must be determined several times or a
trouble free transmission must be aimed at.
Signals D and E are referred to as digital signals; with
respect to the errors resulting from troubles, they are
divided in this paper into incremental signals D and
coded signals E.
Signal D is the mostly used form of transmission of
pulses in lines between the measuring device of a liquid
Fig. 8 Pulses, binary and ternary signals

![](../figures/fig-p011-01.png)

11
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
“For the recognition of faults in pulse generation and
transmission, a pulse control circuit must be provided
after the input part. If two pulses occur in succession
in the one channel, without an intermediate pulse in
the other channel, then the excess pulse must be
detected. It is insignificant in which channel a
superfluous pulse occurs, i.e. an excess pulse in one
channel should not be made ineffective by an excess
pulse in the other channel.”
In 1981 the author presented these requirements, in
the meantime on a more general basis, in a lecture [4]
held during an OIML Seminar in Borås, Sweden. That
seminar for the first time dealt with “electronic devices”
as parts of measuring instruments (the outset of OIML
Document D 11).
Because many people wanted a written version of
this lecture, the author collected all relevant information
about liquid and gas meters equipped with electronic
devices in a special PTB Report [5]. This report included
many detailed requirements depending on the type of
measurement signal and the distance between the
electronic devices.
The measuring system on a pipeline for crude oil,
which is used here as a typical example of a complex
system, was approved by the PTB in March 1982 with
later amendments in 1985, 1992, and 1999. In the type
approval certificate, the requirements for the measurement signals were laid down as shown in the following
table; they were fully in line with the published
requirements [5].
At place 7 a wrong pulse was created in line 1 and
detected by the checking device, because the axis of the
disk of the pulser was moving backwards (swinging
backwards and forwards of the built-in magnetic clutch)
for a very short time.
At place 14 a wrong pulse was created in line 2 (not
in line 1) for the same reason and was again detected by
the checking device.
The real volume passing through the volume sensor
was 13 litres and not 14 litres!
Many additional trials and tests were made to
simulate the generation of pulses, particularly for the
combination of a piston meter (for fuel dispensers) with
an optical-mechanical pulser. These trials did not lead to
a sufficient possibility of simulation in order to clearly
define the “interface” between the output of the pulser
and the input of the calculator. So for many years the
pulser with two pulse systems, with a pulse shift of 90º
and with a mechanical backlash clutch was (and
sometimes is until today) the “state of the art”.
The requirements valid in Germany based on the
principle of “operational fault perceptibility” were at
first laid down in special type approvals given to
European manufacturers. After ten years of experience
the author published (world-wide for the first time)
some of these requirements in the journal “PTBMitteilungen” [3], available also in English and French.
The German requirements were later taken over by the
responsible authorities of The Netherlands, Belgium,
France, Switzerland, and Austria. An important
requirement was that for the generation and transmission of pulses, defined as follows:
Fig. 9 Recording of pulses from an oval gear meter
T Time scale (0 to 1.4 seconds);
A1 Original pulses from pulse generator 1;
A2 Original pulses from pulse generator 2 (pulse shift 90º);
B1 Transformed pulses 1 (edges of original pulses 1);
B2 Transformed pulses 2 (edges of original pulses 2);
C Pulses to be counted (one pulse equals one litre).

![](../figures/fig-p012-01.png)

12
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
4.1.1 Electronic measuring systems shall be designed
and manufactured such that their metrological
functions are safeguarded and their errors do
not exceed the maximum permissible errors as
defined in 2.5 under rated operating conditions.
In the existing version R 117 [1] one can find some
examples of solutions for the requirements:
4.3.2.1 When the signals generated by the flow sensor
are in the form of pulses, each pulse representing an elementary volume, at least
security level B defined by ISO 6551 (Cabled
transmission of electric and/or electronic
pulsed data) is required.
4.3.6 …Examples: four wire transmission for
resistive sensors - frequency filters for density
meters - control of the driving current for 4–20
mA pressure sensors.
These examples are fully in line with the solutions
given by the manufacturer of the discussed measuring
system on a pipeline for crude oil (see column
“Technical realization” in Fig. 4), and they are again
fully in line with the published requirements in the PTB
Report [5].
3 Holistic and atomistic principle
of measuring systems
3.1 Roots in Greek philosophy
In ancient Greek philosophy there existed two main
points of view concerning “systems of parts”, the
“holistic principle” and the “atomistic principle”. Hereby
2.4 Electronic devices with checking facilities
The above-mentioned “signal requirements” are based
on the principle of “operational fault perceptibility”.
During the discussions in the responsible OIML Subcommittee about requirements valid for “electronic
devices” as parts of liquid measuring systems, these
“signal requirements” were the basis of the requirements
laid down in the first drafts of OIML R 117.
Because many people did not understand the term
“operational fault perceptibility” and its philosophy,
another term was introduced in OIML R 117, the
“checking facility” as part of the “electronic devices” of
the measuring system. This term was connected with the
supplements automatic and nonautomatic on the one
hand, and permanent and intermittent on the other hand.
In the new draft [2], the permanent automatic
checking facility is defined as follows:
T.5.1 The checking facility is a facility incorporated in
a measuring system which checks for the
presence of a necessary device, and which
enables incorrectness in the generation,
transmission, processing and/or indication of a
measurement data to be detected and acted
upon.
T.5.2 The automatic checking facility is a checking
facility operating without the intervention of an
operator.
T.5.3 The permanent automatic checking facility is an
automatic checking facility operating during
the entire measurement operation.
In the same draft [2] the necessity for checking
facilities is laid down in general as follows and in detail
in 4.3.2 to 4.3.6 (not cited here):
Measurand Sensor Measurement signal Signal requirement
Volume Turbine wheel Count of pulses 1
Temperature Platinum resistance Pt100 Electric resistance 2
Density Vibrating tube instrument Frequency 3
Pressure Piezoelectric sensor Electric current 4
Viscosity Falling ball viscosimeter Time interval 5
Signal requirement:
1 Two identical pulse transmission systems with a time phase shift between both pulse series of about 90º,
and checking of the conformity of both pulse series after signal transmission.
2 Resistance with four-wire transmission.
3 Checking of the frequency range after signal transmission with a filter network.
4 Current within the standard range 4 mA to 20 mA with suppressed zero.
5 Use of closed-loop current.

13
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
The third conception is the “hierarchical conception”,
that means that the “system” is a part of a “supersystem”, and includes several “sub-systems”. This
conception is a more theoretical conception and will not
be used, because such a partition does not exist here.
In addition to these conceptions G. Ropohl explained
in his publication [7] the “holistic axiom of totality and
parts” as follows:
“The properties and behaviors of higher levels are not
understandable from the sum of the properties and
behaviors of their parts so long as they are observed
insularly. If we know the ensemble of the parts and the
relationships between them, then the properties and
behaviors of the higher levels are derivable from those
of the parts.”
“That means that the whole is the sum of all its parts
and the sum of the relationships between the parts”
(quotations from [7]).
Following the “structural conception” as said before,
this measuring system on a pipeline for crude oil consists of several “elements”, each having inputs and
outputs, and each standing in relationship to the other.
The “elements” are the sensors and transducers of the
volume measuring devices and of the associated measuring devices, in addition the electronic calculator, the
indicating device, and the printers. The “relationships”
are given by the measurement signals between these
devices via the so-called interfaces.
3.3 Holistic principle valid for the measurement of
liquid quantities
In the first edition of the VIM [8] the following terms are
defined:
J The static measurement is the measurement of a
quantity whose value can be considered constant for
the duration of the measurement.
J The dynamic measurement is the determination of
the instantaneous value of a quantity and, where
appropriate, its variation with time.
Notes (in the VIM): The qualifiers “static” and
“dynamic” apply to the measurand and not to the
method of measurement.
Although these definitions are deleted in the second
edition of the VIM [9], they are useful for the following
interpretation.
Coming back to the question whether the “holistic
principle” or the “atomistic principle” should be used,
the combination “turbine measuring device - pulser -
electronic calculator” is a typical example of the “holistic
the Greek word SYSTEMA means originally only
“putting together”.
The “holistic principle” favors the totality, the
thinking in overlapping continuities, the integration of
diversities, and the unit in the varieties. The word
“holistic” derives from the Greek word OLOS and means
the whole or entirety. The “holistic principle” was
represented by Plato (427–347 B.C.) and later by
Plotinus (A.D. 205–270) [6].
The “atomistic principle” favors the priority of the
parts, the analysis of the compound, and the reduction
to the simplest elements. The word “atomistic” derives
from the Greek word ATOMO and means the smallest
indivisible unit or quantity. The “atomistic principle”
was represented by Empedocles (490–430 B.C.) and
Democritus (460–370 B.C.) [6].
These considerations, which are nearly 2500 years
old, have their justification until today. And also the
famous sentence is still valid, which Aristotle (384–322
B.C.), a student of Plato, defined as “The whole is more
than the sum of all its parts”.
3.2 General systems theory
In the last 30 years, a new interdisciplinary scientific
field became a high importance, the so-called “general
systems theory”. For instance Prof. Günter Ropohl
presents this in his publication (in German) “General
systems theory as research program” [7].
The old philosophies of the holistic and atomistic
principles are nowadays taken up in the discussions
about “general systems”. There exist scientists in favor
of one principle, and others who are in favor of the
opposite principle. The following description of the
problems and solutions with liquid flow measuring
systems shows both their validity and boundaries.
In his publication G. Ropohl explains that there exist
three different conceptions regarding the point of view
of a system. The first conception is the “structural
conception”, that means that the “system” consists of
several “elements”, each having inputs and outputs, and
each standing in “relationship” to the other. This conception interprets the general and special requirements
of legal metrology in the best way. Therefore hereafter
only the “structural conception” will be used.
The second conception is the “functional conception”, that means that the “system” is regarded as a
“black box”, and there is no interest in acquiring
knowledge about the technical workings of the inner
parts of the system. This conception does not fulfill
many requirements valid for liquid measuring systems
and will not be used here.

14
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
3.4 Atomistic principle valid for the measurement
of temperature, density, etc.
As the opposite to the measurement of quantities of
liquids, the “atomistic principle” can be used in the case
of the measurement of temperature, density, pressure,
and viscosity. These values can normally be considered
to be constant for the duration of the measurement.
As stated above, the atomistic principle requires the
analysis of the compound. For example, in the case
where one has different parts necessary for the
temperature measurement (platinum resistance Pt100
as “sensor”, and amplifier, etc. as “transducer”) one may
use the atomistic principle, but then one has to lay down
the relation between the errors caused by these parts.
Because the errors created by the two parts (sensor
and transducer) are fully independent from each other,
the following square-law equation can be used (instead
of a linear equation, which is sometimes in use):
(Eo)2 = (Es
)2 + (Et )2 (1)
with Eo the “over-all-error”;
Es the error created by the sensor; and
Et the error created by the transducer.
This is in analogy to the equation in 2.7.4 of the
existing OIML R 117 [1].
The maximum permissible errors MPEo for Eo as
“overall error” for the measurement of temperature,
pressure and density are laid down in 2.7.2 of [1] and are
taken over in the draft [2].
If MPEs is the maximum permissible error for Es (as
error created by the sensor) and MPEt that for Et (as
error created by the transducer), the following equations
are valid:
MPEs = ks × MPEo (2)
MPEt = kt × MPEo (3)
ks and kt are the factors which express the “relationship”
between the “elements” sensor and transducer. In
analogy to equation 1 the following equation is valid:
(ks
)2 + (kt )2 = 1 (4)
For the time being the proposal in the draft [2] is:
ks = 0.8 and kt = 0.6 (5)
In the case of the measurement of temperature,
density, pressure, and viscosity, as mentioned before,
separate tests of the sensors and of the transducers are
possible.
Summing up, in all cases when one uses:
J Displaying measuring instruments (VIM [9] 4.6) or
J Recording measuring instruments (VIM 4.7)
principle”. The consideration of the measurement
signals between these “elements” (interfaces) during a
short time interval (“time window”) says nothing about
the behavior of the signals over a long period of time.
As was shown in 2.3, many trials and tests were
made to simulate the generation of pulses, but without
success. The trials did not lead to a sufficient possibility
of simulation in order to clearly define the “interface”
between the output of the pulser and the input of the
calculator. When one cannot define this “interface”, the
“atomistic principle” is not permissible. That means that
only the “holistic principle” is permissible for the
generation, transportation and addition of pulses, each
pulse representing an elementary volume.
The same “holistic principle” applies, if one uses
other types of liquid meters with pulsers, for instance to
piston meters or oval gear meters. It also applies in the
case when the measurement signal is an electric voltage,
current or phase shift, which represents the flowrate
passing through the measuring device, for example
electromagnetic meters or Coriolis mass flowmeters.
Summing up, in all cases when one uses:
J Totalizing measuring instruments (VIM [9] point 4.8)
or
J Integrating measuring instruments (VIM point 4.9)
as liquid meters (the so-called dynamic measurement),
the “holistic principle” applies and the “atomistic
principle” is not permissible.
For the time being, OIML R 117 [1] is based on the
“holistic principle”. The MPEs given in 2.5 [1] are the
ranges of the “overall errors” valid for all types of
quantity indications. For example, if the system
measures the volume at metering condition with a
volume meter and the density at metering condition
(belonging to that volume) with a density meter, and
calculates the mass as a product of volume and density,
the MPEs given in 2.5 [1] are also valid for that mass
indication compared with the indication of a weighing
instrument.
If the volume measuring device consists of a meter
sensor (part of a turbine meter) and a transducer
(pulser), one cannot partition the “overall error” Eo for
the whole meter into the error Es created by the sensor
and the error Et created by the transducer. In the sense
of the “holistic principle” this partition is not permissible.
Of course there is one exception from the holistic
principle in R 117 saying that one can test the volume
meter alone (as a part of the measuring system) using
the MPEs of line B in Table 2 [1]. But this is only a
preliminary test (first stage of the initial verification) to
show that the meter is good enough for future use. The
final test (second stage of the initial verification) must
be done with the complete measuring system.

15
technique
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
“Bauartanforderungen an elektrische Zählwerke
und elektrische Zusatzeinrichtungen für Flüssigkeitszähler” (Requirements for the type approval of
liquid meters with respect to the electrical registers
and electrical ancillary devices), PTB-Mitteilungen,
84th year, volume 1, February 1974
[4] Mencke, D.: “Pattern approval of liquid and gas
meters equipped with electronic devices”, Lecture
OIML Seminar in Borås, Sweden, September 1981
[5] Mencke, D.: “Elektronische Einrichtungen als Teile
von Messgeräten zur Mengenmessung von Fluiden“
(Electronic devices as components of instruments
measuring the quantity of fluids), PTB-Report Me40, December 1982
[6] “The New Encyclopædia Britannica”, 15th Edition,
Chicago 1989
[7] Ropohl, G., and Lenk, H.: “Systemtheorie als
Wissenschaftsprogramm” (General systems theory
as research program), Athenäum Verlag,
Königstein/Taunus 1978
[8] “International vocabulary of basic and general
terms in metrology” (VIM), first edition, 1984
[9] “International vocabulary of basic and general
terms in metrology” (VIM), second edition, 1993
as instruments to measure temperature, density,
pressure, and viscosity (the so-called static measurement), the “atomistic principle” or the “holistic
principle” is permissible.
But if one combines “elements” following the
“holistic principle” (see Fig. 4, upper section) and
“elements” following the “atomistic principle” (see
Fig. 4, lower section), only the “holistic principle”
applies to the whole “system” consisting of these
“elements”. The discussed measuring system on a
pipeline for crude oil has to be tested (and verified) as a
whole system under the aspect of the “holistic
principle”. K
References
[1] OIML International Recommendation R 117 “Measuring Systems for Liquids other than Water”,
Edition 1995
[2] 2nd Committee Draft of revised OIML International Recommendation R 117-1 “Measuring
Systems for Liquids other than Water”, dated
2 April 2004
[3] Mencke, D., Eberle, J., and Bluschke, H.:
Contact Information
Dr. Detlev Mencke
(Formerly PTB Braunschweig)
Private address:
Mierendorffweg 2
D-38116 Braunschweig
Germany
Phone and fax: +49 531 511 802
E-mail of his successor at the PTB:
michael.rinker@ptb.de

![](../figures/fig-p016-01.png)
