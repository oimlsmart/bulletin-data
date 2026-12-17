---
pubid: OIML Bulletin 2015-03-02
issue: 2015/03
seq: 2
title: Traceability and computerization of alcoholometric tables
authors:
- Evelyne Chanson
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 13
pdf_pages:
  from: 6
  to: 14
figures:
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 268.0
  - 271.0
  - 966.0
  - 699.0
  width_px: 582
  height_px: 357
- file: figures/fig-p011-02.png
  page: 11
  bbox:
  - 1089.0
  - 272.0
  - 1802.0
  - 695.0
  width_px: 595
  height_px: 352
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 267.0
  - 257.0
  - 798.0
  - 963.0
  width_px: 443
  height_px: 588
- file: figures/fig-p012-02.png
  page: 12
  bbox:
  - 956.0
  - 271.0
  - 1736.0
  - 755.0
  width_px: 650
  height_px: 403
- file: figures/fig-p014-01.png
  page: 14
  bbox:
  - 774.0
  - 2071.0
  - 1103.0
  - 2491.0
  width_px: 274
  height_px: 350
source_pdf: oiml_bulletin_july_2015.pdf
series_continuation: false
---

# Traceability and computerization of alcoholometric tables

**Evelyne Chanson**

## Abstract

The alcoholometric tables are still used around the world by wine and spirits professionals, and were originally published by the OIML in 1973 under the reference OIML R 22, which included a mathematical model and a specification. The Recommendation was followed by a European Directive in 1976. However, both the original OIML document and other official documents, models and specifications are reproduced with inaccuracies, or even errors.

The computerization of these tables has therefore become a necessity for wines and spirits professionals. To develop a program that meets OIML R 22 and its specifications for reliable and legitimate computerized tables, research was conducted on the traceability of the proposed model and its validation to ensure that the model was effectively leading to the first tables published by the OIML.

The work described in this article confirms the mathematical model and the specifications for generating the alcoholometric tables. A dedicated computer program was developed, allowing reliable and compliant computerized tables to be generated. This program allows both the mathematical model and some constants used in the original specification to be varied in order to check the impact on the accuracy of the calculated data. It also underlines the inaccuracies related to the use of interpolation methods unduly recommended in some tables, or to an incorrect glass expansion coefficient for the alcoholmeter.

The results of this work and particularly the dedicated program can be used as a basis for reviewing the resulting regulations and official documents.

Key Words: Alcoholometric tables, Computerization, Wines, Spirits, OIML R 22 Traçabilité et informatisation des tables d’alcoométrie Les tables d’alcoométrie, encore très utilisées par les professionnels de vins et spiritueux du monde entier, sont issues d’une Recommandation de l’OIML datant de 1973 qui a publié un modèle mathématique et un cahier des charges, dont découlent ces tables. La Recommandation a été suivie d’une Directive européenne en 1976. Cependant, aussi bien dans le document original de l’OIML que dans les autres documents officiels, le modèle et le cahier des charges sont reproduits avec des imprécisions, voire des erreurs.

L’informatisation de ces tables est donc devenue une nécessité pour les professionnels des vins et spiritueux. Afin de développer un programme respectant la R 22 et son cahier des charges pour disposer de tables informatisées fiables et légitimes, il a été entrepris une recherche sur la traçabilité du modèle proposé et sa validation pour s’assurer que le modèle conduisait bien aux premières tables publiées par l’OIML. Les travaux décrits dans cet article ont permis de confirmer le modèle mathématique et le cahier des charges permettant de générer les tables d’alcoométrie. Il a été développé un programme informatique spécifique permettant de générer des tables informatisées fiables et conformes à la réglementation. Ce programme permet de faire varier aussi bien le modèle mathématique que certaines constantes utilisées dans le cahier des charges original, afin d’en vérifier l’impact sur les données des tables. Il fait aussi apparaître les imprécisions liées à l’utilisation de méthodes d’interpolation indûment recommandées dans certains guides, ou à la prise en compte incorrecte du coefficient de dilatation du verre de l’alcoomètre. Les résultats de ces travaux et en particulier le programme développé peuvent servir de base à des fins de révision de la réglementation et des documents officiels qui en découlent. Mots clés : Tables d’alcoométrie, Informatisation, Vins, Spiritueux, OIML R 22

## 1 Introduction

### 1.1 The use of alcoholometric tables

For over a hundred years professionals in the field of spirits and other alcoholic drinks around the world have needed tables to perform the necessary conversion calculations for certain production activities or production quality controls: conversion of density, alcohol and volume depending on the temperature, measurement of the volume of barrels, measurement of the liquid volume in barrels, etc.

These tables are also used for all commercial transactions and alcohol statements. Therefore, they are essential not only for wine and spirits professionals but also for regulators (e.g. Customs) or agencies that authenticate the volume of pure alcohol content before shipping containers of alcohol sold in bulk.

OIML R 22 Traceability and computerization of alcoholometric tables EVELYNE CHANSON, EC Consulting, France 5 Cet article est également disponible sur simple demande dans sa langue d’origine, le Français (écrire à bulletin@oiml.org).

6 equation which contains 60 constants. From this model, it is possible to calculate 20 tables of various conversions, described in Annex I of the Recommendation, as well as the methodology for reconstructing these tables. The parameters found in these tables are summarized in Table 1. A summary of the functions of these tables is given in Table 2.

(1) Tables for which the density measurements (r) were made with a borosilicate glass apparatus, wherein the cubic expansion coefficient of the glass is

## 10 × 10-6 °C-1

(2) These two tables give, in cubic decimetres, the volume (V) at 20 °C of pure ethanol contained in 100 dm3 of a mixture of known alcoholic strength by mass or volume at the Celsius temperature t, assuming that the volume of 100 dm3 was measured by a steel container calibrated at 20 °C. The cubical coefficient of expansion of steel is 36 × 10-6 °C-1.

(3) These two tables give, in cubic decimetres, the volume (V) at 20 °C of pure ethanol contained in 100 kg of a mixture of known alcoholic strength by mass or by volume at the Celsius temperature (t) (it is assumed that the weighting took place in air whose density was 1.2 kg/m3, by means of weights characterized by the conventional value of the result of their weighting in air - see OIML R 33).

OIML R 22 is associated with the publication of Tables I, II, IIIa, IIIb, IVa, IVb, Va and Vb only.

### 1.3 Mathematical model published by the OIML

The original OIML publication, in French, reproduced the equation leaving some ambiguities in the formula. This work was the object of a European Directive of 1976 (76/766/EEC) [4], in which the equation was deferred, but left some ambiguity about the formula. In addition, a constant is different from that published in OIML R 22.

### 1.2 Origin of alcoholometric tables

Among all the existing tables for use in the field of beverages, the alcoholometry tables allow the conversion of the measurement of the density, alcohol and volume, depending on the temperature.

All the alcoholometric tables result from OIML R 22 [1]. This Recommendation originates from work described and summarized by Wagenbreth in two OIML Bulletins in 1973 [2], [3]. It selected a mathematical model, which is called here “Wagenbreth’s model”, to generate these tables. This model is based on an Table 1 Summary of parameters used in OIML R 22 Table 2 Summary of the synthesis functions of the alcoholometric tables of OIML R 22

7 In most cases, the tables contain reprographic errors, partially corrected in new editions.

In the latest revision of the French alcoholometry Guide (6th edition 2015), obvious errors still exist, including the following two examples:

page 67, 8 % vol. and 3 °C, the value of 9.6 % vol. is given, clearly erroneous; given the proximity values, the value should be 9.5 % vol., as shown in other official tables.

page 253, the scale of (q) should not read from 60 to 60.9 % vol., but from 70 to 70.9 % vol.

Many more errors can be found in the earlier editions which are still in use.

Computerized charts have been developed for personal use, but by copying data from the “paper”

tables, and therefore with the risk of errors.

The French Bureau of Metrology of the Ministry of Economy, Industry and Digital DGE - SQUALPI confirms that the tables of alcoholometry guide edited by Oudin library were never verified. The publisher only received a publishing license. The tables published in this guide cannot be considered as “Official”. Only the mathematical model with the equation and constants, reproduced in Directive 76/166 EEC [4] can be considered as official.

The risk of errors related to incorrect data published in tables, misinterpretation of these tables or misreading can have a significant financial impact on commercial transactions, control of production, or on the statements of pure alcohol stocks.

Moreover, according to the accuracy of the tables, it is sometimes necessary to perform interpolation to improve the accuracy. These calculations may be required by regulations, production specifications or imposed by the final customer. In this case, the risk of errors related to wrong interpolation is even greater.

## 2 Objectives of the work - methodology

and results

### 2.1 Objectives

The main objective is to develop a specific program to generate the alcoholometric tables as computerized databases, while respecting OIML R 22.

To establish the specifications of the program, given the elements set out in 1.3, it was necessary to confirm the equation and associated constants, then check out some assumptions which were not specified in the original document (such as rounding rules).

This article presents the results of the initial research and the methodology for developing such a program.

It also presents some additional work that was done Directive 2011/17/EU [5], although repealing Directive 76/766/EEC, does not include the equation and constants, but surprisingly, maintains the reference to the equation in the 1976 Directive repealed.

Moreover, neither of the two Directives considers a formula for the density conversion, involving the conventional value of the cubic expansion coefficient of sodalime glass specific to alcohol hydrometers and recommended by the OIML. This formula is needed to calculate some of the alcoholometric tables including Table VIIIb: conversion of volumetric alcoholic strength at 20 °C.

The equation and constants reproduced in various official documents (sometimes with differences from the original formula) almost never refer to the correction calculation related to the coefficient of cubic expansion of the glass. This is the case of Regulation (EEC) No. 2676/90 [6] which covers the Community analysis methods for the wine sector or the collection of wines analysis methods published by the International Office of Vine and Wine (OIV) [7].

### 1.4 Reliability and legitimacy of the available

alcoholometric tables Among the existing tables, we can mention:

1) The Practical Guide of alcoholometry published by Adm. P. Oudin [8] in French, in paper format, is used throughout France and in many other countries.

It identifies a number of conversion tables, including Table VIIIb, specific to the conversion of alcohol measurement depending on the temperature, and which also contains the factor for volume correction as a function of volume fraction (q) and temperature. It also contains Table IVa, giving the correspondence between the density (r) and the alcoholic strength by volume (q) expressed in % volume at 20 °C. A new edition, the 6th was published in 2015.

In this guide, in Table VIIIb the conversions of alcohol measurement (q) depending on temperature are reported with intervals of respectively 0.1 % vol. and 0.5 °C, and the volume correction factors depending on (q) and temperature are reported with intervals of respectively 1 % vol. and 1 °C.

2) Luxembourg has published a document in five languages including French, English and German, containing Table VIIIb [9] with the same interval. Volume correction factors are not reproduced in this table.

3) The Swiss Federal Administration also issued an alcohol conversion table depending on temperature.

It is simplified compared to the previous ones, offering only conversions of (q) with an interval of 0.5 % vol. and temperature of 1 °C. Volume correction factors [10] are not reproduced either.

8 of the constants involved and to clarify the methodology to follow up.

Good writing of the equation and associated constants, which led to the publication of tables published in OIML R 22, is given in Figure 1 (see opposite).

It could be inferred that the rounding rule used by the OIML and especially for Table VIIIb, is to round the decimal from the 2nd decimal place, as does a default spreadsheet, when no other rule is imposed.

Thanks to the computerized recording of 98000 data of Table VIIIb from the Practical Guide of alcoholometry [8], the comparison of these values with those of Table VIIIb generated by the program showed that 192 values presented a deviation of +/– 0.1 % vol.

In fact, these differences are absolute values between 0.049 and 0.051 % vol. In the table published by Luxembourg, the differences are almost all the same. However, compared to the Swiss official table, only four differences remain among the 19 values which can be compared. An extract from the comparative is given in Table 3.

These results confirm the origin of the errors, presumably typographical and their propagation by duplication, in several documents including the Practical Guide of alcoholometry.

### 2.3.2 Comparison of the OIML mathematical

model with that of H. Bettin & Al.

The mathematical model proposed in OIML R 22 uses an international standard temperature IPTS-68, which was replaced in 1990 by the ITS-90 standard. It justified the work undertaken by Bettin H. & Spieweck F. [13] in 1990 to propose another equation and the associated constants. Based on this work, the maximum difference found for the values of table Ia, which is obtained directly from the equation, would be only 12 × 10-6 kg/m3.

In 2006 at a conference in Brazil on metrology, Rezende Zucchini R. & de Souza Themudo [14] presented a comparison of these two models. Since this publication includes transcription errors of the constants in the equation, it is best to refer to the original document of Bettin H. & Al.

The program developed in our work has tested this model and compared the results, especially for Tables Ia and VIIIb.

For Table Ia, the differences are greater than those announced by Bettin & Al. Many values exceed

## 12 × 10-6 kg/m3. The maximum calculated difference is

0.0035 kg/m3 and is in a low temperature range (&lt; –15 °C).

Figure 2 shows the ranges of values for the differences.

after development of the computer program, such as the impact assessment of certain assumptions used in the Recommendation, the test of a newer mathematical model, as well as recommendations for proper use of the tables.

### 2.2 Methodology

In the original edition of R 22, the OIML published the first tables (up to Table Vb) and gave the applicable steps to find all the tables.

Some constants of the equation are given with 23 decimals and 16 significant digits. In the 70’s, the programming languages (such as FORTRAN IV) took into account all the significant digits. However, current languages and common calculation sheets only use 15 significant digits, which can create rounding errors. The OIML has not provided the rules for rounding:

all values are presented with a single decimal in the tables published with OIML R 22. Given the absence of an international rounding rule, this creates additional uncertainty.

The generation of these tables has required the development of a sophisticated computer program that takes into account and stores 23 decimals and 16 significant digits.

The resources selected for this program are: C++ /11 that uses a standardized specific library for calculations of “large numbers” BOOST [11], C++ library and interface to the C library “MPFR”, and GNU (Lesser LPG) based on the ANSI/IEEE-754 (standard for doubleprecision floating-point arithmetic). “BOOST” is distributed as a free software license “Boost Software License” [12].

The program was designed so that a number of factors could be varied, in order to study their influence on the final result: the number of significant digits, the rounding method, the mathematical model, the step of the parameters and the coefficient of the cubic expansion of the glass.

### 2.3 Results

### 2.3.1 Validation of the model proposed in

OIML R 22 This program generated tables up to VIIIb (the conversion table of the alcoholic strength by volume measured at a given temperature, to report it at 20 °C). Comparing the overall results of the first five tables with those published by the OIML has allowed the original equation to be corrected, to confirm the values

9 Figure 1 Good writing of the equation and associated constants. Values of n and m: n = 5, m1 = 11, m2 = 10, m3 = 9, m4 = 4, m5 = 2 Table 3 Comparison of the Table VIIIb values generated by the program with a few tables published (Values in bold and grey are those that differ from those obtained with the developed program)

10 obtained from Tables IIIa or IVa to generate respectively Tables VIIIa and VIIIb.

As stipulated in NF B 35-512 [15], depending on the hydrometer’s type of glass used for measuring, its volumetric expansion coefficient may differ. In this case, it is necessary to recalculate the value indicated by the aerometer R’ using the following equation: R = R’ [1 + (0.000025 – g) (q – t), for which q is the measured temperature in °C and g is the cubic expansion coefficient at a given temperature t (generally 20 °C). When looking to determine the volumetric alcoholic strength and in the case of a density measurement with an aerometer R’ at temperature q, after calculation of R, Table VII allows the conversion in volumetric alcoholic strength at temperature q, and then Table VIIIb allows the volumetric alcoholic strength at 20 °C to be obtained.

Typically, the measurement of the volumetric alcoholic strength is made with an alcoholmeter. In this case, we must first find the density equivalent R’ using Table II and then calculate R, applying the above equation, and continue to obtain the previous conversions by volume at 20 °C. Apart from the conventional value of the coefficient chosen in OIML R 22 to establish the tables, different coefficients have been found in the literature, among others 23 × 10-6 and 27 × 10-6. The program developed in this work allows the cubic expansion coefficient of the glass used to be varied. We therefore investigated the impact of replacing the conventional value of these two values in Table VIIIb.

Indeed, for a relatively small difference of 2 × 10-6, the observed differences are very important and can reach 1.5 % vol.

However, the accuracy achieved at 10-2 kg/m3 can be considered as sufficient for the practical use of this Table. As regards Table VIIIb, the calculations of the difference of volume fractions from the two corrected mathematical models (Wagenbreth and Bettin), lead to a maximum difference of 2.5 × 10-2 % vol. It should be noted that the most significant differences (&gt; 0.01 % vol.) are all for measuring temperatures below 11 °C. Figure 3 shows the ranges of values for the differences. In view of the desired accuracy of 0.01 % vol., the model proposed by Bettin & Al. can be considered as identical to the one proposed in OIML R 22.

### 2.3.3 Visual representation of Table VIIIb values

Table VIIIb provides alcohol conversion data depending on temperature. Overwhelmingly we observe a regular interval of 0.1 % vol. between two data. Nevertheless, these intervals are sometimes 0 % vol. or 0.2 % vol. and more rarely 0.3 % vol. Specific software has coloured the data according to the interval value. Interval values that are different from 0.1 % vol. are coloured. Surprisingly, clover shapes appeared, represented in Figure 4.

### 2.3.4 Impact of the value of the cubic expansion

coefficient of glass The cubic expansion coefficient of glass chosen in OIML R 22 is a conventional value of 25 × 10-6. It is used in an additional equation to correct volumetric mass values Figure 2 Highlighting the differences between the values obtained for Table Ia with the mathematical models of Wagenbreth and Bettin

- White zone: differences are less than 0.000012 kg/m3

- Lighter grey zone: differences are between 0.000012 and 0.001 kg/m3

- Darker grey zone: differences are between 0.001 and 0.003 kg/m3

- Black zone: differences are larger than 0.003 kg/m3 Figure 3 Highlighting the differences between the values obtained for Table VIIIb, with the mathematical models of Wagenbreth and Bettin

- White zone: differences are less than 0.001 % vol.

- Lighter grey zone: differences are between 0.001 and 0.01 % vol.

- Darker grey zone: differences are between 0.01 and 0.025 % vol.

![](../figures/fig-p011-01.png)

![](../figures/fig-p011-02.png)

11 Some examples of calculations of the volume correction factor by comparison with the values of the Guide, with and without interpolation, are reported in Table 4.

These examples show that it is more accurate to calculate this factor for all values of (q) and temperature, as a computer program can, incorporating Table II of alcoholometry. Otherwise, it is preferable to indicate the value of the volume correction factor for all values of (q) and temperature, and not encourage the user to apply a method of interpolation.

## 3 Conclusions

This work shows the need to change the tools used by professionals for the characterization of the alcohol content of wines and spirits. The computerization of alcoholometric tables through programs can ensure greater reliability and traceability, compared to conversions and calculations done manually.

Indeed, in this research, numerous copying errors were highlighted in tables regarded as official by many users, including official bodies. It was shown that certain guidelines for the extrapolation of the correction factor of the volume which depends on the alcoholic strength and temperature are incorrect.

It was also shown that OIML R 22, European regulations resulting from it and other official documents describe the mathematical model imprecisely and in an incomplete and sometimes erroneous manner [4]

[5] [6].

For example, Figure 5 highlights the temperature zones and alcoholic strength for which the differences are the most important when comparing the values in Table VIIIb calculated with a cubic expansion coefficient of 23 × 10- 6 instead of 25 × 10-6 (conventional value used in OIML R 22).

In the case where the cubic expansion coefficient of the glass used to make the hydrometer is not 25 × 10-6 at 20 °C, Table VIIIb provides an incorrect response in a wide temperature range.

### 2.3.5 Calculation of the volume correction factor

When measuring the volume of a hydro-alcoholic solution at a given temperature, it is necessary to apply a correction to know the volume at 20 °C.

These correction factors are partly reported in Table VIIIb of the Practical Guide of alcoholometry, only for integer values of alcoholic strength by volume and temperature.

The Guide provides a method of interpolation (page 25 of the 6th edition) to calculate the volume of corrections for intermediate values. Indeed, the method proposed in the Guide works with the example, but this is not the case with all values, as will be demonstrated here.

Table II of OIML R 22 allows the density (r) of a hydro-alcoholic solution to be determined, after measurement of the alcoholic strength by volume (q) and temperature (t). The volume correction factor can therefore be calculated by the ratio of (r) at measured temperature (t) and (r) at 20 °C.

Figure 4 Extract from the imaging differences in steps between two correction values of the alcoholic strength in volume from Table VIIIb Figure 5 Highlighting the differences between the values obtained for Table VIIIb with a coefficient of cubic expansion at 23 × 10-6 instead of the conventional value of 25 × 10-6

- White zone: differences are less than 0.1 % vol.

- Shaded area from light to dark: differences range from 0.1 to 1.5 % vol.

![](../figures/fig-p012-01.png)

![](../figures/fig-p012-02.png)

12 The program developed in this work can be used, should the mathematical model be re-examined or come into question, as suggested in the report of the CIML in 2003 [16].

These tables can therefore be used as computerized databases in software for wine and spirits professionals (producers, traders, brokers, laboratories, computerized management providers of production, customs, etc.).

They are currently used in LABOX®, a software program dedicated to alcohol and volume conversions depending on temperature, which also performs other useful calculations for spirits professionals such as the calculations for increasing or reducing the alcohol content of spirits, taking into account the volume contraction of the calculation or the census of pure alcohols in stock.

It is also possible with the program, which served as the basis for this work, to increase the accuracy of the values obtained with the use of the tables with a reduced interval. For example in Table VIIIb, we can change the 0.1 % vol. into 0.01 or 0.05 % vol. and replace the temperature interval of 0.5 °C by 0.1 °C.

However, the tables generated will be larger. An interval of 0.1 °C will lead to the number of values of the table to be multiplied by 5 (500 000 values, versus about 100 000 currently in the Practical Guide of alcoholometry). If the interval of (q) changes to 0.05 % vol., the multiplication factor will be 5 and 10 with an interval of 0.01 % vol. This amount of data would make the use of paper tables extremely tedious. Access to this level of accuracy is easy with the use of the computer program. This practical difference is an ultimate justification of the need to computerize the alcoholometric tables for wine and spirits professionals.

The work undertaken has helped redefine the formal mathematical model: equations and values of the constants used by the OIML and rounding rules.

This work can serve as the basis for a revision of OIML R 22 and an update of the resulting documents.

The design of the program developed for this work allowed a number of factors to be varied and to study the impact on the values of the tables.

Factor changes studied during this work led to the following:

1) The model proposed by Bettin H. [13], simpler and more recent than the one proposed in OIML R 22, given the generally necessary accuracy, can be considered as achieving the same results. For Table Ia, the density differences are below 10-2 kg/m3. For Table VIIIIb, the differences are less than 0.01 % vol., with the exception of a very small temperature and volume fraction range between 16.2 and 17 % vol.

and –20 °C at –17.5 °C, for which the accuracy is between 0.01 and 0.025 % vol.

2) Tests of the change in the cubic expansion coefficient of soda-lime glass showed that it is important to check that the cubic expansion factor of hydrometers and alcoholmeters used for the measurement is really 0.000025. Otherwise, the use of Table VIIIb may become inadequate.

Comparison of the tables generated by the computer program, developed specifically for this work, with the first tables published by the OIV and Table VIIIb published in paper guides, demonstrated that the program was reliable and that the tables obtained with it comply with the regulation, as they result from the specifications of OIML R 22.

Table 4 Comparison of the calculated factor volume correction using Table II of alcoholometry and the method proposed in the Practice Guide of alcoholometry

13 Thanks Thanks to the two software engineers who developed the computer program needed for this work: Chanson P. et Salgado R.

(*) (Company Object Profil, Santiago, Chile), with the participation of Delassus R. (Company Qucit, Bordeaux, France) and the advice of Boillet K. (manager of Hexasolutions 3D, specialist in software development, including LABOX ®).

Thanks to the company Dujardin-Salleron (France) for the documentation on hydrometer and alcoholmeter manufacturing. - (*) SALGADO Ronie: Also a student researcher in computer science and software engineering at the University of Chile, Faculty of Physical and Mathematical Sciences. Was awarded the 2nd price “ACM ICPC Chile Programming Competition” in November 2013 and the 3rd price at the “11th Innovation Technology Awards of Cambridge” (ESUG 2014) - roniesalg@gmail.com.

## References

[1] OIML R 22:1975 International alcoholometric tables

[2] WAGENBRETH H., Etablissement des tables d’alcoométrie internationales – Mesures et calculs, Bulletin de l’Organisation Internationale de Métrologie Légale, N°51, June 1973, p 7-13.

[3] WAGENBRETH H., Etablissement des tables d’alcoométrie internationales – Mesures et calculs, Bulletin de l’Organisation Internationale de Métrologie Légale, N°52, September 1973, p 7-25.

[4] Council Directive 76/766/EEC, Official Journal of the European Union, of 27 July 1976.

To contact the author:

Evelyne Chanson EC Consulting – 44 Rue du Chail – 16200 Jarnac – France evelyne.chanson@orange.fr

[5] Council and European Parliament Directive 2011/17/UE, Official Journal of the European Union, of 9 March 2011.

[6] Commission regulation (EEC) No 2676/90 determining Community methods for the analysis of wines, Official Journal of the European Union, of 17 September 1990.

[7] Alcoholic strength by volume – Type I method, Compendium of International Analysis methods–OIV, OIV-MA-AS312-01A, R2009, Annexe II.

[8] Guide pratique d’alcoométrie, Imprimerie Librairie Adm. P. Oudin – Poitiers, 6th edition, 2015.

[9] Practical alcoholic-strength tables, Office for Official Publications of the European Communities, Volume 1, 1978.

[10] Détermination de la teneur alcoolique des alcools et eaux-de-vie, Confédération Suisse, 2010.

[11] BOOST, http://www.boost.org/doc/libs/1_57_0/libs/multiprecision /doc/html/boost_multiprecision/tut/floats/mpfr_float.ht ml.

[12] MPFR, http://www.mpfr.org/#intro.

[13] BETTIN H., SPIEWECK F., A revised formula for the calculation of alcoholometric tables”, PTB Mitteilungen, 6/90, 1990, p.457.

[14] REZENDE ZUCCHINI R., de SOUZA THEMUDO J., Contribution of determination of density and alcoholic content in mixtures ethanol-water in Brazil, XVIII Imeko World Congress - Metrology for a Sustainable Development, Rio de Janeiro - Brazil, September 2006, p 17 – 22.

[15] Verrerie de laboratoire – Aréomètres en verre – Valeur conventionnelle pour la dilatabilité du volumique thermique (à utiliser lors de l’établissement des tables de mesure des liquides), Norme Française, NF B 35- 512, ISO 1768, July 1983.

[16] Minutes, 38th CIML Meeting – Kyoto - Japan, 5–8 November 2003, p 31.

![](../figures/fig-p014-01.png)
