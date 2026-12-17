---
pubid: OIML Bulletin 2006-02-16
issue: 2006/02
seq: 16
title: Uncertainty in type approval and verification - H. Morinaka
authors: []
lang: en
kind: article
era: digital-pdf
figures:
- file: figures/fig-p028-01.png
  page: 28
  bbox:
  - 535.0
  - 275.0
  - 1532.0
  - 920.0
  width_px: 1246
  height_px: 806
  extraction_method: scan_native_render
  pixel_width: 1246
  pixel_height: 806
  effective_dpi: 300.0
  source_pixel_width: 1246
  source_pixel_height: 806
  source_dpi: 300.0
- file: figures/fig-p029-01.png
  page: 29
  bbox:
  - 169.0
  - 383.0
  - 1675.0
  - 2135.0
  width_px: 1883
  height_px: 2190
  extraction_method: scan_native_render
  pixel_width: 1883
  pixel_height: 2190
  effective_dpi: 300.0
  source_pixel_width: 1882
  source_pixel_height: 2190
  source_dpi: 300.0
source_pdf: oiml_bulletin_apr_2006.pdf
series_continuation: false
---

26
12th Metrology Congress
OIML BULLETIN V OLUME XLVII • N UMBER 2 • A PRIL 2006
- Storage of data, transmission via communication
systems,
- Compatibility of operating systems and hardware, and
portability,
- Conformity of production devices with the approved
type, and
- Maintenance and re-configuration.
As an example, the specific requirement for software
update is explained in more detail. Taking into consideration manufacturers’ need to update the software in
their instruments, special attention was paid to updating
the legally relevant parts of the instrument software. The
Document provides for such updating only with
approved versions of legally relevant software. The
software to be updated can be loaded locally (i.e. directly
on the measuring device) or remotely via a network. Two
ways to handle the update process are suggested: the
first (verified update) is obligatorily followed by legal
verification of the measuring instrument. After updating
of the legally relevant software of a measuring instrument (exchange with another approved version or reinstallation) it is necessary to perform a verification of
the instrument and renew the securing means (if not
otherwise stated in the approval certificate). The second
way (traced update) does not require verification of the
measuring instrument, but requires recording the event
in the measuring instrument’s audit trail. The procedure
of a traced update comprises several steps: loading,
integrity checking, checking of the origin (authentication), installation, logging and activation. The update
procedure is presented in Figure 2.
Type approval
Test procedures in the framework of the type approval
(e.g. those described in Document D 11) are based on
well-defined test setups and test conditions and can rely
on precise comparative measurements. “Testing” and
“validating” software means something different. The
accuracy or correctness of software in general cannot be
measured in a metrological sense though there are
standards how to “measure” software quality. The
procedures described in the draft Document take into
consideration both the needs in legal metrology and
well-known validation and test methods in software
engineering not having the same goal, for example the
software developer who is searching for errors and
optimizing performance. For each software requirement
an individual adaptation of suitable validation
procedures is proposed in the Document. The effort for
the procedure should reflect the importance of the
requirement in terms of accuracy, reliability and
protection against corruption.
In the continuation of the work, existing software
requirements and validation guidance documents were
analyzed. The first group of documents formed metrology software-related documents (WELMEC, FDA, and
Canadian specifications). The aim of this analysis was to
make the most use of existing knowledge in this area.
Another group gave consideration to OIML Recommendations issued after 1990. The objectives of this
analysis were to extract existing requirements for
software in legal metrology instruments and to avoid the
introduction of possible contradictory requirements in
the newly developed Document.
After compiling all the necessary input data, the
drafting of the skeleton and contents began in several
iterations.
Document content
The Document consists of an introduction, an explanation of the scope and field of application, terminology
(general, software, validation and verification terminology), instructions for use of the Document in drafting
OIML Recommendations, software requirements
(general and specific), type approval guidance (documentation, general requirements, definitions of the
validation plan, validation methods, equipment under
test), verification, assessment of severity (risk) levels,
assessment of software processes and seven annexes.
The requirements are additionally clarified by means of
a description of practical examples.
Below, only the most noteworthy and specific issues
are explained.
Requirements
In the draft Document two sets of software requirements
are defined. The first set comprises general requirements that are in principle applicable to all kinds of
software-controlled instruments. The second set deals
with more complex instruments and measuring systems.
The general software requirements address:
- Identification of software,
- Correctness of algorithms and functions,
- Protection of software from accidental or intentional
misuse, and
- Support of hardware features (diagnostics).
Requirements specific for complex configurations of
measuring instruments address:
- Specifying and separating relevant parts and specifying interfaces of parts,
- Shared indications,

27
12th Metrology Congress
OIML BULLETIN V OLUME XLVII • N UMBER 2 • A PRIL 2006
The idea of the Document is to provide the TCs
responsible for elaborating Recommendations with a set
of methods from which they can select the appropriate
ones according to the severity level of the respective kind
of measuring instrument and area of application. The
following validation methods are proposed:
- Analysis of documentation and specification/
validation of the design,
- Validation by functional testing of the metrological
functions,
- Validation by functional testing of the software
functions,
- Dataflow analysis,
- Code inspection and walk through, and
- Software module testing.
The first three validation methods proposed above
are based on the documentation of the software and do
not presuppose deep IT knowledge. Dataflow analysis,
code inspection and walk through require some
programming experience on the part of the examiner,
however, no expensive software tools are necessary as
prerequisites. Only the last one, software module testing
requires both higher expertise and software testing
tools. To perform the latter three methods the source
code of the measuring instrument’s software is needed.
The selection of the validation method depends on
several factors which are described in chapter 8
“Assessment of severity (risk) levels”, e.g. the foreseen
on-site environment in which the measuring instrument
will be used, the consequences of the measurement
results for human or animal health, or the financial
consequences and legal implications of the measurement result.
Verification
For legal verification of the instrument it is proposed to
identify the software, check the validity of adjustment
and check the conformity with the approved type.
Table 1 Important issues and their priorities

28
12th Metrology Congress
OIML BULLETIN V OLUME XLVII • N UMBER 2 • A PRIL 2006
References
[1] Group of authors, Draft OIML Document:
General Requirements for Software Controlled
Measuring Instruments, 1 WD as of January 2006
[2] Group of authors, Proceedings of the International
Workshop on Future Aspects of Software and IT
in Legal Metrology (FASIT), September 2003,
Ljubljana, Slovenia
[3] Myers G. J.: The Art of Software Testing,
John Wiley & Sons, Inc., 1979 and 2004
Author contact details:
Tanasko Tasic´ (tanasko.tasic@gov.si)
Metrology Institute of the Republic of Slovenia (MIRS),
Grudnovo nabrezˇje 17, 1000 Ljubljana, Slovenia
Ulrich Grottker (ulrich.grottker@ptb.de)
Physikalisch-Technische Bundesanstalt (PTB),
Bundesalee 100, D-38116 Braunschweig, Germany
Samuel Just (samuel.just@oiml.org)*
Laboratoire National d’Essais (LNE),
1 rue Gaston Boissier, 75724 Paris Cedex 15, France
* BIML Note: Samuel Just was employed at the LNE at the time
of writing this article and took up employment at the BIML on
1 March 2006
Annexes
In Annex C there is a sample test report, and Annex D
contains a check list for the examination process.
Annexes F and G give cross-references with Canadian
specifications and the MID-Software Guide.
Conclusion
The poll of the members’ needs for software
requirements showed the importance of a software
Document in the OIML Recommendation system. The
draft Document takes into account that the extent of
legally regulated measuring instruments varies very
much from country to country. The existing experiences
and knowledge were taken into consideration to a great
extent. Responses to a pre-draft endorsed the proposed
structure and contents of the future Document in
general.
The First Working Draft (1 WD) of the document was
distributed to P-and O-members and to liaison
organizations on January 30, 2006. The Secretariat of
TC 5/SC 2 encourages its members and all those
concerned to comment on this draft, at the latest by May
31, 2006. K
Figure 1 Sources of data for the MID-SW draft Guide

![](../figures/fig-p028-01.png)

29
12th Metrology Congress
OIML BULLETIN V OLUME XLVII • N UMBER 2 • A PRIL 2006
Figure 2 Flowchart of the update procedure
Notes to Figure2:
1) In the case of a Traced update, updating is separated into two steps: “loading” and “installing/activating”. This implies that the
software is temporarily stored after loading without being activated because it must be possible to discard the loaded software
and revert back to the old version, if the checks fail.
2) In the case of a Verified update, the software may also be loaded and temporarily stored before installation but depending on the
technical solution, loading and installation may also be accomplished in one step.
3) Here only failing of the verification because of the software update is considered. Failing because of other reasons doesn’t require
re-loading and re-installing of the software, symbolised by the NO-branch.

![](../figures/fig-p029-01.png)
