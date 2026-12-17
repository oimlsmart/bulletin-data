---
pubid: OIML Bulletin 2021-03-08
issue: 2021/03
seq: 7
title: 'ZKASP: ZKP-based attestation of software possession for measuring instruments'
authors:
- Luís Brandão, Carlos Galhardo
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 47
  to: 55
pdf_pages:
  from: 48
  to: 56
figures:
- file: figures/fig-p049-01.png
  page: 49
  bbox:
  - 251.0
  - 923.0
  - 1010.0
  - 1162.0
  width_px: 633
  height_px: 199
source_pdf: oiml_bulletin_july_2021.pdf
series_continuation: false
---

# ZKASP: ZKP-based attestation of software possession for measuring instruments

**Luís Brandão, Carlos Galhardo**

## Abstract

Software-controlled measuring instruments used in commercial transactions, such as fuel dispensers and smart meters, are sometimes subject to “memory replacement” attacks. Cybercriminals replace the approved software by a malicious one that then tampers with measurement results, inflicting a financial loss to customers and companies. To mitigate such attacks, legal metrology systems often require regular device attestation, where an auditor checks that the device possesses (“knows”) the approved software. However, current attestation methods usually require the software to be known by the auditor, thus increasing the risk of inadvertent leakage or malicious theft of proprietary information, besides facilitating its malicious adulteration. To address this issue, we propose that legal metrology systems consider the use of zero-knowledge proofs of knowledge (ZKPoK), as a way of enabling attestation of possession of approved software, while ensuring its confidentiality from the auditor. To further provide publicly verifiable evidence of freshness, each such proof can be related to a fresh random value from a public randomness beacon. This article describes the basic conceptual idea, while also discussing pitfalls that should be avoided.

Keywords Device attestation, Legal metrology, Proof of knowledge, Public auditability, Randomness beacon, Zeroknowledge proof.

## Introduction

In modern society, measuring instruments are a cornerstone of many activity sectors, including trade, safety, the environment and health. For example, when filling up an automobile fuel tank, a customer trusts that the volume of fuel dispensed by the pump corresponds to the displayed measurement result. Given the importance of measurements in many economic activities, each country develops a “legal metrology” framework composed of laws and regulations that strive to ensure that measurements are accurate (agree with corresponding standard units), reliable (stable against environmental changes), and incorruptible (impervious to malicious manipulation).

While scientific metrology is the science of measurement, legal metrology can be defined as the “practice and process of applying a regulatory structure and enforcement to metrology” [OIML12]. Laws concerning measuring instruments are needed when measurement errors or fraud could affect commercial transactions, public safety, health-related measurements, or the environment [Kel19]. Most countries have at least one national metrological authority [OIML13] to enforce the metrological regulations and execute legal metrology procedures1.

Each legal metrology authority enacts, through regulations, a set of software security requirements to mitigate attacks that modify the software embedded in measuring instruments. The embedded software must be approved by the metrological authority to be in use, i.e., must comply with requirements [PBMC+14]. The integrity of the approved software is one of the most critical concerns of software security regulation requirements [PPST15]. In legal metrology, measuring instruments must prove their software’s integrity to a customer or an official auditor. The integrity check is typically obtained through a device attestation protocol. A device attestation protocol allows a softwarecontrolled device to make a reliable statement about its memory content. The device attestation has two SOFTWARE ZKASP: ZKP-based attestation of software possession for measuring instruments LUÍS T.A.N. BRANDÃO, National Institute of Standards and Technology (NIST), USA At NIST as a contractor from Strativia CARLOS E.C. GALHARDO, National Institute of Metrology, Quality and Technology (INMETRO), Brazil RENÉ PERALTA, National Institute of Standards and Technology (NIST), USA 47 1 European harmonized standards rely on Notified Bodies [Gal13]. Author’s note: Certain commercial entities, equipment, or materials may be identified in this document in order to describe an experimental procedure or concept adequately. Such identification is neither intended to imply recommendation or endorsement by INMETRO or NIST, nor to imply that they are necessarily the best available for the purpose. Editor’s note: This paper will be presented at the CIML2021 Conference in Lyon, France in September 2021. The CIM Organization Committee has kindly given permission to the Editors of the OIML Bulletin to publish it in this Special Edition.

48 A proof that uses the randomness from a pulse has a lower bound in time, as it cannot be created before the pulse was publicly known. The time interval between the present moment, and this lower bound could be used as a quantitative measure of freshness. This freshness is publicly verifiable, as the randomness beacon stores each timestamped pulse signed and hash-chained in a publicly-readable database. Furthermore, a user can query the database to retrieve any previous pulse and its associated data [Che18].

Legal metrology tries to mitigate the malicious software replacement attack by requiring regular device attestation (software integrity verification), where an auditor checks that the device possesses (“knows”) the original software by comparing it to a copy held by the auditor. However, the requirement of giving the auditor a view of the software has two important consequences: it impairs the protection of the manufacturer’s intellectual property, and it constrains the set of possible auditors (i.e., to those allowed to see the software). This paper argues that legal metrology frameworks should take advantage of state-of-the-art practical cryptography to provide an enhanced solution to the described attestation problem. In particular, the advanced solution, dubbed ZKASP, proposes the use of a zero-knowledge based attestation of software possession for measuring instruments. By using a zeroknowledge proof of knowledge (ZKPoK), the auditor, even if unacquainted with the approved software, can check whether a measuring instrument contains the approved software. This is a desirable property for legal metrology applications that have a dual requirement of confidentially and auditability of the embedded software.

In the proposed solution, the assurance of confidentiality becomes technical/cryptographic, instead of depending on a non-disclosure agreement by the auditor. Besides the official auditors, the customers can also run the protocol before a commercial transaction, to ensure that the instruments are able to prove knowledge of the correct software.

The proposed solution also enables freshness based on a “nonce”, which is obtained from a public randomness beacon. The timestamped nonce creates an upper bound for the age of the proof, which can be publicly verified. This solution also prevents replay attacks, where a valid proof is maliciously repeated. Current public randomness sources, such as the NIST Beacon have a period of as low as a one-minute.

While the proposed solution is conceptually simple, it is important to avoid a number of pitfalls. For example, while the generation of a hash of the software requires knowledge of the software, a proof of knowledge of the said hash is not a proof of knowledge of the software. Thus, the ZKASP solution should simultaneously be succinct and require access to the full participants: the verifier V (the auditor), and the prover P (the instrument). The main goal is to enable V to check that P is a valid device – usually, that P has some embedded software trusted by V.

Device attestation is, in general, implemented as a challenge-response protocol [CGLH+11]. Figure 1 shows the five main steps:

(1) V creates a challenge for P, and

(2) sends it to P.

(3) P computes a response, and

(4) sends it to V.

(5) V verifies the validity of the response with respect to the challenge.

Fig. 1: Device attestation Often, the response is the output of a hash function that uses the memory content and the challenge. If P is an honest prover (the statement about its memory content is true), it convinces the verifier about memory content. If P lacks the required memory content, it should not be able to convince V.

A device attestation protocol should reflect the current status of P. This property is called freshness. Several techniques can be used to ensure freshness:

local randomness can be used to create a nonce controlled by the verifier [SPVK04];

a pseudo-random number generator could determine a sequence of input memory blocks [CFPS09];

including a monotonically increasing integer [ISZ17] to be hashed along with the code;

session keys [KBGK17]; or timestamps from a real-time clock [ERT17].

In our approach, a public randomness beacon is used as an innovative source of time-bound and verifiable randomness.

A public randomness beacon is a time-stamped source of randomness [KBPB19]. It broadcasts, at regular time intervals, a fresh sequence of time-stamped random bits called a pulse. It has three critical properties: unpredictability, autonomy, and consistency. Unpredictability means no one can consistently predict the output bits provided. Autonomy means no one could alter the probability distribution of the output bits. Consistency means all users could rely on periodically new random bits [FIP11].

![](../figures/fig-p049-01.png)

49 ZKPoK [ZKProof]: A ZKPoK (Zero Knowledge Proof of Knowledge) is a cryptographic method by which a party (the prover) can prove to another party (the verifier) that it knows a secret value x, but without disclosing x itself. For example, the prover may know the factorization of an RSA key N, and wish to prove this to a verifier without revealing the prime factors. The method must ensure that no prover can convince a verifier that it knows a secret if this is not the case. Our proposal also makes use of various components of the infrastructure of the Internet, such as secure communication [RFC 8446] and public-key infrastructure [RFC 5280]. As for the public randomness server, our proposal is to use any server which is interoperable with the NIST Beacon. This server provides, every minute, a timestamped and cryptographically signed 512-bit random string. The signature authenticating these random strings can be verified offline using the server’s public key.

### 2.1 ZKPoK bound to time and identities

The type of ZKPoK we will use – let us call it Π – for proving knowledge of a secret S with a certain property P (i.e., that P(S) = true) is of the following basic form: The verifier sends an external challenge C to the prover2.

The prover replies with a value π ← Π(C, S) that could only have been produced by someone who knows secret S satisfying P, and who simultaneously knows public C.

Given π, the verifier can efficiently compute VerProof(π, C), which returns true if and only if the proof is valid.

Section 3.2 describes our solution, which amounts to designing the external challenge C and choosing a ZKPoK Π so as to ensure zero-knowledge, eliminate some attacks, and mitigate others.

It should not be possible to reuse the proof constructed by one instrument in order to produce a proof for a different instrument. It should also not be possible to use an old proof to construct a fresh proof, even if by the same instrument. More generally, a good solution must ensure that proofs are bound to the context in which they were produced.

To ensure this, we let the external challenge C be the hash of various strings that, together, specify the software. Different mechanisms are possible depending on the legal metrology system model and the allowed interaction between various parties.

## 2 System model and building blocks

For a given type of measuring instrument, there are various parties in the system of interest:

Measuring instruments (a.k.a. provers): the individual instruments that are required to provide a proof of knowledge of the approved software.

Auditors (a.k.a. verifiers): those that interact with the measuring instrument to verify that the instrument “knows” the approved software. Usually these are official auditors, but in the proposed solution they can also be regular customers.

The authority: a legal metrology authority (or notified body) providing public parameters that enable the device attestation protocol.

The randomness beacon: an agreed trusted public randomness source [BeaconUS; BeaconBR;

BeaconCL] that periodically outputs signed timestamped random values. The vendor/manufacturer: the entity that is responsible for setting (and possibly updating) the embedded software in the measuring instruments.

Our proposal makes use of the following cryptographic primitives: Signatures [FIPS 186-5]. Any party can create a pair (k, K) of keys: one private (k) for signing, and one public (K) for verification. Given any string M, the party can use its private key to compute a signature σ ← Sign[k](M). Given M and σ, any party with the public key can verify authenticity:

Verify[K](σ,M) = true. However, without the private key it is unfeasible for any party to compute σ that would pass the verification.

Hash function [FIPS 180-4]. A hash function H takes as input any string M, of arbitrary length, and outputs a (short) string h = H(M). Any party can compute H. Given h it is unfeasible for any party to find an M such that h = H(M). Given M it is unfeasible for any party to find another M’ such that H(M’)= H(M). Furthermore (informally), H(M) reveals no information about M (when the exact M is unpredictable).

## 2 We call it “external” to avoid confusion with a common [internal]

“challenge” step in the generation of π.

50

2. Response. The instrument starts by checking that the received Xi (inside Ct ) is indeed the instrument’s public key. Then it checks the validity of the auditor’s signature σj .

## 4 If the verification fails, then the

instrument aborts the interaction. Otherwise it produces the proof π = Π(Ct , S), i.e., a Ct-bound ZKPoK of “S satisfying H(S) = h”. Finally, the instrument computes a signature Sign[xi ](π) of π and sends (π, σi ) to the auditor.

3. Verification. The auditor checks the validity of (π, σi ), i.e., that VerProof(π, Ct ) = true and VerSign[Xi ](σi , π) = true.

4. Transfer. The auditor can then transfer to the authority the tuple (Ct , π, σi ). From a legal metrology standpoint, this is what we would call the “proof”.

Anyone can check the validity of a published tuple, including that it was requested by auditor j, and produced by instrument i after the beacon value rt was generated. The latter requires using the beacon public key to check the validity of its output value rt from a corresponding signed pulse.

The described protocol is agnostic to the ZKPoK technique used to prove knowledge of a hash pre-image. This may be based on a general-purpose ZKPoK technique to prove knowledge of the input of a function (a hash, in this case), which yields the output h. Details are beyond the scope of this paper. However, we note that computing such ZKPoK entails not only every step of the computation of h = H(S), which processes every bit of S, but also a multiplicative overhead of the ZKP to prove a proper sequence of those steps.

### 3.3 A lightweight ZKASP protocol

It is conceivable that low-resource devices may be unable to efficiently perform the generic ZKPoK described in Section 3.2. For those cases, we describe a much more efficient approach, essentially based on a simple discrete-log ZKPoK (a Schnorr proof [Sch91]). The tradeoff, as compared with the previous solution, is that it requires a more active role by the authority (or the vendor), and a corresponding synchronization by the auditor. Elliptic curve parameters. The system uses global elliptic curve parameters [SP 800-186] agreed by every party. These include a cyclic group Gq of order q and generator G, e.g., based on Curve25519 [RFC 7748], which can be the same as already used for signatures. context. For example, the proof π ← Π(C, S) becomes bound to the time t, and to the prover and verifier identities (IDP , IDV), if we require C = (t, µt , IDP , IDV), where µt is a random string produced at time t by a public source of randomness.

## 3 ZKASP protocols

### 3.1 Setup (initial deployment)

The typical setup setting for a ZKASP protocol is as follows:

Cryptographic keys. All parties have private and public keys for a signature scheme. The j th auditor’s private/public key pair is (yj , Yj ). The i th instrument’s key pair is (xi , Xi ). The authority’s and vendor’s key pairs are, respectively (a, A) and (v, V). The public key of each party is also used as its identity.

Software approval. Through an agreed protocol during the type approval [OIML13], the authority approves the software S developed by a vendor for use with a type of measuring instrument.

Software commitment. At time t0, the authority publishes the hash h = H(S) of the approved software S, along with a signature σA = Sign[a](t0||rto||h) by the authority, and a corresponding signature σV = Sign[v](t0||rto||h) by the vendor, where rto is the most recent beacon randomness (from time t0).

3 Software deployment. The vendor deploys the measuring instruments, each with a private–public key pair (xi , Xi ). Only the instrument knows its own secret key; the authority and the vendor both have a list of the public keys of all instruments.

### 3.2 The baseline ZKASP Protocol

In an attestation interaction, started at time t, between an auditor j and an instrument i:

## 1 External challenge. The auditor determines the

current time t, locally generates a random value r’t , and obtains the most recent random value rt produced by a public randomness beacon. The auditor signs them together, obtaining σj = Sign[yj ](t, rt , r’ t , Xi ) and then sends Ct = (t, rt , r’ t , Xi , Yj , σj ) to the instrument.

## 3 This requires, on purpose, coordination between authority and

vendor to sign the same element.

## 4 An actual implementation can do more verifications, such as

checking that the timestamp is acceptable.

51

### 4.1 Foreseen ZKASP deployment

An adoption of the ZKASP approach is expected to be suitable for deployment in instruments with microcontrollers running without an operating system. These micro-controllers, used in “built-for-purpose measuring instruments” (a type P computer, as specified by WELMEC 7.2 [WEL19]), would be chosen to support a chosen ZKPoK implementation5. Instruments such as fuel dispensers (gas pumps), utility meters, grain moisture meters, and non-automatic weighing instruments (grocery store scales) are examples of measuring instruments that could benefit from ZKASP. It is worth noting that ZKASP is a hybrid device attestation protocol [SL16] that depends on software and specialized hardware to secure the instrument’s secret signing key.

Concrete implementations are beyond the scope of this paper, but even in settings where the general ZKASP approach (a direct ZKPoK of a pre-image of the hash of a long software) may be too expensive (say, due to low resources of the micro-controller), it is possible to consider the lightweight version we described, based on a very efficient Schnorr proof (Section 3.3), albeit requiring a more active role by the authority and synchronization by the auditor.

### 4.2 ZKASP for a digital transformation of

legal metrology The European Union is under a digital transformation of the legal metrology infrastructure, known as The European Metrology Cloud [Thi18]. In the Metrology Cloud, the manipulation of sensors became an important attack vector [OETS18]. ZKASP can mitigate this attack vector, by having the computer play the role of verifier. It can perform the attestation of several sensors in its neighborhood area network [BSK10] and report the results to the Metrology Cloud.

The ZKASP approach can also be used to empower customers as verifiers. The authority can enable a system (e.g., a mobile application) that allows customers to communicate with instruments, run the device attestation, and report proofs. The authority can crowdsource the collected data to better direct the placement of market surveillance operations. In this scenario, the approved software should enforce a period between subsequent attestations to avoid denial of service attacks.

Frequent fresh commitments. For this lightweight solution, we assume that a trusted party with knowledge of the software S periodically computes a secret value ht = H(rt ||S) and then commits to it by publishing Pt = H(rt ||S) · G, where rt is obtained from a public randomness service at time t. The operation represents a multiplication in the elliptic curve. Therefore, Pt is simply a point on Curve25519, which can be represented by a 256-bit integer.

Under standard cryptographic assumptions, the publication of Pt does not reveal ht . Since Pt changes periodically (the frequency can be as high as once per minute), the knowledge of ht = H(rt ||S) can be used as a proxy for the knowledge of S. To prove knowledge of ht , the following protocol suffices:

1. The auditor (verifier) requests a proof, sending the external challenge Ct as in Section 3.2, i.e., Ct = (t, rt , r’ t , Xi , Yj , σj ) to the instrument.

2. The prover makes the necessary checks, including that the embedded identifiers and the signature σj are valid. If any check fails then the instrument aborts. Then, the prover computes the hash ht = H(rt ||S) and the corresponding commitment Pt = ht · G.

3. Then the prover produces the proof π (a ZKPoK of the discrete-log of Pt ):

selects a random number u and computes U = u · G;

computes the internal challenge c = H (Ct ||U);

computes the answer z = u + c · ht mod q.

The prover sends (π, σi ) to the verifier, where π = (U, z) and σi = Sign[xi ](π)

4. The verifier accepts if and only if z · G = U + (c · Pt ), where c is computed as also prescribed in step 3b for the instrument.

Note that U and (c · Pt ) are points in the elliptic curve, and the last addition is an elliptic curve operation. This is known as a Schnorr proof and, under standard cryptographic assumptions, securely demonstrates knowledge of ht , the discrete-log of Pt . By proxy, assuming that within the last minute the instrument did not receive the value ht from an adversary, it follows that the instrument must have computed ht based on the software S.

## 4 Discussion

ZKASP is a proposal for verifying the possession of software by measuring instruments, in a legal metrology framework. It makes essential use of a zero-knowledge proof of knowledge (ZKPoK) in combination with a public randomness server.

5 General-purpose computers, running an operating system, are more flexible for other attestation approaches [PPST15].

52

### 5.2 Some adversarial considerations

The following paragraphs discuss what can(not) be achieved by an adversary without the software, with respect to forging proofs. The considerations are intended as clarifying comments to convey intuition about security properties. However, they are not a proof of security. Concrete protocols following the ZKASP approach (i.e., building on fresh, transferable ZKPs of software possession) should be accompanied by a specific formulation of the properties intended of the system model (possibly derived from a so-called ideal model) and how they are achieved by the proposed concrete protocol.

Goal: A malicious instrument, without the valid software, wants to produce a valid proof of correct software possession. For example, either an adversary has replaced the instrument’s software, or the instrument has not undergone a mandatory software update. Capabilities: The adversary (e.g., a malicious auditor) does not possess the software, but has access to honest instruments, being able to request valid proofs from them, with complete control over the corresponding challenges. The adversary is assumed to not be able to exfiltrate the private signing key from deployed measuring instruments.

Impracticable attacks: Two well-known attacks against device attestation protocols are proxy attacks and precomputing attacks [SL16]. They are prevented in ZKASP:

Pre-computing attack (trying to reuse old proofs):

A malicious auditor is able to interact with an honest instrument and thereby obtain many proofs. In an unprotected system the auditor could now try to reuse these proofs when in fact the instrument could have been corrupted and no longer possess the correct software. ZKASP prevents this forgery of younger proof ages, because of its binding to timestamped (unpredictable) beacon randomness. If at a time t (with precision in minutes) the instrument loses access to the software, from that moment onward it will not be able to produce a proof with an acceptable claim that it was produced after time t.

Proxy attack (trying to use proofs from others): In unprotected attestation protocols, the adversary may try to act as a malicious instrument (without the approved software), evading the attestation by redirecting the external challenge to a nearby honest instrument, acting as a proxy. This is not possible in ZKASP, since the proofs of software possession (ZKPoK) produced by other honest instruments (with access to the software) are bound to the instrument’s identity, and therefore will not be valid if claimed by other instruments.

## 5 Security considerations

### 5.1 Basic properties

Important security properties for the legal metrology system stem essentially from the underlying building blocks: ZKPoK and beacon randomness. Informally:

Completeness. If every party is honest, then the system leads the auditors to obtain valid proofs from instruments, which can in turn be validated by the authority and even verified by the public.

Soundness. A party without access to the software cannot produce a signature. This stems from the “extractability” property of the ZKPoK, i.e., that producing a valid proof implies being able to write down the full software string. Furthermore, the use of a signature also implies access to the secret key of the instrument names in the proof.

Zero-knowledge (with transferability). By definition, the ZKPoK does not reveal any information (in a cryptographic sense) about the software. Actually, the use of the Fiat-Shamir technique (for a noninteractive proof) makes the proof transferable (meaning that one gains the ability to prove that someone has knowledge of the software). This however is an intentional feature.

Verifiable freshness. The use of public randomness from a randomness beacon binds the proof to a public timestamped value trusted to be unpredictable before the timestamp. This means that no one could have generated the proof before said timestamps. This enables placing an upper bound on the age of a proof. The use of a digital signature scheme is crucial for ZKASP, to provide authenticity of the author of a proof, which in turn avoids proxy attacks. Naturally, this relies on a trust model about public keys, which can be supported on a public key infrastructure and blockchains [MMACR19; MMPM20; PWTS18]. Furthermore, the legal metrology itself should promote a system of transparency, which may for example include making publicly accessible a list of the public keys of all measuring instruments.

A formal security analysis should consider an idealization of security, such as in the ideal-real simulation paradigm, e.g., in the universal composability (UC) framework [Can01].

53 than only to the public key, in a way that prevents the malicious auditor from building the proof alone. In other words, the idea would be to require a much higher interaction between the holder of the key and the holder of the software. A proof of software possession would still be possible via an interactive secure computation between the instrument and the malicious auditor, each with the corresponding secret (private key and software, respectively). While this would not eliminate the possibility of the attack (after all, the pair of colluding parties knows the entire secret needed to produce the proof), it would increase the practical difficulty / deterrent for collusion.

## 6 Conclusions

This paper presented ZKASP, an approach for zeroknowledge based attestation of software possession, for measuring instruments in a legal context. It combines a zero-knowledge proof protocol, as well as randomness from a public beacon, to address challenges of device attestation. The zero-knowledge proof allows the verifier (auditor) to remain oblivious of the content of the software embedded in the audited instrument. The use of beacon randomness allows ensuring an upper bound on the age of each proof, which can be publicly verified. ZKASP is a proposal where cryptography meets metrology. It combines a privacy-enhancing cryptographic tool (zero-knowledge proofs) and verifiable randomness to enhance the security guarantees of a real use-case requirement (attestation of software possession) of legal metrology. Being a high-level proposal, there are various aspects that deserve a closer look. The choice of concrete instantiation options can depend on the exact context, e.g., the computational power of the processing unit (often micro-controllers) of the measuring instruments. Interesting options concern the choice of hash function, which may vary between the widely recognized SHA family standard and other more-recent proposals of ZKP-friendly hashes. -

### 5.3 Adversaries with the software

It is important to bear in mind that the ZKASP approach proposes a proof of possession, which is not equivalent to a proof about the entire memory of the instrument. For example, an instrument capable of retaining the correct software and additional malicious code will still be an instance of possession of the correct software. Possible attacks in which the adversary possesses the approved software are out of scope for resolution in this paper. Yet, it is instructive to consider their possibility. The compression attack: in which the adversary compresses the approved software, adds a small malicious code in the instrument’s memory [CFPS09].

The time-of-check to time-of-use attack (TOCTOU):

a malicious instrument can download the approved software just in time for attestation, but during all other times use a malicious software [NJRT20].

The collusion attack: two malicious instruments have complementary pieces of the approved software;

together they can reconstruct the entire approved software [YWZC07].

Proofs-as-a-service (PaaS): An adversary that knows the approved software can create a proof that is bound to the public key of an instrument that does not possess the software. Then, this party could conceivably manipulate the corrupted instrument to simply sign the proof.

Yet, even the sole proof of possession addresses an important problem: it prevents malicious instruments oblivious of the confidential correct software to pose as honest. It is also a good application for enabling proof of proper software update. Possible attacks in which the adversary possesses the approved software do not break the semantics of the proof, although it shows one limitation of the ZKASP approach. The resolution of this case is out of scope of resolution in this paper, but for concrete schemes it is worth considering what complementing techniques may be possible to implement. For example:

System restrictions. The compression attack can conceivably be avoided by a non-compressing software string that fills up the entire memory. The TOCTOU and collusion attacks may be mitigatable by hardware restricting the interaction capabilities of the instrument. While these are conceivable mitigations, ensuring the mentioned restrictions is not trivial in practice.

More sophisticated ZKPoK. The described PaaS attack requires manipulating the instrument to sign a forged proof. Conceivably, this can be mitigated by a more sophisticated ZKPoK that would be verifiably bound also to the private key of the instrument, rather

## References

[BSK10] R. Berthier, W. H. Sanders, and H. Khurana. “Intrusion detection for advanced metering infrastructures: Requirements and architectural directions”. In: 2010 First IEEE International Conference on Smart Grid Communications. IEEE. 2010, pp. 350–355. DOI: 10.1109/SMARTGRID.2010.5622068. [Can01] R. Canetti. “Universally composable security: a new paradigm for cryptographic protocols”. In: Proceedings 42nd IEEE Symposium on Foundations of Computer Science. 2001, pp. 136–145. DOI: 10.1109/SFCS.2001.959888. [CFPS09] C. Castelluccia, A. Francillon, D. Perito, and C. Soriente. “On the difficulty of software-based attestation of embedded devices”. In: Proceedings of the 16th ACM conference on Computer and communications security. 2009, pp. 400–409. DOI: 10.1145/1653662.1653711.

[Che18] S. Chen. “Why are countries creating public random number generators?” In: Science Magazine 28 (2018). DOI: 10.1126/science.aau6171.

[CGLH+11] G. Coker, J. Guttman, P. Loscocco, A. Herzog, J. Millen, B. O’Hanlon, J. Ramsdell, A. Segall, J. Sheehy, and B. Sniffen. “Principles of remote attestation”. In: International Journal of Information Security 10.2 (2011), pp. 63–81. DOI: 10.1007/s10207- 011-0124-7.

[ERT17] K. Eldefrawy, N. Rattanavipanon, and G. Tsudik. “HYDRA: hybrid design for remote attestation (using a formally verified microkernel)”. In: WiSec’17: Proceedings of the 10th ACM Conference on Security and Privacy in wireless and Mobile Networks. July 2017, pp. 99–110. DOI: https://doi.org/10.1145/3098243.3098261. [FIP11] M. J. Fischer, M. Iorga, and R. Peralta. “A public randomness service”. In: Proceedings of the International Conference on Security and Cryptography. IEEE. 2011, pp. 434–438. DOI: 10.5220/0003612604340438. [Gal13] J.-P. Galland. “The difficulties of regulating markets and risks in Europe through notified bodies”. In: Eur. J. Risk Reg. 4 (2013), p. 365. DOI: 10.1017/S1867299X00002634. [ISZ17] A. Ibrahim, A.-R. Sadeghi, and S. Zeitouni. “SeED: secure non-interactive attestation for embedded devices”. In: WiSec’17: Proceedings of the 10th ACM Conference on Security and Privacy in Wireless and Mobile Networks. 2017, pp. 64–74. DOI: https://doi.org/10.1145/3098243.3098260. [Kel19] M. Kellermann. Comprehensive Diagnostic Tool. Annex to the QI Toolkit. The World Bank, 2019. Chap. 11, pp. 187–207. https://www.worldbank.org/en/topic/competitiveness/brief/qi. [KBPB19] J. Kelsey, L. T. A. N. Brandão, R. Peralta, and H. Booth. A Reference for Randomness Beacons: Format and Protocol Version 2. Draft NISTIR 8213. 2019. DOI: 10.6028/NIST.IR.8213-draft. [KBGK17] F. Kohnhäuser, N. Büscher, S. Gabmeyer, and S. Katzenbeisser. “Scapi: a scalable attestation protocol to detect software and physical attacks”. In: Proceedings of the 10th ACM Conference on Security and Privacy in Wireless and Mobile Networks. 2017, pp. 75–86. DOI: 10.1145/3098243.3098255. [MMPM20] W. Melo, R. C. Machado, D. Peters, and M. Moni. “Public-Key Infrastructure for Smart Meters using Blockchains”. In: 2020 IEEE International Workshop on Metrology for Industry 4.0 & IoT. IEEE. 2020, pp. 429–434. DOI: 10.1109/MetroInd4.0IoT48571.2020.9138246.

[MMACR19] W. Melo Jr, R. Machado, B. Abreu, L. F. R. da Costa Carmo, and R. Ramos. “Certificação Digital como Ferramenta de Segurança para Medidores Inteligentes”. In: Anais Estendidos do IX Simpósio Brasileiro de Engenharia de Sistemas Computacionais. SBC. 2019, pp. 89–94. DOI: 10.5753/sbesc_estendido.2019.8641. [NJRT20] I. D. O. Nunes, S. Jakkamsetti, N. Rattanavipanon, and G. Tsudik. “On the TOCTOU problem in remote attestation”. arXiv: Cryptography and Security (cs.CR). 2020. arXiv:2005.03873 (2020). [OIML12] OIML. OIML D 1:2012: Considerations for a Law on Metrology. Organisation Internationale de Métrologie Légale.

2012. https://www.oiml.org/en/files/pdf d/d001-e12.pdf. [OIML13] OIML. OIML V 1: International vocabulary of terms in legal metrology (VIML). Organisation Internationale de Métrologie Légale. 2013. http://viml.oiml.info.

[OETS18] A. Oppermann, M. Esche, F. Thiel, and J.-P. Seifert. “Secure Cloud Computing: Risk Analysis for Secure Cloud Reference Architecture in Legal Metrology”. In: 2018 Federated Conference on Computer Science and Information Systems (FedCSIS). IEEE. 2018, pp. 593–602. DOI: 10.15439/2018F226. 54

55 [PPST15] D. Peters, M. Peter, J.-P. Seifert, and F. Thiel. “A secure system architecture for measuring instruments in legal metrology”. In: Computers 4.2 (2015), pp. 61–86. DOI: 10.3390/computers4020061. [PWTS18] D. Peters, J. Wetzlich, F. Thiel, and J.-P. Seifert. “Blockchain applications for legal metrology”. In: 2018 IEEE International Instrumentation and Measurement Technology Conference (I2MTC). IEEE. 2018, pp. 1–6. DOI: 10.1109/I2MTC.2018.8409668.

[PBMC+14] C. B. do Prado, D. R. Boccardo, R. C. Machado, L. F. da Costa Carmo, T. M. do Nascimento, L. M. Bento, R. O. Costa, C. G. de Castro, S. M. Câmara, L. Pirmez, et al. “Software Analysis and Protection for Smart Metering”. In: NCSLI Measure 9.3 (2014), pp. 22–29. DOI: 10.1080/19315775.2014.11721691. [Sch91] C.-P. Schnorr. “Efficient signature generation by smart cards”. In: Journal of cryptology 4.3 (1991), pp. 161–174. DOI: 10.1007/BF00196725.

[SPVK04] A. Seshadri, A. Perrig, L. Van Doorn, and P. Khosla. “SWATT: Software-based attestation for embedded devices”. In: IEEE Symposium on Security and Privacy, 2004. Proceedings. 2004. IEEE. 2004, pp. 272–282. DOI: 10.1109/SECPRI.2004.1301329.

[SL16] R. V. Steiner and E. Lupu. “Attestation in wireless sensor networks: A survey”. In: ACM Computing Surveys (CSUR) 49.3 (2016), pp. 1–31. DOI: 10.1145/2988546.

[Thi18] F. Thiel. “Digital transformation of legal metrology-The European Metrology Cloud”. In: OIML Bulletin 59.1 (2018), pp. 10–21. https://www.oiml.org/en/publications/bulletin [WEL20] WELMEC. Welmec 7.2: Software Guide (Measuring Instruments Directive 2014/32/EU). 2020. https://www.welmec.org/guides-and-publications/guides. [YWZC07] Y. Yang, X. Wang, S. Zhu, and G. Cao. “Distributed software-based attestation for node compromise detection in sensor networks”. In: 2007 26th IEEE International Symposium on Reliable Distributed Systems (SRDS 2007). IEEE. 2007, pp. 219–230. DOI: 10.1109/SRDS.2007.31.

[BeaconBR] INMETRO. INMETRO Randomness Beacon. https://beacon.inmetro.gov.br/. [BeaconCL] UChile. Randomness Beacon — RandomUChile. https://random.uchile.cl/en/randomness-beacon/. [BeaconUS] NIST. NIST Randomness Beacon. https://beacon.nist.gov. [FIPS 180-4] National Institute of Standards and Technology (2015). Secure Hash Standard (SHS). (U.S. Department of Commerce, Washington, D.C.) Federal Information Processing Standards Publication (FIPS PUBS) 180-4. Aug. 2015. DOI: 10.6028/NIST.FIPS.180-4.

[FIPS 186-5] National Institute of Standards and Technology (2015). Digital Signature Standard (DSS). (U.S. Department of Commerce, Washington, D.C.) Draft Federal Information Processing Standards Publication (FIPS PUBS) 186-5. Oct. 2019. DOI: 10.6028/NIST.FIPS.186- 5-Draft.

[RFC 5280] D. Cooper, S. Santesson, S. Farrell, S. Boeyen, R. Housley, and W. Polk. “Internet X.509 Public Key Infrastructure Certificate and CRL Profile”. In: RFC. Request for Comments 5280.5280 (May 2008), pp. 1–151. DOI: 10.17487/RFC5280.

[RFC 7748] A. Langley, M. Hamburg, and S. Turner. “Elliptic Curves for Security”. In: RFC. Request for Comments 7748.7748 (Jan. 2016), pp. 1–22. DOI: 10.17487/RFC7748.

[RFC 8446] E. Rescorla. “The Transport Layer Security (TLS) Protocol Version 1.3”. In: RFC. Request for Comments 8446.8446 (Aug. 2018), pp. 1–129. DOI: 10.17487/RFC8446. [SP 800-186] L. Chen, D. Moody, A. Regenscheid, and K. Randall. Recommendations for Discrete Logarithm-Based Cryptography: Elliptic Curve Domain Parameters. (U.S. Department of Commerce) National Institute of Standards and Technology. Draft NIST Special Publication (SP) 800-186. Oct. 2019. DOI: 10.6028/NIST.SP.800-186-draft [ZKProof] ZKProof (many contributors). ZKProof Community Reference. Version 0.2. Editors: D. Benarroch, L.T.A.N. Brandão, E. Tromer. 2019. https://zkproof.org.
