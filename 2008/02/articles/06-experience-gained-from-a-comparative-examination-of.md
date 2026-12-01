---
pubid: OIML Bulletin 2008-02-06
issue: 2008/02
seq: 6
title: Experience gained from a comparative examination of measuring instrument software
authors:
- Tanasko Tasic, Dieter Richter, Ulrich Grottker
lang: en
section: evolutions
kind: article
era: digital-pdf
pages:
  from: 23
  to: 27
pdf_pages:
  from: 24
  to: 28
figures:
- file: figures/fig-p026-01.png
  page: 26
  bbox:
  - 408.0
  - 283.0
  - 1513.0
  - 835.0
  width_px: 921
  height_px: 460
- file: figures/fig-p028-01.png
  page: 28
  bbox:
  - 1634.0
  - 758.0
  - 1879.0
  - 1074.0
  width_px: 204
  height_px: 263
- file: figures/fig-p028-02.png
  page: 28
  bbox:
  - 974.0
  - 1078.0
  - 1218.0
  - 1393.0
  width_px: 203
  height_px: 263
- file: figures/fig-p028-03.png
  page: 28
  bbox:
  - 1637.0
  - 1394.0
  - 1880.0
  - 1709.0
  width_px: 203
  height_px: 262
- file: figures/fig-p028-04.png
  page: 28
  bbox:
  - 974.0
  - 1709.0
  - 1219.0
  - 2024.0
  width_px: 204
  height_px: 263
- file: figures/fig-p028-05.png
  page: 28
  bbox:
  - 1635.0
  - 2025.0
  - 1879.0
  - 2337.0
  width_px: 204
  height_px: 260
source_pdf: oiml_bulletin_apr_2008.pdf
series_continuation: false
---

Abstract
This paper describes an approach to the validation of
the guidance document WELMEC 7.2 “Software Guide
(Measuring Instruments Directive 2004/22/EC)”. The
aim of the Guide, which was developed in the EUfunded project “MID-SOFTWARE”, is to support a
harmonized implementation of the MID with regard to
software in measuring instruments.
Although the Guide is relatively comprehensive, a
residual uncertainty among national metrological
institutes and manufacturers is still present and
concerns the uniform implementation of the Guide.
A comparative examination of measuring instrument
software appeared as being the most appropriate way to
resolve these concerns.
Six European national metrology institutes
volunteered to participate in the experiment. Remarkable
results were achieved, both with respect to improvements in the Guide and also with respect to general
experience. The results proved the suitability of the
Guide for its intended purpose. In addition, the
experiment provided valuable knowledge about the
prerequisites and necessary procedures to perform such
types of comparisons. The approach proved to be
basically suitable for application in other similar fields.
The experiment was restricted as regards the
coverage of requirements of the Guide. In particular,
more complex IT configurations were not included. It is
considered as extremely beneficial to repeat such
comparative tests with other measuring instruments in
order to increase the validation coverage of the Guide.
1 Introduction
Being aware of the importance of software in measuring
instruments, the legal metrology community has
developed several software-related guidance documents
in the past years ([1]). One particular project, funded by
the European Commission, aimed at supporting the
implementation of the Measuring Instruments Directive
(MID) [2] in the field of software. This project had
already been launched during the final phase of the
harmonization of the MID once the technical requirements had become stable. It was part of the 5th
Framework Program and ran under the name “MIDSoftware” from 2002 through 20041. The outcome was a
software Guide for measuring instruments, adopted in
2005 as WELMEC Guide 7.2 ([3], [4]).
Since the software-related requirements of the MID
are very general, refinements are necessary to sufficiently support software tests. In addition, validation
guidance is necessary since the conformity assessment
of measuring instruments is generally supposed to be
performed by metrologists who are not software testing
experts. This guidance must be coherent with the
refined requirements. WELMEC Guide 7.2 is the result
of the endeavor to fulfill these aims.
The validation of software with respect to the
developed requirements remains a demanding task due
to the absence of straightforward defined procedures,
i.e. of dedicated technical standards for metrological
software. This becomes especially evident when
comparing this area with other technical testing fields
with available dedicated standards, such as for example
electrical safety, electromagnetic immunity and
chemical analysis.
Although WELMEC Guide 7.2 provides much
assistance, it still leaves a certain degree of freedom for
testers. The freedom consists in the selection of test
methods and strategies to be applied, but also in the
application of the requirements to new technical
solutions. Consequently, there is a latent danger of
different interpretations by different software testers;
this could lead to different test results and finally to
different conclusions on the conformity of the same unit
under test.
This concern arose among participants in the MIDSoftware project at the outset during the preparation of
the Guide. The idea arose in the WELMEC Working
Group “Software” to apply the principle of intercomparison to remove uncertainty about the interpretation
from the new Guide. This principle is well known in
metrology, but has never before been applied to software. The implementation of the MID was the ideal
opportunity for its realization. The main uncertainty
which had to be resolved was the concern that
WELMEC Guide 7.2 could not be sufficiently clear and
straightforward to ensure that testers from different
laboratories would come to the same results when
SOFTWARE
Experience gained from
a comparative examination
of measuring instrument
software
TANASKO TASIC´, DIETER RICHTER, ULRICH GROTTKER,
PAUL KOK, CHRISTOPH RAHM
23
evolutions
OIML BULLETIN V OLUME XLIX • N UMBER 2 • A PRIL 2008
1 contract G7RT-CT-2001-05064

24
evolutions
OIML BULLETIN V OLUME XLIX • N UMBER 2 • A PRIL 2008
 built-for-purpose measuring instruments with
embedded IT components and dedicated application
software (called type P instruments); and
 measuring instruments using a universal computer
and software running on it (called type U instruments).
Each type of measuring instrument can be assigned
to exactly one basic configuration, the basic rule being
that any instrument that cannot be unambiguously
classified as a type P instrument is a type U instrument.
The following extended IT configurations have been
introduced:
 long-term storage of measurement data (called
extension L);
 transmission of measurement data (called extension T);
 software download (called extension D);
 software separation (called extension S).
Each set of these requirements is only applicable if
the corresponding function exists.
Furthermore, risk classes have been introduced. All
requirements are differentiated according to risk
classes. This means that before a measuring instrument
can be assessed, the applicable risk class must be chosen
so that the appropriate requirement blocks can be
selected. Risk of software in legal metrology is influenced by three factors:
 risk that the software and the measurement data are
accidentally changed or tampered with;
 risk that individual instruments are not in conformity
with the instrument type approved;
 risk that examinations at type approval are not
exhaustive enough to reasonably reduce the probability of deviations from requirements.
Based on this assessment, risk classes are defined by
the combination of risk levels introduced for the
relevant aspects: software protection, software
conformity and software examination. For more details
refer to [3].
The definitions in WELMEC Guide 7.2 are organized
as a structured set of requirement blocks (see Figure 1).
The overall structure follows the classification of
measuring instruments into basic configurations and
the use of IT configurations as described above. These
sets of requirement blocks are complemented by
instrument-specific requirements, which cannot be
considered as being isolated from the instrument-independent parts. They are restricted to specific aspects of
measuring instruments.
The use of the Guide is supported by a recommended
procedure, comprising the following steps:
 Step 1: Selection of the basic configuration (P or U);
examining the same software. In other words, a sort of
degree of equivalence of software examination results
was sought. And it was a challenge to produce results by
the time the MID came into force on October 30, 2006.
Laboratories from six European national metrology
institutes represented in WELMEC Working Group 7
took part in the intercomparison experiment2. The
software of an electrical energy meter was selected as
the unit under test. The software, together with the
meter itself and the documentation, were provided by
Landis+Gyr from Switzerland. The experiment was
coordinated by the Metrology Institute of the Republic
of Slovenia (MIRS).
2 WELMEC Guide 7.2
The intention of WELMEC Guide 7.2 is to remove
uncertainty over the interpretation of software
requirements laid down in the MID and to establish
mutual confidence in the results of software examination and testing. The Guide has been harmonized among
the 16 participating organizations from 13 countries,
and beyond.
The Guide developed provides support to all those
concerned with the application of the MID. It addresses
both manufacturers of measuring instruments and
third-party examiners. The Guide is purely advisory and
does not itself impose any restrictions or additional
technical requirements beyond those contained in the
MID. Alternative approaches may be acceptable, but the
guidance provided in this document represents the best
practice to be followed. Although the Guide is oriented
towards instruments included in the regulations of the
MID, the results are of a general nature and may be
applied beyond.
The main content of the Guide consists of specific
software requirements based on the general requirements as given in Annex I of the MID. Furthermore,
recommendations are given to carry out validations of
the software.
The overall structure of the requirements follows the
classification into configurations of measuring instruments. There are so-called basic configurations and
extended IT configurations. The basic configurations
are divided into two classes:
2 Performers of the examination were Aleksander Premusˇ (MIRS,
Slovenia), Wolfgang Waldmann (BEV, Austria), Petr Klapetek
(CMI, Czech Republic), Jan Konijnenburg, Marcel Cloo and
Henri Schouten (NMi, The Netherlands),
Kazimierz Karnaszewski (GUM, Poland) and Heike Wippich
and Ulrich Grottker (PTB, Germany).

25
evolutions
OIML BULLETIN V OLUME XLIX • N UMBER 2 • A PRIL 2008
Declaration.pdf;
 H 71 0200 0268 en - ZMD100AR - User Manual.pdf;
 H 71 0200 0270 en - ZMD100AR - Functional
Description.pdf;
 H 71 0200 0405 en - ZMD100AR - Software
Description.pdf;
 H 71 0200 0406 en - ZMD100 AR - Parameter List.xls.
A test plan was drawn up according to WELMEC
Guide 7.2 with some help from ISO/IEC GUIDE 43-
1:1997 [6].
3.2 Execution of the comparison
The comparison was carried out in the following steps:
1 Preparation of instructions for all participants by the
coordinator;
2 Simultaneous distribution of the EUT packages;
3 Parallel and independent execution of the test by the
participants;
4 Provision of a test report by all participants to the
coordinator;
5 Preparation of the test reports by the coordinator (e.g.
anonymization of reports) for a comparative evaluation;
6 Evaluation of the test reports by an appointed group
consisting of Christoph Rahm (Landis+Gyr), Paul
Kok (NMi), Dieter Richter, (PTB) and Tanasko Tasic´
and Roman Flegar (MIRS).
The main objective of the comparison was the
validation of the applicability of Guide 7.2, in this
particular case for the conformity assessment of the
MID MI-003 instruments according to module B. It was
not the aim to assess the capabilities of participating
laboratories. The focus was the understandability and
applicability of the Guide.
To meet the aim, each participant had to:
 Step 2: Selection of applicable IT configurations
(extensions L, T, S and D);
 Step 3: Selection of instrument specific requirements
(extension I);
 Step 4: Selection of the applicable risk class.
In addition to this procedure, checklists are
introduced to further support the work with the Guide.
Checklists are a means to ensure that all the requirements within a chapter have been covered by the manufacturer or third party examiner.
To support the validation of requirements by
independent test authorities, validation recommendations have been developed and associated with the
requirements. These recommendations are differentiated according to the risk classes. Furthermore, a set of
test methods for the validation has been compiled; this
compilation is not part of the requirement guide but an
additional supporting means [5].
3 The comparison
3.1 Preparation of the comparison
The equipment under test (EUT) was a static
Landis+Gyr electrical energy meter with communication interfaces and without download possibility. The
assumed risk class was “C”. The EUT documentation
was in English and one copy of the EUT package was
sent to each participant in the comparison, giving the
possibility for all the participants to perform the work
simultaneously. Each EUT package contained:
 one Landis+Gyr ZMD120AR meter;
 Landis+Gyr MAP110 service software for PC together
with the necessary user manual and user authentication data;
 H 71 0015 0029 en - ZMD100AR - MID Software
Figure 1 Modular structure of WELMEC Guide 7.2

![](../figures/fig-p026-01.png)

26
evolutions
OIML BULLETIN V OLUME XLIX • N UMBER 2 • A PRIL 2008
3 A need was revealed for a more precise definition of
the user and the communication interfaces.
4 The need for an unambiguous interpretation of the
requirement P2 “SW identification for verification
and inspection purposes has to be easily shown” was
stated.
5 It occasionally happened that the acceptable solutions
proposed in the Guide were understood as being
mandatory requirements, whereas in fact they are just
proposals for acceptable solutions. The conclusion is
to clearly differentiate in the Guide between requirements and acceptable solutions wherever appropriate.
An example is the proposal to use the checksum of the
software for the identification. It is not required to use
the checksum as an identifier. Different types of
identifiers are allowed.
6 An inconsistency was found among the requirements
for long term storage of measurement data
concerning the required warning from overwriting
data. This warning is indeed not necessary if valid
data are protected from overwriting by technical
means.
7 A specific observation concerned an instrumentspecific requirement. Clarification is necessary to
establish what is considered as acceptable behavior in
the case of a watchdog event.
4 Conclusions
Comparative measurement or testing of the same
artefact among different laboratories is an established
practice in many areas, including intercomparisons at
the highest level of measurement (key comparisons) and
so-called proficiency testing, which may even be
understood as the comparison and ranking of the
laboratories’ measurement capabilities.
Comparative software examination was never before
carried out, at least in the area of metrological software.
No systematic knowledge of how to set up and organize
such types of comparisons was available. Therefore, the
approach of comparative testing was an experiment
with the focus on the validation of the guidance
document, but not on the capabilities of the participating laboratories.
The harmonization aim that shall be supported by
WELMEC Guide 7.2 in the software area is finally met if
the Guide is understandable, unambiguous and consistent. Furthermore, freedom shall be left for technological developments within the boundaries of the
requirements given in the MID. The comparative
examination of the software proved to be an appropriate
way of validating these standards.
The comparative examinations performed were
restricted to a certain type of instruments and only
 identify the applicable requirements from WELMEC
Guide 7.2 by himself;
 develop a test plan;
 carry out the validation close to the validation
guidance given in Guide 7.2;
 select the appropriate test methods and strategies by
himself;
 perform the test as decided;
 write a test report following the pattern in Guide 7.2
and including results and additional information as
the test plan developed, an evaluation of the applicability of Guide 7.2 parts used and other comments
relating to the work performed.
In the case of detecting a deviation from requirements or a failure, participants were required to record
the detection, not to replace the EUT or parts of it and
to continue testing.
3.3 Results
As regards the execution of the comparison, the
evaluation group found:
1 The EUT packages prepared by Landis+Gyr were
complete and enabled an immediate start to the tests.
2 The documentation submitted was complete. In
particular, the document “MID – Software declaration
ZMD100AR”, which explains where answers to
particular requirements are described, was considered as very helpful, and saved a significant
amount of time. It is recommended to have a corresponding document in all type approval applications.
3 The template of the test report in Guide 7.2 is
adequate. All participants used the template for their
reports.
The following observations with respect to Guide 7.2
were made:
1 The applicability of the long-time storage extension of
the guide (part “L”) to electricity meters was
reconsidered. The conclusion was that it is necessary
to apply this part to electricity meters.
2 At first glance it appeared that there were significant
discrepancies in the validation outcomes for requirements P3 (Influence via user interface), P4 (Influence
via communication interface) and P7 (Parameter
protection). It turned out that different results were
caused by a different understanding of the legal
relevance of the particular parameters. As the result,
it was concluded that a classification of the
parameters with respect to their legal relevance
should be part of the type documentation. However,
this is beyond the scope of WELMEC Guide 7.2.

27
evolutions
OIML BULLETIN V OLUME XLIX • N UMBER 2 • A PRIL 2008
[4] Dieter Richter, Ulrich Grottker, Daryosh Talebi, Roman
Schwartz: The new European software guide for legal
metrology: Basic principles, Computer, Standards &
Interfaces, 28,3, 270-276, 2006.
[5] Jan Jacobson, Bengt Johansen: Methods for validation
and testing of software, Report of the EU funded project
“MID-Software”, download from
http://www.welmecwg7.ptb.de/Guides/MID-SW-ReportValidation_Testing.pdf, 2004
[6] ISO/IEC GUIDE 43-1,2: Proficiency testing by
interlaboratory comparisons, 1997.
Author details
Tanasko Tasic´, METREL d.d.3, Slovenia:
Head of the Testing Laboratory for Measuring and
Regulation Equipment (tanasko.tasic@metrel.si)
Dieter Richter, PTB, Germany:
Head of the Department for Metrological
Information Technology
(dieter.richter@ptb.de)
Ulrich Grottker, PTB, Germany:
Head of the Working Group for IT in Legal Metrology
(ulrich.grottker@ptb.de)
Paul Kok, NMi, The Netherlands:
Senior Scientist in the Field of Electronics
with special expertise in weighing and
traffic measuring instruments
(pkok@nmi.nl)
Christoph Rahm, Landys+Gyr, Switzerland:
Head of Application Technology Department
(christoph.rahm@landisgyr.com)
covered a small portion of the Guide. The restriction
applies both to the set of requirements and to the risk
classes. In particular, more complex IT configurations
were not included. It is considered as extremely
beneficial to repeat such comparative tests with other
measuring instruments in order to increase the coverage
of the Guide. In practice, a comparison of software tests
is hardly possible since there is no identical software
tested by different notified bodies.
Some findings were revealed by the comparison;
these findings have led to improvements that were
incorporated in the latest revision of the Guide.
Besides the special benefit for the intended purpose,
this method of validation by comparative examination
was found to be a very useful procedure for some basic
aspects:
 at first, this method of validation is particularly useful
for newly developed guides;
 one can determine something like a degree of
application equivalence of an implemented guide;
 the third aspect is that comparative tests may be
useful for maintaining a once achieved degree of
application equivalence along with new technological
developments.
The comparative examination of software has one
significant advantage compared to other comparative
examinations: there is no need for a unit under test to be
transported from place to place. Certainly, each participant needs to have one sample instrument with
embedded software, but the unit under test is the
software so it is permitted to use copies of the instrument without impairing the test results. Consequently,
all the participating laboratories may perform the work
simultaneously and the duration of the comparison is
significantly shorter than, for example, key comparisons. Well prepared documentation is essential for the
quality of the examination and particularly for the
comparison.
References
[1] Tanasko Tasic, Ulrich Grottker: An overview of guidance
documents for software in metrological applications,
Computer, Standards & Interfaces, 28,3, 256-269, 2006.
[2] Directive 2004/22/EC of the European Parliament and of
the Council of 31 March 2004 on Measuring Instruments
(“The Measuring Instruments Directive”), available for
download from http://eurlex.europa.eu/LexUriServ/site/en/oj/2004/l_135/l_13520040
430 en00010080.pdf, 2004.
[3] WELMEC Guide 7.2: Software Guide (Measuring
Instruments Directive 2004/22/EC), available for
download at www.welmec.org.
3 The work described in this article was performed during the
author’s employment in the Metrology Institute of the Republic
of Slovenia (MIRS)

![](../figures/fig-p028-01.png)

![](../figures/fig-p028-02.png)

![](../figures/fig-p028-03.png)

![](../figures/fig-p028-04.png)

![](../figures/fig-p028-05.png)
