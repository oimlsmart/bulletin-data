---
pubid: OIML Bulletin 2018-03-04
issue: 2018/03
seq: 3
title: How to ensure the future quality of utility meters
authors:
- Katy Klauenberg and Clemens Elster
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 16
  to: 23
pdf_pages:
  from: 17
  to: 24
figures:
- file: figures/fig-p019-01.png
  page: 19
  bbox:
  - 125.0
  - 100.0
  - 496.0
  - 342.0
  width_px: 309
  height_px: 202
- file: figures/fig-p020-01.png
  page: 20
  bbox:
  - 498.0
  - 481.0
  - 837.0
  - 688.0
  width_px: 283
  height_px: 172
source_pdf: oiml_bulletin_july_2018.pdf
series_continuation: false
---

UTILITY METERS

# How to ensure the future quality of utility meters

KATY KLAUENBERG and CLEMENS ELSTER  
Physikalisch-Technische Bundesanstalt (PTB), Germany

## Abstract

OIML Guide 20 [1] states that the key elements of metrological quality control for utility meters are initial verification, followed by subsequent verification at periodic intervals.

Focusing on subsequent verification, the PTB has developed a procedure that guarantees with high confidence that 95 % of the measuring instruments fulfil conformance standards at all times. This procedure exceeds the scope of OIML Guide 20, current practices and former German regulations that merely guarantee that measuring instruments fulfil conformance standards at the time of inspection.

The procedure developed by the PTB consists of two complementary statistical methods that combine standard statistical sampling methods with the assumption of a linear decrease in the number of conforming meters over time. Without further knowledge, standard sampling plans [2] need to be applied to reliability levels higher than 95 % due to the linear transformation. The second of the two statistical methods permits application of the more efficient sampling plans contained in OIML Guide 20 (which ensure 92 % reliability), when more stringent conditions are tested and additional criteria are fulfilled.

This procedure will be enforced in Germany beginning in 2019. As a result, the level of consumer protection in utility billing will increase.

## 1 Introduction

### 1.1 Legal background and current practice

Metrological quality control for utility meters is regulated in many countries. In Europe, initial verification of a variety of measuring instruments is harmonized in the MID Directive [3]. This directive establishes requirements that utility meters must satisfy when placed on the market or put into use in the EU; Annexes F and F1 of this directive describe conformity assessment procedures that may include statistical verification (as supported in WELMEC Guide 8.10 [4]).

Subsequent verification of utility meters is not harmonized in the EU (see section 1.3). Typically, only a subset of all meters is selected according to statistical principles. Based on the result of such a sample, an entire lot is to be removed from use or may be retained. In Germany the Measures and Verification Ordinance [5] regulates subsequent verification. This ordinance was revised in 2014 and now states the following in section 35:

> (R) *The period of verification is to be extended when, according to statistical principles, it can be expected, that at least 95 % of the devices in the lot conform to essential requirements [...] during the entire period of extension.*

A new feature of this regulation is its goal of ensuring the future quality of meters. By contrast, the former German regulation (section 14 in [6]) aimed only to prove the correctness of utility meters at the time of their verification. The same is true of OIML G 20 [1]. End users expect utility meters and the bills issued based on their use to be correct at all times – and not merely to have been correct in the past. The new German regulation takes this expectation into account.

A second feature is the fact that the regulation refers specifically to the quality requirement. The former regulation referred instead to lower-order provisions that directly specified sampling plans. These sampling plans, in turn, guarantee compliance of 92 % of utility meters at the time of inspection.

The two new aspects of subsequent meter verification have clear advantages: they lead to a higher level of consumer protection when implemented and increase transparency and flexibility when sampling procedures are adapted to new market requirements. Such requirements may arise from the so-called energy transition (“Energiewende”), from digitalisation or from technical developments.

However, regulation (R) also increases the requirements on meter quality which may result in meter surveillance entailing additional effort and expense. This may prove to be of crucial importance, as the replacement of in-service utility meters is costly (introduction to [1], [7, 8, 9, 10]). In addition, no procedure was available to enforce the regulation after it took effect.

### 1.2 New developments

The PTB has developed two statistical methods to implement section 35 of the Measures and Verification Ordinance [5]. The first method [11] can be applied as a default method when little knowledge is available on the utility meters tested. The second method [8] employs the more efficient sampling plans in [1]. However, these sampling plans need to be implemented under stricter specifications and linked to evidence verifying certain quality characteristics.

This article summarizes how the future quality of utility meters can be guaranteed based on these two statistical methods. Section 2 recapitulates the background of these methods, provides details of requirements and describes and provides examples of their implementation. Look-up tables are given in the Appendix for simple application. Recently, verification authorities have developed procedural instructions [12] based on the PTB’s research and guidance. Starting in 2019, these procedural instructions will take effect, thus allowing regulation (R) to be enforced in Germany. Section 3 gives an outlook of how evidence supporting the second method can be provided as well as of conceivable alternative methods.

In the future, European and other countries will also be able to benefit from these developments taking place in Germany. Section 1.3 describes some international aspects of legal quality control. The statistical approaches themselves may also be of interest outside legal metrology – in particular concerning sampling whose objective is to ensure future conformance or high reliability levels.

### 1.3 International context

This work describes how the quality of in-service utility meters is monitored in Germany. Other countries have different or, in some cases, no regulations for subsequent verification. For example, Austria, Sweden, the UK and Canada have voluntary or required sampling schemes to demonstrate that meters are continuing to conform to regulations [13, 14, 15, 16]. A comprehensive overview is challenging due to language barriers and to modifications to laws, regulations and practice.

Austria’s regulation for subsequent verification (section 18 in [13]) is similar to Germany’s and requires that trueness and reliability of the measuring devices are ensured for the entire validity extension period. However, lower-order provisions in Austria [17, 18, 19] refer only to conformity at the time of inspection, for which purpose sampling plans [1] are directly applied for electricity meters and, under somehow stricter conditions, for gas and heat meters.

Often, in smaller countries, fewer utility meters are operated, and homogeneous lots tend to have smaller sizes. Efficient sampling plans are therefore even more important in these countries.

OIML G 20 [1] states, “one generally accepted aim of legal metrology is that a high percentage of the utility meters installed in the utility service networks respect the maximum permissible errors (MPE) in service during use”. Apart from those in Germany and Austria, the authors are not aware of regulations in place in other countries that cater explicitly to this aim.

## 2 The procedure

Standard sampling methods [20, 2, 21] verify the compliance of measuring instruments at the time of inspection. They do not verify compliance during an extension of the period of validity (as acknowledged in the introduction to [1]). To predict future compliance based on a sample of devices, a so-called reliability function needs to be assumed. Section 2.1 describes the linear reliability function, which allows the future requirement of 95 % to be transformed into a higher requirement at the time of verification.

Based on this transformation, the method in section 2.2 (called the Default Method here) applies standard attribute sampling methods [2]. Application of this method relies on minimum assumptions. Section 2.3 relies on the linear transformation as well, but makes use of a more efficient method for meters whose measurement deviation is known to take a certain form and for which measurement deviation is the only cause of failure. A theorem [8] has shown that verifying stricter thresholds for the measurement deviation then guarantees regulation (R) when the well-known sampling plans in [1] are applied.

These two alternative methods are combined in section 2.4.

### 2.1 The basis: Linear reliability

The reliability function for a lot is linear when the portion of functioning devices decreases linearly over time. Because a maximum of all devices can comply at the start of their lifecycle, the compliance of 95 % required in the future can be transformed into a maximum required compliance $p_i$ at the time of inspection $i$, with

$$p_i = 1 - 0.05 \left(1 + \frac{T}{t_i}\right)^{-1} \qquad (1)$$

for validity extension periods $T$ and ages at the time of inspection $t_i$. This transformation is displayed schematically in Figure 1.

![](../figures/fig-p019-01.png)

**Figure 1** Transformation of the 95 % reliability required at the time of the next inspection $t_2 + T$ into a reliability $p_i$ at the time of the current inspection $t_2$ for a linearly decreasing number of functioning meters in a lot (Cf. equation (1).)

The linear reliability function is the simplest such function and is approximately equivalent to the well-known exponential reliability model, which has a constant failure rate. (Cf. [11] for detailed reasoning and limitations.)

When the time periods $T$ and $t_i$ are not known exactly, [11] also generalizes the linear transformation (1). For example, when authorities know the date of the next inspection only in terms of the calendar year, and when in addition the lot is composed of meters with different ages (where $d$ is the maximum age difference in a lot, and $t_i = t_1 + T(i - 1)$ composed of the initial period of validity $t_1$ and $(i - 1)$ extensions of length $T$), then the required proportion of compliant meters increases to

$$p_i = 1 - 0.05 \left(1 + \frac{T + 1}{t_1 + T(i - 1) - d}\right)^{-1}. \qquad (2)$$

In summary, to apply transformation (2), the following assumptions must hold:

---

**Assumptions 1:** Linearity

- the number of functioning devices decreases linearly with time;
- instead of exact times, only whole calendar years are known, with
  - meters of $d$ different years of initial operation in one lot,
  - the initial period of validity being $t_1$ years
  - inspections $1, \dots, i$ having extended (or extending) the period of validity by $T$ years.

---

Procedures to verify assumptions (1) are currently being developed (see section 3). As discussed in [11], utility meters showing some specific non-linear behaviour still may be conservatively covered by the linear approach. For short validity extension periods, assumptions (1) continue to hold approximately after the inspection. For example, in Germany the reliability of utility meters is trusted to still be linear when the validity period is extended by only two years.

---

**Example 1:** Linearity

If meters in a lot are inspected in the calendar year in which the initial verification period of 6 years is completed ($t_i = t_1 = 6$, such as meters for cold water in Germany), if the meters were all put into service in the same calendar year (e.g. in 2001, such that $d = 1$), and if the meters are to be inspected in the calendar year in which the two-year extension period is completed ($T = 2$), then verifying the reliability $p_1 = 1 - 0.05 \left(1 + \frac{2 + 1}{6 - 1}\right)^{-1} = 0.969$ at the time of inspection according to transformation (2) guarantees regulation (R).

---

### 2.2 The Default Method

Regulation (R) can be guaranteed by verifying the transformed reliability $p_i$ with standard sampling procedures. For utility meter surveillance, the attribute sampling plans in [2] are usually applied (e.g. [1, 17, 18, 19, 22], as well as Germany’s former provisions); these sampling plans were expanded to include intermediate reliability levels to increase their efficiency (cf. Table A1 in [11]). These plans rely on the following assumptions:

---

**Assumptions 2:** Sampling

- the lot is homogeneous with respect to the factors which affect reliability;
- the lot is of a finite size and is sampled from without replacement;
- the classification of sampled meters as non-/conforming is error-free; and
- the statistical test properties are specified.[^1]

---

[^1]: The specification of test properties is a subjective decision. Typically, a type I error of 10 % – or equivalently a confidence of 90 % – is chosen at the required reliability $p_i$ (that is, no more than every 10th lot of unsatisfactory quality is to be falsely accepted), and a type II error of 5 % is chosen at the reliability level $q_i &gt; p_i$ (that is, no more than every 20th lot of satisfactory quality is to be falsely rejected).

Specific sampling plans may be calculated efficiently via software or may be retrieved from look-up tables. Table 1 in the Appendix contains an extract of typical settings for ease of application. In brief, the default procedure for guaranteeing regulation (R) is summarized as follows:

---

**Procedure 1:** Default Method

- provide evidence verifying assumptions (1) and (2);
- calculate $p_i$ according to equation (2);
- choose the column of Table 1 such that $1 - p_i \le \text{LQ}/100$ and the row according to the lot size;
- verify $n$ randomly selected utility meters; and
- the lot is accepted when $c$ or fewer devices are non-conforming, and is not accepted otherwise.

---

**Example 2:** Default Method

Continuing Example (1) with 1201 to 3200 meters in the lot, verifying the reliability $p_i = 0.969$ at the time of inspection requires the sampling plan in the column $\text{LQ} = 2.7$ of Table 1 and thus $(n, c) = (141, 1)$. That is, when no more than one out of 141 randomly sampled meters is non-conforming, the lot meets regulation (R) with high confidence.

---

The sample sizes in Table 1 are larger than those in [1] because the requirements are distinctly stricter ($p_i &gt; 0.92$). As a result, consumers are better protected against malfunctioning meters and incorrect utility bills – especially between inspections.

The main advantage of these default sampling plans is their simplicity: look-up tables can be used, while few assumptions are needed. The course of action for Procedure 1 is similar to the course of action formerly used in Germany and similar to the one in [1]. Finally, this Default Method is safer for consumers than any method not containing a prediction.

### 2.3 The Efficient Method

When, in addition to the minimum assumptions of the Default Method, knowledge about the quality of utility meters is available, more efficient sampling plans are conceivable. The high costs associated with replacing in-service utility meters may be reduced, allowing effort to instead be directed towards improving specific quality characteristics of meters and obtaining evidence verifying these characteristics.

A quality characteristic whose quantitative impact was proven in [8] is measurement deviation. Specifically, when the following assumptions hold, it is now known that at least $100p_i$ % of a population meets specification $\Delta$:

---

**Assumptions 3:** Measurement deviation

The measurement deviation (or its maximum over a range)

- is the only criterion to judge the lot,
- is known to have a Normal distribution (with arbitrary parameters), and
- is smaller than specification $\Delta/\gamma$ for at least 92 % of the lot, where

$$1/\gamma = \frac{\Phi^{-1}\left(\frac{0.92 + 1}{2}\right)}{\Phi^{-1}\left(\frac{p_i + 1}{2}\right)} \qquad (\text{with } p_i &gt; 0.92 \text{ and } \gamma &gt; 1) \qquad (3)$$

---

That is, instead of requiring a large sample to verify the high reliability $p_i$, it is sufficient to apply a smaller sample to verify the reliability of 92 % at tighter specifications. Figure 2 illustrates this relation.

![](../figures/fig-p020-01.png)

**Figure 2** Illustration of the relation between the reliabilities $p_i$ and 92 % for a specific Normal distribution.

To verify the stricter specification above, standard sampling procedures such as [2] can again be applied. Consequently, the more efficient sampling plans in [1] (which were formerly used in Germany) guarantee regulation (R) when the assumptions (3) apply. These sampling plans are more efficient than the Default Method yet also provide a higher level of protection to consumers against malfunctioning meters and incorrect utility bills than with previous practice. That is, only with the mathematical proof in [8] and only with

evidence verifying the above assumptions does application of the sampling plans in [1] guarantee future conformance of 95 %.

For ease of application, the single and double sampling plans of [1, 2] are reproduced in Tables 3 and 4 in the Appendix.

In brief, the efficient procedure for guaranteeing regulation (R) is summarized as follows:

---

**Procedure 2:** Efficient Method

- provide evidence verifying assumptions (1), (2) and (3);
- look up $1/\gamma$ in Table 2 (or use equations (2) and (3));
- decide on single or double sampling;
- choose the row in Table 3 or 4 according to the lot size;
- verify $n$ randomly selected utility meters;
- the lot is accepted when
  - all meters are compliant with respect to all criteria other than measurement deviation, and
  - no more than $c$ devices have a measurement deviation larger than $\Delta/\gamma$;

otherwise, the lot is not accepted.

---

Procedures for verifying the additional assumptions (3), so-called qualification procedures, are currently being developed. See section 3 for some key aspects.

---

**Example 3:** Efficient Method

Verifying the reliability $p_i = 0.969$ in Example (1) consists in verifying the reliability of 92 % when assumptions (3) hold. For the lot, conformance then focuses on measurement deviations being smaller than $\Delta/\gamma$ according to equation (3). With 1 201 to 3 200 meters in the lot, sampling plan $(n, c) = (80, 3)$ (cf. Table 3) enforces regulation (R). That is, no more than three out of 80 randomly sampled meters may be non-conforming; furthermore, these three failures must all be due to measurement deviations that are larger than $0.812\,\Delta$.

Compared to the sampling plan (141,1) in Example (2), the Efficient Method reduces the number of devices under test considerably and allows for more failures – although under stricter specifications.

---

The main advantages of these sampling plans are their efficiency and the fact that they continue current practice. Fewer samples are needed than with the Default Method. The sampling plans previously applied in Germany and in [1] are retained. The course of action is similar as well, and look-up tables can still be used. Finally, the Efficient Method is also safer for consumers than any method that does not contain a prediction.

### 2.4 Combination of both methods

It is clear that the Default Method and the Efficient Method are complementary. If the quality of a lot can be proven by verifying assumptions (3), the method in section 2.3 can be applied. That is, smaller sample sizes and larger acceptance numbers are sufficient to guarantee regulation (R), but stricter specifications need to be applied as well. If evidence verifying these assumptions is unavailable, the method in section 2.2 can be applied. That is, standard sampling procedures at higher reliability levels guarantee regulation (R).

Both methods implement section 35 of [5] and form the basis for procedural instructions [12]. These instructions, issued by the state verification authorities, will enforce section 35 of [5] starting in 2019. Consequently, meter users will be better protected against non-compliant meters; the authors hold the opinion that higher-quality meters will dominate the German market in the future. If needed, other aspects of meter quality may enable alternative efficient sampling plans. (See section 3 for an outlook.)

## 3 Future developments

To benefit from the Efficient Method (section 2.3), evidence is needed that reliability decreases linearly and that measurement deviations (or their maximum over a range) are Normally distributed. Currently, Germany’s associations involved in the meter market are jointly developing qualification procedures for this purpose. The standards [23] (and in future [24]) may provide a basis to test for departure from the Normal distribution, and parametric or non-parametric estimators (such as [25]) to test for departure from linearity. In general, small samples will rarely lead to a detection of non-Normal distributions or non-linear reliability, whereas large samples may lead to the detection of very small departures from the hypothesized Normality or linearity.

Furthermore, evidence is needed that measurement deviations are the only cause of non-conformance. In practice, support for this assumption is gained with each sample. Meters that are clearly non-conforming are removed from service immediately (i.e. before sampling) under good quality management systems.

The German regulation for subsequent verification is not confined to the two sampling procedures introduced above, but leaves room for alternative or additional methods in the future. For example, more efficient sampling could be performed at shorter time intervals. A series of smaller samples could contribute more information (possibly at an earlier stage) about future insufficient reliability. To this end more flexible reliability models may be needed which may also decrease the risk to consumers of non-linearly aging meter populations. Bayesian methods and variable sampling methods may include valuable additional information. Future research could explore these approaches, quantify their benefits and weigh them against practical possibilities.

Currently, regulation (R) does not account for the economic value of mis-measured goods. If desirable, future research could also design sampling procedures to balance the costs incurred by replacing a meter with the costs incurred by a meter that obtains incorrect measurements (e.g. similarly to [9, 26]).

## 4 Conclusions

For metrological control of the quality of in-service utility meters, we have described two methods that guarantee with high confidence that 95 % of the measuring instruments fulfil conformance standards at all times. Both methods are simple and supported by look-up tables; the general course of action is similar to the one currently used. The two methods represent a choice between minimum assumptions and maximum sampling efficiency.

The PTB has thus shown how to verifiably implement “one generally accepted aim of legal metrology”, as stated by the OIML [1], “that a high percentage of the utility meters installed in the utility service networks respect the maximum permissible errors (MPE) in service during use”. The research presented here and the consultation that the PTB has provided to German authorities, solves an important problem in legal metrology and enables enforcement of the new regulation for subsequent verification of utility meters in Germany. The sampling procedures may serve as a template for increasing consumer protection in other countries.

## Acknowledgements

The authors would like to thank Dr. Stephan Mieke (PTB) for his preliminary work on section 1.3, as well as the members of the AGME-AA committee “Prüfstellen und Stichprobenverfahren”, and the PTB-AK committee “Statistik für das Mess- und Eichrecht” for their valuable feedback on the applicability of this research.

## References

[1] OIML G 20:2017 “Surveillance of utility meters in service on the basis of sampling inspections”.

[2] ISO/TC 69/SC 5, “Sampling procedures for inspection by attributes - Part 2: Sampling plans indexed by limiting quality (LQ) for isolated lot inspection,” ISO 2859-2:1985, 1985.

[3] European Parliament and Council, “Directive 2014/32/EC MID on the harmonisation of the laws of the Member States relating to the making available on the market of measuring instruments (recast),” *Official Journal of the European Union*, vol. 96, 2014.

[4] WELMEC European cooperation in legal metrology: Working Group 8, “Measuring Instruments Directive (2004/22/EC): Guide for generating sampling plans for statistical verification according to Annex F and F1 of MID 2004/22/EC,” vol. WELMEC 8.10, no. 1, 2011.

[5] “Bundesgesetzblatt,” *Bundesanzeiger Verlag*, vol. 1, pp. 2010-2073, 2014.

[6] “Bundesgesetzblatt,” *Bundesanzeiger Verlag*, vol. Letzte Änderung 2011, pp. 1657-1684, 1988.

[7] H. Schonlau and H. Rubach, “Wasserzähler auf dem Prüfstand - Sind die vorgeschriebenen Eichfristen noch zeitgemäß?,” *wf - Wasser|Abwasser*, vol. 155, pp. 504-509, 2014.

[8] K. Klauenberg, R. Kramer, C. Kroner, J. Rose and C. Elster, “Reducing Sample Size by Tightening Test Conditions,” *Quality & Reliability Engineering International*, vol. 35, pp. 333-346, 2018.

[9] H. Karlsson, Å. A. F. Olsen and L. Pendrill, “Conformance assessment of electrical energy meters investigated by risk analysis - a case study,” *OIML Bulletin*, vol. LVII, pp. 5-20, 2016.

[10] G. Wendt, H. Schonlau, T. Oldörp, D. Schumann and T. Jahn, “Investigation of domestic water meters with regard to their measuring stability during installation in communal water supply networks,” *OIML Bulletin*, vol. LVIII, pp. 10-16, 2017.

[11] K. Klauenberg and C. Elster, “Sampling for assurance of future reliability,” *Metrologia*, vol. 54, pp. 59-68, 2017.

[12] Deutschen Akademie für Metrologie DAM, “Gesetzliches Messwesen - Verfahrensanweisung für Stichprobenverfahren zur Verlängerung der Eichfrist (GM-VA SPV),” 2018.

[13] “Bundesgesetz vom 5. Juli 1950 über das Maß- und Eichwesen (Maß- und Eichgesetz - MEG),” *Rechtsinformationssystem des Bundes*, 2016.

[14] Swedac, “Styrelsens för ackreditering och teknisk kontroll (Swedac) föreskrifter och allmäänna råd (STAFS 2009:9) om återkommande kontroll av mätare för aktiv elenergi,” Ändring införd: t.o.m. STAFS 2015:3, 2015.

[15] Office for Product Safety & Standards, *In-service testing handbook version 3.2*, 2018.

[16] Minister of Justice of Canada, “Electricity and Gas Inspection Regulations,” *SOR/86-131*, Section 19, 2014.

[17] “Verordnung des Bundesministers für Wirtschaft, Familie und Jugend über die Verlängerung der Nacheichfrist für Balgengaszähler,” *Rechtsinformationssystem des Bundes*, 2009.

[18] “Verordnung des Bundesministers für wirtschaftliche Angelegenheiten über die Verlängerung der Nacheichfrist für Elektrizitätszähler und elektrische Tarifgeräte,” *Rechtsinformationssystem des Bundes*, 2009.

[19] “Verordnung des Bundesministers für Wirtschaft und Arbeit über die Verlängerung der Nacheichfrist für Wärmezähler,” *Rechtsinformationssystem des Bundes*, 2009.

[20] ISO/TC 69/SC 5, “Sampling procedures for inspection by attributes - Part 1: Sampling schemes indexed by acceptance quality limit (AQL) for lot-by-lot inspection,” ISO 2859-1:1999, 1999.

[21] ISO/TC 69/SC 5, “Sampling procedures for inspection by variables - Part 1: Specification for single sampling plans indexed by acceptance quality limit (AQL) for lot-by-lot inspection for a single quality characteristic and a single AQL,” ISO 3951-1:2013, 2013.

[22] Measurement Canada, “Sampling Plans for the Inspection of Isolated Lots of Meters in Service,” S-S-06, 2010.

[23] ISO/TC 69/SC 6, “Statistical interpretation of data - Tests for departure from the Normal distribution,” ISO 5479:1997, 1997.

[24] ISO/TC 69, “Statistical interpretation of data - Part 3: Tests for departure from the Normal distribution,” ISO/DIS 16269-3, under development.

[25] E. L. Kaplan and P. Meier, “Nonparametric Estimation from Incomplete Observations,” *Journal of the American Statistical Association*, vol. 53, no. 282, pp. 457-481, 1958.

[26] L. R. Pendrill, “Operating ‘cost’ characteristics in sampling by variable and attribute,” *Accreditation and Quality Assurance*, vol. 13, pp. 619-631, 2008.

## Appendix

**Table 1** Sampling plans $(n, c)$ for different levels of required reliability $p_i$ with $1 - p_i \le \text{LQ}/100$ for the default sampling method (cf. section 2.2), which guarantees regulation (R). The sample size is denoted by $n$ and the criterion for acceptance of the lot by $c$. Values are selectively extracted from Table A1 in [11].

<table>
  <thead>
    <tr>
      <th></th>
      <th colspan="2">LQ = 1.69</th>
      <th colspan="2">LQ = 2.0</th>
      <th colspan="2">LQ = 2.31</th>
      <th colspan="2">LQ = 2.7</th>
      <th colspan="2">LQ = 3.15</th>
      <th colspan="2">LQ = 3.64</th>
      <th colspan="2">LQ = 4.17</th>
    </tr>
    <tr>
      <th>Lot size</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
      <th>&lt;em&gt;n&lt;/em&gt;</th>
      <th>&lt;em&gt;c&lt;/em&gt;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>53 to 90</td>
      <td>52</td><td>0</td>
      <td>50</td><td>0</td>
      <td>50</td><td>0</td>
      <td>47</td><td>0</td>
      <td>44</td><td>0</td>
      <td>38</td><td>0</td>
      <td>37</td><td>0</td>
    </tr>
    <tr>
      <td>91 to 150</td>
      <td>81</td><td>0</td>
      <td>80</td><td>0</td>
      <td>70</td><td>0</td>
      <td>65</td><td>0</td>
      <td>55</td><td>0</td>
      <td>48</td><td>0</td>
      <td>46</td><td>0</td>
    </tr>
    <tr>
      <td>151 to 280</td>
      <td>103</td><td>0</td>
      <td>95</td><td>0</td>
      <td>83</td><td>0</td>
      <td>72</td><td>0</td>
      <td>65</td><td>0</td>
      <td>56</td><td>0</td>
      <td>49</td><td>0</td>
    </tr>
    <tr>
      <td>281 to 500</td>
      <td>118</td><td>0</td>
      <td>105</td><td>0</td>
      <td>88</td><td>0</td>
      <td>80</td><td>0</td>
      <td>80</td><td>0</td>
      <td>59</td><td>0</td>
      <td>52</td><td>0</td>
    </tr>
    <tr>
      <td>501 to 1200</td>
      <td>128</td><td>0</td>
      <td>125</td><td>0</td>
      <td>110</td><td>0</td>
      <td>95</td><td>0</td>
      <td>125</td><td>1</td>
      <td>103</td><td>1</td>
      <td>90</td><td>1</td>
    </tr>
    <tr>
      <td>1201 to 3200</td>
      <td>150</td><td>0</td>
      <td>200</td><td>1</td>
      <td>164</td><td>1</td>
      <td>141</td><td>1</td>
      <td>125</td><td>1</td>
      <td>125</td><td>1</td>
      <td>125</td><td>2</td>
    </tr>
    <tr>
      <td>3201 to 10000</td>
      <td>227</td><td>1</td>
      <td>200</td><td>1</td>
      <td>200</td><td>1</td>
      <td>200</td><td>2</td>
      <td>200</td><td>3</td>
      <td>200</td><td>3</td>
      <td>200</td><td>4</td>
    </tr>
    <tr>
      <td>10001 to 35000</td>
      <td>315</td><td>2</td>
      <td>315</td><td>3</td>
      <td>315</td><td>3</td>
      <td>315</td><td>4</td>
      <td>315</td><td>5</td>
      <td>315</td><td>7</td>
      <td>315</td><td>8</td>
    </tr>
    <tr>
      <td>35001 to 150000</td>
      <td>500</td><td>4</td>
      <td>500</td><td>5</td>
      <td>500</td><td>7</td>
      <td>500</td><td>8</td>
      <td>500</td><td>10</td>
      <td>500</td><td>13</td>
      <td>500</td><td>15</td>
    </tr>
  </tbody>
</table>

Table 2: For typical scenarios, values of the factor 1/γ are listed to verify the tighter specification Δ/γ in the efficient sampling method (cf. section 2.3), which guarantee regulation (R). Values are selectively extracted from Table 2 in [8].

| Initial period of validity *t*₁ | Number of different years of initial operation *d* | Extension period *T* | 1/γ for 1st extension | 1/γ for 2nd extension | 1/γ for 3rd extension | 1/γ for 4th extension | 1/γ for 5th extension |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 8 | 2 | 8 | 0.753 | 0.809 | 0.833 | 0.846 | 0.854 |
| 8 | 1 | 8 | 0.764 | 0.813 | 0.835 | 0.847 | 0.855 |
| 8 | 2 | 4 | 0.793 | 0.823 | 0.839 | 0.849 | 0.856 |
| 8 | 1 | 4 | 0.803 | 0.827 | 0.842 | 0.851 | 0.857 |
| 6 | 2 | 6 | 0.741 | 0.804 | 0.829 | 0.843 | 0.852 |
| 6 | 1 | 6 | 0.758 | 0.809 | 0.832 | 0.845 | 0.854 |
| 6 | 2 | 3 | 0.781 | 0.816 | 0.834 | 0.845 | 0.852 |
| 6 | 1 | 3 | 0.796 | 0.823 | 0.838 | 0.848 | 0.854 |
| 5 | 2 | 5 | 0.731 | 0.800 | 0.827 | 0.842 | 0.851 |
| 5 | 1 | 5 | 0.753 | 0.807 | 0.830 | 0.844 | 0.852 |
| 5 | 2 | 3 | 0.761 | 0.807 | 0.829 | 0.842 | 0.850 |
| 5 | 1 | 3 | 0.781 | 0.816 | 0.834 | 0.845 | 0.852 |

Table 3: Single sampling plans for the efficient sampling method (cf. section 2.3) that guarantee regulation (R). Values are selectively extracted from Table 2 in [1] and Table A in [2].

| Lot size | Sample size | Number of non-conforming meters: Criterion for acceptance of lot | Number of non-conforming meters: Criterion for rejection of lot |
| --- | --- | --- | --- |
| up to 90 | 24 | 0 | 1 |
| 91 to 150 | 26 | 0 | 1 |
| 151 to 280 | 28 | 0 | 1 |
| 281 to 500 | 32 | 0 | 1 |
| 501 to 1200 | 50 | 1 | 2 |
| 1201 to 3200 | 80 | 3 | 4 |
| 3201 to 10000 | 125 | 5 | 6 |
| 10001 to 35000 | 200 | 10 | 11 |
| 35001 to 150000 | 315 | 18 | 19 |

Table 4: Double sampling plans for the efficient sampling method (cf. section 2.3), which guarantees regulation (R). Values are selectively extracted from Table 4 in [1] and compiled from Tables D3 and D4 in [2].

| Lot size | Sample | Sample size\* | Number of non-conforming meters: Criteria for acceptance of lot\* | Number of non-conforming meters: Criteria for rejection of lot\* | Number of non-conforming meters: Criteria for required 2nd sample |
| --- | --- | --- | --- | --- | --- |
| 501 to 1200 | first | 32 | 0 | 2 | 1 |
| 501 to 1200 | second | 64 | 1 | 2 | |
| 1201 to 3200 | first | 50 | 1 | 4 | 2 to 3 |
| 1201 to 3200 | second | 100 | 4 | 5 | |
| 3201 to 10000 | first | 80 | 2 | 5 | 3 to 4 |
| 3201 to 10000 | second | 160 | 6 | 7 | |
| 10001 to 35000 | first | 125 | 5 | 9 | 6 to 8 |
| 10001 to 35000 | second | 250 | 12 | 13 | |
| 35001 to 150000 | first | 200 | 9 | 14 | 10 to 13 |
| 35001 to 150000 | second | 400 | 23 | 24 | |

\* In each of the lines corresponding to a second sample, the sample size and the number of non-conforming meters relates to the cumulative numbers.
