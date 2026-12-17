---
pubid: OIML Bulletin 2020-02-02
issue: 2020/02
seq: 2
title: Designing the European Metrology Cloud
authors:
- Maximilian Dohlus
- Martin Nischwitz
- Artem Yurchenko
- Reinhard Meyer
- Jan Wetzlich
- Florian Thiel
lang: en
section: technique
kind: article
era: digital-pdf
figures:
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 439.0
  - 262.0
  - 1431.0
  - 970.0
  width_px: 2804
  height_px: 2018
  extraction_method: embedded_xobject
  pixel_width: 2804
  pixel_height: 2018
  effective_dpi: 680.6
  source_pixel_width: 2804
  source_pixel_height: 2018
  source_dpi: 680.6
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 160.0
  - 1969.0
  - 908.0
  - 2445.0
  width_px: 639
  height_px: 409
  extraction_method: embedded_xobject
  pixel_width: 639
  pixel_height: 409
  effective_dpi: 204.47
  source_pixel_width: 639
  source_pixel_height: 409
  source_dpi: 204.47
- file: figures/fig-p016-01.png
  page: 16
  bbox:
  - 972.0
  - 1629.0
  - 1725.0
  - 2475.0
  width_px: 1100
  height_px: 1243
  extraction_method: embedded_xobject
  pixel_width: 1100
  pixel_height: 1243
  effective_dpi: 350.12
  source_pixel_width: 1100
  source_pixel_height: 1243
  source_dpi: 350.12
- file: figures/fig-p017-01.png
  page: 17
  bbox:
  - 560.0
  - 660.0
  - 1495.0
  - 1899.0
  width_px: 2551
  height_px: 3405
  extraction_method: embedded_xobject
  pixel_width: 2551
  pixel_height: 3405
  effective_dpi: 657.0
  source_pixel_width: 2551
  source_pixel_height: 3405
  source_dpi: 657.0
source_pdf: oiml_bulletin_april_2020_part1.pdf
series_continuation: false
---

# Designing the European Metrology Cloud

MAXIMILIAN DOHLUS, MARTIN NISCHWITZ, ARTEM YURCHENKO, REINHARD MEYER, JAN WETZLICH AND FLORIAN THIEL

Physikalisch-Technische Bundesanstalt (PTB), Berlin, Germany

## Abstract

Legal metrology defines regulated processes in which data are exchanged in order to achieve a specific goal while accomplishing the aims of protection in this sector. Nowadays, these processes are only partially digitized and harmonized, hence their optimization is hampered. Many stakeholders employ their own data systems leading to bottlenecks that hinder process efficiency with regard to time and cost. The European Metrology Cloud Initiative (EMC), coordinated by the Physikalisch-Technische Bundesanstalt (PTB), aims to solve these issues by providing the seamless integration of all stakeholder systems and by streamlining the interactive processes between them. Another goal of this approach is the ability to manage future types of measuring devices such as IoT-devices and distributed measuring systems. This article aims at demonstrating how legal and related requirements are translated into technical requirements. We present the set of requirements relevant for the EMC and the design decisions we extracted from those general demands. Finally, we describe in detail the technical solutions we employed to comply with all these constraints.

## Introduction

Legal metrology is the application of legal requirements to measurements and measuring instruments. The regulatory systems surrounding legal metrology are designed to establish a chain of trust aiming at ensuring correctness of measurements. Correct and traceable measuring instruments can be used for a variety of

measurement tasks: responding to reasons of public interest, public health, safety and order, protection of the environment and the consumer, of levying taxes and duties and of fair trading, and directly and indirectly affect the daily life of citizens in many ways. These measurements may require the use of legally controlled measuring instruments. To this end, all countries employ their own regulatory framework. The task of harmonizing the multitude of the world's regulatory systems in legal metrology is carried out and organized by the OIML and by regional organizations such as WELMEC in Europe. By design, these regulatory systems require a lot of data collection, data exchange and communication between stakeholders within regulated processes.

Technical documentation that is produced within these processes, e.g. for type examination, must be identified first and commonly prepared for further processing by the examination laboratory of the conformity assessment body. In the past, the manufacturer delivered the approval prototype together with its paper-written handbook to the examination laboratory. Meanwhile, the manufacturers are free to hand over documentation (including source code) electronically to the laboratory by local storage media or via e-mail (see Figure 1).

Often, documentation comprises several gigabytes. Obviously, security and privacy is of vital importance for such data. When technical documentation from the manufacturer has arrived at the examination laboratory, the conformity assessment process starts with the formal verification regarding completeness, consistency and congruence with the prototype features and against the legal metrology requirements (e.g. OIML[1], WELMEC[2], EU[3], PTB requirements (PTB-A) and federal law[4]). Normally, at this point, questions and remarks from the examiner arise and are discussed with the manufacturer. This procedure is only completed if a high level of compliance against legal metrological requirements documentation and prototype specification has been achieved. Finally, a positive test report or certificate is released. To support the manufacturer in generating software-relevant documents, a couple of leaflets have been published by the PTB software group, consisting of requirements for writing best reviewable documentation to speed up the software type examination ([5]). Nevertheless, tasks carried out manually such as the preparation of technical documents and identification of changes in huge document stacks remain time-consuming and offer an opportunity to simplify, secure and speed up the document exchange and preparation, e.g. by establishing a standardized secure communication framework between the stakeholders in legal metrology conformity assessment.

Almost all stakeholder organizations in legal metrology (manufacturers, user of instruments, Notified

![](../figures/fig-p010-01.png)

Fig.1 How documentation finds its way to the examination laboratory

Bodies, market surveillance/verification authorities (MS/VA))[6], have their own internal computer network of workstations and data-, compute- or applicationservers as well as peripheral systems. All such interrelated internal processes are already highly digitized and thus the data produced is available in the digital domain. Since most organizations use their own purpose-built systems, the data generated will differ in structure, format, language, encoding, physical units used, nomenclature for formulas and thus be, in general, highly heterogeneous. Additionally, on the European level, regulatory demands might differ from country to country due to the concept of the European legal framework, which in turn leads to slightly differently structured processes. In broad terms, the EMC's goal translates into creating a way for all these systems to be easily integrated into a metrology network, to manage and streamline processes and exchange related data. In research, this subject is mostly referred to as data integration (DI) and described as the "800-pound gorilla in the corner" [7] by the well-known expert Michael Stonebraker. This metaphor stands for the often vastly underestimated effort required to integrate even low numbers of data sources. The EMC's goal is thus to integrate thousands of data sources and allow for the implementation of relevant legal processes such as preparing a new measuring device for market deployment (type examination, etc.) or updating the software of existing measuring instruments (MI) in the field.

describe in detail our own use case and show why it also pertains to many other real-world scenarios. We consider that such systems are often influenced by policies between participants as well as regulatory constraints and not solely by technical optimization.

In simple terms, the EMC aims to create an Integrated Information System (IIS) within the realm of legal metrology [6]. We present an overview of the main design decisions involved in creating such an IIS,

For the EMC, there are four requirements set by the consortium:

- a secure legal basis for processes involving data shared among the participants;

- data privacy, authenticity and integrity;

- secure data transfer and process execution;

a query-based information system to access all shared data.

In section I, we identify seven major design options for an IIS fulfilling all four requirements. Section II gives an overview of our solution regarding data integration and explains our choices as framed by the PACELC [9] theorem. Section III states the requirements for the hardware the system is built on and why this is an important topic. In section V, a detailed explanation of our privacy and data storage solution is given. Finally, section VII contains our conclusion and outlook for future work.

## I Design options for integrated information systems

Many options for designing an IIS are described in the literature. Some of these options contradict each other or lack practicality. Thus, we aim to present an overview

of current design options and explain how our own approach fits within the described range of possible configurations.

From an abstract point of view, data integration (of data systems $ S_{i} $ ) could be described as an IIS T not only linking data from all $ S_{i} $ to a combined whole (T) but also mapping processes from all $ S_{i} $ to T and vice versa. In this article we discuss the main design decisions to be made and how a given use case can be easily classified to find the most appropriate system design solution. Assuming that we have too much data for one single machine to handle, data will be spread over several machines which we call nodes. The main degrees of freedom for T are:

Data Locality: will the machines/servers be physically close (i.e. data center) or distributed over various locations - this decision mainly affects latency and bandwidth between nodes.

Data Integration: the two main types of data integration are virtual and what we call manifested. Simply said, virtual data integration means connecting existing systems to a virtualized whole while manifested means integration into a singular data warehouse (DWH) [8]. This decision pertains to implementation effort and to less technical effects such as the willingness of source system owners to change their systems or give data control to third parties.

PACELC: for distributed systems, PACELC [9] always forces us to decide between availability and consistency in the partitioned-network case and between latency and consistency otherwise - this decision affects things such as using or not using (node-/data-) replication as well as enforced vs eventual consistency. PACELC is an extension of the well-known CAP theorem [30].

Hardware: which hardware will the system run on, who chooses the components, what are the storage capacity and other performance indicators - this not only affects overall performance but also cost and system security on the hardware side.

Operating System: which Operating System will the platform run on, how are the software components isolated.

Storage: how and where logs will be stored, who can access what data and which information about other participants can be inferred. The latter is especially important because having immutable logging is one of the main requirements of our system in order to be accepted as proof in legal proceedings. Also affected are storage access times and network traffic.

Privacy: multiple competing stakeholders that share their databases in one system is only possible if the privacy and authenticity of each stakeholder is guaranteed. Protecting that privacy while still having enough transparency to e.g. manage access rights or

provide consistent system logs and protocol compliance raises multiple design questions.

## II Data

## A. Data Locality

Since we assume we have more data than can be stored on one single machine (and more than one stakeholder), we are left with the need for a network of computers. In the past, the only practical solution for data processing to be handled efficiently was that those systems needed to be physically close together and linked via high bandwidth LAN connections [10]. While this still holds true for most cutting edge applications, compute arrays and web services, thanks to ever-increasing bandwidth available over the internet, a number of systems can be realized without having to keep the machines close together. Some well-known examples of this are peer-to-peer networks (p2p) that realize blockchains such as Bitcoin, or decentralized applications (dApps). With p2p, dApps and similar cloud-based approaches, a growing tendency towards decentralized systems exists and is likely to continue.

In our use case, we have to deal with about 2000 heterogeneous data sources that need to be combined into an IIS. Modern data centers (e.g. cloud services such as AWS) can easily offer that number of servers and deliver very good network bandwidth and minimal latency. On the other hand, allowing participants to freely choose where to put their machines and securely manage the data they want to share with the system is an obvious advantage, since it removes the need for third-party housing and administration of the hardware. Depending on system location, putting all machines in one central location also poses risks such as power outages and other mostly localized phenomena that could be avoided if the nodes are spread over much larger distances and connected via the internet instead of a LAN. This also avoids creating a central honeypot.

## B. Data Integration type

When talking about linking heterogeneous data sources the first step is to define a global mediated schema and map all sources to that schema. The two main ways of doing this are what we call manifested, i.e. translate all data once and copy the result into a centralized Data-Warehouse (DWH), or virtual, i.e. on-demand by deploying so-called local wrappers for each data source that translate global queries into local ones and the local

result sets back to the global schema [11], [8]. There are two main options for this virtual approach: so called global-as-view and local-as-view. The first means expressing the global schema in terms of local queries while the latter means expressing local systems by queries on the global schema. In general, schema refers to the data structure of a given database.

Consider the following simple example: a local field "address", consisting of a street name and a number, is represented in the global system as two separate fields, one for street name, one for the number. In that specific instance, data transformations are required to split or concatenate those fields depending on the direction of the request. Now consider additional sources for the same field, using even more different formats (maybe even GPS coordinates) for the semantically same thing: a physical location. Even from this simple example, it is obvious that those transformations are not trivial and may not be automatically derivable, thus requiring extensive work by a data expert.

Design decision: Data Locality and Data Integration type: Part of our design goals was to have a system with maximum flexibility and security while maintaining better-than-average performance and - mostly for security and scalability reasons - keeping the architecture as distributed and decentralized as possible. We chose to base our system on (potentially) physically distributable nodes, but use a single schema over all nodes.

We do not use node- or data-replication and thus create a distributed database in the exact same way relational tables get spread over multiple nodes: by slicing relations horizontally as well as vertically and distributing the data over all nodes (see Figure 2). That

![](../figures/fig-p012-01.png)

Fig. 2 How data will be distributed over the Stakeholders

way, there is no need for a centralized data cluster and every participant can choose what data to share via his own node. A node may be shut off at any time, which causes the remaining system to lose access to the data stored only on that node. If a use case allows for the implementation of a centralized authority, this would in general be the simpler but less secure solution. This effectively manifests the whole dataset in a data structure similar to a regular DWH, but instead of being hosted by a central authority it can be deployed in a distributed manner. These design decisions mainly lead to fulfilling requirements (1) and (4) stated in the Introduction.

## C. PACELC

Another degree of freedom for distributed data systems is based on the PACELC theorem. It states the following: in the case of having network partitioning (P), a system designer must choose between availability (A) of the system and consistency (C) (of data replicated across multiple machines). When there is no network partition (E), the designer still must choose between latency (L) and consistency (C). The first part is equivalent to the well-known CAP-theorem. The reason for this is easily explained: to achieve better availability, data can be replicated such that when one of the data nodes A gets too many calls to handle, some of those requests can be transferred to one of its replicas $ A_{i}^{*} $ , thus increasing availability. Using replication also means that, in case a data change needs to be applied to A, only one replica gets the update, which then would need to be propagated to all other replicas $ A_{i}^{*} $ (including A itself). This is what introduces the consistency problem where systems using replication only get eventual consistency or lose out on the availability side of things while the system asserts consistency after value updates, which is only achieved once all replicas $ A_{i}^{*} $ again hold the same values as A.

Design decision: PACELC: As consistency of the data is of utmost importance to fulfill regulatory demands and maintain data integrity, we do not use node-replication. What we might have is a situation where two or more participants have several data cells or even full relations duplicated. In that case, our approach is to solve these issues on query execution when the node merging the result sets gets conflicting overlapping information from other nodes. Thus, we focus on consistency in the nonpartitioned case. When dealing with network partitioning, we lose data from other partitions while those nodes cannot be reached, only preventing processes needing that data from continuing.

## III Hardware configuration

Given a decentralized system, every node is an equally important security anchor for the overall network. Such trusted systems require a special focus on software security, but this is not feasible without a secure hardware foundation. The commonality of all hardware, software and firmware is directly or indirectly securityrelevant and is therefore referred to as a Trusted Computing Base.

Ever since the media-effective publication of the processor vulnerability families Spectre [12] and Meltdown [13], the issue of hardware security has caught the attention of the masses. In most cases, exploiting such vulnerabilities requires code execution on the affected system, which implies the attacker already having direct access to the system. Nevertheless, these gaps should not be underestimated. New zero-day exploits are discovered on a regular basis, and additionally there is a Spectre variant which only requires the execution of a malicious JavaScript in the browser. Spectre and Meltdown exploit hardware bugs, but they are implemented in software and thus can potentially be detected by conventional safeguards such as antivirus software. Another class of threats, that until recently has been assumed to be purely theoretical but has become more prevalent since the release of the StuxNet Virus, is firmware-affecting malware. This type of malware exploits vulnerabilities in the firmware of system components and thus bypasses existing protective measures. In some cases, implementation errors can weaken system security, as was the case with a bug in some TPM chips from Infineon [14]. In other cases, the firmware vulnerabilities even allow unauthorized access to the system, bypassing system protection mechanisms, as it happened with recently discovered bugs in the Intel Active Management Technology [15]. Even permanent modifications of firmware, such as UEFI, are possible which can then provide stealth functionality for other malicious software [16]. Such modifications are very efficient and hard to detect. The potential possibilities extend to the modification of the microcode loaded into the system processors [17], which can be used to influence the execution of the commands in the processor on the lowest possible level. Due to strong encryption, microcode updates for current processors can be considered safe. Fortunately, such firmware attacks today are often limited to specific hardware/firmware versions, but it is to be expected that the number of such attacks will increase over time and diversify to different hardware configurations.

These examples are intended to show that without secure hardware, integrity of the software cannot be achieved. In addition, hardware security can only be

assumed for a certain period of time and this estimate can be subject to change. This results in a requirement to reduce hardware diversity to a manageable level, providing a better overview of the current threats and thus enabling faster reaction in terms of software or even hardware updates. Unfortunately, the use of typed hardware and software also allows the potential attacker to completely focus on the given system. The choice between typed and non-typed hardware is therefore of a political nature. No hardware typing is associated with the tacit acceptance of some compromised network participants, while highly standardized hardware leads to an all or nothing situation. Both variants are found in the market: for example, the MacOS operating system from Apple requires typed hardware, while Microsoft only sets the minimum requirements for their operating systems.

A secure node prevents unauthorized entities from gaining access to the user data, but another security risk remains, namely the user himself. If the user logs into the node from an untrustworthy device, his credentials can be stolen and used for extensive manipulations according to his authorization level. This would require that all devices used to access the node are subject to strict security requirements similar to the node itself, however, this solution is hardly practical. Therefore, it is more convenient to protect the authorization attributes by storing the user's key material on external hardware. The hardware itself does not offer any security against theft and should therefore be combined with other features, such as biometrics, in order to be able to assume the physical presence of the person in certain situations. Some actions require a higher level of authorization than others (e.g. password entry, browser cookies, hardware presence, biometric authorization), so that a tiered authorization concept is considered useful.

Design decision: Hardware: For our system, the solution with typed hardware appears to be the preferred variant, as it not only keeps the development and maintenance effort within manageable limits, but also makes the security of the overall system easier to assess. Due to standardized components, the operating system no longer needs to support a variety of hardware and can therefore be stripped to the core functionalities, further reducing the attack surface while increasing the system efficiency. In order not to reinvent the wheel, the decision was made to develop the hardware token for user authentication based on the FIDO2 standard [18], [19], tailored to the special requirements of our use case. In order to support many different devices, the hardware token should offer a USB interface and, if possible, NFC or Bluetooth to include mobile devices. The outsourcing of key material to secure external hardware allows less

trustworthy devices to log into the metrology cloud network without greatly compromising security, making it more convenient for users. The concepts described lay the foundations for data security, authenticity (2) and secure data transfer (3).

## IV Operating system

The approval of a measuring instrument is a trustworthy process and accompanied with the processing of sensitive technical data in a competitive environment. Therefore, the protection of these documents in a distributed environment plays a significant role for the construction of a digital quality infrastructure in legal metrology. Today, the general purpose / multi-user operating systems (OS) are equipped with comprehensive tools for remote diagnostic and maintenance. Unfortunately from the manufacturer's data privacy perspective, an intrinsic connectivity to proprietary cloud systems is mostly configured by default (and sometimes cannot be switched off) to share technical and customer-specific data with the manufacturer of the operating system. Often these systems hide their source code completely or partially, which complicates an examination of the shared data by the laboratory.

A second decision that has to be made is whether and how to use virtualization to separate and protect sensitive data. By default, the underlying OS delivers some protection techniques, e.g. memory protection, process isolation or sandboxing to avoid unauthorized access to the data. With operating system virtualization, applications can be more strictly separated, each one or a bundle is running in a specified environment, but is sharing the same host OS kernel (container) [20]. To go one step further, hardware virtualization separates programs and data into different operating systems (virtual machines), controlled by a hypervisor and thus delivers the most flexibility, referring to the underlying hardware. Also virtualization solutions often come with productive failover-features and provide high portability and scalability. A major drawback of virtualization is its performance overhead, caused by inter-process communication through all layers of the architecture, and some effort for the setup and design of the virtualization-layer.

Design decision: Operating systems: We decided to use a proven-in-use and widely adopted OS such as Debian Linux, which results in less effort and lower costs in developing the platform, while its open-source nature leaves full control over a large number of fine-grained configuration settings, that can be made easily and transparently on different aspects such as user permissions, network access, etc.

To meet requirement (2) and (3) we will combine the decision for Linux with the hardware virtualization technique on a microkernel-based hypervisor in the future when it comes to the distribution of the platform. To address the performance issue, high-performance energy-efficient hardware will be used (see section III).

## V Storage and privacy

The choice for a distributed system with a single data schema based on typed node hardware results in no further restrictions concerning the storage technology for the data itself beside robustness, capacity, etc., although the system logs need to be stored in a different, more complex way, i.e. distributed over all nodes. This again raises new privacy issues.

## A. Immutable Logging

To fulfill requirement (1), all interactions in legally relevant processes need to be logged. We identified the following requirements for such a logging service:

- immutability of logs by any stakeholder and any malware;

- availability of logging service;

- persistency of log files over time;

- scalability;

- secure against future developments such as quantum computers.

- In general there are three possibilities for immutable logging in distributed systems:

- A hardware solution (HS) [21], for example write once/read-many (WORM) storage as provided by optical drives (physical WORM) or flash storage (physical but mostly achieved by a device controller). Each node logs its own interactions and keeps the log files. The logging devices need a unique and authentic identifier, that will be registered. Devices whose storage capacity is exhausted have to be stored.

- A trustworthy third party entity (TWE), that keeps logbooks about processes that are conducted on the platform. All interactions are reported to the TWE which creates and maintains a centralized logbook.

- A distributed ledger (DL) [22] under control by the consortium shared across all stakeholders, with its integrity being provable by cryptographic means.

Immutability: The first requirement is fulfilled by HSs as well as by software solutions such as logbooks kept by a TWE or DL under public control.

Availability: As processes rely heavily on the logging service, a centralized logbook on a single node is a single point of failure. HSs require specialized hardware that is more costly than software solutions that only require more standard hardware.

Persistency: If the legal frame requires storing of log data for an extended period, the storage has to be permanent and redundant. HSs would require physical copies as offsite backup, which would become costly and a logistical challenge. Logbooks by a TWE can be backed up with standard archiving software and the archive can be stored offsite. DLs are very durable based on their intrinsic replication across nodes.

Scalability: Scalability is needed if the system is expected to grow over time but also to satisfy the availability requirements while the system is under heavy load. This can be achieved in both software and hardware solutions. As mentioned before, specialized hardware is more costly than software solutions that only require more standard hardware.

Future-proof: Quantum computers are becoming more and more reliable and powerful [23], so we have to assume that there will be practically usable quantum computers within the next three decades. There are well-known symmetric encryption and hashing schemes known to be resistant against quantum computers, but until now there are no asymmetric signature/encryption schemes that have been proven to be resilient against quantum computers and at least as resistant as ECC against conventional computers[24]. Therefore a TWE cannot be assumed to fulfill this requirement. HS by themselves are not assumed to be vulnerable to quantum computers, but the bookkeeping of the logging devices and the way in which authenticity is proven may be vulnerable.

Design decision: immutable logging: We conclude that a DL would fit our use case best, as HS would be too expensive, which might prevent stakeholders from joining. If a stakeholder decides to e.g. add a file to the system, he/she commits a file creation event to the ledger. Other stakeholders can now interact with that file, depending on their respective access rights. The logging is implemented by letting other stakeholders set a so-called lock on a committed file or data object, assuming they were granted the appropriate rights from the owner of that file. Once a file is locked by another stakeholder, any changes to that file need to be communicated to and approved by every lock-holder. To guarantee compliance with these rules, DL technology in the form of a blockchain is utilized, i.e. every event or

process involving sensitive data of a stakeholder is written to the blockchain once consensus in the network has been established, thus guaranteeing that an established lock cannot be removed without permission from all lock-holders. Having consensus-based logging also implies a certain level of security against quantum computer based attacks.

## B. Privacy vs verifiability

The decision to utilize DL technology to implement immutable logging prompts the question of how the data is written to the ledger. The data written to the blockchain might contain sensitive information about the respective stakeholder that should only be visible to selected other stakeholders. A possible solution is a symmetric encryption scheme in which each authorized stakeholder shares the same secret key. To prevent any form of invalid transactions from entering the blockchain and thus exposing potentially compromised nodes, each new block (and therefore every new transaction) is verified by at least one other node in the network. To enable a node to verify a newly proposed block, that node must, at least partially, be able to read the transactions in that block. This heavily compromises the privacy of each participant, especially considering the case that multiple stakeholders could trace all transactions of their respective competitors, given their node is involved in the verification process. The concepts of transparency and privacy are contradictory. This is even more important, given that most participants in the network are competing business entities. Any revelation of sensitive information could cause tremendous damage to the participant involved, thus rendering participation in such a system unappealing. This problem however is well-known and existing blockchain technologies already implement processes to preserve varying levels of privacy.

Blockchains can be differentiated into permissioned and permission-less blockchains, depending on how new nodes are allowed to join the network. In permissioned blockchains, the privacy issue can be simplified since nodes are assumed to be more trustworthy, resulting in a less demanding verification process, e.g. in the form of a centralized control. A fully decentralized permission-less blockchain, on the other hand, always requires the majority of the network to verify and approve each transaction. The following list gives a short overview of concepts deployed by blockchains with the goal of preserving privacy(2):

- Bitcoin [25] utilizes multiple obfuscation schemes to hide the complete transaction history of an identity, e.g. a user can create multiple accounts (wallets) with unique private keys, thus allowing him to divide up his transactions. Other approaches are "Bitcoin

laundries", that allow multiple users to mix their transactions, thus obfuscating transaction history.

Ethereum is working on implementing zero-knowledge succinct non-interactive arguments of knowledge (zkSNARKs) in their blockchain, e.g. ZoKrates [26]. Based on zero-knowledge proofs, this technology allows verification of computations, without knowing the actual content of the computation. The same technology is applied in Zcash, a blockchain with a focus on zkSNARKs to allow "shielded" transactions.

Monero is implementing RingCT [27], a technology based on ring signatures. A ring signature proves that the signer's private key corresponds to one of a set of public keys without identifying the specific key.

- Hyperledger Fabric [28] is a permissioned blockchain that solves the privacy issue by introducing channels that hide the transactions from all peers that are not members of the channel the transactions are posted to. Only peers participating in the channel can see and verify the content of the transactions.

Preserving privacy in public ledgers is a difficult task, since a majority of the network is required to verify all transactions to prevent attacks such as doublespending. A general solution to the problem are zeroknowledge proofs. However, the current implementations are still in an early development stage and require a lot of resources in deployment [29]. Ethereum is also working on implementing zkSNARKs in their blockchain, but due to the Turing-complete virtual machine behind the blockchain, the process is even more resource-intensive compared to using a zkSNARK for specific tasks, as is done in Zcash.

Preserving privacy on permissioned blockchains on the other hand can often be simplified, since the participating nodes are more trustworthy.

Design decision: privacy vs verifiability: Privacy on DLs is always based on encryption. Different technologies can be applied, resulting in different levels of transparency. Ring signatures can be implemented to obfuscate the identity in a group or simple symmetric encryption to enable only the key owners to see and verify the respective transactions. The latter can be used in a scheme where consensus is only established if every single owner of a group of symmetric key owners has signed a transaction encrypted with that key. This could be described as an undisclosed ledger. The ideal solution would be a low-cost and fast zero-knowledge proof, enabling every node to verify every transaction without reading the actual content. Applied to our use case: if a party e.g. proposes a transaction to delete a file, the current verifier only needs to evaluate the fact that no other party has an active lock on that file. The identities of those involved and the content of the file itself bear no

relevance to the verification process. This variant can be described as a hybrid approach between verifiability and privacy.

## VI Current demonstrator state

Based on the design decisions detailed above, we developed a first demonstrator of such an information system, which was presented at last year's EMC consortium meeting (see Figure 3). An advanced version implementing a number of improvements will be ready for test deployment to interested stakeholders sometime this year and is going to be demonstrated at our consortium meeting in May 2020.

## VII Conclusion

We showed that our consortial platform setting is a new challenge and we developed an appropriate solution for it. Some design decisions are cascading (see Figure 4), as data locality implies different requirements for all the following decisions. We described our solution that satisfies all the given requirements, including data locality, data integration, a platform trust anchor and tamper-proof logging with an emphasis on privacy issues.

![](../figures/fig-p016-01.png)

Fig. 3 First demonstrator of the described system approach

Designing an IIS for a consortial platform is a relevant task for various other scenarios in the industry. Combining the varying interests of different stakeholders in a system that implements immutable logging of processes to be available as legal proof can be applied to areas such as healthcare, insurance policies, and similar scenarios. The design decisions presented in

this paper give an overview of what technologies we consider appropriate for a consortial platform. There is still a lot of room for deciding which specific implementations are the most efficient. An evaluation of existing and comparable solutions is required in order to decide which implementations can be applied to our scenario.

![](../figures/fig-p017-01.png)

Fig. 4 All design options we identified and the choices we made (red bar). Dependencies among decisions are indicated by a chain linking the items.

## References

[1] OIML, "General requirements for software controlled measuring instruments (OIML D 31), edition 2008," 2008, last seen: 2019. [Online]. Available: https://www.oiml.org/en/files/pdf_d/d031-e08.pdf

[2] WELMEC, "WELMEC 7.2 Software Guide (Measuring Instruments Directive 2014/32/EU)," 2015, last seen: 2019. [Online]. Available: https://www.welmec.org/documents/guides/72

[3] European Parliament, "DIRECTIVE 2014/32/EU OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL of 26 February 2014 on the Harmonisation of the Laws of the Member States Relating to the Making Available on the Market of Measuring Instrument," 2014, last seen: 2019. [Online]. Available: https://eur-lex.europa.eu/legal-content/ EN/TXT/PDF/?uri=CELEX:32014L0032&from=EN

[4] J. Gauck, "Gesetz über das Inverkehrbringen und die Bereitstellung von Messgeräten auf dem Markt, ihre Verwendung und Eichung sowie über Fertigpackungen (Mess- und Eichgesetz - MessEG)," 2013, last seen: 2019. [Online]. Available: https://www.gesetze-im-internet.de/messeg/ BJNR272300013.html

[5] Physikalisch-Technische Bundesanstalt (PTB), Working Group Metrological Software, 2020, last seen: 2019. [Online]. Available: https://www.ptb.de/cms/en/ptb/fachabteilungen/abt8/fb-85/ag-851. html#maincontent_informationen_header

[6] F. Thiel, M. Esche et al., "A digital quality infrastructure for Europe: The European metrology cloud," PTB-Mitteilungen. Volume 127, pp. Issue 4, Page 83 to 97 0030-834, 2017, iSSNX.

[7] M. Stonebraker, "Big Data, Disruption and the 800-pound Gorilla in the Corner," 2018. [Online]. Available: http://web.stanford.edu/class/ ee380/Abstracts/160601-slides.pdf

[8] P. Ziegler and K.R. Ditttrich, Data Integration — Problems, Approaches, and Perspectives. Berlin, Heidelberg: Springer Berlin Heidelberg, 2007, pp. 39-58. [Online]. Available: https://doi.org/10.1007/978-3-540-72677-7_3

[9] D. Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design: CAP is Only Part of the Story," Computer, vol. 45, no. 2, pp. 37-42, Feb 2012.

[10] M. Stonebraker, S. Madden et al., "The End of an Architectural Era: (It's Time for a Complete Rewrite)," in Proceedings of the 33rd International Conference on Very Large Data Bases, ser. VLDB '07. VLDB Endowment, 2007, p. 1150-1160.

[11] Z. Abedjan, L. Golab, and F. Naumann, "Profiling relational data: a survey," The VLDB Journal, vol. 24, no. 4, pp. 557-581, Aug 2015. [Online]. Available: https://doi.org/10.1007/s00778-015-0389-y

[12] P. Kocher, D. Genkin et al., "Spectre Attacks: Exploiting Speculative Execution," arXiv e-prints, p. arXiv:1801.01203, Jan 2018.

[13] M. Lipp, M. Schwarz et al., "Meltdown," 2018.

[14] "CVE-2017-15361." Available from MITRE, CVE-ID CVE-2017-15361., Oct. 16 2017. [Online]. Available: https://www.cvedetails.com/ cve/CVE-2017-15361/

[15] "CVE-2017-5689." Available from MITRE, CVE-ID CVE-2017-5689., Feb. 1 2017. [Online]. Available: https://cve.mitre.org/cgi-bin/cvename. cgi?name=CVE-2017-5689

[16] C. Kallenberg, X. Kovah et al., "Extreme privilege escalation on windows 8/uefi systems." 2014. [Online]. Available: https://www.blackhat.com/docs/us-14/materials/ us-14-Kallenberg-Extreme-Privilege-Escalation-On-Windows8-UEFI Systems.

[17] P. Koppe, B. Kollenda et al., "Reverse engineering x86 processor microcode," in 26th USENIX Security Symposium (USENIX Security 17). Vancouver, BC: USENIX Association, Aug. 2017, pp. 1163-1180. [Online]. Available: https://www.usenix.org/conference/ usenixsecurity17/technical-sessions/presentation/koppe

[18] F. Alliance, "FIDO Specifications," 2019, last seen: 2020. [Online]. Available: https://fidoalliance.org/specifications/download/

[19] W3C, "WebAuthn Specification," 2019, last seen: 2020. [Online]. Available: https://www.w3.org/TR/webauthn/

[20] J. M. Murugiah Souppaya and K. Scarfone, "Application Container Security Guide," NIST Special Publication, pp. 800-190, 2017. [Online]. Available: http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP. pdf, September2017

[21] B. Laurie, "Network forensics," Queue, vol. 2, no. 4, p. 50-56, Jun. 2004. [Online]. Available: https://doi.org/10.1145/1016978.1016982

[22] L. Aniello, R. Baldoni et al., "A prototype evaluation of a tamper-resistant high performance blockchain-based transaction log for a distributed database," in 2017 13th European Dependable Computing Conference (EDCC), Sep. 2017, pp. 151-154.

[23] F. Arute, K. Arya et al., "Quantum supremacy using a programmable superconducting processor," Nature, vol. 574, pp. 505-510, 10 2019.

[24] D. J. Bernstein, Introduction to post-quantum cryptography. Berlin, Heidelberg: Springer Berlin Heidelberg, 2009, pp. 1- 14. [Online]. Available: https://doi.org/10.1007/978-3-540-88702-7_1

[25] S. Nakamoto, "Bitcoin: A peer-to-peer electronic cash system," 2008. [Online]. Available: http://bitcoin.org/bitcoin.pdf

[26] J. Eberhardt and S. Tai, "Zokrates - scalable privacy-preserving offchain computations," in 2018 IEEE International Conference on Internet of Things (iThings) and IEEE Green Computing and Communications (GreenCom) and IEEE Cyber, Physical and Social Computing (CPSCom) and IEEE Smart Data (SmartData), July 2018, pp. 1084-1091.

[27] S. Noether, "Ring signature confidential transactions for monero," 2015, https://eprint.iacr.org/2015/1098.

[28] E. Androulaki, A. Barger et al., "Hyperledger Fabric: A Distributed Operating System for Permissioned Blockchains," in Proceedings of the Thirteenth EuroSys Conference, ser. EuroSys '18. New York, NY, USA: Association for Computing Machinery, 2018. [Online]. Available: https://doi.org/10.1145/3190508.3190538

[29] E. C. Company, "Cultivating Sapling: Faster Zk-SNARKs," 2017. [Online]. Available: https://blog.z.cash/cultivating-sapling-faster-zksnarks

[30] S. Gilbert, N. Lynch, "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services" in SIGACT News, June 2002, pp. 51-99, doi = 10.1145/564585.564601

[31] "Digital transformation of legal metrology - The European Metrology Cloud". OIML Bulletin, vol. LIX, January 2018, pp. 10-21)

ECONOMIC DISTORTION
