---
pubid: OIML Bulletin 2004-02-05
issue: 2004/02
seq: 5
title: Integrity check of embedded software in weighing instruments via the Internet
authors:
- Satoshi Matsuoka
lang: en
section: evolutions
kind: article
era: digital-pdf
pages:
  from: 14
  to: 18
pdf_pages:
  from: 14
  to: 18
figures:
- file: figures/fig-p015-01.png
  page: 15
  bbox:
  - 161.0
  - 294.0
  - 911.0
  - 899.0
  width_px: 625
  height_px: 504
- file: figures/fig-p015-02.png
  page: 15
  bbox:
  - 160.0
  - 1017.0
  - 908.0
  - 1486.0
  width_px: 624
  height_px: 391
- file: figures/fig-p015-03.png
  page: 15
  bbox:
  - 159.0
  - 1594.0
  - 910.0
  - 2072.0
  width_px: 626
  height_px: 399
- file: figures/fig-p016-01.png
  page: 16
  bbox:
  - 255.0
  - 280.0
  - 1007.0
  - 753.0
  width_px: 627
  height_px: 394
- file: figures/fig-p016-02.png
  page: 16
  bbox:
  - 255.0
  - 1986.0
  - 1008.0
  - 2460.0
  width_px: 628
  height_px: 395
- file: figures/fig-p017-01.png
  page: 17
  bbox:
  - 1089.0
  - 297.0
  - 1611.0
  - 779.0
  width_px: 435
  height_px: 401
- file: figures/fig-p017-02.png
  page: 17
  bbox:
  - 1096.0
  - 1970.0
  - 1614.0
  - 2442.0
  width_px: 432
  height_px: 393
source_pdf: oiml_bulletin_apr_2004.pdf
series_continuation: false
---

1 Introduction
It will soon be the general case that nonautomatic
weighing instruments (NAWIs) have network connections and that their embedded software is stored on rewriteable media rather than in read-only memory
(ROM). These new features offer considerable benefits
to manufacturers: for example, if a manufacturer discovers a bug in his products, he will be able to fix the
problem via a network. Moreover, he can even add new
functions to his products after they have been put into
service.
But these new features create a new problem with
regard to the integrity of embedded software. In particular, they are incompatible with the idea of type
approval in legal metrology, the aim of which is to stipulate those properties that are subject to legal control at
the type approval stage. However, the new features do
allow manufacturers to change the properties of their
products after type approval has taken place. Worse, a
malicious attacker may change the embedded software
in a NAWI which has been put into service via a network.
Conventional solutions to the problem are:
J to seal the media physically;
J to store embedded software in ROM; and
J to block network connections.
The solutions presented in this paper are:
J to confirm software separation;
J to use web-based technologies; and
J to use digital signatures and Public Key Infrastructure
(PKI) [1].
The details of the proposed solution are also
explained and snapshots of a prototype system based on
the solution developed are shown.
2 NAWI up to now and in the future
Figure 1 shows a typical example of conventional
nonautomatic weighing instruments. The load cell sends
analog signals to the A/D converter, which converts them
into digital signals; the latter are processed by the
embedded software in the NAWI. For example, the
embedded software implements the zero-tracking
device, checks stability and calculates weights, which
are then displayed or printed. Conventionally the
embedded software is stored in ROM. Therefore after
the NAWI has been put into service, the embedded software cannot be altered unless somebody exchanges the
media on which the embedded software is stored. By
physical sealing, a verifier can find evidence of such an
exchange.
In the near future a typical example of a nonautomatic weighing instrument will be such as in Figure 2.
The differences are that:
J the embedded software is stored on re-writeable
media, e.g. EEPROM, Flash memory;
J the NAWI has network connections.
If a NAWI has both these two features, then it can
have a software download mechanism.
3 The problem and our solution
As stated in the Introduction, the software download
mechanism causes a new problem with regard to type
approval in legal metrology. The problem is also discussed in WELMEC Guide 2.3 [2]. The most important
idea in [2] is that of software separation which makes a
distinction in the embedded software between the
legally relevant parts and the non-legally relevant parts.
The legally relevant parts must be determined at type
approval stage, but the non-legally relevant parts may
change after the NAWI has been put into service. We also
follow the idea of software separation and one of our
contributions is a proposal for defining what the legally
relevant parts are; the proposal is given in Section 5.
Software separation is necessary in order to reconcile the software download mechanism with type
approval. However, software separation itself is not sufficient for the reconciliation. It is necessary to have a
method to confirm whether the legally relevant software
parts of a NAWI put into service are the same as those
stipulated at type approval stage. In [2], it is claimed
that the NAWI itself should have the confirmation mechanism, for example, by storing the checksums of the
legally relevant software in the NAWI. But if a NAWI has
only re-writeable media, the checksums themselves can
SOFTWARE
Integrity check of
embedded software in
weighing instruments
via the Internet
SATOSHI MATSUOKA, AIST, Japan
14
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 2 • APRIL 2004

15
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 2 • APRIL 2004
J periodically, the legally relevant software parts of a
NAWI put into service should be verified by comparing their fingerprints with the saved fingerprints at
type approval stage.
The advantages of our proposal are as follows:
J there is no need for additional hardware: merely
codes of several 10 Kb for generating fingerprints are
added to the embedded software; and
J it is secure for legally relevant software, because the
saved codes on an authority’s server are fingerprints,
not real programs and the codes extracted from
NAWIs put into service are also fingerprints. It is
impossible to recover the real programs from these
fingerprints.
In the next section, an implementation of our proposal which uses web-based technologies and PKI [1] is
explained.
4 Integrity check using PKI and
web-based technologies
The implementation of our proposal employs web-based
technologies; Internet browsers such as Internet
Explorer are used as far as possible. However, for security reasons, not all should be done by web-based technologies. For example, there is a security risk in using
such technologies to extract a fingerprint from legally
relevant software, because a third person between the
client and the server may be able to intercept the legally
relevant software. Therefore, the extraction should be
done by local host itself. Since we use web-based technologies, persons using these services may be anonymous. However, in legal metrology, authentication and
identification are very important. In order to identify the
participants clearly, we use PKI.
The technical background to PKI is public key cryptography. At first, a user of PKI must create a pair consisting of a private key and a public key for himself (see
Figure 3). The private key must be kept secret but the
public key can be open to anyone. However, there is a
problem in that if the public key is distributed publicly,
then the public key owner’s identification may be
“leaked”, because a malicious attacker may pose as the
owner by using another public key. In order to avoid
such an incident, PKI requires certification authority
(CA) as an indispensable element. The owner of a public
key requests a certificate for the public key to a CA. If
the CA confirms the identity of the owner, then the CA
issues the certificate (see Figure 4).
The two main usages of public key cryptography are
(1) encryption by public key and (2) digital signatures.
be rewritten. Moreover, if a NAWI has a special ROM for
the checksums, the cost of the NAWI increases in line
with that. Our proposal is that:
J the checksums or fingerprints of the legally relevant
software parts should be saved by a type approval
authority at type approval stage;
Figure 1
Figure 2
Figure 3

![](../figures/fig-p015-01.png)

![](../figures/fig-p015-02.png)

![](../figures/fig-p015-03.png)

16
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 2 • APRIL 2004
At type approval stage, the following should be done:
J the manufacturer and the type approval authority
discuss which are the legally relevant software parts
of the NAWI type, then which legally relevant functions should have been defined. In the next section,
we discuss this matter. The type approval authority
must confirm the software separation of the embedded software of the NAWI type.
J the manufacturer registers the digital signatures of
the legally relevant software parts on a server belonging to the type approval authority.
After type approval, NAWIs of the approved NAWI
type will be put into service. To these NAWIs the following should be done periodically:
J the verifier should be able to extract the fingerprints
of the legally relevant software parts of a NAWI to be
verified. Of course, the NAWI must incorporate such a
mechanism. But open sources that generate fingerprints (for example, MD5) are readily available.
Moreover, the sizes of these programs are relatively
small (for example, the size of an executable code for
the original MD5 source code is about 18 Kb).
J the verifier should compare the fingerprints generated with the digital signatures stored on the server of
the type approval authority. In our implementation
this is done by a web-based application. This is secure
because the transmitted data via the network only
contains fingerprints, not the actual programs themselves.
5 Our proposal for a definition of “legally
relevant functions” in NAWI
embedded software
In this section we discuss a definition of legally relevant
functions in NAWI embedded software. First let us recall
the main purpose of a NAWI, which is to measure the
weight of an object placed on it. Therefore the software
parts which implement the weight calculation using
digital signals are important. Without any doubt, the
software is under legal control.
Concerning the other parts, the software that calculates the price from a measured weight and a unit price
given by an operator of the NAWI shall also be under
legal control. For example, see OIML R 76-1 4.15.2 [3].
The user interface parts that receive operators’
inputs and store data deal with unit prices and tare
values. But the parts are important to manufacturers,
because they can demonstrate individual features in
their products such as design, functionality, etc.
Therefore, it is not advisable to stipulate that such parts
We mainly use digital signatures (see Figure 5 for a
typical usage). An individual wishing to distribute his
data publicly (for example, the legally relevant software
parts of a NAWI) but who does not want distorted versions of the data to be distributed, generates the digital
signature from the data and his private key (see (1) in
Figure 5). Then the data is distributed publicly (see (2)
in Figure 5).
After the data has been distributed, one might doubt
the integrity of the data which has been obtained: this
integrity can be validated using the digital signature and
the certificate of the distributor of the data (that
includes his public key) (see (3) in Figure 5). It is
obvious that the framework of the integrity check
applies to the problem which we are faced with.
Next, we explain the implementation of our proposal. As an example, a manufacturer wishes to request type
approval of a NAWI type that has a software download
mechanism to a type approval authority. Before the
request, the manufacturer must:
J create a public key and a private key pair; and
J obtain a certificate for the public key from a CA (the
CA can be the type approval authority itself).
Figure 4
Figure 5

![](../figures/fig-p016-01.png)

![](../figures/fig-p016-02.png)

17
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 2 • APRIL 2004
the records of his public key and his e-mail address.
Then the server sends a password encrypted by his
public key to his e-mail address. The only person who
can decode the encrypted password is the manufacturer, because the only person who knows his private
key is himself. Using the password the manufacturer
can log in. After login, he registers the type of his
product that he wants to be type-approved. Finally he
registers the digital signatures for the legally relevant
software parts of the product type. Legally relevant
software parts are dynamic link libraries; we have not
considered a solution in the case where an operating
system cannot permit dynamic link libraries, i.e., all
the modules are combined together in one executable
file. But what we must tackle are new technologies
such as modern operating systems (e.g. Microsoft
Windows and Linux support dynamic link libraries).
Figure 6 shows the registration page for digital signatures.
J Web pages for verifiers. By using these web pages, a
verifier can confirm that the legally relevant software
parts of a NAWI put into service were not modified.
But as stated in Section 4, in order to do this, the
NAWI must have a mechanism which can extract the
are legally relevant parts at the type approval stage.
Moreover, these inputs are indicated on a display. So, if
the program parts were modified, it would be easy to
detect this fact.
The program parts for displaying and printing deal
with weight, price, and tare values and zero indicators
which are under legal control (see 4.5.5, 4.6, 4.15.2 of
[3]). Many possibilities about software separation of the
program parts may be considered. For example, both
program parts for displaying and printing might be
under legal control, or only those parts for displaying. It
seems difficult to put forward a unique concrete solution to such a problem, and it would seem better to
propose a standard by which type approval authorities
can judge whether a NAWI type should be approved.
A standard that we propose is as below. Legally relevant functions are:
J the functions that are needed to calculate the weight
from a digital signal sent from the A/D converter; or
J the functions that are not included in (1) but that are
needed for commercial transactions and whose modifications can not be easily detected.
Clause (2) states that a function should be nonlegally relevant if any modification of the function can
be easily detected, even if the function is needed for a
commercial transaction.
The application of the standard to a concrete
instance of NAWI types should be determined by discussion between the type approval authority and the manufacturer.
6 Our prototype system
We have implemented a prototype system for the integrity check of embedded software in weighing instruments
using standard web-based technologies based on a
client-server model. The server-side system uses
Microsoft .NET Framework and the server program was
written in C#. The client side uses a web browser such as
Internet Explorer. But for security reasons described in
Section 4, for example, extracting fingerprints should
not be done by using web-based technologies. It is also
risky to use these technologies in order to generate a
digital signature, because a private key must be transmitted to the server-side in order to do this. So we have
also developed utility programs for extracting fingerprints and generating digital signatures.
Our prototype system consists of two parts:
J Web pages for manufacturers to register digital signatures. At first a manufacturer registers his certificate
for his public key. The registered certificate contains
Figure 6
Figure 7

![](../figures/fig-p017-01.png)

![](../figures/fig-p017-02.png)

18
evolutions
OIML BULLETIN V OLUME XLV • N UMBER 2 • APRIL 2004
References
[1] Housley, R.; Polk, T.: Planning for PKI: Best
Practices Guide for Deploying Public Key
Infrastructure, John Wiley & Sons, March 2001
[2] WELMEC: Guide for Examining Software
(Weighing Instruments). WELMEC 2.3 (Issue 2),
2002 [www.welmec.org]
[3] International Recommendation OIML R 76-1:
Nonautomatic weighing instruments, Part 1:
Metrological and technical requirements - Tests,
OIML, Paris, 1992
Other literature
- MID software: MID-Software Guide (Draft version
0.38), August 2003 [www.mid-software.org]
- Schwartz, R.; Grottker, U: Software in Legal
Metrology. OIML Bulletin, Volume XLIV, No. 2 (April
2002), pp 24–31 [www.oiml.org/bulletin]
- WELMEC: Software Requirements on the Basis of the
Measuring Instruments Directive. WELMEC Guide
7.1 (Issue 1), 1999 [www.welmec.org]
Contact details
Satoshi Matsuoka
AIST, Japan
Laboratory for Verification and Semantics
National Institute of Advanced Industrial Science
and Technology,
3-11-46 Nakoji,
Amagasaki Hyogo,
661-0974 Japan
E-mail: s-matsuoka@aist.go.jp
fingerprints (also called hash codes) from these
legally relevant software parts. Figure 7 shows the
web page which enables the user to verify these software parts. By pushing a button for verification, a verifier can compare a hash code extracted from the
NAWI put into service with the digital signature saved
in the type approval authority’s server.
7 Summary
J Introducing new features of network connections and
re-writeable media in weighing instruments challenges the way of thinking of traditional type
approval.
J We propose a solution to the problem which uses PKI.
J We also propose a definition of what software parts in
weighing instruments are legally relevant.
J We have implemented a prototype system for integrity check based on our proposal.
8 Acknowledgements
The author thanks Yoshiki Kinoshita and Koichi
Takahashi (Laboratory for Verification and Semantics)
for helpful comments. He also thanks Mitsuru Tanaka,
Tsuyoshi Hamakawa, and Takeshi Itoh (NMIJ) for providing useful information on legal metrology. K
