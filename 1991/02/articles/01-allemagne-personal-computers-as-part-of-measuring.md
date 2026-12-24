---
pubid: OIML Bulletin 1991-02-01
issue: 1991/02
seq: 1
title: ALLEMAGNE - Personal computers as part of measuring instruments subject to
  verification, by U. GROTTKER and J. GLIMM
authors:
- U. Grottker
- J. Glimm
lang: en
section: null
kind: article
era: image
pages:
  from: 3
  to: 9
figures:
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 344.0
  - 387.0
  - 1602.0
  - 1118.0
  width_px: 2225
  height_px: 1293
- file: figures/fig-p008-02.png
  page: 8
  bbox:
  - 386.0
  - 1234.0
  - 1527.0
  - 2300.0
  width_px: 2017
  height_px: 1885
source_pdf: 1991-bulletin-123.pdf
series_continuation: false
---

2. Requirements on Personal-Computers as part of measuring instruments

## 2.1 Metrological reliability

Answers to the question which levels of metrological reliability and protection against manipulations are necessary for a software-controlled measuring instrument subject to verification certainly depend on its class of application.

In general, measurement tasks in legal metrology split up in three significantly different classes of application [1], [2]:

- repeatable measurements

- nonrepeatable measurements

- noninterruptable measurements

They are necessary because they are governed by significantly different characteristics. For non-automatic weighing instruments two options are open for repeatable measurements:

- incorporation of checking facilities

- highly reliable equipment design

both popping up overall metrological system reliability to an appropriate or required level (though undefined yet).

In other metrological application classes different, i.e. more sophisticated or more complicated measures must be taken, e.g. switch off gasoline pump or activate (automatically) redundancy to maintain required uninterrupted system operation in case of failures, to achieve sufficient metrological reliability.

Metrological reliability dealing with software related problems is called software reliability. This is the probability of failure-free operation of a computer program for a specified period of time. Critical to understanding the significance of software reliability is the distinction between the event of a "failure" and the status of a "fault". Any beginning of a situation where a program does not function so as to meet user needs is a failure, whereas a fault is the actual defect in the program code that causes the failure.

The reliability of a program is affected by three factors: introduction of unintentional faults, removal of faults, and the way the software is being used [3]. Reliability of a program first can be improved if the programmer considers certain rules of good programming practice in constructing the software. Moreover the software should be tested exhaustively and faults should be removed before the software is distributed or used until the failure rate falls below a certain limit.

Requirements for software reliability have not been defined by PTB yet. Concerning the approval procedure up to now, software reliability was left out of consideration. Measuring instruments will be more and more complex and the significance of the standard testing method - the

black-box test - decreases. The objective should be to achieve the same quality level of the pattern approval procedure with complex instruments as with conventional ones. This in some cases seems possible only by verifying their software. Since this is very costly a compromise must be found between quality of verification and cost. The extent of the verification should depend on:

- the possible consequences of a malfunction of the measuring instrument, distinguishing personal harm and property damage

- the requirements on a conventional measuring instrument of the same type

- the required protection level against manipulations

- the functional characteristics of the instrument.

## 2.2 Data security, protection against manipulations

Main concerns with software-controlled (programmable) measuring instruments in legal metrology are hacking, intrusion and manipulation, leading to change or deletion of measurement data or altering program code. A probabilistic approach answering the question: "How many erroneous measurement results versus time because of manipulation may be expected?" does not seem to be possible at the moment. Human intuition and phantasy for breaking protection means can hardly be quantified.

It has been generally recognized that any protection measures against manipulations can be overcome by intelligent hacking. But protection against intentional (criminal) attacks is not the aim of regulations in the legal metrology area. On the other hand, operators of measuring instruments must be prevented to bypass protection measures easily by using standard software tools or even by unintentional false operation.

In order to determine and test the security level of measuring equipment in a practical way, a prototype of a measuring instrument with PC has been designed and constructed during a R&D- project in PTB. Guideline in constructing the protection hard- and software were five general requirements derived from the German Law of Verification, dealing with protection against loss of data and/or manipulation of program code. They may form a general basis for pattern approval procedures of software-controlled measuring instruments in legal metrology.

A catalogue of requirements for software-controlled measuring instruments could read as follows:

1) Make sure that measurement data stored anywhere in the computer system cannot be falsified.

It covers protecting measures during runtime of certified programs as well as measures to protect data stored on floppy disks or during transmission in open networks. Manipulating, changing, deleting or adding data must be either prevented or at least marked in the dataset. Deleting of the hole dataset does not need to be prevented if one deals with repeatable measurements.

In an open computer-system like a PC, data can be falsified indirectly e.g. by changing a program. Therefore more requirements are necessary:

2) Make sure that approved, certified, or licensed software cannot be altered accidently or on purpose.

Again different measures are needed when running approved programs and during storage e.g. on a floppy disc.

3) Make sure that relevant measurement data can be accessed, processed, transmitted or displayed and safely stored in mass storage devices by approved programs only.

4) On a multi-tasking and/or multi-user system: Make sure that the relevant approved program gains highest priority. It must be ready for being called at any instant of time and must run without disturbance or interruption from other programs.

5) Make sure that measurement output data on a display unit be marked clearly as "verified measurement results".

## 3. Description of the PTB prototype

In PTB, a data security kernel for personal-computers has been developed according to the above mentioned requirements. The special features of the kernel are:

- program modules subject to verification can be loaded with high protection against manipulation,

- combinations of normal functions and functions subject to verification are possible,

- all metrological data security requirements are met on a high level in all operating phases.

Nevertheless the user of the PC does not need to dispense with the main normal functions of the PC. The kernel allows that the PC is:

- almost freely applicable for normal purposes other than legal metrology even when functions subject to verification are active at the same time,

- freely applicable for normal purposes when no functions subject to verification are active.

When running, programs and data are protected by additional hardware (Fig. 1). On the PC-board there is a program memory for firmware containing:

- software for controlling the hardware on the board,

- software for loading a program module subject to verification and for encrypting and decrypting data and programs,

- software for controlling the display layout.

The address decoder in figure 1 watches memory areas which are reserved for programs and data subject to verification. If it detects a program running in such an area it triggers the mode switch and turns the computer into a verified mode. Only in this mode the interrupt trigger is inhibited if a write access to a reserved data area occurs. Else an interrupt is sent to the CPU on every write operation in a reserved memory area. The interrupt-service-routine which in this case displays a message and turns the computer into its non-verified mode, is part of the firmware.
![](../figures/fig-p008-01.png)

Fig.1 - Master controller of the data security system

![](../figures/fig-p008-02.png)

Fig. 2- Generation of a loadable program module subject to verification

Using a CPU adapter gains highest priority for the interrupt signal. A timer triggers the control software cyclically for polling the measuring values refreshing the display etc.

Even if the computer is in the non-verified mode and the display is used for other than legal metrology purposes, a message is being displayed to prevent the observer from being deceived by a falsified screen format.

This hardware unit cannot directly prevent data or programs from being falsified during storage on floppy or hard disk. But it is required that any falsification is at least traceable afterwards. For this reason additional protection measures are necessary. In the prototype an authentification method based on the RSA algorithm [4] is applied.

As an example which was realised during a research & development project with the PTB prototype, the step by step procedure of generating and approving a protected loadable program module with a modern encryption method could read as follows (Fig. 2):

1) The manufacturer submits the compiled program code to PTB.

2) PTB would apply the RSA algorithm to the program code by means of a secret key and generate an electronic signature.

3) The manufacturer would distribute the protected program together with the electronic signature to his customers.

4) The program module subject to verification could only be started, if it were authentical. This would be verified by the data security kernel consisting of the above described hardware and firmware.

The decryption software would use another key, which would not have to be kept secret. This public key would then be applied to the electronic signature just before starting the program module subject to verification.

## 4. Conclusion

New technology in measuring instruments subject to verification requires rethinking and extending the pattern approval procedures in legal metrology. The valuation of measuring instruments with personal computers is possible today, but there are not so many experiences yet. It is not possible, however, to calculate a characteristic value for the level of data security against manipulations. The methods to calculate such values for software reliability are uncertain compared to those for hardware reliability. An objective of future R&D work is to rationalize the valuation of software-controlled measuring instruments using software tools based on artificial intelligence.

## References

[1] J. Glimm

Über die Zuverlässigkeit eichpflichtiger Meßgeräte (On Reliability of Measuring Instruments Subject to Verification),

in German

PTB-Mitteilungen 93 (1983) 1, pp. 15-20

[2] J. Glimm, U. Grottker Zuverlässigkeit von Komponenten für Meßsysteme im gesetzlichen Meßwesen (Reliability of Subsystems for Measuring Systems in Legal Metrology), in German VDI-Berichte (of TTZ'89) No 771 (1989), pp. 121-131

[3] J.D. Musa, A. Iannino, K. Okumoto Software Reliability - Measurement, Prediction, Application McGraw Hill, Singapore 1987
