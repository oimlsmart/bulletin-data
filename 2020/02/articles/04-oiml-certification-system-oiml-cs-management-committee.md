---
pubid: OIML Bulletin 2020-02-07
issue: 2020/02
seq: 4
title: OIML Certification System (OIML-CS) Management Committee meetings
authors:
- Paul Dixon
lang: en
section: update
kind: news
era: digital-pdf
pages:
  from: 39
  to: 39
pdf_pages:
  from: 15
  to: 15
figures: []
source_pdf: oiml_bulletin_april_2020_part1.pdf
series_continuation: false
---

14
process involving sensitive data of a stakeholder is
written to the blockchain once consensus in the network
has been established, thus guaranteeing that an
established lock cannot be removed without permission
from all lock-holders. Having consensus-based logging
also implies a certain level of security against quantum
computer based attacks.
B. Privacy vs verifiability
The decision to utilize DL technology to implement
immutable logging prompts the question of how the
data is written to the ledger. The data written to the
blockchain might contain sensitive information about
the respective stakeholder that should only be visible to
selected other stakeholders. A possible solution is a
symmetric encryption scheme in which each authorized
stakeholder shares the same secret key. To prevent any
form of invalid transactions from entering the
blockchain and thus exposing potentially compromised
nodes, each new block (and therefore every new
transaction) is verified by at least one other node in the
network. To enable a node to verify a newly proposed
block, that node must, at least partially, be able to read
the transactions in that block. This heavily compromises
the privacy of each participant, especially considering
the case that multiple stakeholders could trace all
transactions of their respective competitors, given their
node is involved in the verification process. The
concepts of transparency and privacy are contradictory.
This is even more important, given that most
participants in the network are competing business
entities. Any revelation of sensitive information could
cause tremendous damage to the participant involved,
thus rendering participation in such a system
unappealing. This problem however is well-known and
existing blockchain technologies already implement
processes to preserve varying levels of privacy.
Blockchains can be differentiated into permissioned
and permission-less blockchains, depending on how
new nodes are allowed to join the network. In
permissioned blockchains, the privacy issue can be
simplified since nodes are assumed to be more
trustworthy, resulting in a less demanding verification
process, e.g. in the form of a centralized control. A fully
decentralized permission-less blockchain, on the other
hand, always requires the majority of the network to
verify and approve each transaction. The following list
gives a short overview of concepts deployed by
blockchains with the goal of preserving privacy(2):
 Bitcoin [25] utilizes multiple obfuscation schemes to
hide the complete transaction history of an identity,
e.g. a user can create multiple accounts (wallets) with
unique private keys, thus allowing him to divide up
his transactions. Other approaches are “Bitcoin
Availability: As processes rely heavily on the logging
service, a centralized logbook on a single node is a single
point of failure. HSs require specialized hardware that is
more costly than software solutions that only require
more standard hardware.
Persistency: If the legal frame requires storing of log data
for an extended period, the storage has to be permanent
and redundant. HSs would require physical copies as
offsite backup, which would become costly and a
logistical challenge. Logbooks by a TWE can be backed
up with standard archiving software and the archive can
be stored offsite. DLs are very durable based on their
intrinsic replication across nodes.
Scalability: Scalability is needed if the system is expected
to grow over time but also to satisfy the availability
requirements while the system is under heavy load. This
can be achieved in both software and hardware
solutions. As mentioned before, specialized hardware is
more costly than software solutions that only require
more standard hardware.
Future-proof: Quantum computers are becoming more
and more reliable and powerful [23], so we have to
assume that there will be practically usable quantum
computers within the next three decades. There are wellknown symmetric encryption and hashing schemes
known to be resistant against quantum computers, but
until now there are no asymmetric signature/encryption
schemes that have been proven to be resilient against
quantum computers and at least as resistant as ECC
against conventional computers[24]. Therefore a TWE
cannot be assumed to fulfill this requirement. HS by
themselves are not assumed to be vulnerable to
quantum computers, but the bookkeeping of the logging
devices and the way in which authenticity is proven may
be vulnerable.
Design decision: immutable logging: We conclude that a
DL would fit our use case best, as HS would be too
expensive, which might prevent stakeholders from
joining. If a stakeholder decides to e.g. add a file to the
system, he/she commits a file creation event to the
ledger. Other stakeholders can now interact with that
file, depending on their respective access rights. The
logging is implemented by letting other stakeholders set
a so-called lock on a committed file or data object,
assuming they were granted the appropriate rights from
the owner of that file. Once a file is locked by another
stakeholder, any changes to that file need to be
communicated to and approved by every lock-holder. To
guarantee compliance with these rules, DL technology
in the form of a blockchain is utilized, i.e. every event or
