---
pubid: OIML Bulletin 2006-01-00
issue: 2006/01
seq: 0
title: Uncertainty in type approval and verification
authors:
- H. Morinaka
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 11
pdf_pages:
  from: 6
  to: 12
figures:
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 983.0
  - 455.0
  - 1704.0
  - 1121.0
  width_px: 217
  height_px: 207
  extraction_method: embedded_xobject
  pixel_width: 217
  pixel_height: 207
  effective_dpi: 71.87
  source_pixel_width: 217
  source_pixel_height: 207
  source_dpi: 71.87
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 175.0
  - 673.0
  - 924.0
  - 1050.0
  width_px: 227
  height_px: 118
  extraction_method: embedded_xobject
  pixel_width: 227
  pixel_height: 118
  effective_dpi: 72.07
  source_pixel_width: 227
  source_pixel_height: 118
  source_dpi: 72.07
- file: figures/fig-p010-02.png
  page: 10
  bbox:
  - 172.0
  - 1335.0
  - 924.0
  - 1726.0
  width_px: 227
  height_px: 120
  extraction_method: embedded_xobject
  pixel_width: 227
  pixel_height: 120
  effective_dpi: 72.07
  source_pixel_width: 227
  source_pixel_height: 120
  source_dpi: 72.07
- file: figures/fig-p010-04.png
  page: 10
  bbox:
  - 184.0
  - 1955.0
  - 925.0
  - 2336.0
  width_px: 223
  height_px: 122
  extraction_method: embedded_xobject
  pixel_width: 223
  pixel_height: 122
  effective_dpi: 72.07
  source_pixel_width: 223
  source_pixel_height: 122
  source_dpi: 72.07
- file: figures/fig-p010-03.png
  page: 10
  bbox:
  - 1034.0
  - 293.0
  - 1762.0
  - 670.0
  width_px: 221
  height_px: 118
  extraction_method: embedded_xobject
  pixel_width: 221
  pixel_height: 118
  effective_dpi: 71.97
  source_pixel_width: 221
  source_pixel_height: 118
  source_dpi: 71.97
- file: figures/fig-p010-05.png
  page: 10
  bbox:
  - 1028.0
  - 1136.0
  - 1776.0
  - 1515.0
  width_px: 227
  height_px: 120
  extraction_method: embedded_xobject
  pixel_width: 227
  pixel_height: 120
  effective_dpi: 72.09
  source_pixel_width: 227
  source_pixel_height: 120
  source_dpi: 72.09
- file: figures/fig-p010-06.png
  page: 10
  bbox:
  - 1036.0
  - 1957.0
  - 1767.0
  - 2331.0
  width_px: 223
  height_px: 118
  extraction_method: embedded_xobject
  pixel_width: 223
  pixel_height: 118
  effective_dpi: 71.97
  source_pixel_width: 223
  source_pixel_height: 118
  source_dpi: 71.97
source_pdf: oiml_bulletin_jan_2006.pdf
series_continuation: false
---

# Uncertainty in type approval and verification

**H. Morinaka**  
National Metrology Institute of Japan / AIST

## Abstract

This paper investigates how to introduce the concept of uncertainty in the criteria of conformity in type approval and verification. The following are the results obtained from this study:

1. The uncertainty in type approval is different from that obtained in the actual performance of measuring instruments.
2. In type approval, if the uncertainty is equal to or less than one-third of the maximum permissible error (MPE), then the uncertainty should be included in the criteria of the conformity. If the measurement results, including the uncertainty, are within the MPE, then the instrument is deemed to conform; if it is outside the MPE, it is deemed to be non-conforming.

## 1 Introduction

In Japan, measuring instruments for commercial transactions and certification are regulated by the Measurement Law and are termed “specified measuring instruments”. The legal regulatory system demands that they pass type approval tests and be subject to verification before they are placed on the market. In this paper, the criteria for deciding conformity of measuring instruments at the type approval stage and on verification will be discussed.

In the current type approval tests and verification the evaluation is only based on whether or not the test results fall within the MPE specified by the Measurement Law, and the uncertainty in measurement is not considered at all. The current criteria for deciding conformity is not wholly reliable because of the uncertainty of measurement results of tests. To improve the reliability, the uncertainty in measurement needs to be taken into account. Research institutes in several countries have begun to consider how to introduce the concept of uncertainty in measurement into the criteria for deciding conformity [1–8].

The purpose of this paper is to study methods of calculating the uncertainty in measurement based on the statistical interpretation of type approval tests and verification specified by the Measurement Law, and then propose criteria, including the uncertainty in measurement, for deciding conformity to legal metrology requirements.

As a specific example, type approval tests on nonautomatic weighing instruments (NAWIs) will be discussed, since the number of applications submitted for type approval under this category is the largest among all specified measuring instruments.

## 2 Uncertainty in type approval tests and in verification

### 2.1 Test requirements of type approval and verification for weighing instruments

The test requirements for type approval and verification of NAWIs, as stipulated in the current Measurement Law, are shown in Table 1.

The MPE is specified for each test. If the measurement errors are within the specified MPE in every test, then the test result is deemed to conform. If the errors exceed the MPE, then it is decided as non-conforming. Thus, only a NAWI that passes all the tests will be accepted, and one that fails to pass any one of the tests will be rejected.

**Table 1** Test requirements of type approval and verification

| Type approval | Verification |
| --- | --- |
| Instrumental error test | Instrumental error test |
| Eccentricity test | Eccentricity test |
| Tilting error test | Discrimination test |
| Temperature characteristics test | Zero error test just after switching on |
| Zero error test just after switching on | Repeatability test with series of loading |
| Span stability test just after switching on | *(about 5 items)* |
| Repeatability test with series of loading | |
| Indication limit test | |
| Creep characteristics *(about 30 items)* | |

### 2.2 Definition of type approval and verification

In this paper, type approval and verification will be defined respectively and the uncertainty in measurement will be discussed based on these definitions.

In type approval tests, the design of a new type of specified measuring instrument is examined in order to ascertain its conformity with the technical requirements. Type approval tests consist of tests on the characteristics that solely depend on the design.

Therefore, one or several samples of a measuring instrument are submitted to type approval tests. When type approval is obtained, the design of this type of instrument shall meet the requirements laid down by the relevant legal regulation and it shall perform adequately under the conditions of practical specified use.

Verification is carried out in order to ascertain the conformity of individual items of a type-approved specified measuring instrument to the requirements for performance. Verification tests consist of the tests on those characteristics that depend on each item. If each item gives rise to a major instrumental error, some of the tests performed in type approval could be applicable to verification as well. Actually, the test results of type approval can be substituted in verification.

### 2.3 Uncertainty in type approval tests and verification

There are various methods for estimating uncertainty in measurement [9–14]. This paper shows two ways of estimating the uncertainty in measurement as follows:

- (i) Uncertainty of performance of NAWIs (see Equation (1))
- (ii) Uncertainty in type approval tests on NAWIs (see Equation (2))

$$u = \sqrt{V_r + V_d + V_s + (V_e + V_t) \times W^2} \tag{1}$$

$$u = \sqrt{V_d + V_s} \tag{2}$$

where:

- $u$ = standard uncertainty in each test
- $V_r$ = variance of repeatability
- $V_d$ = variance of rounding error
- $V_s$ = variance of the test load of the weight
- $V_e$ = relative variance by eccentric load
- $V_t$ = relative variance by temperature characteristic
- $W$ = load on a receptor

Regarding (i) above, each term in Equation (1) is chosen from major factors of the uncertainty in measurement in type approval tests. This information is what users will need as well as the satisfactory performance of NAWIs.

In type approval tests, each factor of the errors related to the performance of NAWIs is tested one by one. Other factors are small enough to be ignored when estimating the total uncertainty under standard conditions. As shown in Equation (2), error factors of the uncertainty of NAWIs are the variance of rounding errors and that of the test load of the weights.

The reason why the variance of the rounding errors should be considered as a factor of the uncertainty in measurement is as follows: If six measurements gave the same values, each value might fall under one scale interval but be spread over the interval. Therefore, the variance within one scale interval should be considered. In this respect, the variance of the rounding errors should be included in the factors of the uncertainty of the type approval test. However, if all the values measured six times are totally different, rounding errors are naturally included and they do not need to be included in the uncertainty of the type approval test. Here, assuming that all the values are almost equivalent, rounding errors should be included in the factors of uncertainty of the type approval test.

Regarding the specified measuring instruments whose conformity is decided based on the average of measurement results or standard deviation, the variance of repeatability is included in the factors of the uncertainty. But concerning NAWIs, it is not included due to the following reason: Regarding repeatability test on NAWIs, a series of six measurements is taken and the results of each measurement are assessed separately. In other words, if one of the six measurement results fails to pass the test despite the other five passing, the instrument will be rejected as a non-conforming item. Thus the average or standard deviation of the measurement results is not used for the assessment of NAWIs. This is why the variance of repeatability is not included as a factor of the uncertainty in measurement here.

Type approval tests and verification are basic rules provided by the Japanese Measurement Law and related regulation. If the enforcement of requirements is tightened, this will increase production costs and retail prices of the specified measuring instruments, which would finally act against the public interests [15, 16]. Setting stricter standards should be left to the voluntary control of the manufacturing industry, since their requirements in general are stricter than those of national regulations. If the national law is tightened, they will make their standards stricter than ever. This situation could increase the cost considerably and never benefit the public.

The uncertainty of verification can also be evaluated in the following way:

1. Estimate the uncertainty by the same way as at type approval.
2. Not consider the uncertainty because the main purpose of verification is to ensure that the structure of each instrument conforms to the design.
3. Not consider the uncertainty in view of time, cost and public interests.

## 3 Criteria of conformity in type approval

### 3.1 Criteria of conformity in type approval and verification

Figure 1 shows an example of the relationship between measurement result, uncertainty, MPE and conformity criteria.

- **Case 1:** Both the measurement result and the uncertainty lie within the MPE. In this case, the result is obviously conforming.
- **Case 2:** The measurement result lies within the MPE but a part of the uncertainty lies outside the MPE. Under current legislation, the result is conforming, since the conformity is decided only by the measurement value. If the uncertainty in measurement is considered, however, the result can be deemed to be non-conforming.
- **Case 3:** The measurement result lies outside the MPE and the result is non-conforming under current legislation. But if the uncertainty in measurement is considered, a part of the uncertainty lies within the MPE, and it is deemed to be conforming.
- **Case 4:** Both the measurement result and the uncertainty lie outside the MPE. In this case, the result is obviously non-conforming.

![](../figures/fig-p008-01.png)

**Figure 1** Relationship between measurement value, uncertainty, maximum permissible error and criteria for deciding conformity

Regarding Cases 2 and 3, the question would arise of how to decide the conformity considering the uncertainty in measurement.

In ISO 14253-1 [17], the criteria for deciding conformity of measurement results, including the uncertainty in measurement, is provided as follows: First, discuss how to consider the uncertainty in measurement and achieve a consensus about the standard of acceptance among the parties involved. If a consensus cannot be achieved, accept only Case 1 as conforming for consumer protection. In type approval and verification, the relevant parties are the government (or organizations designated by the government) and private companies that apply for type approval. Their relationship is not equal, as the position of the applying customer tends to be weaker. Since it should be difficult to reach a consensus through discussion between them, only Case 1 will be accepted according to ISO 14253-1.

The MPE is a concept which was introduced at the time when the uncertainty in measurement had not been considered. To introduce the concept of uncertainty in measurement, the MPE should also be reviewed. It is possible to extend the range of the MPE in accordance with the uncertainty in measurement. Nevertheless, the uncertainty in measurement will be reduced by the development of technology in the future. It is not a worthwhile idea to extend the range of the MPE periodically in accordance with the uncertainty in measurement. In this paper, discussion is based on the premise that the MPE should not be changed.

Market surveillance was carried out focusing on the performance of NAWIs which are in daily use, not on the needs of users.

Classes of NAWIs are shown in Table 2. The accuracy is classified from class 1 to class 4. A NAWI of class 1 has the narrowest range of MPE, whereas one of class 4 has the largest. As to NAWIs of classes 3 and 4, the range of MPE is larger, while the uncertainty in measurement is quite small. Therefore, the uncertainty in measurement does not affect the conformity decision on the instruments of classes 3 and 4. The uncertainty in measurement will greatly affect the conformity decision on NAWIs of class 1. Incidentally, a scale interval of a NAWI of class 1 is specified to be equal to or more than 0.01 g in Japan while that in some of EU countries is 0.001 g. Therefore, the uncertainty in measurement will significantly affect NAWIs of class 1 in those countries.

In Japan, there are several manufacturers of NAWIs of class 1. Through voluntary cooperation between three companies, the instrumental error tests in type approval were carried out on the NAWIs of class 1 of some of EU countries and the NAWIs of classes 1 and 2 of Japan. The relationship between the measurement results, uncertainty in measurement and the MPE is shown in Figures 2–7.

On the horizontal axis of each figure, the mass of the weights loaded on the NAWIs is shown, and on the vertical axis, the deviation between the indication of the NAWIs and the mass of a weight. The dashed line in each figure shows the range of the MPE. If the deviation is within the dashed line range, the instruments will be deemed to be conforming.

In the case of Figure 2, weights of 50 g, 100 g, 150 g and 200 g were loaded. When a weight of 50 g was loaded, the indication was 50.000 g and when 100 g was loaded, it was 100.001 g, with a deviation of 0.001 g.

It was confirmed that the test result of domestic NAWIs of classes 1 and 2 lay well within the range of MPE, even inclusive of the uncertainty in measurement (Figures 2–5). The test results of NAWIs of class 1 of some EU countries also lay within the range of MPE inclusive of the uncertainty, whereas one of them gave a little larger degree of uncertainty (Figures 6 and 7). In fact, for these manufacturers, it is acceptable that the uncertainty in measurement is introduced into the conformity decision in type approval and verification.

Accordingly, this paper proposes that only Case 1 should be accepted in type approval tests for NAWIs.

As Case 2 is also accepted under current legislation the downside of rejecting Case 2 shall be discussed. The downside would be as follows: an increase in the proportion of defective items at the manufacturer’s before shipping, an increase in the time needed for inspection and an increase in the retail price. If these downsides exceed the advantage of an improvement in performance, then the revision of the Measurement Law would not be preferable. Conversely, the revision would be desirable when the advantage exceeds the downside.

**Table 2** Relationship between accuracy class of domestic NAWIs and uncertainty

| Accuracy class | Scale intervals | Number of scale intervals (maximum capacity / scale interval) | Example: Indication value of NAWI with maximum capacity 500 g | Degree of influence of uncertainty |
| --- | --- | --- | --- | --- |
| 1 | $0.01\text{ g} \le e$ | $50,000 \le n$ | 0.00 g, 0.01 g, 0.02 g, …, 500.00 g | large |
| 2 | $0.01\text{ g} \le e \le 0.05\text{ g}$ | $100 \le n \le 100,000$ | 0.00 g, 0.05 g, 0.10 g, …, 500.00 g | |
| 2 | $0.1\text{ g} \le e$ | $5,000 \le n \le 100,000$ | 0.0 g, 0.1 g, 0.2 g, …, 500.0 g | |
| 3 | $0.1\text{ g} \le e \le 2\text{ g}$ | $100 \le n \le 10,000$ | 0 g, 2 g, 4 g, …, 500 g | |
| 3 | $5\text{ g} \le e$ | $500 \le n \le 10,000$ | 0 g, 5 g, 10 g, …, 500 g | |
| 4 | $5\text{ g} \le e$ | $100 \le n \le 1,000$ | 0 g, 10 g, 20 g, …, 500 g | small |

However, in the case of NAWIs, the above downside would be impossible. This will not occur because manufacturers have improved the designs and quality of products and realized automatic/unmanned inspection in-house. Even if Case 1 became the only case that would be accepted in type approval tests, no problem would arise due to the advances in manufacturing technology.

![](../figures/fig-p010-01.png)

**Figure 2** Domestic NAWI of class 2: Relationship between measurement results, measurement uncertainty and MPE(1) (maximum capacity 220 g, scale interval 0.01 g, complementary scale interval 0.001 g)

![](../figures/fig-p010-02.png)

**Figure 3** Domestic NAWI of class 2: Relationship between measurement results, measurement uncertainty and MPE(2)

![](../figures/fig-p010-04.png)

**Figure 4** Domestic NAWI of class 1: Relationship between measurement results, measurement uncertainty and MPE(1) (maximum capacity 620 g, scale interval 0.01 g, complementary scale interval 0.001 g)

![](../figures/fig-p010-03.png)

**Figure 5** Domestic NAWI of class 1: Relationship between measurement results, measurement uncertainty and MPE(2) (maximum capacity 620 g, scale interval 0.01 g, complementary scale interval 0.001 g)

![](../figures/fig-p010-05.png)

**Figure 6** NAWI of class 1 in certain EU countries: Relationship of measurement results, measurement uncertainty and MPE(1) (maximum capacity 220 g, scale interval 0.001 g, complementary scale interval 0.0001 g)

![](../figures/fig-p010-06.png)

**Figure 7** NAWI of class 1 in certain EU countries: Relationship between measurement results, measurement uncertainty and MPE(2) (maximum capacity 220 g, scale interval 0.001 g, complementary scale interval 0.0001 g)

### 3.2 Criteria for deciding conformity of the specified measuring instruments other than NAWIs in type approval tests

For NAWIs, even if Case 1 became the only case that would be accepted in type approval tests, no problem would occur. But this is not applicable to other categories of specified measuring instruments.

#### 3.2.1 Uncertainty $>$ MPE

Some categories of specified measuring instruments have an uncertainty in measurement larger than the MPE. No result could pass type approval tests if Case 1 became the only case of conforming. Type approval tests have no meaning for them. In this case, the uncertainty in measurement should not be considered in the conformity decision. First of all, the uncertainty in measurement should be reduced.

#### 3.2.2 Uncertainty $\le$ MPE

Other categories of specified measuring instruments have an uncertainty in measurement smaller than the MPE. If the proportion of the uncertainty to the MPE is large, requirements would be much more severe by making Case 1 the only case of conforming compared to current legislation in which the uncertainty in measurement is not considered. For example, if the proportion of the uncertainty in measurement rises up to 90 % of the MPE, the MPE will virtually become one-tenth compared with that of the current legislation. This means a high probability of being decided as non-conforming. Accordingly, this paper proposes that the uncertainty in measurement should not be considered in a conformity decision if the proportion of the uncertainty in measurement to the MPE exceeds one-third. For these categories of specified measuring instrument as well, the uncertainty in measurement should be reduced first.

This paper proposes that the uncertainty in measurement should be considered in a conformity decision if the proportion of the uncertainty in measurement to the MPE is less than one-third. This value of one-third is based on long-standing experiences in industry and this would be accepted by manufacturers. In any case, the consensus among manufacturers is indispensable to avoid confusion.

## 4 Conclusion and summary

The following are the conclusions obtained from the investigation:

1. The uncertainty in measurement in the type approval tests is different from that in the performance of nonautomatic weighing instruments (NAWIs). The factors of the uncertainty in measurement in type approval tests are the variance of the rounding error and the variance of the test load of the weights.
2. If the conformity decision in type approval tests is based on the average or standard deviation of the measurement values, the variance of repeatability should also be evaluated as one of the factors of the uncertainty in measurement.
3. In type approval tests, if the uncertainty in measurement is equal to or less than one-third of the MPE, the uncertainty in measurement should be considered in the conformity decision. In this case, if the measurement results including the uncertainty in measurement lie within the MPE, it should be decided as conforming, and the rest as non-conforming. Before applying these criteria, consensus among the manufacturers of each instrument shall be achieved.
4. In type approval tests, if the uncertainty in measurement exceeds one-third of the MPE, the uncertainty in measurement should not be considered in the conformity decision. Efforts should be made to reduce the uncertainty in measurement.
5. As to the uncertainty in measurement in verification, there are several ways of approaching this such as the way applied to type approval tests, or the way in which the uncertainty in measurement is not considered at all, etc.

## Acknowledgements

The author is indebted to Shinko Denshi Co., Ltd., Sartorius K.K. and Mettler-Toledo K.K. for their substantial contribution to the completion of this paper.

He wishes to thank Dr. M. Tanaka, Dr. M. Koike, Dr. K. Ehara, Dr. H. Tanaka, Mr. T. Nakamura, Mr. M. Horita, Mr. T. Kojima, Mrs. Y. Ohtake, the staff of the Mass and Force Standards Section of the Mechanical Metrology Division, and the staff of the Legal Metrology Division of the National Metrology Institute of Japan (NMIJ), AIST for their helpful suggestions and useful discussions.

## References

- [1] W. Schulz and K.D. Sommer, Uncertainty of measurement and error limits in legal metrology, *OIML Bulletin* Vol. XL, No. 4, pp. 5–15, 1999.
- [2] M. Buzoianu, Measurement uncertainty and legal limits in analytical measurements, *OIML Bulletin* Vol. XLI, No. 1, pp. 5–12, 2000.
- [3] V. Daniela and I. Castanheira, Uncertainty budgets and MPEs in refractometry: A project study, *OIML Bulletin* Vol. XLI, No. 4, pp. 8–12, 2000.
- [4] T. Skwirczynski, Uncertainty of the calibrating instrument, confidence in the measurement process and the relation between them, *OIML Bulletin* Vol. XLII, No. 3, pp. 5–10, 2001.
- [5] T. Lammi, Calibration of weighing instruments and uncertainty of calibration, *OIML Bulletin* Vol. XLII, No. 4, pp. 9–20, 2001.
- [6] M.T. Clarkson, T. Collins and B. Morgan, A combinatorial technique for weighbridge verification, *OIML Bulletin* Vol. XLIII, No. 2, pp. 5–12, 2002.
- [7] K.D. Sommer and M. Kochsiek, Role of measurement uncertainty in deciding conformance in legal metrology, *OIML Bulletin* Vol. XLIII, No. 2, pp. 19–24, 2002.
- [8] J.G.M. Grinten, Confidence levels of measurement based decisions, *Proc. of 11th Flomeko Conf.*, Groningen, Netherlands, May 2003, pp. 1–10.
- [9] J.G.M. Grinten and Charles M.E.E. Peters, Trend analysis, General model and application to high-pressure gas flow standards, *Proc. of the IMEKO XIII Conf.*, Turin, Italy, Sep. 1994, pp. 1161–1164.
- [10] Japanese version supervised by Kozo Iizuka, ISO International document – *Guide to the Expression of Uncertainty in Measurement*, Japanese Standards Association, 1996.
- [11] Masayoshi Koike, *Instrument and Control*, 37-5, pp. 312–317, 1998.
- [12] S. Bell, *Measurement Good Practice Guide No. 11*, National Physical Laboratory, 1999.
- [13] Study group of traceability of weighing instruments, Japan Measuring Instruments Federation, *Guideline for calibration laboratory of weighing instruments to acquire JCCS accreditation*, 2002.
- [14] National Institute of Technology and Evaluation, Japan Calibration Service System, *Guidelines for evaluation of uncertainty in calibration*, 2002.
- [15] Toshiro Masui, Consideration on accuracy for deciding instrumental errors in inspection of verification standards, *Institute Symposium on Accuracy*, JCSS committee, 1969.
- [16] JIS Z 8403, *Quality characteristics of products – General rules for deciding the standard value*, Japanese Standards Association, 1996.
- [17] ISO 14253-1: *Geometrical Product Specifications (GPS) – Inspection by measurement of workpieces and measuring equipment – Part 1: Decision rules for proving conformance or nonconformance with specifications*, 1998.
