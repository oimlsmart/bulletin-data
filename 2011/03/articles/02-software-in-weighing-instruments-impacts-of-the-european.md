---
pubid: OIML Bulletin 2011-03-02
issue: 2011/03
seq: 2
title: Software in weighing instruments - Impacts of the European Directive on measuring
  instruments (MID)
authors:
- Karsten Schulz
lang: en
section: evolutions
kind: article
era: digital-pdf
pages:
  from: 5
  to: 9
pdf_pages:
  from: 6
  to: 10
figures:
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 777.0
  - 1729.0
  - 1109.0
  - 2152.0
  width_px: 276
  height_px: 352
source_pdf: oiml_bulletin_jul_2011.pdf
series_continuation: false
---

Foreword
For millennia, weighing was a matter of mass
comparison by means of mechanical instruments such
as equal arm beam scales. While these instruments
gradually grew more and more sophisticated (steelyard
balance, decimal balance, Roberval balance, etc.) they
were still mechanical instruments without any electronics. Electronics were introduced when, for example,
double beam inclination balances were no longer
equipped with optical scales having weight figures which
were optically enlarged and projected onto a frosted
glass pane. Instead, the instruments had digitally
encoded optical scales which used a simple electronic
logic to show the weight by means of Nixie tubes.
Still the determination of mass in most instruments
was performed without using electronics, especially
with those instruments that employed the principle of
mass comparison. The situation became different with
the invention of new technologies such as electromagnetic (or electro-dynamic) force compensation and
strain gauge load cells. These instruments no longer
performed a mass comparison. Instead, they measured
the force acting on a system that either measured a
current necessary to produce the magnetic force to
compensate for the force of the load, or determined the
change of a voltage from a Wheatstone bridge glued on
a metal body, as employed with strain gauge load cells.
These instruments needed some kind of analogue to
digital converter, that is, electronic circuitry that
converts analogue current or analogue voltage signals to
digital signals. Moreover, additional electronic circuitries had to process the raw digital data to show it on an
electronic display (e.g. seven segments display).
1 Steps towards electronic software
controlled instruments
In the beginning, simple electronic or electromechanical
weighing instruments were discretely designed, that is,
for example, the analogue to digital converter was
composed of transistors and operational amplifiers.
Further processing of simple digital signals (e.g. the
number of clock pulses only) was done by discrete logic
circuits formed by simple AND or NAND gates (e.g. the
7400 series by Texas Instruments). Simple microprocessors, though, quickly became available (Intel 4004 in
1971, Intel 8080 in 1974 and the MOS 6502 in 1975) and
increasingly found their way into weighing instruments.
In those days most program storage media were a
kind of ROM (read only memory) which could be
written to electrically (EPROM), yet which could only be
erased by optical means (ultraviolet light). Later
EEPROMs became progressively more common and
contained programs (data) which could be deleted by
electrical means. This was done, however, mostly using
special devices. Yet EEPROMs as well as electrical
buffered RAMs could also be written to without the chip
being taken out of the system, e.g. via interfaces
available on the instrument. For some years testing
authorities did not quite grasp the meaning of this
detail, assuming that programs could generally be
considered as being unalterable.
Thus, early European Directives on non-automatic
weighing instruments (73/360EEC [2] of 1973 and
90/384/EC [3] of 1990) did not consider the problem of
software at all. Likewise, neither did OIML R 76:1988 [4]
nor the 1992 edition, which were significantly influenced by concepts and technical regulations of the
73/360/EEC. Only in the nineties did European testing
and approval bodies increasingly discover the software
as being really “soft”, that is, alterable, and as such
creating a problem concerning the legal metrological
requirements. However, initially they did not perceive
that problem with standard weighing instruments but
with instruments that partly used the hardware of a
computer. Of course, adjustment parameters which
were intended to be overwritten, e.g. at subsequent
verification, were always considered to need a special,
physical (electrical interruption of a write line) or logical
(switch polled by the program of the weighing
instrument) write protection means.
2 First steps towards legal relevant software
on open platforms
Early PC systems used for weighing purposes under
legal control (subject to verification), for instance,
SOFTWARE
Software in weighing
instruments – Impacts
of the European Directive
on Measuring Instruments
(MID)
KARSTEN SCHULZ
Head of “Dynamic Weighing” Working Group,
PTB, Germany
5
evolutions
OIML BULLETIN V OLUME LII • N UMBER 3 • J ULY 2011

6
evolutions
OIML BULLETIN V OLUME LII • N UMBER 3 • J ULY 2011
was also tested and certified on the basis of the first
edition of WELMEC Guide 2.3. The weight display,
however, is an essential part of a non-automatic weighing instrument, which, when part of a conventional electronic instrument, must of course not be replaced after
verification and securing of the instrument. In order to
transfer this philosophy to weighing instruments partly
or fully based on open platform hardware, WELMEC
Guide 2.3 was supplemented.
3 Loading software onto non-automatic
weighing instruments
The second edition (2002) of WELMEC Guide 2.3 was
supplemented by an annex dealing with the problem of
software downloading (exchanging / replacing) on nonautomatic weighing instruments. This annex acknowledged that “new data storage technologies (e.g.
EEPROM, Flash Memory) and new concepts of
instruments (open platforms, such as PCs) admit an
exchange of software via communication interfaces
without interfering in hardware”. New software, of
course, could also lead to different metrological properties because it determines how the instrument works,
even if adjustment parameters had not been altered. So
the annex required that “suitable conditions have to be
established under which a download by the manufacturer could be performed on an instrument in service, as
long as the metrological characteristics remain unchanged and the declaration of conformity [i.e. the verification] is still valid”. To accomplish that, the following
requirements were considered as being essential:
 it shall be guaranteed by appropriate technical means
that no software other than that approved for the
respective instrument can be loaded;
 it shall be possible for the weighing instrument itself
to check the authenticity and integrity of the loaded
software by appropriate technical means at every
download procedure;
 it shall be guaranteed by appropriate technical means
that downloads of software are adequately traceable
within the instrument for subsequent controls;
 it shall be guaranteed by technical means that software can only be loaded with the explicit consent of
the user of the measuring instrument.
4 Considerations on automatic weighing
instruments
The ideas mentioned above were taken up in the
requirements of the “Measurements Instruments
showed the weight on the monitor. The monitor thus
became subject to legal control and therefore the
contents of the monitor image had to be kept under
surveillance in order that weighing results emanating
from the weighing instrument (separate from the PC but
using the PC as a display device) could not be overwritten or covered by other programs running on the PC.
Hence, the first concepts used special surveillance
controllers to which the normal video controller (EGA
standard) also fed its data. The surveillance controller
also presented data from the weighing instrument and
reserved a certain area of the monitor for the weighing
instrument while the rest could be used for standard PC
programs. Other concepts used the PC’s habit of first
checking at start up what executable software there was
on cards in the slots of the PC (BIOS functionality). The
software that polled the weight values from the weighing
instrument connected to a PC interface started as the
first program. This software had exclusive access to the
interface the weighing instrument was connected to. If
terminated, the program blocked access to the interface
to which the weighing instrument was connected. In
addition to that, an LED on the front of the PC lit up to
indicate that the system was not in an operating mode
subject to legal control. This principle could only be
used on single task operating systems such as IBM-DOS
or MS-DOS. Nowadays, multi-task operating systems
such as Windows, UNIX, LINUX and MacOS prevent
such solutions from being realized.
New ways of treating software subject to legal
control had to be found. The first new approach was
made by working group 2 (WG 2) of WELMEC
(European Cooperation in Legal Metrology) in 1994,
based on “software requirements for freely programmable, PC-based modules or peripheral devices which
are linked to, or form part of, non-automatic weighing
instruments subject to legal control” (introduction to
WELMEC Guide 2.3 [5]). A sub-group of WG 2 then
drew up a guide (Guide 2.3) named “Guide for
examining software (non-automatic weighing instruments)”. The guide contained the following essential
requirements:
 the legally relevant software shall be protected against
intentional changes with common software tools;
 interfaces between the legally relevant software and
the software parts not subject to legal control shall be
protective;
 there must be a software identification, comprising
the legally relevant program parts and parameters,
which is capable of being confirmed at verification.
As a matter of fact, the problem of replacing the
initially installed “verified” software by a new version
was not considered by the first edition of the guide,
which primarily aimed at peripheral devices, although
software intended for displaying the weighing results

7
evolutions
OIML BULLETIN V OLUME LII • N UMBER 3 • J ULY 2011
At the same time WELMEC Guide 7.2 offers
different levels of software security. Depending on the
kind of measuring instrument and the impact of
manipulations, risk classes from A to F have been
defined. Automatic weighing instruments have been
assigned to risk classes B and C. Class B is for all
instruments which are built for (a dedicated) purpose
and class C is for all instruments based on a universal
hardware device (e.g. a PC). Totalizing weighing
instruments are assigned to risk class C regardless of
whether they are type P or type U instruments.
The meaning of the risk classes with regard to
software is as follows:
 Risk class B requires:
- a middle level of software protection,
- a middle level at software examination, and
- a low level with regard to the degree of conformity.
 Risk class C requires:
- a middle level of software protection,
- a middle level at software examination, and
- a middle level with regard to the degree of
conformity.
The middle level of software protection means that
“the software is protected against intentional changes
made by using readily available and simple common
software tools (e.g. text editors)”.
The middle level at software examination means that
“standard type examination functional testing of the
instrument is performed. In addition, the software is
examined on the basis of its documentation. The
documentation includes the description of the software
functions, parameter description, etc. Practical tests of
the software-supported functions (spot checks) may be
carried out to check the plausibility of documentation
and the effectiveness of protection measures”.
The low degree of conformity requires that “the
functionality of the software implemented for each
individual instrument is in conformity with the documentation approved”. With the middle degree of
conformity, “in addition to the conformity level “low”,
depending on the technical features, parts of the
software shall be defined as fixed at type examination,
i.e. alterable only with Notified Body approval. The
fixed part shall be identical in every individual
instrument”.
As so-called “built for purpose” instruments - due to
their specific hardware and operating systems - are not
as liable to fraud as “universal” instruments based on PC
hardware and common operating systems, the
requirements are generally less stringent than those for
“universal instruments”.
Directive” 2004/22/EC – “MID” – (which also deals with
automatic weighing instruments) and which contains
the following paragraphs in Annex I:
“8.3. Software that is critical for metrological
characteristics shall be identified as such and
shall be secured.
Software identification shall be easily provided by
the measuring instrument.
Evidence of an intervention shall be available for a
reasonable period of time.
8.4. Measurement data, software that is critical for
measurement characteristics and metrologically important parameters stored or transmitted
shall be adequately protected against accidental
or intentional corruption”.
In order to facilitate consideration of these basic
requirements, a software Guide for measuring instruments under the MID was drawn up by WELMEC
Working Group 7 (WG 7). Its title is “Software Guide
(Measuring Instruments Directive 2004/22/EC)” [6] and
it goes into technical details. Most requirements of this
Guide have their counterpart in OIML D 31 [12].
The Guide distinguishes “built-for-purpose” devices
“type P” from “universal” devices “type U”.
With regard to software, type P instruments are
characterized as follows:
 the entire application software has been constructed
for the measurement purpose. This includes both
functions subject to legal control and other functions;
 the user interface is dedicated to the measuring
purpose, i.e. it is normally in an operating mode
subject to legal control. Switching to an operating
mode not subject to legal control is possible;
 if there is an operating system, it has no user shell that
is accessible to the user (to load or change programs,
send commands to the OS, change the environment of
the application, etc.).
The software properties of type U instruments can be
described as follows:
 any operating system may be used. In addition to the
measuring instrument application, other software
applications may also reside on the system at the
same time. Parts of the software, e.g. the measuring
instrument application, are subject to legal control
and may not be inadmissibly modified after approval.
Parts not subject to legal control may be modified;
 the user interface may be switched from an operating
mode which is not under legal control to one which is,
and vice-versa;
 the operating system and low level drivers, e.g. video
drivers, printer drivers, disk drivers, etc., are not
legally relevant unless they are specially programmed
for a specific measuring task.

8
evolutions
OIML BULLETIN V OLUME LII • N UMBER 3 • J ULY 2011
Continuous and discontinuous totalizers must be
considered as being even more critical because the
measurement process can hardly be repeated and
because huge amounts of mass values are accumulated
within the memory of these instruments. If the totalized
load value is lost or if it can easily be falsified, then this
could lead to significant commercial or even political
(carbon dioxide balancing) consequences. Discontinuous totalizers achieve an accuracy that corresponds to
that of non-automatic weighing instruments of class III.
They may, therefore, normally be used without any
restrictions for commercial transactions, e.g. in ports for
unloading bulk material (grain) from ships. When the
material is dispatched within a short period of time or
filled into large silos, a control weighing is impossible.
So the weighing must be very reliable and totalized
weights may not be lost by, e.g., an interruption of the
electrical power supply (see OIML R 107, 4.2.7).
Continuous totalizers (belt weighers) are rarely used for
commercial purposes since in many countries their
accuracy is considered insufficient. For commercial
purposes many countries require instruments that have
an accuracy corresponding to that of a non-automatic
weighing instrument of class III, which means a relative
accuracy of at least 0.1 % (non-automatic weighing
instrument with a Max corresponding to 500 verification
scale intervals “e”, verification error limit from zero to
Max is 0.5 e). However, as well as rail-weighbridges, belt
weighers are used for measuring the fuel (coal) delivered
to power plants for purposes of carbon dioxide
balancing. Risk class C is generally assigned to totalizers
because huge amounts of bulk material are weighed
without interruption.
Future prospects and benefits
The essential ideas of the first WELMEC software Guide
WELMEC 2.3 have meanwhile found their way into
OIML Recommendations such as R 76:2006 and
R 51:2006, as well as into R 107:2007. OIML Recommendations R 51 and R 107:1997 are in turn normative
documents to the European Measuring Instruments
Directive (2004/22/EC - MID) which means that fulfilling
the requirements of these Recommendations leads to
the presumption that the essential requirements of the
MID are fulfilled as well (see Article 13, §(2) of
2004/22/EC).
Recommendations R 50 and R 106 are currently
under revision* and will probably adopt the software
concepts of R 51 and R 76 (already revised), a fact that
means a step towards the uniform treatment of
weighing instruments. If weighing instrument manufacturers observe the requirements of the recently revised
5 Special impacts on the different types
of automatic weighing instruments
under the MID
The MID covers the following categories of automatic
weighing instruments:
 belt weighers (continuous totalizing weighing instruments) in accordance with OIML R 50 [7];
 automatic catchweighers as per OIML R 51 [8];
 automatic gravimetric filling instruments according
to OIML R 61 [9];
 automatic rail-weighbridges as per OIML R 106 [10];
and
 discontinuous totalizing automatic weighing instruments dealt with under OIML R 107 [11].
Instruments covered by OIML R 51 and R 61 are in
most cases intended to check or to produce prepackages. The user needs the option of setting the
nominal load of the pre-package and thus could easily
tamper with the quantity of product if he so wished.
There is, as a consequence, a high responsibility on the
part of the user to correctly fill the pre-packages. In
comparison to that, fraud by means of manipulating the
software is complicated and therefore rather unlikely.
Moreover, most countries have provisions for checking
pre-packages that are finally delivered to the stores or
that are in stock at the producer’s premises. So the
challenges associated with the requirements of assigning these instruments to risk class B seem to be
sufficiently high. In principle all weighings performed
by these instruments can be repeated as long as the
packages remain unopened.
The situation is more complicated with train
weighing using automatic rail-weighbridges (OIML
R 106). These instruments are, for example, used for
determining the mass of coal delivered to a power
station for the purpose of invoicing but also for carbon
dioxide balancing for climate protection reasons. Since
every state has been assigned a maximum amount of
carbon dioxide it may produce, controlling the mass of
fuel generating carbon dioxide when being burned is
important. When the coal is stored in bulk or
immediately burned, a subsequent check of the amount
delivered is difficult or impossible. For other goods and
purposes, moreover, using rail-weighbridges, the
contents of single wagons may be the target of mass
determination, yet normally only within the scope of
commercial transactions. Assigning risk class B to these
instruments seems to be appropriate because in
comparison to totalizers, to which the risk class C has
been assigned, smaller portions of mass are determined
at one measurement (train weighing) than with
totalizers (e.g. when unloading ships).

9
evolutions
OIML BULLETIN V OLUME LII • N UMBER 3 • J ULY 2011
References
[1] European Directive on measuring instruments
(MID), 2004/22/EC
[2] European Directive on non-automatic weighing
instruments, 73/360/EEC (Edition 1973)
[3] European Directive on non-automatic weighing
instruments, 90/384/EEC (Edition 1990)
[4] OIML R 76-1, Non-automatic weighing
instruments
[5] WELMEC 2.3, Guide for Examining Software
(Non-automatic weighing instruments)
[6] WELMEC 7.2, Software Guide (Measuring
Instruments Directive 2004/22/EC)
[7] OIML R 50-1, Continuous totalizing automatic
weighing instruments (belt weighers)
[8] OIML R 51-1, Automatic catchweighing
instruments
[9] OIML R 61-1, Automatic gravimetric filling
instruments
[10] OIML R 106-1, Automatic rail-weighbridges
[11] OIML R 107-1, Discontinuous totalizing automatic
weighing instruments (Totalizing hopper
weighers)
[12] OIML D 31, General requirements for software
controlled measuring instruments
R 51, R 76 or R 107, obtaining a European Type
Examination Certificate will probably be facilitated.
Although WELMEC Guide 7.2 shall also be taken into
account, this will not be so much an obstacle because
the essentials of this Guide can also be found in the
revised OIML Recommendations mentioned above.
Vice-versa, European manufacturers are prompted by
the MID to follow OIML Recommendations when
applying for a Type Examination Certificate and are thus
prepared for the worldwide market, at least with regard
to OIML Member States.
* BIML note (May 2011): R 106-1 has just been approved for
publication by the CIML.
The Author
Karsten Schulz
Head of “Dynamic Weighing” Working Group,
PTB, Germany

![](../figures/fig-p010-01.png)
