---
pubid: OIML Bulletin 2022-02-04
issue: 2022/02
seq: 3
title: Autonomous driving − Overview and challenges
authors:
- Stefan Kothe, Sascha Meyne
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 16
  to: 18
pdf_pages:
  from: 17
  to: 19
figures:
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 1819.0
  - 2407.0
  - 1881.0
  - 2479.0
  width_px: 51
  height_px: 60
- file: figures/fig-p019-01.png
  page: 19
  bbox:
  - 423.0
  - 1605.0
  - 1651.0
  - 2480.0
  width_px: 1024
  height_px: 729
source_pdf: oiml_bulletin_april_2022.pdf
series_continuation: false
---

# Autonomous driving − Overview and challenges

**Stefan Kothe, Sascha Meyne**

16 Imagine you are sitting alone in your car, enjoying your favorite book, while your car smoothly navigates through traffic-filled roads and takes you safely home...

## 1 Introduction

Considering the current developments in the field of autonomous driving, it is not unlikely that a scenario such as this will become reality within the next few years. But on the path to a successful market introduction there are various non-technical questions of ethical and legal dimensions. The discussions and answers to these questions will be instrumental for a broad acceptance of this emerging technology.

## 2 The taxonomy and current state

of autonomous driving systems Assisted driving functions such as lane centering (LC) or adaptive cruise control (ACC) have been in use for over two decades. A taxonomy of the different levels of automation was defined by SAE International (formerly the Society of Automotive Engineers, SAE) in their Standard J3016 [1]. It differentiates between Level 0 (no driving automation), Level 1 (driver assistance, e.g., LC and ACC), Level 2 (partial driving automation), Level 3 (conditional driving automation), Level 4 (high driving automation), and Level 5 (full driving automation).

Driving automation systems for restricted operational domains are beginning to appear in production vehicles. The first type approval of a Level 3 system was granted to Mercedes-Benz’s Drive-Pilot in 2021 in Germany [2]. The scope of the system is the guidance of the vehicle on a motorway at velocities up to 60 km/h. Earlier that year, the UNECE Working Party 29 (WP.29) Regulation No. 157 - Automated Lane Keeping Systems (ALKS) [3] became effective, providing a harmonized basis for the type approval of such systems.

Equivalent international regulations are currently being developed for vehicles with Level 4 systems [4]. On a national scope, in July 2021 Germany passed the Act on Autonomous Driving [5, 6], which represents the first legal framework for the (national) introduction of highly automated vehicles worldwide.

## 3 The systemic dimension of autonomous

driving Autonomous driving (AD) functions are based on a complex system consisting of a multitude of different sensors, software components (such as Artificial Intelligence (AI) and algorithms), and actuator technology. The AI components responsible for vehicle guidance are of particular interest in safety-related contexts.

Machine-learning techniques are commonly used in the field of autonomous driving. This category of AI learns correlations between an input and an interpretation based on training data. The trained component is validated by a separate set of test data. A challenge for machine learning is the preparation of correct, representative, and non-discriminating sets of training and test data. Because it is very difficult to trace and understand the decision-making of the trained AI system, trust in its decisions relies on the quality of the training data set. The high number of different sensors utilized in AD systems and the fusion of their respective data streams adds to the complexity of this endeavor.

This same fusion of data from various sources represents a strong point of many AD vehicle designs. Sensors such as cameras, radars, lidars, ultrasonic sensors, inertial sensors (IMUs), satellite navigation (GNSS), and V2X-connectors (car to everything) present different advantages and disadvantages. For example, the performance of a camera is reduced in rain, fog, and snow. These conditions, however, have negligible impact on the operation of radar sensors. In turn, radars cannot obtain detailed information on an object’s shape and texture. While many vehicle designs rely on cameras and radars, lidar sensors can add complementary capabilities. Reference [7] provides a technical overview of sensor data fusion.

TRAFFIC Autonomous driving − Overview and challenges STEFAN KOTHE, SASCHA MEYNE, ROBERT WYNANDS AND THORSTEN SCHRADER Physikalisch-Technische Bundesanstalt (PTB) Berlin and Braunschweig, Germany*

* ORCID numbers of the authors (https://orcid.org):

Stefan Kothe: 0000-0001-6255-3581 Sascha Meyne: 0000-0002-0347-1663 Robert Wynands: 0000-0002-4518-9703 Thorsten Schrader: 0000-0002-7073-2106

17 there are different numbers of potential victims involved in each action’s prospect? Will the safety of the vehicle’s passengers be rated more highly by the vehicle? Is it possible to anticipate these situations on an abstract level and pre-decide them on a technical level? Should this even be done? These moral dilemmas are the focus of complex ethical discussions [9] and cannot be answered in this article. However, they are crucially important for the future development of legislation and also to ensure public acceptance of this new technology. An example of a law which addresses these situations is given in the German Act on Autonomous Driving which states that the vehicle’s system must not take any personal attributes into account when deciding on a course of action ([5] Section 1e, Paragraph 2 (2c)). In addition to these ethical questions, there are also legal aspects to be considered. The international acceptance of vehicle type approvals rests on the 1968 Vienna Convention on Road Traffic [10]. It stipulates that every vehicle shall have a driver in control of the vehicle. The German law therefore requires a technical supervisor (in the vehicle or in a remote location) who can control the vehicle if needed [5], but one could argue that in the long run maybe the Convention needs to be adapted to allow fully driverless operation. Traditionally, the driver carries a large part of the responsibility regarding liability. But who will assume this responsibility in the case of accidents involving vehicles driven in fully autonomous mode? The vehicle’s owner, the manufacturer as a company, or the programmer who developed the algorithms guiding the vehicle?

Finally, we would like to raise a question that is intended to encourage discussion among the readers of this edition of the OIML Bulletin and indeed among all OIML stakeholders:

What can or should be the role of legal metrology (and therefore of the OIML) in the context of the emerging validation methods for autonomous vehicles?

From the point of view of (systemic) metrology, there are many possibilities to contribute to the development of precise, reproducible, and reliable validation methods. The question of explainable AIs could benefit from our experience in the field of traceability. Is that sufficient (or necessary) to derive a mandate for the inclusion of automated vehicles into the realm of legal metrology?

The authors welcome feedback on this article and are keen to learn the experiences of readers in this field. -

## 4 Validation of autonomous driving functions

Validation concepts for ADAS/AD vehicles (especially those of Levels 4 and 5) must accommodate the complexity that is inherent in an inhomogeneous set of sensors. Current approval guidelines for non-automated vehicles assume that in real traffic conditions everyone in possession of a driver’s license can master the scenarios examined during vehicle validation. Consequently, the test cases exclusively focus on the validation of the vehicle under test. However, for autonomous systems the vehicle-guiding AD functions must also be tested as part of the complete system. Therefore, new test concepts must be established.

Current testing methods verify the safety of vehicles by focusing on the quality of AI training data and on demonstrations of the vehicle’s safety by driving millions of accident-free (virtual) test kilometers. The WP.29 Regulation tackles the challenge with a multi-pillar approach. In [4] a combination of scenarios-cataloguebased virtual testing, physical testing on tracks and in real-world traffic, as well as audits and assessments of the testing strategies themselves are proposed. The testing methods are complemented by in-service monitoring and reporting to gain insights from field data, such as failures and accidents. The actual translation of these concepts into legal requirements also raises interesting research questions from a metrological point of view.

## 5 Open questions

Recent studies conclude that the number of accidents – especially fatal ones – in urban and interurban areas will be significantly reduced by the introduction of autonomous vehicles. It is expected that approximately half of the accidents in both domains will be prevented following a complete transition towards autonomous vehicles [8]. So, ethics alone already mandates the introduction of autonomous vehicles.

Nevertheless, situations in which people will be injured are inevitable. This raises another ethical question. We can assume that future vehicles will be able to react faster than any human driver and will in addition have a more comprehensive perception of the situation. But how shall an autonomous vehicle react in a situation where an accident can no longer be prevented or avoided? Especially situations in which an evasive action might save one person but cause fatal harm to another. How should the vehicle react when

![](../figures/fig-p018-01.png)

18

[6] Federal Ministry for Digital and Transport, 2021, Germany will be the world leader in autonomous driving, available at: https://www.bmvi.de/ SharedDocs/EN/Articles/DG/act-on-autonomousdriving.html, accessed 2022-02-15.

[7] Wang, Zhangjing; Wu, Yu; Niu, Qingqing; 2020, Multi-Sensor Fusion in Automated Driving:

A Survey; IEEE Access, Vol. 8 p. 2847-2868.

[8] Rösener, Christian; Sauerbier, Jan; Zlocki, Adrian; Eckstein, Lutz; Hennecke, Friederike; Kemper, Dirk, Oeser, Markus; 2019, Potenzieller gesellschaftlicher Nutzen durch zunehmende Fahrzeugautomatisierung, Berichte der Bundesanstalt für Straßenwesen, Fahrzeugtechnik, Heft F 128, available at: https://bast.opus.hbznrw.de/opus45-bast/frontdoor/deliver/index/docId/ 2140/file/F128_barrierefr+ELBA+PDF+neu.pdf, accessed 2022-02-15.

[9] Federal Ministry for Digital and Transport, EthikKommission: Automatisiertes und vernetztes Fahren, 2017, available at:

https://www.bmvi.de/SharedDocs/DE/Publikatione n/DG/bericht-der-ethik-kommission.pdf?__ blob=publicationFile, accessed 2022-02-17.

[10] Convention on Road Traffic, Nov. 8, 1968, 1042 U.N.T.S. 15705, available at: https://treaties.un.org/ Pages/ViewDetailsIII.aspx?src=TREATY&mtdsg_no =XI-B-19&chapter=11&Temp=mtdsg3&lang=en, accessed 2022-02-15.

## 6 References

[1] SAE International (2018). Surface vehicle recommended practice – Taxonomy and definitions for terms related to driving automation systems for on-road motor vehicles. USA; 2018.

J3016_201806.

[2] Kraftfahrtbundesamt, 2021, KBA erteilt erste Genehmigung zum automatisierten Fahren, Pressemitteilung Nr. 49/2021, available at:

https://www.kba.de/DE/Presse/Pressemitteilungen/ Allgemein/2021/pm49_2021_erste_Genehmigung_a utomatisiertes_Fahren.html, accessed 2022-02-14.

[3] UN Regulation No. 157 - Automated Lane Keeping Systems (ALKS), 2021, Uniform provisions concerning the approval of vehicles with regard to Automated Lane Keeping Systems, Revision 3, E/ECE/TRANS/505/Rev.3/Add.156.

[4] VMAD - 23rd session, 2022, New Assessment/Test Method for Automated Driving (NATM), UNECE Wiki, available at https://wiki.unece.org/display/ trans/VMAD+-+23rd+session, accessed 2022-02-17.

[5] Gesetz zur Änderung des Straßenverkehrsgesetzes und des Pflichtversicherungsgesetzes – Gesetz zum autonomen Fahren, Bundesgesetzblatt Teil 1, Nr. 48 vom 27.07.2021.

Photo: PTB

![](../figures/fig-p019-01.png)
