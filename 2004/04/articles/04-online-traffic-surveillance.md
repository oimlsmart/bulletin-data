---
pubid: OIML Bulletin 2004-04-04
issue: 2004/04
seq: 4
title: Online traffic surveillance
authors:
- Walter Fasel
lang: en
section: evolutions
kind: article
era: digital-pdf
pages:
  from: 17
  to: 21
pdf_pages:
  from: 18
  to: 22
figures:
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 973.0
  - 1774.0
  - 1880.0
  - 2418.0
  width_px: 756
  height_px: 537
- file: figures/fig-p019-01.png
  page: 19
  bbox:
  - 102.0
  - 280.0
  - 1010.0
  - 918.0
  width_px: 757
  height_px: 532
- file: figures/fig-p019-02.png
  page: 19
  bbox:
  - 372.0
  - 1715.0
  - 1704.0
  - 2401.0
  width_px: 1110
  height_px: 572
- file: figures/fig-p020-01.png
  page: 20
  bbox:
  - 239.0
  - 283.0
  - 1654.0
  - 777.0
  width_px: 1179
  height_px: 412
- file: figures/fig-p020-02.png
  page: 20
  bbox:
  - 797.0
  - 1701.0
  - 1879.0
  - 2472.0
  width_px: 902
  height_px: 643
- file: figures/fig-p022-01.png
  page: 22
  bbox:
  - 1075.0
  - 2161.0
  - 1631.0
  - 2500.0
  width_px: 463
  height_px: 282
source_pdf: oiml_bulletin_oct_2004.pdf
series_continuation: false
---

Abstract
Today, pictures of road traffic violation are recorded on
site onto film or video together with the corresponding
measurement data. Future surveillance systems will
digitalize these pictures and transmit them together with
the measurement data to an evaluation center. How safe
are these systems? Is it possible to manipulate the data? In
order to ensure the reliable transmission of legally binding
measurement values, attention has to be paid to the
criteria illustrated in the report.
This article was originally published in [1] and has
since been revised and translated.
1 Introduction: Digital cameras
in road traffic
With today’s traffic surveillance, measurement readings
and documentary photographs are generally recorded
and stored on site by the police or by a measuring
system. The data is usually stored on film or disk and
can serve at a later date as evidence for prosecution.
This data is reliable and therefore also legally binding
because the capture, storage and safeguarding all occur
only within the “protected” area of the police. The
measurement value initially produced, visualized and
stored (in whatever form) is regarded as original.
However, each subsequent processing and even the
transmitting of this measurement constitute a copy.
The introduction of digital cameras in the field of
road traffic, the possibility to digitalize analogue
recorded measurements and to transmit both picture
and measurements together as one record to an evaluation center, places new demands on such measuring
systems in ensuring the reliability of the measurements
made [2]. The recording of the measurement values and
the visualization of the binding measurements are now
performed in separate locations.
Measuring systems of this type comprise sensors,
data transmission equipment and a computer for the
evaluation. The combination of the various measurement data (speed) and parameters (speed limits, time of
day) into one integral record, and the transmitting and
evaluation require new assessment criteria; hence the
approval and verification processes (see Fig. 1) must be
evaluated individually and defined correspondingly [3].
The present report deals with the problematic nature
of establishing and transmitting measurement values in
the field of road traffic. Several of the criteria described,
however, are also applicable in other areas [4].
2 Criteria for the capturing and
processing of data
If the binding data is stored on film or video, one can be
confident that these measurements are unaltered on the
original film or tape. This confidence is based on
experience, is not founded on the technical characteristics of the documentation and does not yet exist in the
new electronic form of documentation of measurements
and visual data. The general public still regards this
technology with skepticism, due to reports of data
manipulation.
In Switzerland, the aim of METAS is to dispel this
doubt by using transparent technical procedures. This
calls for the procedures employed to be comprehensible
at all times for those involved, including the law courts.
The criteria below illustrate how digitally transmitted
measurements can be secured.
ROAD SAFETY
Online traffic surveillance
WALTER FASEL
Head of Traffic Laboratory
METAS, Switzerland
17
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
Fig. 1 Speed measuring instruments are compared with the METAS reference
installation under realistic traffic conditions (Photo: METAS)

![](../figures/fig-p018-01.png)

18
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
photo (see Fig. 2). Two photographs, which are taken
consecutively at a pre-determined interval of time, also
unequivocally verify the speed at which the vehicle was
moving at the time of the offence.
However, if measurement values (speed) are
provisionally stored digitally and combined with timerelated data such as speed limits, the time of day, and
digital photographic recordings of the traffic situation
stemming from different systems and possibly also from
different origins, the case becomes considerably more
complex. In cases of traffic light violation, it is a matter
of combining this causally related data electronically
and transmitting it to an evaluation center [3].
A typical example of this is the documentation of a
speeding violation within variable speed limits that are
regulated by a traffic control system: the measuring
instrument which registers the vehicle’s speed must, at
all times, receive information on the correct authorized
speed limits, transmitted to it by the traffic control
system. This value is stored in the system in digital form.
Parallel to this, a digital camera records the traffic
situation. These three occurrences - speed of the vehicle,
imposed speed limit and traffic situation - belong
together time wise and are to be verified in a case of
traffic violation (see Fig. 3).
The correct incorporation of different measurements, data and photographic documentation from
various locations to form one record can be solved
technically, yet it is a costly and complex operation to
demonstrate this and make it comprehensible to those
involved. An initial attempt is to provide each measurement with a fixed time stamp at the time of registration.
The superimposition in of a clock and the authorized
speed limit is a confidence-building measure.
2.1 Secure classification of measurement readings
With traffic surveillance, the traffic situation at the time
of the violation and the relevant measurement values are
causally inter-connected. They therefore have to be
documented together in order to be credible. If
measurements are recorded in an analogue format, then
they immediately have to be recorded on film or video;
this guarantees that the measurement readings do really
belong to the photographic or video recording.
When simultaneously monitoring a vehicle jumping
a red traffic light and the speed of the vehicle, the
current status of the traffic light is superimposed on the
Figure 2 Red light and speed surveillance with on site double image
on wet film (Photo: METAS)
Figure 3 Scheme showing the principle of a traffic surveillance system with a variable speed limit controlled
by a traffic regulation system. The measurement values are transmitted to a center for evaluation,
where they are stored (Illustration: METAS)

![](../figures/fig-p019-01.png)

![](../figures/fig-p019-02.png)

19
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
2.3 Intactness/integrity
Data records must be protected against unidentifiable
alteration along the path of transmission. In order to
ensure this, so-called digital signatures are employed.
The digital signature of a data record is a “fingerprint”
of the data that includes the sender’s private key. The
recipient examines the intactness of the data record by
de-coding the enclosed “fingerprint” using the sender’s
public key, and comparing this with the new
“fingerprint” created on arrival of the data record (see
Fig. 4).
2.2 Data compression/data format
Once a traffic violation has occurred and the data record
is complete, it can then be transmitted to another
location for evaluation, though if the data record
includes high-resolution photographs, this results in
large quantities of data, which can cause capacity
problems during digital transmission. A solution to this
problem lies in the compression of the data.
There is no danger of losing data with loss-free
compression methods. These processes are, however,
inefficient for digitally recorded photographs. For this
reason, irreversible compression
processes are generally applied, which
results in parts of the data record being
irreversibly lost during compression.
The authorized compression level for
metrological applications, which still
guarantees reliable data, cannot be
established generally but can only be
empirically determined, due to the
different varying compression algorithms used [5].
A further aspect of digital data
reports is the data format. Should
publicly accessible or proprietary data
formats be used? Proprietary formats
increase protection against unauthorized access, although it is
essential here that the manufacturer’s
software is also stored. As digital data
can be modified at any time with the aid
of a trivial editor, the integrity of the
data is not increased by proprietary
formats. Figure 5 The padlock blended into the picture reveals the data integrity (Photo: METAS)
Figure 4 Functioning of the digital signature: the scheme on the left illustrates the creation of the digital signature,
and the one on the right the verification after transmission (Illustration: METAS)
Above: Data integrity is intact: the data record is complete
and was not altered during transmission
Below: Data integrity is no longer guaranteed: individual
data or even the entire data record may have been
manipulated

![](../figures/fig-p020-01.png)

![](../figures/fig-p020-02.png)

20
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
2.6 Access protection/remote maintenance
This criterion is of importance to maintenance and
verification. The protection of the autonomous,
decentralized measuring installation is endangered not
only physically, but also by electronic access. It can also
be assumed that the data records are stored at least
temporarily on site. In the past, there was a risk of
destruction or theft of autonomous measurement
systems; in such cases, no reporting of drivers was
possible since the film was no longer available.
However, if the measurements are registered
digitally and transmitted to a center to be evaluated, it is
possible to manipulate this data flow, either consciously
or unconsciously. A hacker might gain access to the
system on site, or an unintentional error (possibly unobserved) may be committed during remote maintenance of the software by the manufacturer, which
could after a certain period of time lead to false
reporting. It could, under circumstances, even be indiscernible to the prosecuting authorities that such data
records can no longer be considered as valid evidence
[3].
The measuring equipment on site must be protected
in such a way that prevents unauthorized persons from
gaining access to the functional components, without
the use of force. Each kind of access to these systems is
to be documented in a log file. Due to the innovation of
the system and the lack of confidence in measurements
registered using this method, METAS has decided that
no remote maintenance work is to be performed. Access
authorization on the administration level is only
possible via the terminal on site.
With these systems, only data transfer is possible
using the data transmission path, and no programming.
According to Swiss instructions, both maintenance work
on hardware components and the replacement of
software require a new verification to be performed.
Verified measurement systems of this type are to be
sealed on site.
In order to guarantee the long-term security of such
measurement systems on initial verification, the
contents of the files relevant to the awarding of access
rights, the most important code data of the system and
the test evaluations are registered and deposited at
METAS. This master data serves as reference values for
regular subsequent verifications, and helps - together
with the contents of the log file recordings - to determine
if and when access offences have taken place.
2.7 Secure storage of legally-binding data records
Data records are to remain available until conclusion of
the legal proceedings. In order to protect the integrity of
Although a digital signature cannot prevent
manipulation of the data record, it enables the recipient
to ascertain without doubt whether the transmitted data
is intact or not. The digital signature guarantees the
integrity of a data record. Furthermore, it is impossible
for the recipient to alter the contents of the data record
unidentifiably at a later date.
The two keys (private and public) are created
individually in each separate camera. The private key
remains in the camera, and only the public key is transmitted to the place of evaluation. Each measurement
system has only one pair of keys. The digital signature
enables both the person in the evaluation center and the
prosecuting authorities to confirm that the data
integrity is guaranteed (see Fig. 5).
2.4 Authenticity
Authenticity is an important factor of data transmission.
Authenticity means assured identity, assured origin or
assured genuineness of data. In data transmission,
authenticity is guaranteed by certification of the digital
signature. Such a signature is provided with a key certificate emanating from a certification body.
When establishing measurements, the authenticity is
provided by the on site photographic documentation of
the situation details; it is visible to those involved. The
person in the evaluation center can therefore unmistakably locate where the data was registered, although
electronic access to the sender’s private key is not
permitted.
2.5 Confidentiality or data coding
Data records should not be readable by unauthorized
persons. Data protection is, in terms of confidentiality,
not an essential element for the approval authorities,
although if (due to an unprotected data transmission
path) there is a danger that information may be gained
that may stimulate manipulation of the data record,
then coding in accordance with a technically recognized
and equivalent process is necessary.
From a technical standpoint, symmetrical or
asymmetrical coding or even hybrid forms may be
chosen. Which coding algorithms one decides upon
depends on the size of the data record that is to be
processed, and on the level of security of the transmission path which is to be protected. Data protection
regulations are effective for procedures in road traffic
surveillance.

21
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 4 • O CTOBER 2004
ventional measuring systems: the new systems with on
site measuring facilities, digital transmission and
evaluation, are to be regarded and examined as a single
unit. This is essential in order to guarantee that they can
function reliably both autonomously and for the
required number of years, 24 hours a day. In the future,
a driver involved in a case of traffic violation should still
be confident that a report filed against him is correct
and that, in case of doubt, the facts of the case can be
reconstructed. K
References
[1] Fasel, W. (2002): Verkehrsüberwachung online.
metINFO Vol. 9, No. 3, pp. 13–16.
[2] Kochsiek, M. (2003): Wie entwickelt sich das
gesetzliche Messwesen international?, wdm wägen
dosieren mischen Vol. 34, No. 3, pp. 19–21.
[3] Richter, D. (2002): Software in der Metrologie –
Chancen und Risiken, PTB-Mitteilungen Vol. 112,
No. 2, pp. 99–113.
[4] Grottker, U. and Roman Schwartz (2003): Software
in Legal Metrology, OIML Bulletin Vol. 44, No. 2, pp.
24–31.
[5] Systeme für die automatische Verkehrskontrolle mit
digitaler Bildtechnik; Studie im Auftrtag des
Bundesamts für Strassen ASTRA, erarbeitet durch
Rapp Ingenieure + Planer, September 2002.
these data records, they are to be stored together with
the relevant public key. In cases of proprietary formats,
the relevant software is also to be stored. This can lead
to a considerable amount of work for the evaluation
center.
Work will also increase for legal experts as, unlike
previously, not only the relevant film is to be examined,
but additional details have to be considered and must be
available, such as the public key and usually also the
processing software with the access license and
password. These disadvantages are considerably compensated for by the elimination of film changing, by the
simplified automation of data evaluation and by the
opportunity to automatically identify number plates.
This facilitates the correct location of the corresponding
vehicle owner.
The integrity of the data records plays a subordinate
role, and more common archive formats may be
employed without difficulty.
3 Promoting confidence in
data transmission
In future, there is to be an increased application of
measurement systems which transmit the measured
data to a center for evaluation. Through this, the
possibility to digitalize analogue recorded measurement
values and to transmit these digitally as a complete data
record (photographic and measurement data) will gain
significance. The legally binding measurement values
are to be documented only in the evaluation center [3],
[4].
Automatic traffic surveillance is an important field
of application. Other areas will follow: where, in trade
and transport, the public comes into contact with
measurements, digital transmission will become the
standard procedure, for example with energy and water
meters. In time, confidence will grow in digitally
recorded and transmitted measurements. The criteria
described here for methods of confidence building are
recognized and must be applied.
Road-users still regard automatic speed measurement using digital transmission with skepticism. A false
conviction for speeding due to incorrectly recorded
measurements has unpleasant and sometimes dramatic
consequences for the person involved. For this reason,
METAS places strict requirements on the approval of
such measurement systems. The security procedures
employed when recording the measurement values have
to be reliable and trustworthy for the prosecuting
authorities as well.
The work of the verification laboratories will prove
more demanding and complex compared to conThe Author
Walter Fasel, El. Engineer FH
Head of Traffic Laboratory
Swiss Federal Office of Metrology
and Accreditation (METAS)
CH-3003 Bern-Wabern, Switzerland
E-mail: walter.fasel@metas.ch Web: www.metas.ch

![](../figures/fig-p022-01.png)
