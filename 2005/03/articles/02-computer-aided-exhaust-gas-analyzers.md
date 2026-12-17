---
pubid: OIML Bulletin 2005-03-02
issue: 2005/03
seq: 2
title: Computer-aided exhaust-gas analyzers
authors:
- new options for modern measuring instruments - P. Ulbig, H. Wippich
lang: en
kind: article
era: digital-pdf
figures:
- file: figures/fig-p006-01.png
  page: 6
  bbox:
  - 113.0
  - 1143.0
  - 997.0
  - 1690.0
  width_px: 273
  height_px: 175
  extraction_method: embedded_xobject
  pixel_width: 273
  pixel_height: 175
  effective_dpi: 72.0
  source_pixel_width: 273
  source_pixel_height: 175
  source_dpi: 72.0
- file: figures/fig-p006-02.png
  page: 6
  bbox:
  - 115.0
  - 1863.0
  - 1000.0
  - 2414.0
  width_px: 273
  height_px: 182
  extraction_method: embedded_xobject
  pixel_width: 273
  pixel_height: 182
  effective_dpi: 72.04
  source_pixel_width: 273
  source_pixel_height: 182
  source_dpi: 72.04
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 456.0
  - 273.0
  - 1430.0
  - 950.0
  width_px: 302
  height_px: 221
  extraction_method: embedded_xobject
  pixel_width: 302
  pixel_height: 221
  effective_dpi: 71.93
  source_pixel_width: 302
  source_pixel_height: 221
  source_dpi: 71.93
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 514.0
  - 284.0
  - 1581.0
  - 1027.0
  width_px: 340
  height_px: 243
  extraction_method: embedded_xobject
  pixel_width: 340
  pixel_height: 243
  effective_dpi: 71.93
  source_pixel_width: 340
  source_pixel_height: 243
  source_dpi: 71.93
- file: figures/fig-p013-01.png
  page: 13
  bbox:
  - 164.0
  - 271.0
  - 1705.0
  - 1203.0
  width_px: 471
  height_px: 296
  extraction_method: embedded_xobject
  pixel_width: 471
  pixel_height: 296
  effective_dpi: 72.0
  source_pixel_width: 471
  source_pixel_height: 296
  source_dpi: 72.0
source_pdf: oiml_bulletin_july_2005.pdf
series_continuation: false
---

5
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
1 Introduction
In the 1970’s and 1980’s there were growing problems
with environmental pollution caused by the increasing
number of motor vehicles, especially in city centers. Due
to pollutant exhaust gases, there was high exposure to
people and to the environment and at that time there
were no possibilities to check the emissions of motor
vehicles. As a result, in various countries world-wide
exhaust-gas tests were demanded and corresponding
measuring instruments developed. For this reason
exhaust-gas tests were regulated by legislation in many
countries, e.g. for new motor vehicles and as repeated
exhaust-gas tests at certain intervals for older motor
vehicles. On April 1, 1985, the exhaust-gas test was
introduced in Germany. At that time, the measurement
was relatively simple. Usually, besides a visual check of
the exhaust-gas system, only the carbon-monoxide
content of the exhaust gas was measured despite the fact
that carbon dioxide, unburned hydrocarbons and nitric
oxide are also emitted. For diesel vehicles soot particles
are also present.
In 1991, OIML R 99 Instruments for measuring
vehicle exhaust emissions was first published. This
Recommendation is valid for exhaust-gas analyzers for
the examination of emissions of four-stroke sparkignition engines and Wankel engines. Exhaust-gas
analyzers determine the volume concentration of certain
exhaust-gas components (carbon monoxide, carbon
dioxide, and hydrocarbons). Since it was revised and
published jointly with ISO in 2000, OIML R 99/ISO 3930
[1] includes 24 functional tests for the corresponding
exhaust-gas analyzers, so that they can be set up within
the scope of legal metrology. These tests, however,
concern the hardware of the measuring instrument, but
not the software.
Legislation has become stricter recently concerning
gas emissions of motor vehicles, and the maximum
permissible values for exhaust-gas components are
becoming smaller, for example the classification
EURO 1 to EURO 4 which is valid in Europe. Exhaustgas analyzers, therefore, must determine lower concentrations of emissions within narrower limits of error.
Microprocessors are now used to enable more functions
and easier operation, and computers are used to operate
measuring instruments, evaluate data and display
results.
Within the scope of legal metrology, the use of a PC,
however, requires compliance with special technical
requirements in order to guarantee the measurement
accuracy and reliability, e.g. electromagnetic compatibility or security against manipulation. Thus, hardware
and software requirements were developed which
essentially originate from the introduction of information technology for scales with respect to legal
metrology; e.g. the activities of WELMEC [3].
The advantage of computer-aided exhaust-gas
analyzers (besides simplicity of application) is their
capability to statistically evaluate test results. Certain
car manufacturers wish to record the results from
garages centrally in order to draw conclusions as to the
quality of their engines and the exhaust-gas system.
Therefore, computer-aided exhaust-gas analyzers are
increasingly integrated into computer networks which
also offer the possibility of automatic invoice printing
and data integration.
As exhaust-gas analyzers must be serviced at regular
time intervals due to dirt, the question arose as to how
such maintenance can be made as cost-effective as
possible, while at the same time guaranteeing availability for the customer. Therefore, manufacturers
decided to only exchange the transducer: on the due
date of a maintenance or verification or when a defect
occurs, an exchange transducer is sent to the garage by
the manufacturer and simply exchanged so that the
garage can be operational again within minutes. In the
past, such a procedure necessitated an on-site reverification (with the corresponding expense) and good
timing coordination with the verification authorities. As
in most cases there were delays, the manufacturers of
exhaust-gas analyzers asked the PTB to research
possibilities which would render a subsequent verification of the whole system on site or at the manufacturers’
premises unnecessary, and so technical requirements
were developed allowing this possibility.
Below, first the general requirements on software are
described, which are basically valid for exhaust-gas
analyzers within the EC in accordance with the
Measuring Instruments Directive (MID, 2004/22/EC)
AIR POLLUTION
Computer-aided exhaust-gas
analyzers – new options
for modern measuring
instruments
P. ULBIG, H. WIPPICH, B. KULESSA and U. GROTTKER
Physikalisch-Technische Bundesanstalt (PTB)
Braunschweig, Germany

6
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
instruments). Alternatively, the exhaust-gas analyzer can
be composed of compatible sub-assemblies (2.3). This
solution implies that the system has special software
features, described in 3.2.
2.1 Microcontroller based measuring instruments
Microcontroller based measuring instruments can be
realized as measuring systems in one enclosed casing.
As shown in Fig. 1 the sensors for gas and/or soot are
connected to the internal microcontroller bus, as is the
display. All components together form an inextricable
built-for-purpose unit. Concerning software requirements the solution illustrated in Fig. 2 belongs to the
same category. Here the components are connected via
cable but exchanging is inhibited by sealing or
reciprocal identification under seal.
2.2 Computer-aided measuring instruments
Figure 3 illustrates a computer-aided measuring system
in which some parts are placed in the transducer unit
and others realized as software on a general purpose
computer. To guarantee the conformity of each measuring system with the approved type, one solution is to
preserve the configuration and the properties of the
system by sealing the cables and housing of the
computer and to restrict software functions. Another
more flexible solution that allows exchange of the
hardware (transducer unit TU or device for operation,
control, and display) without re-verification of the
system is possible provided the conditions described
below are observed. The software on the general
purpose computer may be separated as in Fig. 3 in a
legally relevant data path and in non-legally relevant
software or the complete software may be legally
relevant.
3 Requirements for exhaust-gas analyzers
3.1 General requirements
3.1.1 Conformity of serial produced instruments
with the approved type in respect to software
Each verified instrument must comply with the
approved type. It must be possible to verify without
further tools whether an approved software version is
installed in the instrument.
and the associated MID requirements on software [2].
This is followed by a description of additional requirements which must be fulfilled in the case of exchanging
instrument subassemblies.
2 Basic assembly of measuring instruments
An exhaust-gas analyzer includes all the components
and their software which contribute to the generation,
evaluation and display of the measurement values as
well as the corresponding controls for the operator.
These measuring systems can contain all the components
in one housing (microcontroller based measuring
instruments, see 2.1) or can be made up of parts which
are connected to each other by sealed links or reciprocal
identification under seal (microcontroller based
measuring instruments or computer-aided measuring
Fig. 1 Exhaust-gas analyzer, build-for-purpose measuring instrument
Fig. 2 Exhaust-gas analyzer with several inherent components
(protected by sealing or reciprocal identification under seal)

![](../figures/fig-p006-01.png)

![](../figures/fig-p006-02.png)

7
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
of the software, if the design of the software complies
with the requirements on software separation. The
software must be designed such that changes in legally
non-relevant software parts do not affect the functions
and data in the relevant part.
Figure 4 shows a symbolic presentation according to
IEC 61131-3 [4] of software separation. In the part with
the grey background the “legally relevant data path” is
marked. This data path consists of two elements:
J all variables of the program that carry data relevant
for the measurement result, and
J all subroutines or procedures that transport the
relevant data along the path and contribute to the
calculation of the final measurement result or have
any impact on it.
In the following, three examples for technical
solutions for separation of software components are
described.
A) Independent program containing all legally relevant
data and functions.
B) Dynamic Link Library (DLL) containing all legally
relevant data and functions.
C) Set of legally relevant variables and subroutines
within a program with other variables and subroutines.
3.1.1.1 Software identification
For exhaust-gas analyzers the software identification - a
distinctive string or number inextricably linked with the
software, mentioned in the approval certificate - is
suitable for that purpose. It may also be a checksum of
the executable code but this is not required. The
instruction manual must explain to the user how to
display the software identification.
3.1.1.2 Software separation
The manufacturer generally has two options to design
software:
J No distinction is drawn between legally relevant and
non-legally relevant functions. In this case, the
complete software is legally relevant.
J A distinction is drawn between legally relevant and
non-legally relevant functions. In this case, a software separation must be realized.
Software separation would be useful, for example, if
the engine diagnosis software is to be updated regularly.
As this software is regarded as being not legally relevant
the holder of the type approval could avoid re-approval
1 TU = Transducer Unit 2 FOCD = Facility for Operation, Control and Display
Fig. 3 Exhaust-gas analyzer with several inherent components

![](../figures/fig-p007-01.png)

8
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
3.1.2 Protection against manipulation
The measuring instrument software must not have any
function which enables the user to perform unauthorized functions. If the software separation is
realized according to 3.1.1.2 and 3.1.1.3, even legally
non-relevant programs, which the user possibly starts,
do not influence the legally relevant functions and data.
In order to show changes in the program codes, a
check sum is calculated from the program code and the
parameters. This serves as protection against manipulation by the user and may be additionally used as
software identification for the conformity check (see
above). The legally relevant program calculates the
check sum of its own machine code and of relevant
parameters and compares the result with the nominal
value and induces an error reaction if necessary.
3.1.3 Protectiveness of interfaces of measuring
system components
All interfaces of the measuring system shall be
protective. An interface is protective if no inadmissible
influence of measurement values or functions is
possible.
3.1.1.3 Software interface
Depending on the programming language there is a
certain risk that the legally relevant functions or data
can be affected by program changes in the legally nonrelevant part. It is required that exchange of data
between these parts can only be performed via a clearly
defined software interface. The interface may be
realized e.g. by one variable or a set of variables, that
one program part writes to and the other reads from for
further processing and vice versa.
The software interface must be “protective” as is
required for a hardware interface, i.e. there must be
neither commands nor data flows via this interface,
which influence legally relevant functions, data, or
parameters in an unauthorized way (compare with
3.1.3).
The following solutions for a software interface are
acceptable:
a) Data exchange via file,
b) Dynamic data exchange (DDE) or “pipes”,
c) Subroutine or function parameters.
These proposed solutions yield the advantage that
there is a low risk that the application programmer of
the legally non-relevant software part inadvertently
realizes a path different from the approved one.
1 TU = Transducer Unit 2 FOCD = Facility for Operation, Control and Display
Fig. 4 Exhaust-gas analyzer with compatible subassemblies

![](../figures/fig-p008-01.png)

9
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
3.1.4.1 Loading of approved software
The following solutions are acceptable:
I) In order to exchange software subject to legal
control, a switch or a jumper protected by a seal
must be actuated. Before verification, it is checked
whether the approved software is installed on the
measuring system (Table 3-1, (c),(d),(e); Table 3-2,
(h), (l)).
II) It must be technically guaranteed that the holder of
the approval has authorized the loaded software.
This can be realized e.g. by a modem connection
with a secret telephone number or a CD ROM or
similar supplied by the holder of the approval.
Thus, it can be assumed that the software is
authentic and it is the approved version. The
software changes are recorded in a sealed event
logger. Subsequently, it can be asserted by means of
the event logger, if all registered versions had been
approved for this measuring system (Table 3-1, (a),
(b); Table 3-2, (f), (g)).
III) When using a PC-based FOCD with encoded
measuring data transfer, a seal must be broken, to
use a new software version on the PC (see 3.2.1).
Thereby, legal control is possible (Table 3-2, (f), (g),
(i), (k)).
3.1.4.2 Fixed software components
Fixed software components consist of non-loadable
program parts and data. With respect to software
download, fixed software components have the
following functions:
J Automatic prevention of measurements during
loading, unless a correct measurement can be
guaranteed,
J Check of memory capacity of the event logger,
J Prevention of download if memory capacity of the
event logger is depleted,
J If loading occurs via communication channels: Dial
up to the server,
J Automatic buffering of received software,
J Automatic authenticity and integrity check of the
software, query of the user’s agreement,
J Recording of all essential events and test results by
the event logger for subsequent download monitoring,
J Automatic software installation in a secure memory
space,
J Initiation of suitable error-handling routines, if need
be,
The manufacturer of an exhaust-gas analyzer is
responsible for ensuring that all commands, parameters
and data which can be exchanged via a protective
interface are interpreted in a correct way by the
interface program and have an exactly defined effect.
There must be neither undocumented commands nor
commands with undefined functions. The manufacturer
must provide a complete list of commands and must
confirm the completeness of this list. The Notified Body
responsible for type examination decides on the
admissibility of the documented commands.
The same applies to a protective software interface
which is needed when software separation is realized
(compare with 3.1.1.3).
3.1.4 Exchange of legally relevant software
components – Download of legally relevant
software
This item is of particular importance if the hardware
and the operating system enable loading of software, e.g.
in case of a PC-based FOCD. Here “loading” comprises
transferring, activating, and starting programs without
instantaneous re-verification.
Software can be loaded into the PC by means of
different media:
J by memory media such as memory sticks, CDs,
floppy disks,
J by exchange of memory media, e.g. memory cards,
EPROMs,
J by communication networks via modem connection
or internet,
J by a direct connection to another computer, e.g. a
notebook.
First of all, the manufacturer must decide whether
loading of software is needed after verification. If the
measuring system offers the technical facility of loading
software due to its characteristics, and the manufacturer
decides not to make use of it, measures must be taken to
prevent loading e.g. by sealing (see 3.2.1). Depending on
the features of the system different options are given for
software loading and hardware exchange. These are
compiled in Table 3-1 for a transducer with microcontroller and in Table 3-2 for a FOCD based on a
universal computer.
A mark in the columns (f), (g) and (i), (k) for a FOCD
indicate that the hardware (universal computer, PC) can
be exchanged without breaking a seal provided that the
requirements stated in 3.2.1 are fulfilled. If solutions (h)
or (l) apply, the following requirements do not need to
be fulfilled. However, a re-verification is necessary after
loading or hardware exchange.

10
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
3.1.4.3 Authenticity and integrity
Authenticity
Here authenticity of the loaded software means that it is
a version designated by the holder of the approval for
the relevant instrument. It is assumed that the holder
only supplies approved versions as legally relevant
software components, since he as holder is responsible
for the conformity between the entire exhaust-gas
analyzer and the approved type.
Technical protection measures cannot prevent the
holder of the approval from making software available
for loading which has not been approved. They shall,
however, ensure that the instrument itself recognizes
whether a loaded software module originates from the
holder or whether it is a deceptive simulation by an
intruder. This can be realized by cryptographic
measures such as signing with a public key system,
assuming that the approval holder has the secret key and
keeps it confidential.
J If loading is performed via public communication
channels without the presence of a verification
officer or maintenance clerk: dialing up enabling a
remote control by the verification authority.
Fixed software components also include the legally
relevant data and parameters which shall not be
changed without breaking a seal:
J Key for verification of integrity and authenticity of
loaded software,
J Key of encoded data transfer according to requirement 3.2.1,
J When loading via communication channels: Internet
addresses, network-card address, telephone number
of modem, server password etc.,
J Metrological parameters.
Fixed software components cannot be realized on a
standard PC without additional hardware. Normally,
these components reside in the transducer.
Table 3-1 Software exchange for transducers or FOCDs (no PC)

11
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
J The program governing the event logger entries is
part of the fixed non-downloadable software component (see 3.1.4.2),
J Only an approved program displays the registry of
the event logger.
It is important that the verification authorities, when
downloading via internet or modem, have the possibility
to control the registry of the event logger via internet or
modem. The measuring instrument’s corresponding
internet address or telephone number of its modem
must be supplied to the verification authorities including, if needed, suitable software for communication
with the measuring instrument.
3.1.4.5 Agreement of the user
The user is responsible for the measuring instrument,
once he holds it ready for use or puts it into service.
When all steps to release and download are accomplished, the readiness for download of the measuring
system must be obvious. The release is only valid for one
download with a certain time limit.
Integrity
Integrity means that loaded software has not been
changed during transport, transmission, or loading.
3.1.4.4 Provisions for metrological monitoring
The verification authorities must be able, by technical
means, to trace back all legally relevant loading
processes.
These can be realized e.g. by means of an event
logger with the following characteristics:
J Automatic storage of date, time, and identification of
the loaded legally relevant software and an
identification of the loader,
J If memory capacity is depleted, the fixed software
component in the measuring instrument prevents a
further download,
J Only by breaking a seal can the event logger memory
be erased,
Table 3-2 Software and hardware exchange (for FOCDs) based on a universal computer (e.g. a PC)

12
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
FOCD as well can be exchanged without re-verification,
as the protective mechanism is independent of the
hardware. The terms stated in 2.3 have to be taken into
account.
3.2.1.2 Prevention of unauthorized software loading for
components on the basis of a micro-controller
circuit
For transducer units and FOCDs not including a
universal computer and therefore not having features
for which the software loading is required, the
fulfillment of the download requirements guarantees
that unauthorized loading is impossible. Even if not all
of these download requirements are fulfilled, loading of
non-legally relevant software is acceptable under the
following conditions (Table 3-1, column (c)):
1) Software is separated according to chapter 3.1.1.2. It
was proven that any downloaded non-legally relevant
program cannot affect the functions of the legally
relevant part.
2) Legally relevant data and programs are protected
against manipulation or exchange by means of mechanical sealing.
3) It is confirmed in the approval that loading of nonlegally relevant software is allowed.
Alternatively, loading of non-legally relevant
software must be prevented by sealing (Table 3-1,
columns (d) and (e)).
3.2.2 Additional specifications required
by the manufacturer
If the FOCD is designed as “universal” hardware (e.g.
computer), the manufacturer must lay down in the
instructions for use the necessary characteristics of the
hardware for proper operation of the exhaust-gas
analyzer. Specifications on the following items are
particularly necessary:
J minimum efficiency pulse frequency of the computer
hardware,
J minimum memory equipment, if necessary, specification of technology,
J minimum equipment of interfaces, drives etc.,
J requirements on video card,
J description of operating system and its version
number,
J necessary low-level drivers,
J CE sign of PC components.
This requirement is described in detail in connection
with software loading in chapter 3.2.1.
3.2 Additional requirements for the
exchange of subassemblies
3.2.1 Prevention of unauthorized loading of
legally relevant software
The metrological characteristics of an exhaust-gas
analyzer must not be changeable after verification
without being traceable. The mentioned requirement
takes into account especially universal computers which
are used as FOCD. For FOCDs, an acceptable solution is
described in 3.2.1.1. The features to be considered for an
exhaust-gas analyzer are described in chapter 3.2.1.2.
3.2.1.1 Prevention of unauthorized software loading
for FOCD with universal computer
An FOCD is often realized with a universal computer,
that normally allows loading of software at any time. In
3.1.4.1 the alternatives I), II), and III) are distinguished:
for I), software loading is completely prevented by
sealing, for II) and III) loading is possible. The following
solution refers to II) and III). Figure 5 shows the data
path of measured values in a system under consideration.
Encoded data of measurement values are transferred
from the transducer to the legally relevant FOCD
software on the universal computer, meaning that only
this FOCD software can process the measurement
values. Other PC software, which cannot establish a
communication with the transducer since the key is
unknown, cannot be used for the measuring purpose.
The use of the keys can be configured conveniently if
the check sum of the FOCD software or a value derived
from it is used as a key. Thereby, on the PC no key must
be stored. If new FOCD software is installed on the PC,
the new key of the FOCD software derived from the
check sum must be stored in the transducer and must be
sealed.
If a new FOCD software version is installed, a reverification must be carried out since the new key
applied by the FOCD software is not suitable for
decoding data of the transducer being encoded by the
old key. It is assumed that the holder of the approval
arranges for a new key for decoding values measured for
each new software version. It is laid down in the
approval, whether and when the FOCD software can be
changed without implementing a new key.
The quality of the encoding must be high enough
that it is impossible to expediently manipulate the values
measured despite encoding, for example when using an
editor program.
If an exhaust-gas analyzer is protected against
unauthorized exchange of the legally relevant FOCD
software as described, vice versa, the hardware of the

13
evolutions
OIML BULLETIN V OLUME XLVI • N UMBER 3 • J ULY 2005
approached with this development. Therefore, the
authors are prepared to disseminate experience gained
in Germany or to perform an international exchange of
experience.
After the MID will have been introduced in October
2006, it remains to be seen in which way the different
notified bodies will act with respect to conformity
assessment for new exhaust-gas analyzers and which
possibilities will arise, concerning a possible nationally
required re-verification. K
5 References
[1] OIML R 99/ISO 3930:2000(E) “Instruments for
measuring vehicle exhaust emissions”
[2] www.mid-software.org
[3] www.welmec.org
[4] IEC 61131-3:2003(E) “Programmable controllers -
Part 3: Programming languages“
4 Summary
Exhaust-gas analyzers have evolved during approximately 20 years from stand-alone measuring instruments to complex computer-aided measuring systems,
which are often connected to data networks. In order to
guarantee the accuracy and reliability of measurements,
even if modern cost-saving exchange concepts take
place, the requirements described had to be defined. The
extensive MID software requirements acted as a basis so
that only a small number of additional requirements had
to be defined.
Meanwhile, a first measuring system based on
exchangeable subassemblies was approved by the PTB.
Verification officers were correspondingly advised on
the new special features of the new concept and are now
able to perform verifications and re-verifications. Other
manufacturers have shown an interest in the realization
of the new concept for their products. As many
manufacturers market Europe-wide and to some extent
also world-wide, it can be conceived that in other
countries corresponding notified bodies are as well
Fig. 5 Securing of legally relevant FOCD software against unauthorized exchange

![](../figures/fig-p013-01.png)
