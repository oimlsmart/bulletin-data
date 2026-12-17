---
pubid: OIML Bulletin 2023-04-01
issue: 2023/04
seq: 1
title: Propagation of conformity statements in weighing procedures for law enforcement
authors:
- Gisa Foyer
- Katy Klauenberg
- John Greenwood
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 8
pdf_pages:
  from: 6
  to: 9
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 435.0
  - 1848.0
  - 1605.0
  - 2383.0
  width_px: 1603
  height_px: 735
  extraction_method: embedded_xobject
  pixel_width: 1603
  pixel_height: 735
  effective_dpi: 330.02
  source_pixel_width: 1603
  source_pixel_height: 735
  source_dpi: 330.02
source_pdf: 2023-04_oiml_bulletin_october_2023_part1.pdf
series_continuation: false
---

# Propagation of conformity statements in weighing procedures for law enforcement

**Gisa Foyer, Katy Klauenberg, John Greenwood**

## 1 Abstract

In some practical cases direct weighing is not feasible and weights have to be calculated from several weighing results. For most legal purposes, a risk-based evaluation of the non-conformance is still necessary. This paper focuses on the use of decision rules to derive conformity statements and technical rules that comply with ISO 17025 in these cases.

## 2 Introduction

The main aim of legal metrology is to ensure trust and fairness in measurements covering consumer protection, health, safety, and other areas [1]. One of the cornerstones of reaching this aim is a general acceptability of measurement results, which can, among other things, be established by statements of conformity. Such statements are made according to ISO/IEC 17025:2017

[2] and are based on measurement uncertainty and risk evaluation as described in JCGM 106:2012 [3].

Some use cases require the combination of several measurement results, each with limited conformity information, to come to an overall measurement result, as well as a statement of conformity about this.

Reference [4] gives an overview of the propagation of conformity statements in accordance with [2], [3], [6] when linearly combining quantities. For instance, it is argued and demonstrated in [4] that simply combining specification limits might lead, in the worst case scenario, to the wrong acceptance of the combined measurement results. The guidance provided and the decision rules developed in [4] enable the risk of the non-conformance of linearly combined quantities to be calculated.

This summary paper gives an overview of the results found in [4] and focusses on their practical application in developing technical rules for legally regulated measuring instruments. Conformity statements in legal metrology generally include a minimum amount of information, without additional information on the measurement uncertainty and the corresponding probability distribution, complicating their dissemination. This is discussed in [4] with reference among others to OIML G 19:2017 [5]. The example of weighing long trucks for law enforcement purposes as taken from

[4] clarifies these conditions. Weighing procedures for long trucks and rules for the propagation of conformity statements are developed on a national level and are influenced by national laws and regulations. The main question to be answered in this summary paper is whether guidance provided in [4] on new decision rules is sufficient to determine the acceptance of a linearly combined measurement result in advance of the execution of each input measurement. Moreover, can such guidance be considered in the decision-making process for new technical rules?

## 3 Summary of options to propagate

conformity In [4] the topic of propagating conformity statements is discussed. In particular, statements of conformity are investigated for linear combinations of quantities for which, in turn, conformity statements are available. In

[4] the development of decision rules on how to propagate conformity statements is performed in two steps:

i) classifying the scenario based on the amount and quality of the knowledge on the input statements of conformity, and ii) mathematically deriving the risk of nonconformance for common scenarios. Let us summarise both steps in the following.

Knowledge on input statements of conformity can vary greatly. This might range from the complete measurement results including probability distributions on all inputs to just conformity to specification statements. In [4] four main cases are distinguished, resulting in different approaches. A brief overview of the four cases and general guidance on risk calculation is summarised in Table 1.

CONFORMITY Propagation of conformity statements in weighing procedures for law enforcement GISA FOYER1, KATY KLAUENBERG2, JOHN GREENWOOD3 1 Physikalisch-Technische Bundesanstalt, Bundesallee 100, 38116 Braunschweig, Germany 2 Physikalisch-Technische Bundesanstalt, Abbestr. 2-12, 10587 Berlin, Germany 3 United Kingdom Accreditation Service (UKAS),

## 2 Pine Trees, Chertsey Lane, Staines-uponThames, TW18 3HR, United Kingdom

5

6 instructions for different weighing procedures exist worldwide, for example in Germany [9], Australia [10], and the United Kingdom [11]. In the German document, the specification that the truck weight is said to conform to is the sum of the specifications for each input measurement e.g. the maximum permissible error (MPE) in service. The other two documents do not give any specifications that the sum of the input measurements must conform to. The risk of non-conformance is not quantified in any of the documents even though [2] requires risk-based statements.

In the following, the risk of the calculated truck weight not conforming to the sum of the in-service specifications for each input measurement is calculated for different weighing procedures, which are shown in Figure 1. It should be noted that this paper focuses solely on the impact of the propagation of conformity statements and not on any metrological effects the described procedures might be involved with, e.g.

shifting of loads during moving of the vehicle or influences of the alignment of the weighing instruments. First of all, procedures a)-d) have to be classified into one of the cases of G, C, S, or M from [4]. Therefore, the amount and quality of knowledge on the weighing instruments has to be analysed. For all four procedures, it is assumed that weighing instruments are used that Cases S and M are the prevailing ones in the use of measuring instruments in legal metrology. Reference [4] gives general guidance for stating conformity in the cases of G, C, S and M. It also provides two sets of examples, one of which is presented and discussed in more detail in the following section.

## 4 Example of weighing for law enforcement

purposes The propagation of statements of conformity may in general be avoided by directly using measurement results for which a statement of conformity is available. One such instance might be the reading on a conformity-assessed weighing instrument. However, in some cases this is not possible practically, for example, when weighing very long trucks especially for law enforcement purposes. Trucks may be too long to fit on a single weighbridge (e.g. due to having loaded long logs) or no suitable weighing instrument may be available. The issue of non-compatibility between the weighing instrument and the object to be weighed is neither new nor specific to a single nation. Furthermore, Table 1: Four main cases (G,C, S, and M) of risk calculation for the propagation of conformity statements and a summary of the methods to calculate the risk of non-conformance (based on [4]) Figure 1: Different weighing procedures for weighing a long vehicle. a) Sequential weighing on the same instrument. b) Simultaneous weighing on different instruments of the same type (axle weighers). c) Simultaneous weighing on different instruments of the same type (short bridge). d) Simultaneous weighing on different instruments of different types

![](../figures/fig-p007-01.png)

7 The results in Table 1 show large differences in the risks of non-conformance between the four scenarios. Case M1 stands out in particular because the input risks accumulate. The resulting risk thus increases with the number of input quantities, which is not expected for the other cases. However, case M1 is the only one applicable for correlated input quantities whose correlation is unknown. The assumption of independence needed for the scenarios in case S is thus a vital one and should be valid.

## 5 Application of results in developing

technical rules Knowledge on the risk of non-conformance can be used for developing technical rules in several ways. These include evaluating existing rules and determining the most suitable procedures, as well as more detailed requirements. One common approach for propagating conformity statements for all cases and measurement scenarios is however not possible as this depends on the measurement procedure and the purpose of the measurement, as well as legal or technical restrictions. In the following, a few examples of the requirements needed for technical rules when weighing very long trucks are given along with further details.

Procedure a) with the highest risk of nonconformance might be considered for very specific purposes, such as weighing clearly heavily overloaded and dangerous vehicles. The risk of harm to others may outweigh the risk of wrongly accusing someone of overloading in this case. Therefore, a description of the measurement scenario, the protection goal and the mathematical methods used for the risk analysis should be included in the decision for a technical rule. are conformity assessed in line with OIML Recommendation R 76 [12]. The relevant metrological specification for the displayed weight during initial or subsequent verification is given in the form of an MPE, and the conformity is established using weights with expanded uncertainty (k = 2), being smaller than or equal to 1/3 of the MPE. For procedures b)-d), a sufficient degree of independence can be assumed between the input measurements, thus allowing the application of the decision rules of case S. In contrast, procedure a) requires the classification of the decision rules in case M as the input measurement values are clearly correlated (cf. [4] for details).

Within case S, several scenarios permit a particularly simple evaluation of the risk of non-conformance, two of which are important for the example: scenario S1 when the MPEs for all measurement inputs are identical, and scenario S2 when MPEs for all but one measurement are identical. Assuming an evenly distributed weight on the trucks in Figure 1, procedures b) and c) can be classified as S1 and procedure d), as S2. For cases S1 and S2, the relation m between the standard uncertainty of the weights that were used to establish conformity and the in-service MPEs is needed. As the relation between the initial and the in-service MPE is 2, m ≤ 12 (cf. [4] for details). Additionally, for case S2, the ratio between the MPE of the different instruments (short bridge and axle weigher) is needed. This is assumed to be 0.4.

Table 1 summarises the appropriate cases and assumptions for all the procedures shown in Figure 1 to give the resulting risk of non-conformance for in-service MPEs. For comparison, the results of a single weighing on a suitable weighbridge are given as well using case S0. For this case, the assumptions of case S apply, and an online app [8] was used to calculate the risk of nonconformance based on distributional assumptions taking into account MPE and measurement uncertainty information (see Theorem 1 in [4]).

Table 2: Resulting risk of non-conformance for the linear combination in different weighing procedures

8

[2] ISO/CASCO Committe on Conformity Assessment, “ISO/IEC 17025:2017 General requirements for the competence of testing and calibration laboratories,” 2017.

[3] Joint Committee for Guides in Metrology, “JCGM 106 - Evaluation of Measurement Data:

The Role of Measurement Uncertainty in Conformity Assessment.” 2012.

[4] K. Klauenberg, J. Greenwood, and G. Foyer, “Propagation of conformity statements in compliance with the GUM and ISO 17025,”

Metrologia, 2023, doi: 10.1088/1681-7575/acf3eb.

[5] OIML, “OIML Guide G 19 Edition 2017 ‘The role of measurement uncertainty in conformity assessment decision in legal metrology,’” 2017.

[Online]. Available:

https://www.oiml.org/en/files/pdf_g/g019-e17.pdf.

[6] Joint Committee for Guides in Metrology, “JCGM 100 - Evaluation of measurement data — Guide to the expression of uncertainty in measurement,”

2008.

[7] Joint Committee for Guides in Metrology, “JCGM 101 Supplement 1 – Propagation of distributions using a Monte Carlo method,” vol. 1. p. 90, 2008.

[8] K. Klauenberg, “Propagation of conformity statements in compliance with the GUM and ISO 17025 - Decision rule S0,” R Shiny App version 1.0, 2023.

https://klauenberg.shinyapps.io/PropagatingConfor mity.

[9] BTE-Wäge-Team, “Rund um das Wägen von Kraftfahrzeugen nicht nur im Rahmen der Verkehrsüberwachung,” BTE Wäge-Broschüre vol 2022, 2022.

www.bte.dbb.de/fileadmin/user_upload/www_bte_ dbb_de/pdf/magazin/220901_waegebroschuere202 2-1.pdf.

[10] National Measurement Institute, “Weighbridge Operators Manual: A Guide for Operators who Conduct Public Weighings,” 5 th ed, 2013.

www.industry.gov.au/sites/default/files/2019- 03/weighbridgeoperatorsmanual.pdf.

[11] Driver and Vehicle Standards Agency and Legal Metrology Expert Panel, “Guidance - Consolidated code of practice: enforcement weighing of vehicles,” 2014.

www.gov.uk/government/publications/weighingvehicles-for-enforcement-consolidated-code-ofpractice.

[12] OIML, “OIML Recommendation R 76-1 Edition 2006 ‘Non automatic weighing instruments - Part 1: Metrological and technical requirements - Tests,’” 2006.

A technical rule might restrict the number of input values for procedure a) to limit the increase in the risk of non-conformance.

A technical rule might comprise conditions for procedures b)-d) as regards the input values. This might be a recorded assessment or even proof of the independence of the input values.

A technical rule for any procedure should require a statement on the risk of non-conformance for each output value similar to what is required in [2].

All these are only options and are hypothetical, but they clearly show the benefit of risk calculations when developing technical rules, as well as laws, and regulations for statements of conformity on linear combinations of quantities.

## 6 Summary and outlook

The research presented in [4] has been summarised.

It gives an overview of approaches to assess the conformity of linear combinations of quantities, for which conformity statements with different kinds of information are available. The guidelines provided and the decision rules developed enable a risk calculation for the non-conformance of linear combined quantities.

These can be used to enable risk-based decisions on which measurement procedures fulfil legal and technical requirements and on where additional knowledge is needed to safely use measuring instruments. With the help of the online app [8], which is also supplied in [4], further scenarios are easy to calculate.

This paper demonstrated that the guidance given in

[4] is sufficient to allow very concrete technical rules. The example also shows that assumptions that are made in the process of risk calculations have to be checked for their validity as they can have a large effect on the result. This applies especially to the independence of the input values.

Even though this summary, as well as the original paper [4], focusses on examples from weighing, it is expected that the research results can be used for other measuring scenarios as well. Such scenarios include electrical metering, where not all sources and rates of consumption are measured separately. -

## 7 References

[1] OIML, “OIML Document D 1 - National metrology systems-Developing the institutional and legislative framework,” OIML.org. 2020.
