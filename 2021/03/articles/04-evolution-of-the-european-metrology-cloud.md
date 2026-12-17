---
pubid: OIML Bulletin 2021-03-05
issue: 2021/03
seq: 4
title: Evolution of the European Metrology Cloud
authors:
- Jan Nordholz, Maximilian Dohlus, Jasper Gräflich, Alexander Kammeyer, Martin Nischwitz,
  Jan Wetzlich, Artem Yurchenko
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 27
  to: 34
pdf_pages:
  from: 28
  to: 35
figures:
- file: figures/fig-p030-01.png
  page: 30
  bbox:
  - 507.0
  - 281.0
  - 1434.0
  - 1319.0
  width_px: 773
  height_px: 865
- file: figures/fig-p032-01.png
  page: 32
  bbox:
  - 154.0
  - 591.0
  - 1662.0
  - 1119.0
  width_px: 1257
  height_px: 440
- file: figures/fig-p034-01.png
  page: 34
  bbox:
  - 169.0
  - 270.0
  - 1726.0
  - 991.0
  width_px: 1297
  height_px: 601
source_pdf: oiml_bulletin_july_2021.pdf
series_continuation: false
---

# Evolution of the European Metrology Cloud

**Jan Nordholz, Maximilian Dohlus, Jasper Gräflich, Alexander Kammeyer, Martin Nischwitz, Jan Wetzlich, Artem Yurchenko**

OIML-PTB WEBINAR DIGITAL TRANSFORMATION IN LEGAL METROLOGY

## 5 MAY 2021

## Abstract

Legal metrology regulations define the processes in the lifecycle of metrological instruments such as conformity assessment of new device series, verification of devices in the field, and updates to device software. The European Metrology Cloud (EMC) is an initiative by the Physikalisch-Technische Bundesanstalt (PTB) to build a platform for the digitization of existing and future processes. It provides stakeholders in legal metrology with a single point of contact to interact seamlessly, to initiate new processes using their own databases, and to reintegrate the resulting data or certificates. As the EMC has now been in development for three years and its base functionality is ready for testing on a larger scale, we present its overall architecture and key aspects of its security design, we describe how to join the network, and we showcase the opportunities of the growing platform.

## Introduction

The purpose of legal metrology is to ensure correctness of measurements “in the field” by establishing a chain of trust among many different stakeholders: from the manufacturer of a device to its user, from the NMI to the market surveillance, following regulatory frameworks such as those published by WELMEC for the European market. By design, these regulatory systems require a lot of data collection, data exchange and communication between stakeholders within regulated processes.

Until now, data has been exchanged using a plethora of channels, even in the course of a single process, such as sending paper forms and USB thumb drives by mail, emailing attachments, and uploading data to file hosting services. Yet, even in cases where data is exchanged in digital form, the transport is often insecure and missing machine-readable metadata that would be needed for more automated process handling. While there are instances of more modern systems, e.g. the DEMOL system of the German market surveillance agencies used to apply for reverification of measuring devices, those services are in no way unified. While each of these solutions provides a step up from solely paper-based applications, their heterogeneity implies that each stakeholder would have to implement a large number of interfaces in order to be able to interact with all these services. The growing number of such localized digitization efforts makes it infeasible for stakeholders to incorporate and maintain all these services within their own ecosystems. In order to resolve these issues, a unified data platform is needed that can encompass all related data and allow for seamless data transfers and process execution while still maintaining compliance with regulatory demands on the one hand as well as data security and privacy of the participants on the other. The European Metrology Cloud (EMC) is the vision of the PTB to create a common digital platform where all stakeholders can seamlessly interact, share data and engage in legal metrology processes. Its initial conception [1] and important technical decisions [2] have been described in previous issues of the OIML Bulletin. At its core, the EMC is designed as a distributed cloud where each participating stakeholder owns and runs one server installed with a common software stack, an “EMC node”. Each of these nodes acts as a gateway for its respective stakeholder to start new or react to existing legal metrology processes and to exchange data with other stakeholders. The development of this software stack and the realization of exemplary legal metrology processes on top of this infrastructure has been the main focus of the EMC project. Obviously, the data shared among stakeholders for certain types of processes – such as the type examination for a new device series – is highly confidential, so maintaining high security and privacy standards is a vital aspect of the overall design. DIGITAL TRANSFORMATION Evolution of the European Metrology Cloud JAN NORDHOLZ, MAXIMILIAN DOHLUS, JASPER GRÄFLICH, ALEXANDER KAMMEYER, MARTIN NISCHWITZ, JAN WETZLICH, ARTEM YURCHENKO, FLORIAN THIEL Physikalisch Technische Bundesanstalt (PTB), Germany 27

28 not be further from the truth. The EMC was explicitly designed as a fully decentralized network, comprising a set of equal nodes, each located at a participating stakeholder (see Figure 1). Each node is integrated into its stakeholder’s institutional network, so data can be easily transferred between the stakeholder’s existing databases and their local EMC node. Communication among EMC nodes is performed over encrypted connections built on top of the modern, low-overhead WireGuard VPN technology.

## 1 The combined EMC nodes

thus form a closed network. These design decisions have two key advantages:

No honeypot: There is no central data storage or “master controller” that could attract malicious activity. The data is dispersed over all nodes, and additionally needs only to be stored as long as the corresponding process is incomplete (we explore this aspect further in Section II);

Tightly controlled accessibility: Each stakeholder interacts with the EMC—including the upload and download of data – only through their own node, which is accessible via the node’s own minimal web interface or the stakeholder’s integrated user interface solution (see Section IV). In either case, all requests to the EMC are protected by a flexible authentication concept (see “Authentication” in Section II). EMC nodes communicate with each other only through encrypted and integrity-protected channels, which reduces the threat of an external attacker breaking into these connections to almost zero.

The data in the EMC is organized as a relational database (for a discussion of its structure, see Section III). The central concept is the “digital representation” of individual measuring instruments and of instrument types. Using this digital representation, stakeholders can modify the data or start different processes, depending on their role: a device manufacturer could upload updated documentation (such as a user manual), a device owner could start a process to roll out an available firmware update to all applicable devices, and a conformity assessment body could issue a certificate and attach it to the instrument type it pertains to.

For all these activities, the common root of trust of the EMC network is a set of distributed ledgers (often called “blockchains”) that are shared by all nodes. These ledgers are used to record changes to the network itself, such as the addition of a new node or the creation or removal of user identities at one of the nodes, as well as After three years of development, the core system architecture of the EMC node is now ready for deployment and the first sample processes have been transformed into digital form. The EMC provides a number of unique features ensuring security and data sovereignty to all its participants:

a decentralized blockchain based PKI, providing secure identities for all stakeholders (see Section II / Identities);

a decentralized, encrypted logging system, also based on blockchain technology;

secure authentication encompassing the whole EMC system using a specialized security dongle, currently under development (see Section II / Authentication); fine-grained data access policies specified by each node-owner individually;

a simple (i.e. human readable) language for smartcontracts generation to mimic the previously analogbased legal procedures in the digital realm; a way for stakeholders to introduce additional services related to measuring devices; and a harmonized data-schema to minimize data transformations and to ensure data consistency throughout the EMC network.

In the following sections we present our platform, discuss its merits, and identify those areas where more work is needed. We invite more stakeholders to join our nascent network and collaborate in its further development. In Section I, we describe the network topology of EMC, how processes are started and advanced, and how queries and responses travel through the network. In Section II, we provide an overview of our security mechanisms and how privacy of past and ongoing processes is maintained. Section III explains how data can be exchanged between the existing stakeholder databases and the EMC network. In Section IV, we identify opportunities how the EMC could be connected to or made compatible with other service infrastructures, and describe possible extensions of the concept to other applications beyond legal metrology. Finally, we present the future direction of the project and invite interested parties to join the EMC test network in Section V.

I. Network Today, the term “cloud” often evokes the mental image of large centralized server farms that are provided to customers in the form of IaaS (infrastructure as a service) or even SaaS (software as a service) to run their software, as is the case with Amazon EC2 or Microsoft Azure. In case of the EMC, this image of a cloud could

## 1 Therefore, the EMC node is usually a part of the institution’s

outward-facing server systems and as such is commonly placed in a “Demilitarized Zone” (DMZ).

29 event. Instead, the action of joining a new node into the EMC network must be confirmed by a consensus among all existing participants. This consensus is then recorded in the distributed ledger, which is also used to store the cryptographic identity of the new node, thus adding the node to the set of participants. For the synchronization of the ledger among all nodes, the EMC uses the “Raft” algorithm [3]. Once a node has learned from the ledger that the consensus for joining the new node is complete, it will establish VPN connectivity with the new node and include it in further network queries, ledger updates and process notifications.

As already elaborated in the previous section, attacks on these encrypted node-to-node network connections are very unlikely to succeed. The only connections that a node responds to are from authenticated users, registered measuring instruments and integrated service components (see Section IV) – all of these are strongly authenticated and protected by a transport encryption layer. In addition, stakeholders whose EMC activity is entirely performed on site could limit the valid origins for these connections to their internal network, thus completely eliminating network-based attack vectors towards their node.

the advancement of legal metrology processes. They thus play a pivotal role in maintaining security and privacy of the whole system, which we investigate in Section II.

II. Security and privacy The EMC needs to be secure against fraud and theft of intellectual property. For this, the system contains various protective measures which can be used by the stakeholders and dynamically scaled according to their own security requirements. Every node maintains a separate database and has complete sovereignty over its data. A stakeholder can decide freely which data sets and documents to upload to the EMC node, who should have access to these pieces of information, and when to remove them again from the EMC.

In contrast to other ledger-based networks such as Ethereum and the global cryptocurrency Bitcoin, where anybody can participate in the network and obtain a copy of the ledger, the EMC network is a “permissioned” network where the participating institutions know each other and adding a new member is not an arbitrary Figure 1: Visualization of the EMC network. Stakeholder networks (violet triangles), themselves possibly consisting of several subnetworks (yellow triangles), are connected with each other to form the EMC network (inner, blue circle) with an EMC node acting as a gateway for each stakeholder.

![](../figures/fig-p030-01.png)

30 threshold of stakeholders specified during the key generation algorithm collaborate, they can sign and encrypt data as a group. With threshold signatures, it is no longer possible to trace the individual identities of the signers, yet it is ensured that enough stakeholders have agreed to the execution of the smart contract and thus to the advancement of a particular process to its next stage.

Authentication Many scientific studies [9,10,11] show that even a secure network can be compromised by employee inattention.

The damage is often proportional to the employee’s position in the company. Such mistakes often happen without malicious intent, but because of insufficient security awareness. As a result, the employee’s digital identity could be abused. While we can confirm our identity in the real world using various physical methods, our digital identity is often protected merely by a combination of a username and a password. The disadvantage of a password is that it can be copied using a variety of ways, e.g. tricking the user into entering it into a crafted web page (“phishing”), monitoring the keystrokes using a malicious program (a “trojan”), or even simply watching them type.

For this reason, two-factor authentication was introduced, which requires a second form of authentication. Often, this is realized as proving that the user is in possession of something (such as a mobile phone which they use to receive a TAN via SMS) in addition to the secret knowledge they have (the password). The use of a second factor makes identity theft much more difficult (but not impossible, since the device used for the possession factor can also be stolen). Therefore, settings with even higher stakes make use of inherent properties of the authenticating user, i.e. biometrics such as a fingerprint, iris images or the palm vein structure. Nowadays, support for biometric authentication is already available in a wide range of smartphones.

In order to protect the cryptographic keys that represent the user in the federated PKI with this multitude of authentication factors, the EMC endorses the use of so-called “key dongles”. These dongles are small USB devices built to protect the set of stored cryptographic keys from unauthorized use: when the system asks the dongle to generate a cryptographic signature, the dongle will in turn ask the user to confirm the action by presenting the necessary factors, which – depending on the physical size and the complexity of the device – might be a simple button press, entering a PIN, or using a fingerprint scanner [5]. The integration of such dongles into web-based authentication schemes has been made comparatively easy through the development of the FIDO2 protocols, which have been accepted as a standard by the W3C [6].

Identities As all actions in the EMC have potential legal impact, all requests and all records stored into the distributed ledgers have to be cryptographically signed. A signature identifies the signed data as having originated from the person in possession of the cryptographic key that was used for the signature. The framework to support this scheme, including the mapping from keys to identities and identities to organizational structures, is called a “Public Key Infrastructure” (PKI) and is usually realized as a tree-like hierarchy with a universally-trusted entity acting as the root of trust. As the EMC network is inherently without such a leader, the PKI of the EMC is instead realized as a federation, where each node maintains and publishes its own tree of identities and corresponding keys. If a stakeholder prefers, the identities on such a tree could even be pseudonyms, as long as the stakeholder is able to reconstruct the real persons that participated in a process under such a pseudonymous identity in case of a legal dispute. Just like modifications to the set of nodes, additions and removals of identities are published throughout the EMC network through the distributed ledger.

Privacy While each stakeholder has sovereignty over their node and the data they upload to it, the EMC as a distributed system records all identities and processes (realized as so-called “smart contracts”) on a blockchain. The blockchain is implemented in a flat hierarchy, i.e. all nodes in the network take part in the “Raft” distribution algorithm and are therefore able to read the (meta-)data of each block. This is vital for the distribution of changes to the network and the set of identities (see Section I above), yet the storage of process advancement requires special treatment.

The actual data files that a stakeholder supplies to a running process (such as source code, documentation, firmware packages, etc.) are only referenced by a cryptographic checksum and not themselves stored in the ledger; however, the ledger contains metadata (e.g. the type of process, the ID of the measurement device type involved, etc.) for all processes that have taken place or are currently ongoing in the system. Hiding these pieces of information from other participating stakeholders, most importantly from competitors, is highly desirable.

To this end, ledger blocks which contain process metadata are encrypted using a “threshold encryption” scheme [4]. Each time a smart contract is initiated, all participating stakeholders perform a distributed key generation algorithm resulting in a shared public key and unique secret key shares for each stakeholder. If the

31 signature and submission to the network. Although such attacks are very difficult, they are not impossible. A possible solution could be to display the operation on the dongle before authorization, similar to how smartphone banking apps ask the user to check the details of a wire transfer as part of the confirmation process.

But even with all these authentication factors in place and with the cryptographic keys stored in a dedicated dongle, the threat remains that an attacker could infiltrate the user’s workstation. A determined attacker could maliciously modify the browser so that it displays the intended EMC operation to the user, but submits a different operation to the dongle for the Figure 2: Sample EMC request involving the proposed key dongle. After a user requests a certain resource from the EMC network (1), the node that owns the requested resource replies with the level of user authentication (i.e. the set of factors) required to access this resource (2). The browser on the user’s device forwards the set of factors to the dongle (3), which asks the user to confirm the request and provide the necessary factors. After the user has confirmed the request, the dongle uses its stored cryptographic key to sign the request (4). The request is now complete and can be resent to the remote node, which will check the signature against the user’s key stored in the EMC PKI and respond with the desired resource. Often, use-cases for secure authentication of processes may vary greatly in the scope of their required level of security. Additionally, users of such a system might be less willing to accept complex or timeconsuming authentication processes especially for tasks performed many times a day. As such, there is no simple, all-encompassing answer to the question of how much security is actually necessary for performing actions in the EMC network. The answer will depend on the kind of action, but it will also most likely be different for different stakeholders. To mitigate this issue, the EMC will offer a dynamic security level, that allows (within certain guidelines) to assign different levels of authentication security to different actions within the EMC. Mostly, this is done by varying the number or type of requested authentication-factors. Another aspect is that in most shared data-systems, each participant has to trust in the effectiveness of all other participant internal identity management and authentication policies. One key feature of the EMC is that the required level of security for access to their data must be specified by each organization individually but will affect every user trying to access their data instead of being limited to the internal identity management. Under this assumption we see our task in providing the possibility to demand the highest level of security, but also support other levels which might increase the overall usability.

We believe that a dongle with support for various, individually requestable authentication factors and equipped with a display would fit these demands perfectly. Depending on the action, the data items and the stakeholders involved, the EMC network could request a different level of user confirmation, ranging from a simple button press (e.g. when requesting the status of an ongoing process) to a combination of several strong factors (e.g. when starting a new type examination process). As such a device is not available on the market, the PTB has created a spinoff project with the company Nitrokey, a German specialist in the field of two-factor authentication solutions, in order to jointly develop such a flexible key dongle. This development will not exclude other options, but is meant to showcase the ideal combination of a strong, but flexible and highly usable authentication solution. III. Data integration One of the main problems when trying to share data between different stakeholders is that data can only be interpreted if sufficient metadata is provided. For example, the value 9.81 is meaningless unless its context

![](../figures/fig-p032-01.png)

32 original example, it may be that the mentioned value of 9.81 is stored redundantly at multiple locations. That means, if one instance of that value is changed, say to 9.82, these datapoints are now in an inconsistent state as they still refer to the same object. To avoid the negative effect a loss in data integrity might have on how processes can be performed on that data (e.g. a measurement might have to be repeated using a different parameter), the EMC provides an automated way to detect and repair data errors of this type.

IV. Interconnectivity The EMC was designed with accessibility and interoperability in mind. Different methods exist for users, measuring devices and services to connect to and interact with the EMC. We will now visit each of these categories step by step.

The core services of an EMC node, such as the local data storage or the ledger subsystem, are accessible via a REST API which expects and returns JSON objects.

These are standard methods used in many web services today. The node also offers a minimal web-based user interface which allows users interactive access to most API functions. However, we acknowledge that most stakeholders already have their existing in-house user interface that allows efficient navigation of their custom database. Stakeholders are therefore free to integrate the functionality of the EMC node as exported by its REST API into their own user interface: this way, interaction with processes in the EMC can be integrated much more tightly into existing workflows and disruption for employees is as small as possible.

As smart measuring devices with direct network connectivity become more and more common, the EMC also supports direct data exchange with these devices. To this end, the EMC offers a special device interface that can be used to couple such measuring devices with the EMC. This interface supports the OPC-UA protocol

[8] or regular REST/JSON queries and allows the EMC to query and update certain device information such as conformity assessment data, and to push firmware updates to the device. Like many other aspects, this interface is not designed to replace or exclude other (possibly proprietary) protocols – in fact, many legacy devices do not offer such connectivity at all, and even those that do might only support much simpler protocols. In the case of these simpler protocols, stakeholders are free to implement a “connector” service that translates between the EMC and the measuring device.

In a very similar fashion, the EMC node also supports connecting to existing stakeholder services and and physical units (SI units) are provided as well, i.e. meter per second squared (m/s2) for gravitational pull or cubic meters per second (m3/s) for flowrate. Similarly, a given date such as June 6, 2021 could refer to the last time a measuring device has been checked by market surveillance or to the end of the current calibration period.

From these examples, it is obvious that data without context is meaningless. Each stakeholder stores their data in a format (in database terms: schema) individual to that stakeholder and its internal usage, meaning these schemata are tailored to the individual needs of a given stakeholder. This can make it hard to exchange data because for each data transfer between two stakeholders, the data would need to be transformed from the sender’s to the receiver’s schema.

While data integration research suggests a number of solutions to this issue, none of these is precise and efficient enough to be applied in the context of legal metrology or would require extensive human interaction. Additionally, this work of matching schemata would have to be performed for each and every pair of stakeholders, which would grow quadratic in the number of stakeholders. Given the potentially high amount of work necessary for each individual schemamatching task and the potential number of stakeholders that are active in legal metrology in Europe, this approach is infeasible.

To mitigate this issue, the EMC defines a unified schema that defines a standard representation and structure for those (and only those) data fields that are necessary for the execution of legal metrology and related processes. With this approach, each stakeholder only has to develop a single schema translation: from their own individual data representation to the common “unified” one specified by the EMC. This unified schema directly induces a generalized taxonomy of values and terms within the realm of legal metrology and uses the standardized notation of the “digital SI” (D-SI, [7]) for the handling of physical units.

The further development of this unified schema is envisioned as a community process among the stakeholders involved in the EMC: the PTB offers a schema definition wiki 2 that allows for multi-party harmonization based on an integrated voting system.

Within that unified schema, a unique name is provided to all data attributes as well as a unified data structure that encompasses and connects these items.

Another aspect of shared data-systems such as the EMC is to ensure data integrity. Going back to the 2 https://wiki.metrologycloud.eu/doku.php?id=start; see also the main page of the EMC: https://metrologycloud.eu

33 is complete, we will add support for the integration of DCoC elements in the digital representation as well. Finally, the architecture of the EMC has several striking similarities to GAIA-X, the European initiative to develop a generic European cloud service and data infrastructure. Like GAIA-X, the EMC was designed with security, federation and data sovereignty in mind. While GAIA-X is currently under development and in an early design phase, the EMC will eventually be extended to cooperate with services in the GAIA-X ecosystem. The exact form of interaction will not only depend on the details of the technical realization of the GAIA-X specifications, but also on the desire of the stakeholders in legal metrology to exchange data between the “walled garden” EMC and the more open, unrestricted GAIA-X environment.

V. Conclusion The European Metrology Cloud has now reached a stage where the basic feature set is complete. The focus will in the future no longer lie in the development of the architecture, but in the creation of digital representations (“smart contracts”) for more processes in legal metrology and in the integration of more stakeholders with their databases, infrastructures and existing digital services. The PTB has created the technological foundation, but the further steps cannot be performed by the PTB alone; in order to bring the EMC into productive use, input from stakeholders across the legal infrastructures as an automated processing step. One notable example of this is the “DEMOL” web service of the German market surveillance organizations, which enables device owners to digitally request a reverification. This obviates the need for market surveillance agents to manually transform the incoming EMC process for a device reverification into their own workflow. Instead, the EMC directly performs the callout to DEMOL through a corresponding tailor-made “service connector” component.

Beyond legal metrology The Digital Calibration Certificate (DCC) is a standard developed at the PTB for the digital and machinereadable representation of a calibration certificate, including a cryptographic signature to prove its authenticity. In a first step towards supporting applications beyond legal metrology, the digital representation of measuring instruments in the EMC has been extended to also allow users to upload a DCC. As it is very easy to check the structural integrity of a DCC and to extract individual pieces of information, it becomes possible to build derivative workflows, e.g. where the uncertainty ranges of all measuring instruments that are being used for a new measurement or calibration are automatically extracted from the EMC for inclusion in a new certificate.

Likewise, the Digital Certificate of Conformity (DCoC) is a planned specification for the digital representation of the CoC, again with a digital signature for authenticity verification. As soon as the specification Figure 3: Visualization of connections to and from an EMC node. The “Raft” distributed ledger synchronization protocol uses its own protocol; all other components interact with the node using REST-style API calls.

![](../figures/fig-p034-01.png)

34

[4] L. T. Brandão, M. Davidson, A. Vassilev, “NIST Roadmap Toward Criteria for Threshold Schemes for Cryptographic Primitives”, NIST Internal or Interagency Report (NISTIR) 8214A, National Institute of Standards and Technology, 2020

[5] C. Harrell, “Getting a biometric security key right”, Yubico Company Blog, November 2020, https://www.yubico.com/blog/getting-a-biometricsecurity-key-right/

[6] The FIDO Alliance, “FIDO2: Moving the World Beyond Passwords”, https://fidoalliance.org/fido2/

[7] D. Hutzschenreuter, F. Härtig, W. Heeren, T.

Wiedenhöfer, A. Forbes, C. Brown et al., “SmartCom Digital System of Units (D-SI)”, DOI 10.5281/zenodo.3816686

[8] OPC Foundation, “OPC Unified Architecture”, h t t p s : / / o p c f o u n d a t i o n . o r g / a b o u t / o p c - technologies/opc-ua/

[9] K. Hughes-Lartey, M. Li, F. E. Botchey, Z. Qin, “Human factor, a critical weak point in the information security of an organization’s Internet of things”, Heliyon Journal, Volume 7 Issue 3, 2021

[10] S. L. Pfleeger, M. A. Sasse, A. Furnham, “From Weakest Link to Security Hero: Transforming Staff Security Behavior”, Journal of Homeland Security Emergency Management, Volume 11 Issue 4, 2014, pp. 489-510

[11] N. Sebescen, J. Vitak, “Securing the human:

Employee security vulnerability risk in organizational settings”, Journal of the Association of Information Science and Technology, Volume

## 68 Issue 9, 2017, pp. 2237-2247

metrology ecosystem is required. In parallel, the PTB group will continue its work towards compatibility with the upcoming GAIA-X standards and with new generations of smart and distributed measuring instruments.

The architecture of the EMC node has been developed as a group of modular microservices, which are perfectly suitable for reuse in other cases where similar requirements exist. The extension of the EMC towards other aspects of metrology already demonstrates how easily adaptable the system is. We invite all interested parties who would like to learn more or to set up a node to contact us. We will gladly provide more information on the node API and how to integrate the node into the stakeholder infrastructure. -

## Bibliography

[1] F. Thiel, “Digital transformation of legal metrology - the European Metrology Cloud”, OIML Bulletin, vol.

LIX, January 2018, pp. 10-21

[2] M. Dohlus, M. Nischwitz, A. Yurchenko, R. Meyer, J. Wetzlich, F. Thiel, “Designing the European Metrology Cloud”, OIML Bulletin, vol. LXI, April 2020, pp. 8-17

[3] D. Ongaro, J. Ousterhout, “In search of an understandable consensus algorithm”, 2014 USENIX Annual Technical Conference To contact the Authors Jan Nordholz Physikalisch Technische Bundesanstalt (PTB) Abbestr. 2-12, 10587 Berlin, Germany Email: jan.nordholz@ptb.de Maximilian Dohlus ............maximilian.dohlus@ptb.de Jasper Gräflich...................jasper.graeflich@ptb.de Alexander Kammeyer .......alexander.kammeyer@ptb.de Martin Nischwitz ...............martin.nischwitz@ptb.de Jan Wetzlich........................jan.wetzlich@ptb.de Artem Yurchenko...............artem.yurchenko@ptb.de Florian Thiel.......................florian.thiel@ptb.de Physikalisch Technische Bundesanstalt
