---
pubid: OIML Bulletin 1998-02-29
issue: 1998/02
seq: 29
title: Other information
authors: []
lang: en
section: null
kind: article
era: image
pages: null
figures:
- file: figures/fig-p007-02.png
  page: 7
  bbox:
  - 277.0
  - 293.0
  - 606.0
  - 714.0
  width_px: 578
  height_px: 740
- file: figures/fig-p009-02.png
  page: 9
  bbox:
  - 880.0
  - 312.0
  - 1186.0
  - 630.0
  width_px: 538
  height_px: 559
source_pdf: oiml-bulletin-april-1998.pdf
series_continuation: false
---

about the staff and other expenditure. So the activity-related information is to be made accessible for EDP evaluation independently of the object.

The example of the liquid fuel dispenser will serve to illustrate the official definition of the key number for the calculation of the charges in the legal regulation (short EBKVo):

Measuring systems for liquids other than water

Measuring assemblies tested within the scope of a round trip 05.3.2.2 more than 20 l/min up to 100 l/min DM179.70 If more than two measuring assemblies exist, for the third and any additional assembly

05. 3.3.2 more than 20 l/min to 100 l/min ... DM 120.84

Table 4 Bill lines corresponding to object example given in Tables 2 and 3

<table><tr><td>Key number</td><td>Text</td><td>Number</td><td>Results</td><td>Charges</td></tr><tr><td>05.3.2.2</td><td>Liquid fuel dispenser; $ Q_{n}:&gt;20\text{ l/min}-100\text{ l/min} $ testing within the scope of a round trip</td><td>2</td><td>V</td><td>DM 359.40</td></tr><tr><td>05.3.3.2</td><td>Liquid fuel dispenser; $ Q_{n}:&gt;20\text{ l/min}-100\text{ l/min} $ from $ 3^{rd} $ dispenser</td><td>3</td><td>V</td><td>DM 362.52</td></tr></table>

In MOSEL, this selection takes place as follows:

1 Selection of the object via a menu (see Table 2);

2 Selection of the additional activity criterion (see Table 3);

3 Via a complex software algorithm the program automatically calculates a so-called quantity scale, and on the bill (for example, for five liquid fuel dispensers) the lines shown in Table 4 appear, including the number and the results V (verification).

Below the customer number corresponding to the place of installation of the liquid fuel dispensers (e.g. a petrol station in a town), the object number - in this case 0105011102 - is entered and can be evaluated by the database in many ways. Thus a measuring instrument management system furnishes more precise information about where the objects are used. From the period of validity of verification and additional information, organizational forms such as, for example, subsequent verification at regular intervals can be derived. MOSEL is based on the principle that the object definitions (cf. Table 1 ) represent the smallest information units. Accordingly, database evaluation is possible in arbitrary combinations (algebraic and logic operations). The characteristic and the input of identification criteria allow additional information to be obtained.

The central definition and provision of an object structure has far-reaching consequences. The data should be comparable over long periods of time (e.g. detailed statements on the metrological results for liquid fuel dispensers between $ Q_{\mathrm{n}}=2 0-1 0 0 \mathrm{l / m i n} $ over several years). Particular importance must therefore be attached to data maintenance. Reference lists must be consistently evaluated for all unavoidable changes.

The focus areas of the current MOSEL version 2.3 which has been used by the verification offices for some years are:

- customer master data management with a list of towns and streets, including post code, for the whole Federal Republic, the regions covered by the respective verification offices, printing routines for correspondence (labels for letters and post cards, address lists);

- making out of bills via a fourstage object menu system or by entering activities. The menu system leads the user to the definition of the object (e.g. vehicle scale from 10-50 t, liquid fuel dispenser from 20-50 l/min, sampling inspection of prepackages from 5-13 packages). Depending on the workstation, the printouts are furnished by various printers in one office;

- accounting by the different methods applied by the treasuries of the federal states Rhineland-Palatinate, Saxony and Thuringia, considering the different titles;

- statistical evaluation of the objects relevant to billing (measuring instruments and prepackage testing);

- organization of subsequent verification in subsequent verification centers specifically set up for this purpose, with work lists and printout of notice post cards;

- management of weights and scheduling, reservations, printouts of delivery notes and bills;

- planning of the use of the 50 t verification vehicle for Rhineland-Palatinate, with scheduling reservations, letters, commissions and printouts of bills.

The data of the MOSEL database system are subdivided into a master database (fixed data) and a verification office database (variable data). The master database is centrally maintained by Rhineland-Palatinate and exchanged in the case of changes (e.g. new EBKVo or updating of list of streets). The data structure of the verification office database is the

same for all agencies, only the data content being different. In 1992 and 1993, the Verification Authorities of Saxony and Thuringia adopted the MOSEL system, meaning that the existing concept had to be extended. The uniform basic software was extended by the two employees of Saxony and Thuringia responsible for software issues, who integrated the modules specific to the two federal states. To adapt the databases to the topical requirements, the MOSEL partners meet at regular intervals. At the same time, their meetings are used as a forum for general EDP problems, and solutions are found. It may be expected that other federal states will adopt MOSEL in the near future.

MOSEL is based on the 4GL-PROGRESS software. This is a relational database system which can work both as client-server and as a single station under many platforms. As in the past this database system allowed all problems of the verification practice to be satisfactorily solved, the new event-oriented version of MOSEL is also developed under PROGRESS V8. The Novell networks (version 3.12 and 4.1) with 10 to 50 users, which are used in the individual offices of the verification administrations of the federal states, have also proved to be fail-safe and reliable and thus will first be used unchanged under the new verification office database. As an alternative to a Novell server, operation of the database is also possible under an NT server.

The author expresses special thanks to Mr. Dipl. Ing. H.J. Knospe (Eichdirektion), who has realized the software, the system installation and the successful operation with extraordinary efforts and ingenious ideas.

This brief summary cannot replace comprehensive explanations, so presentations are held to further inform interested parties, who should contact the author (fax +49 671 73475) for more details.

![](../figures/fig-p007-02.png)

# Seventy-five years of metrology in the Republic of Kazakhstan

M. RYSBEKOV, President, Alma-Ata Standardization and Metrology Center (Gosstandard), Republic of Kazakhstan

In 1998 the national metrology service of the Republic of Kazakhstan celebrated its seventy-fifth anniversary.

Metrology - at all stages of its development - is of great national importance in so far as it regulates day to day practical activities in numerous fields concerning the gathering and subsequent application of measuring information.

Metrology in the Republic of Kazakhstan has a deep-rooted history: the first metrology institute was created in 1923 as the verification branch of the Main Chamber of Weights and Measures, set up at the end of the 19th century by the scientist D. Mendeleev. Initial problems addressed included the verification and marking of weights. The verification branch was then transformed into an independent chamber due to the increasingly important role it played, and has since continued to make a decisive contribution to the development of the Republic's economy.

Today, the metrology service of the Republic of Kazakhstan, which is a government department, maintains uniformity of measurements in the Republic in close cooperation with the metrology services of the CIS (Community of Independent States) countries. These institutes include:

- the Gosstandard of the Republic of Kazakhstan;

- nineteen Gosstandard centers for standardization, metrology and certification, located in large regional cities;

- a specialized state enterprise (SE "Metrology");

- the state service for standard reference materials, and

- company metrological services.

The centers, equipped with modern verification equipment, carry out state supervision of observance of metrological rules and render metrological services. SE "Metrology" develops normative documents and coordinates the work for metrological supervision in the Republic.

A uniform system of maintenance of unity of measurements functioned before the disintegration of the USSR. These basic principles have been retained, taking into account the degree of integration of the economies of the CIS countries. Since the Republic of Kazakhstan became an independent state and its industries began to develop separately, development of the aspects of metrological supervision is a condition for ensuring international competitiveness.

Metrological activity is ruled in this country by a law concerning the uniformity of measurements. This law covers the units of physical quantities, state measurement standards and measuring instruments, requirements of means, methods and results of

measurements, pattern evaluations and approvals, and verification and metrology certification of measuring instruments. SI units and other units accepted by the Gosstandard are applied within the country.

There are over eight million measuring instruments in the Republic, used for practically all kinds of measurements; these are subject to verification by Gosstandard bodies or by public and private companies' metrological services in order to establish their suitability.

The Gosstandard bodies verify the measuring instruments which are used in the realization of trade customs, post and tax operations the account of material assets and power resources, diagnosis and treatment of diseases, control of medicines, management of the environment, health and safety at work, transport and mineral mining.

Both the manufacturing and metrology servicing of measuring instruments may be carried out by the manufacturing and metrology services of public and private companies, provided that the appropriate license has been delivered by the Gosstandard.

The Republic owns seventeen national measurement standards including standards of units of weight, length, deviation from rectilinearity and flatness, pressure AC voltage, electrical capacity specific electrical conductivity temperature, acceleration at a

shock movement, and the pH unit. Besides, more than 13000 precision measuring instruments are available, thus ensuring accurate verification of the basic instruments used in the country.

The Gosstandard also has an acoustics and vibration laboratory equipped with anechoic chambers, standard verification installations and vibro transformers, ensuring verification of sound level meters and means concerning the measurement of vibration parameters not only within the Republic but also for Middle Asian CIS countries and Western Siberia. A specialized laboratory was created in the field of measurements of ionizing radiations, equipped with mobile verification installations and reference sources of alpha, beta and gamma radiation. This laboratory verifies ionizing radiation measuring instruments for Kazakhstan and Middle Asia.

To further develop a national measurement standard of units of physical quantities, the Gosstandard initiated a program of creation and development of a national reference basis until the year 2000, as detailed below:

1 Increase in accuracy of measurements of separate units of physical quantities - for example, at the level of measurement standards necessary to ensure the accuracy of measurements of time and frequency, frequency modulation, electrical resistance, etc., to a total of 18 groups of standards of separate units.

2 The expansion of the measurement range of quantities - in the fields of measurement of force, pressure and temperature.

3 The introduction and development of new kinds of verification not previously carried out in the Republic, including instruments for measuring deviations from

roundness, gear wheel parameters, external and internal sizes, ultrasonic and electromagnetic flowmeters of liquids and other devices.

This program stipulates stepby-step implementation of 32 measurement standards, taking into account their rational accommodation in regional centers for standardization, metrology and certification.

The criteria for maintenance of uniformity and accuracy of measurements are increasing in line with the growing need to closely define the composition and properties of substances and materials with the development of industrial production, due to the complex use of raw materials, the creation and development of modern materials and a rational expenditure of resources.

The national service of standard reference materials carries out the development and certification of standard reference materials on ores and alloys of non-ferrous metals; the main consumers of these materials are, in addition to Kazakhstan companies, enterprises both within and outside the CIS countries, which use the raw materials and processed products of the Republic.

Changing market mechanisms led to the need to revise the sphere of national metrological supervision and to create a voluntary professional, competent and profitable non-governmental verification service structure which guarantees the dissemination of physical quantities from the measurement standards to working measuring instruments. The creation in the Republic of the "metrological services" market will contribute to this evolution.

Understanding the role of ensuring the uniformity of measurements is vital in order to improve international cooperation; to this end the Gosstandard is co-executor of a program for the development of measurement standards, standard reference materials of composition and properties of substances and materials in the framework of the CIS Interstate Council for Standardization, Metrology and Certification.

Metrological cooperation agreements are ongoing both with CIS countries and with foreign institutes, and extend to the NIST (USA), to the Turkish Institute of Standards (TSE), to the Iranian Standards and Industrial Technology Institute (ISIR), and to the PTB in Germany; an important joint project was undertaken with the PTB to create a "National Mass Laboratory". Within the framework of this cooperation, the Gosstandard has accepted to participate in international intercomparisons of a 1 kg unit of measurement. Comparisons resulted in the fact that the national standard of this mass is on the same level as that of the European countries.

In 1994 the Republic of Kazakhstan became an OIML Member State; participation in OIML activities enables the ideas of the most representative international metrological organizations to be implemented, and OIML Recommendations provide appreciable support in the work of the Republic's metrological services.

The objective of the Gosstandard of the Republic of Kazakhstan is to continue to actively participate in the work of international metrological organizations (such as the OIML and COOMET) in order to ensure effective utilization of advanced scientific and technical experience in the field of maintenance of uniformity of measurement.

![](../figures/fig-p009-02.png)
