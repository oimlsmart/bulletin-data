---
pubid: OIML Bulletin 1997-03-06
issue: 1997/03
seq: 6
title: Pooled variance and its applications with specific reference to Type A uncertainty
  in the calibration of measuring instruments - S. V. Gupta
authors: []
lang: en
section: technique
kind: article
era: image
pages:
  from: 31
  to: 35
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 266.0
  - 285.0
  - 597.0
  - 709.0
  width_px: 582
  height_px: 745
source_pdf: oiml-bulletin-jul-1997.pdf
series_continuation: false
---

S. V. GUPTA, National Physical Laboratory, New Delhi, India

## Abstract

This paper deals with the concept of pooled variance, the conditions under which it is valid, the categorizing of measuring instruments in order to calculate variance, and also the necessity for pooled variance for evaluating Type A uncertainty for measuring instruments received for calibration.

A method is proposed for calculating pooled variance and justification for pooling, taking a typical example of five proving rings. It has been suggested that in addition to its use for the estimation of Type A uncertainty, standard deviation from the pooled variance may be used for:

- testing the authenticity of fresh observations;

- maintenance of measuring instruments;

- fixing the maximum permissible error for regulatory purposes; and

- rejection of an instrument under calibration.

## 1 Introduction

The Guide to the Expression of Uncertainty in Measurement [1] is consistent with the recommendations of the Working Group instituted by the BIPM in 1980 [2] and those of the CIPM in 1981 and 1986 [3, 4]. The GUM is the most widely accepted international document; besides some suggestions by Ernesto et al. [5] it is also a most comprehensive and concise document.

The National Physical Laboratory (New Delhi) and in particular the author have been associated with the subject of uncertainty and its dissemination for some time. Various documents and lectures [6,7,8] were prepared on the hitherto accepted concepts on behalf of the Commonwealth Science Council (London) and widely distributed in training programs held under the Asia Pacific Metrology Program and at the Commonwealth India Metrology Centre, New Delhi.

The concept of Type A and Type B uncertainties is relatively new to scientists in calibration laboratories at secondary and tertiary levels and also to users in industry, especially in developing countries. Therefore wider publicity is necessary, in terms of detailed papers on the various aspects dealt with.

To disseminate the concepts of the Guide to the participants of the National Workshop on the Role of Metrology in Total Quality Management (18-19 August 1995), in a recent paper [9] the author discussed estimation of Type A and Type B uncertainties when dealing with a single measurand or when assigning the value to an artifact. Several highly useful concepts are only briefly mentioned in the Guide.

One such important concept is the pooled variance of the instrument; its applications and methods of calculation are highlighted in this paper, as is the difficulty in finding a solution to assign Type A uncertainty to instruments received for calibration.

## 2 Pooled variance

The pooled variance of an instrument is the arithmetic mean of a large number of variances, after taking into consideration their respective degrees of freedom. It is valid when the value of the input supplied to the instrument remains constant for each repetition, and the variation is mainly due to the instrument under calibration. This situation exists during the calibration of many measuring instruments, e.g. when calibrating weighing instruments against standard weights or linear dial gauges against slip gauges.

A similar situation may arise during the calibration of electrical instruments, when a current or voltage of constancy by one order of magnitude or better is

supplied to an ammeter/voltmeter, or during the calibration of a proving ring using a dead weight machine. In all these cases, observations mainly vary due to the instruments under calibration.

## 3 Type A uncertainty of measuring instruments received for calibration

Most instruments are calibrated by observing the reading of the instrument, the value of the standard input supplied to it being known. Ammeters, voltmeters, dial pressure gauges, linear dial gauges and weighing machines are but a few examples. Such instruments are calibrated at several points: at each point, in addition to the correction to be applied, Type A as well as Type B uncertainties are required to be given.

As per the Guide, Type A standard uncertainty is equal to the standard deviation. To calculate the latter, a large number of repetitions should be taken at each point being calibrated. However due to time and resource constraints, it is not possible to take a sufficiently large number of repetitions at each point, so the calculation of variance for the purpose of Type A uncertainty presents a problem.

Firstly the standard deviation of two or three observations has little meaning and secondly, it is more likely that there are wide variations in its values from one point to another of the same instrument. So the Type A uncertainty reported is more likely to be different not only for two calibrated instruments of the same type (for the same user) but may also be different at the various points at which the instrument has been calibrated. This will naturally confuse the user and may also cause some surprise especially when several different values of uncertainty appear on the instrument certificate.

The concept of pooled variance may be used to solve this problem. It has been suggested that the standard deviation at each point of calibration may be replaced by the square root of the pooled variance.

## 4 Calculation of pooled variance

All instruments may be divided into two categories for the purpose of calculation of pooled variances:

## Category I: the variance is independent of the input quantity

All instruments having a linear relation between the input quantity and the reading on their scale fall into

this category. In this case, variances at different points of the scale may be pooled together.

## Category II: the variance depends on the input quantity

All instruments having non linear scales will fall into this category. In this case, only variances for the same input quantity can be pooled together. So the pooling is to be carried out on different instruments of same kind for each input quantity, which requires more effort and a larger number of instruments before a reliable estimate of pooled variance is obtained.

## 4.1 Category I: the variance is independent of input quantity

Let an instrument be calibrated at I number of points and at each point, J number of observations have been taken. The mean of J observations at the $ \mathrm{i}^{th} $ point is $ \mathrm{R}_{i} $ and the $ \mathrm{j}^{th} $ observation at the $ \mathrm{i}^{th} $ point is denoted by $ \mathrm{r}_{ij}. $ Then

$$
R _ {i} = \left[ r _ {i 1} + r _ {i 2} + r _ {i 3} + \dots \dots + r _ {i J} \right] / J = \Sigma \left(r _ {i j}\right) / J
$$

If the variation in the indications of the instrument is independent of the value of the indication, then to obtain the pooled variance $ S^{2} $ the squares from the mean value of each indication are added and the sum thus obtained is divided by I(J-1). This is illustrated in Table 1.

Table 1

<table><tr><td>Point of the scale</td><td>Observations</td><td>Mean</td><td>Sum of squares from the mean</td></tr><tr><td>L1</td><td>r11,r12,r13,...r1J</td><td>R1</td><td>$\Sigma(r_{1j}-R_{1})^{2}$</td></tr><tr><td>L2</td><td>r21,r22,r23,...r2J</td><td>R2</td><td>$\Sigma(r_{2j}-R_{2})^{2}$</td></tr><tr><td>L3</td><td>r31,r32,r33,...r3J</td><td>R3</td><td>$\Sigma(r_{3j}-R_{3})^{2}$</td></tr><tr><td>L4</td><td>r41,r42,r43,...r4J</td><td>R4</td><td>$\Sigma(r_{4j}-R_{4})^{2}$</td></tr><tr><td>..</td><td>...</td><td></td><td>...</td></tr><tr><td>..</td><td>...</td><td></td><td>...</td></tr><tr><td>..</td><td>...</td><td></td><td>...</td></tr><tr><td>L1</td><td>rI1,rI2,rI3,...rIJ</td><td>R1</td><td>$\Sigma(r_{Ij}-R_{I})^{2}$</td></tr></table>

The pooled variance is:

$$
S ^ {2} = \Sigma \Sigma \left(r _ {i j} - R _ {i}\right) ^ {2} / I (J - 1)
$$

where i takes values from 1 to I in the first summation and j takes values from 1 to J in the second summation.

## 4.2 Category II: the variance depends on input quantity

In this case variances taken for the same input quantity magnitude are pooled together for similar kinds of instruments.

If $ s_{i}^{2} $ is the variance of $ n_{i} $ number of observations then the pooled variance $ S^{2} $ for N such sets for a particular point of similar instruments is given by:

$$
S ^ {2} = \Sigma \left(n _ {i} - 1\right) s _ {i} ^ {2} / \Sigma \left(n _ {i} - 1\right)
$$

where i takes values from 1 to N.

An example follows for the justification and calculation of pooled variance from variances taken at different points of calibration of the same instrument; the pooled variances for several instruments of the same kind are themselves also pooled. The square root of the pooled variance will then be the Type A standard uncertainty for the instrument under calibration at all points.

## 5 Uses of pooled variance

## 5.1 Estimation of Type A uncertainty of an instrument

The calibration data of five proving rings was analyzed: each of three rings A, B and C of the same type had a dial gauge as an indicating device, while each of the others (D and E) were fitted with a six-digit electronic indicating counter. The latter were much more readable.

The mean value of the variance, the value of the ratio between the maximum and minimum variances and the ratio of the maximum variance with the mean variance have been tabulated in the $ 1^{\mathrm{st}} $ $ 2^{\mathrm{nd}} $ and $ 3^{\mathrm{rd}} $ rows of Table 3. The greater variance has always been taken as the numerator, so that all ratios are suitable for Fisher's F test [10].

Each ring was tested at ten points and observations for each point were repeated three times. The variances of three observations at each point are given in Table 2.

Table 3 Mean variances and ratios of maximum to minimum and maximum to mean variances

<table><tr><td>Mean var.</td><td>0.1087</td><td>0.0453</td><td>0.0360</td><td>13.000</td><td>217.767</td></tr><tr><td>Ratio of Max./Min.</td><td>72.6418</td><td>16.335</td><td>26.8656</td><td>49.3333</td><td>55.5807</td></tr><tr><td>Ratio of Max./Mean</td><td>2.2387</td><td>3.6059</td><td>2.5000</td><td>3.7948</td><td>2.6358</td></tr></table>

Fisher's F test has been applied to test the hypothesis that variances under test belong to the same population. The degree of freedom for variances at each of ten points is only 2, while the degree of freedom for the mean variance = 20.

The value of F for 2/20 degrees of freedom at 1 % level is 5.85 and 3.49 at 5 % level of significance. Similarly the F values for 20/20 degrees of freedom are 2.94 and 2.12 at 1 % and 5 % levels of significance respectively.

The application of Fisher's F test indicates that none of the variances in any of the 5 proving rings is outside the population at 1% level of significance. The limiting value of F at 1% level of significance for 2 degrees of freedom for each variance is 99.0.

Comparing the ratios of maximum value of the variance with the mean of variances in the set indicates that none of the maximum variance is outside the limits

Table 2 Variances of five proving rings

<table><tr><td>S. No.</td><td>A</td><td>B</td><td>C</td><td>D</td><td>E</td></tr><tr><td>1</td><td>0.0067</td><td>0.0267</td><td>0.0600</td><td>4.6667</td><td>20.6667</td></tr><tr><td>2</td><td>0.0800</td><td>0.0200</td><td>0.0867</td><td>2.0000</td><td>44.6667</td></tr><tr><td>3</td><td>0.0600</td><td>0.0000</td><td>0.0867</td><td>4.6667</td><td>98.0000</td></tr><tr><td>4</td><td>0.2600</td><td>0.1400</td><td>0.1400</td><td>4.6667</td><td>186.000</td></tr><tr><td>5</td><td>0.4867</td><td>0.2067</td><td>0.0267</td><td>4.6667</td><td>254.000</td></tr><tr><td>6</td><td>0.0600</td><td>0.0600</td><td>0.1800</td><td>56.0000</td><td>416.666</td></tr><tr><td>7</td><td>0.4067</td><td>0.0600</td><td>0.0867</td><td>14.0000</td><td>542.000</td></tr><tr><td>8</td><td>0.3467</td><td>0.0467</td><td>0.0267</td><td>98.6667</td><td>772.667</td></tr><tr><td>9</td><td>0.1800</td><td>0.0200</td><td>0.0067</td><td>42.0000</td><td>872.000</td></tr><tr><td>10</td><td>0.2867</td><td>0.3267</td><td>0.0200</td><td>28.6667</td><td>1148.000</td></tr></table>

even at 5% level of significance for rings A, C and E and at 1% level for rings B and D.

The ratios of the mean variances for rings A, B and C show that all mean variances belong to the same population at 1% level of significance.

It may be noticed that the ratio of mean variances of rings E and D is 16.75, which is much larger than the F value of 2.94 for 20/20 degrees of freedom. Hence the two mean variances cannot be said to belong to the same population even at 1% level of significance.

As the data analyzed has only two degrees of freedom and the last digit in the data is only a visual estimate, a stray case of wide variation may be neglected.

From the above, it may be reasonably concluded that all variances in the set may be pooled and the resulting square root taken as the Type A standard uncertainty. It is also reasonable to take the average of the variances for similar proving rings to form a pooled variance. When such data is accumulated over one or two years, a reliable value of the pooled variance may be established. The square root of this pooled variance may thus be taken as the Type A standard uncertainty for future use.

A similar process gives a reliable value of pooled variance when used for many similar instruments of category II.

## 5.2 Testing the authenticity of observations

The standard deviation (S), the square root of the pooled variance, may also be used for testing the authenticity of the observations taken in the future on a similar instrument. A criterion may be formulated that the difference between any two observations should not be greater than the standard deviation or its multiple. For example assuming the normal distribution for all observations with S as its standard deviation, then no difference between any two observations should be greater than twice the value of 1.96S, at 95% level of confidence.

The idea of pooled variance has been used for routine calibration of weights in mass standards activity of the New Delhi National Physical Laboratory for a number of years. In a precision balance for a specific range, the variation in the observations is almost independent of the denomination of weights. The standard deviation from the pooled variance is determined and used as permissible limits for the two mass values obtained for the same weight by two observers under almost the same environmental conditions. If the difference between the two values is less than 2S, their mean is taken as the mass value of the weight piece with S as one component of Type A standard uncertainty. Otherwise the mass value of the

weight is re-determined; this is a stricter criterion than that suggested in the previous paragraph.

## 5.3 Maintenance of laboratory instruments

To ensure the correct operation of a measuring instrument, not only its calibration but also its repeatability should remain unaltered, or at least within a specified range. The standard deviation - i.e. the square root of the variance - is a good measure of the repeatability of an instrument, hence continuous monitoring of its variance should be carried out. Variances are calculated at prescribed regular intervals of time, preferably based on the same number of observations (for ease of calculation). The progressive mean of these variances, i.e. the pooled variance, is calculated. For a good working instrument the new variance should belong to the same population; to verify this Fisher's F test may be applied. The ratio of the new variance to its pooled variance should not exceed the value of F, tabulated for appropriate degrees of freedom at a prescribed level of significance (e.g. 5 %). The degree of freedom of the new variance would be the number of observations-1, while for pooled variance it would be:

$ \Sigma(\mathrm{n_{i}}-1) $ , where the summation is taken over N pooled variances.

A graph of all the previous values of standard deviations should also be drawn - if it shows an upward trend and the new value exceeds a certain specified value then the instrument may either be discarded or downgraded for less precise work.

## 5.4 Fixing the maximum permissible error (mpe) of an instrument

Having determined the pooled variance, the mpe may be fixed. Indeed, mpe and standard deviation are related: an instrument having an mpe lower than its repeatability is clearly of no practical value. For example, a reasonable value of the mpe of the instrument may be twice the value of the standard deviation, i.e. the standard deviation of any instrument should not be greater than half of its maximum permissible error.

## 5.5 Rejection of an instrument received for calibration

If the pooled variance of a certain type of instruments is already known, then a particular instrument received

for calibration may be rejected if its sample variance is greater than the prescribed limits. Fisher's test may be considered again, for example the ratio of the sample variance to the pooled variance of the group of instruments may not exceed the tabulated value for the known degrees of freedom at 1% level of significance. Attention is drawn to the ratio of the mean variances of proving rings D and E in 5.1. Had some fixed criterion existed, it would have been possible to reject the proving ring on the basis of its variance. For example, according to the criterion proposed above, proving ring E could be rejected.

## 6 Conclusions

The concept of pooled variance is relatively new to scientists engaged in calibration work, so its potential uses have not been fully exploited. It is hoped that this work may serve as a "stepping stone" to realize the importance of this concept and the full exploitation of its applications. Use of pooled variance for fixing maximum permissible error and rejection of an instrument may also help in preparing quality manuals. National laboratories and custodians of national measurement standards should play an active role in this area. Usually, such laboratories have the capability and resources to generate sufficient data in terms of pooled variances for common measuring instruments and to discuss and finalize the criteria for (a) maintenance, (b) fixing maximum permissible errors of measuring instruments and (c) rejection of measuring instruments received for calibration.

## 7 Acknowledgments

The author is grateful to Shri M. K. Dasgupta and Shri R. S. Sharma of the Activity of Force Standards at National Physical Laboratory, New Delhi for providing necessary data on proving rings and also for useful discussions held with the author.

## References

[1] Guide to the Expression of Uncertainty in Measurement - BIPM, IEC, IFCC, ISO, IUPAC, IUPAP, OIML; ISO/TAG 4/WG 3:1993

[2] CIPM, BIPM Proc. Verb. Com. Int. Poids et Mesures; Vol. 48, C1-C30, 1980 (French); BIPM; "Report on the BIPM Inquiry on Error Statements", Rapport BIPM-80/3, 1980 (English)

[3] Kaarls, R. Proc. Verb, Comm. Int. Poids et Mesures, Vol. 49, A1-A12, 1981 (French); Giacomo, P. Metrologia Vol. 17. 73-74, 1981 (English)

[4] CIPM; BIPM Proc. Verb. Comm. Int. Poids et Mesures, Vol. 54, 14, 35, 1986 (French); Giacomo, P. Metrologia Vol. 24, 49-50, 1987 (English)

[5] "On the application of the Guide to the Expression of Uncertainty in Measurement to Measuring Instruments" - Ernesto Arri, Franco Cabiati, Saverio D'Emilo, Luingi Gonella; Measurement, Vol. 18, 51-57, 1995

[6] "Guidelines for Estimation & Statement of Overall Uncertainty in Measurement Results" Commonwealth Science Council, London Publication No. CSC (80) MS-9, Feb. 1980

[7] "Computation of Uncertainty" - Gupta, S. V. Mapan-Journal of Metrology Society Of India, Vol. V, 237-243, 1990

[8] "How to Compute Uncertainty" - Gupta, S. V. Report on the Training Workshop on Metrology and Standardization for Developing Countries and Small Island States, 6-17 Feb. 1984. CSC Technical Publication Series 158, CSC(85) ISP-4, 1985

[9] "Error in Measurement & Estimation of Uncertainty in Measurement" - Gupta, S. V. Mapan Journal of Metrology Society Of India, Vol. X, 123-127, 1995

[10] "Analysis of Variance" - Guenther, William C. Prentice-Hall Inc.; Englewood Cliffs, N. J 1964

![](../figures/fig-p007-01.png)
