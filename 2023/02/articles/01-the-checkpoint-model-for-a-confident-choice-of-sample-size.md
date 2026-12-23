---
pubid: OIML Bulletin 2023-02-02
issue: 2023/02
seq: 1
title: The checkpoint model for a confident choice of sample size
authors:
- Manuel Bastuck and Yoshitada Tanaka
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
- file: figures/fig-p006-01.png
  page: 6
  bbox:
  - 488.0
  - 541.0
  - 949.0
  - 759.0
  width_px: 1144
  height_px: 764
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 165.0
  - 98.0
  - 780.0
  - 508.0
  width_px: 992
  height_px: 938
- file: figures/fig-p009-01.png
  page: 9
  bbox:
  - 155.0
  - 95.0
  - 845.0
  - 345.0
  width_px: 993
  height_px: 470
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 95.0
  - 95.0
  - 845.0
  - 465.0
  width_px: 1232
  height_px: 841
source_pdf: oiml_bulletin_april_2023.pdf
series_continuation: false
---

SAMPLE SIZE

# The checkpoint model for a confident choice of sample size

DR MANUEL BASTUCK, Wipotec GmbH, Germany  
DR YOSHITADA TANAKA, AIST, Japan

## Abstract

All measuring instruments that are put on the market must comply with certain regulations. Arguably, the most important aspect of this is the precision and accuracy of the actual measurement result. Testing for compliance is often done by measuring known objects and, from the measurement error, determining whether all the relevant parameters are within the prescribed limits. The number of such measurements, although crucial to the confidence in the result, is often not given much thought. It is then either too high, wasting resources, or too low, lowering the confidence. In this paper we present the checkpoint model which, given a tolerable risk for false decisions, increases the sample size gradually just until the decision can be taken with enough confidence. Applied to the real-world data of checkweighers, the sample size can be reduced from 60 with the classical approach to as low as around 20 with the checkpoint model.

## Introduction

It is a basic principle in measurement technology that the confidence¹ in the result of a measurement increases with sample size. Therefore, the larger the sample size, the better – at least in theory. In reality, increasing the sample size often requires considerable resources such as time, money, or effort. Thus, a compromise between the sample size and the confidence in the result must be found.

The resources required to collect data are usually considerable for the person performing a test or an experiment. The statistical concept of “confidence”, on the other hand, often feels much more abstract and like a sidenote, so that the sample size is “intuitively” chosen to “feel right” (Figure 1) without any statistical justification. In most cases, the chosen sample size will either be too small to reach an (implicitly) assumed confidence, prompting false decisions, or too large, wasting resources.

The problem of choosing a sample size is not new and there are many different recommendations depending on the problem at hand. This paper focuses on the special problem of testing whether a measurand (of a sample) exceeds a predefined limit. For this case, we propose an approach which will enable the examiner to choose just the right sample size depending on an easily understandable interpretation of confidence. Our approach, the next iteration of Tanaka and Tanaka (2021) [2], is first introduced theoretically, but with a strong focus on application instead of statistical theory. Afterwards, it is applied to the practical application of testing checkweighers for compliance with the well-known OIML Recommendation R 51 *Automatic catchweighing instruments*. This serves as an example of a much wider field of possible applications, such as testing utility meters for electric energy, gas, water, or heating.

![](../figures/fig-p006-01.png)

| Class | Mass of load | Number of test weighings |
| --- | --- | --- |
| X(x) | m ≤ 10 kg | 60 |
| 10 kg < m ≤ 25 kg | 32 |  |
| 25 kg < m ≤ 100 kg | 20 |  |
| 100 kg < m | 10 |  |
| Y(y) | Minimum 10 for any load |  |

| Category | Load | Number of test weighings |
| --- | --- | --- |
| X | m ≤ 1 kg | 60 |
| 1 kg < m ≤ 10 kg | 30 |  |
| 10 kg < m ≤ 20 kg | 20 |  |
| 20 kg < m | 10 |  |
| Y | Minimum of 10 for any load |  |

**Figure 1:** Comparison of the prescribed sample size between OIML R 51:1996 (top) and OIML R 51:2006 (bottom). The load and number of test weighings (the sample size) have changed, in some cases dramatically, without a statistical justification.

---

¹ We use “confidence” in a loose, everyday meaning; in the sense “confidence of making a right decision” and as the opposite of “risk” (“of making a wrong decision”). We do not imply a relation with “confidence intervals” or “precision” which can be problematic [1].

## Dynamic sample collection

Let us consider, without loss of generality, an instrument which shall not exceed a certain maximum permissible standard deviation² (MPSD, generally “error limit”) of its measurement errors. For example, and for easier wording in the following, it could be an automatic weighing instrument which measures the mass of objects. Its true standard deviation (SD&lt;sub&gt;real&lt;/sub&gt;) is unknown, but we can estimate it. To do so, a certain number of objects *n* with known masses are measured, and the measurement errors are recorded as the difference between known and measured mass. Computing the standard deviation of this sample of size *n* provides an estimate SD&lt;sub&gt;meas&lt;/sub&gt; for SD&lt;sub&gt;real&lt;/sub&gt;.

The “classical” procedure to test whether the scale’s measurement errors are below the MPSD is as follows:

1) Take a sample of measurement errors of predefined size *n*,
2) compute its standard deviation as an estimate SD&lt;sub&gt;meas&lt;/sub&gt; for the true SD&lt;sub&gt;real&lt;/sub&gt;,
3) decide “fail” if SD&lt;sub&gt;meas&lt;/sub&gt; &gt; MPSD, “pass” otherwise.

Being predefined, it is unlikely that the sample size *n* is the best compromise between confidence in the result and resource usage. But what is the best compromise, i.e. the best sample size, in this case?

To answer this question, consider the worst-case scenario. This is not a measuring instrument with an extremely large SD&lt;sub&gt;real&lt;/sub&gt;, but one with SD&lt;sub&gt;real&lt;/sub&gt; = MPSD. This instrument should theoretically “pass”, but is infinitely close to the border of “failing”, so that any small disturbance could change the decision. Hence, the number of false decisions in this worst-case scenario will always be close to 50 %. The risk of a false decision will be lower for any other instrument with SD&lt;sub&gt;real&lt;/sub&gt; above or below MPSD as this makes the decision “clearer”.

We take the worst-case scenario as the basis for a Monte Carlo simulation. This means that we use a computer to simulate, for example, 100 000 normally distributed samples with a given sample size. The normal distribution is chosen because that is how random measurement errors are distributed. The SD&lt;sub&gt;meas&lt;/sub&gt; is computed on these 100 000 samples as if they were real data, resulting in 100 000 possible outcomes of an actual measurement. Figure 2a shows that even though the SD&lt;sub&gt;real&lt;/sub&gt; was 1 for all samples, possible SD&lt;sub&gt;meas&lt;/sub&gt; range from 0.4 to 1.6 if the sample size was as low as 10. This kind of uncertainty decreases with larger sample sizes, but never becomes zero for a finite sample size. This is true for any measurement.

---

² Please note that the checkpoint model is applicable to all sorts of statistical measures and the standard deviation is only a convenient example.

It is impossible to pick a finite value and tell with 100 % confidence that we will never measure any value above or below it. However, we can determine a value below which only 1 % of all measurement results are located. This value is the maximum of the 1 % smallest values (1 000 in a simulation of 100 000) and shown in Figure 2a in blue. It is also known as the 1st percentile because 1 % of the data are smaller than this value. The same can be done to determine the (red) 99th percentile. 1 % of the data are larger than this value. Both percentage values can be arbitrarily chosen.

If our aim is to test whether the SD&lt;sub&gt;real&lt;/sub&gt; of an instrument is below the MPSD, we could interpret the blue 1st percentile as an “acceptance boundary”: if the SD&lt;sub&gt;meas&lt;/sub&gt; is smaller than the acceptance boundary, the instrument is “passed”. Similarly, if SD&lt;sub&gt;meas&lt;/sub&gt; is larger than the red, 99th percentile “rejection boundary”, the instrument is “failed”. Any SD&lt;sub&gt;meas&lt;/sub&gt; between these boundaries does not prompt a decision. This interval thus acts as a kind of “safety margin”.

If a measured value falls within this safety margin, more samples need to be taken. This influences the next comparison in two ways. First, both the acceptance and the rejection boundary move closer to the MPSD, as determined by the percentiles based on the worst-case simulation. Second, SD&lt;sub&gt;meas&lt;/sub&gt; becomes a better estimate for SD&lt;sub&gt;real&lt;/sub&gt;. The acceptance boundary *b*&lt;sub&gt;*acc*&lt;/sub&gt; (*n*) and the rejection boundary *b*&lt;sub&gt;*rej*&lt;/sub&gt; (*n*) are functions of the sample size *n*, which cancels out the improving estimate and maintains the same confidence in the decision independent of the sample size.

The confidence in the decision can now be quantified with this model. In the worst case, 1 % of tests will produce a false decision because *b*&lt;sub&gt;*acc*&lt;/sub&gt; and *b*&lt;sub&gt;*rej*&lt;/sub&gt; have been chosen accordingly. That also means that we can be at least 99 % sure that our decision is correct. The assumption of the worst case is very strict and provides a lower limit for the confidence. The performance will be significantly better, although hard to quantify, for real instruments.

Summarized, our approach works as follows:

1) start with an empty sample;
2) add a number *n*&lt;sub&gt;*p*&lt;/sub&gt; of measurement errors to the sample, resulting in a total sample of size *n*;
3) compute its standard deviation as an estimate SD&lt;sub&gt;meas&lt;/sub&gt; for the true SD&lt;sub&gt;real&lt;/sub&gt;;
4) go back to step 2) if *b*&lt;sub&gt;*acc*&lt;/sub&gt;(*n*) ≤ SD&lt;sub&gt;meas&lt;/sub&gt; ≤ *b*&lt;sub&gt;*rej*&lt;/sub&gt;(*n*);
5) decide “fail” if SD&lt;sub&gt;meas&lt;/sub&gt; &gt; *b*&lt;sub&gt;*rej*&lt;/sub&gt;(*n*), or “pass” if SD&lt;sub&gt;meas&lt;/sub&gt; &lt; *b*&lt;sub&gt;*acc*&lt;/sub&gt;(*n*).

Step 4 can be interpreted as a checkpoint for the current sample size which only allows a decision to be made if it can be made with sufficient confidence. Hence the name “checkpoint model”.

![](../figures/fig-p008-01.png)

**Figure 2a:** Possible measured values of the standard deviation (SD&lt;sub&gt;meas&lt;/sub&gt;) for a worst-case instrument, given a true standard deviation of 1 (SD&lt;sub&gt;real&lt;/sub&gt;) for different sample sizes, *n*. The 1st percentile (blue) and the 99th percentile (red) are drawn and mark the acceptance and rejection boundaries, respectively. Figure 2 (b) uses the determined boundaries to show the decision performance of a simulated instrument with an SD&lt;sub&gt;real&lt;/sub&gt; of 0.6. Already at a sample size of 10, the instrument can be “passed” correctly in around 25 % of the cases, indicated by around 25 % of the possible SD&lt;sub&gt;meas&lt;/sub&gt; being in the blue acceptance region.

**Figure 2b:** The determined boundaries are used to show the decision performance of a simulated instrument with an SD&lt;sub&gt;real&lt;/sub&gt; of 0.6. Already at a sample size of 10, the instrument can be “passed” correctly in around 25 % of the cases, indicated by around 25 % of the possible SD&lt;sub&gt;meas&lt;/sub&gt; being in the blue acceptance region.

We would currently recommend limiting the number of checkpoints to a “reasonable” amount, e.g., not more than one checkpoint every ten measurements. In principle, each checkpoint is a new test, and in statistics, testing too often or indiscriminately easily produces wrong results. The amount of dependence between two following tests is yet to be investigated, so the checkpoints should neither be considered fully dependent nor fully independent from each other.

Figure 2b shows an example of using the checkpoint model for testing a (simulated) instrument with an SD&lt;sub&gt;real&lt;/sub&gt; of 0.6 and a worst-case false decision risk of 1 %. In roughly 25 % of cases, this instrument can already be “passed” with a sample size of only 10. Two thirds of all cases have been decided at a sample size of 20, and over 90 % at a sample size of 30. The average sample size is around 20 which is a large improvement over the classical approach with a sample size of 60 as currently used in [3]. Both approaches produce no false decisions in this relatively easy case.

Even with 60 samples, there is still a very small number of cases (invisible in Figure 2b) in the safety margin and not passing the checkpoint. Instead of increasing the sample size over and over, it is often useful in reality to implement a maximum permissible number of samples. Then the decision can either be a default, e.g. “fail due to insufficient confidence”, or the decision can be made according to the classical approach. This is easily incorporated into the model by setting both boundaries at the maximum permissible number of samples equal to the MPSD. Obviously, the desired confidence is void in this case.

![](../figures/fig-p009-01.png)

**Figure 3:** The risk of a false decision when SD&lt;sub&gt;real&lt;/sub&gt; is close to the MPSD is around 50 % for any approach. However, simply reducing the sample size of the classical approach results in a higher risk, as shown by the widening of the red curve in the top plot. The checkpoint model can make “easy” decisions with sample sizes as small as 10 or 20, and increases the sample size automatically when the decision is harder to make, i.e. when SD&lt;sub&gt;real&lt;/sub&gt; is close to the MPSD. This keeps the risk constant despite varying sample sizes. Note that the checkpoint model was configured to enforce a “classical” decision at *n*=60 in this case, otherwise the sample size would increase more around SD&lt;sub&gt;real&lt;/sub&gt;.

Figure 3 compares the checkpoint model with a maximum permissible number of samples of 60 with the classical approach with two different sample sizes, 60 and 30. The risk of a false decision is almost equivalent between the checkpoint model and the classical approach with sample size 60 and increases significantly for the classical approach with sample size 30. It can be seen that the checkpoint model dynamically increases the sample size for values close to the MPSD while, at the same time, reaching a very quick decision (with only a small sample size) for values far from the MPSD.

## Practical application: checkweigher testing

This work was motivated by a practical issue in the revision of OIML R 51:2006 [3], which currently requires that checkweighers for loads below 1 kg shall be tested by measuring 60 known masses. The “mean error” (ME, computed as the absolute mean) and standard deviation of their measurement errors are computed and individually compared against the maximum permissible mean error (MPME) and the maximum permissible standard deviation (MPSD). If both the ME and the SD are below their individual limits, the instrument passes the test, otherwise it fails.

Collecting 60 measurements, even if one intuitively knows that the instrument “will obviously pass” after 20 measurements, wastes resources. One initial proposal was to reduce the required sample size to 30. However, this comes with a seriously increased risk of false decision, as discussed earlier. Instead, the checkpoint model has been developed and proposed as an alternative approach for the next edition of R 51. Discussions about this are still ongoing at the time of writing this article.

Checkweighers must pass two independent tests, one for the mean error and one for the standard deviation, in order to be considered acceptable. Combining the tests in this way makes it less likely to pass both tests at the same time as compared to passing either one of the individual tests. This will increase the sample size at decision, but also add another layer of safety to the final decision. Any decrease in sample size can save a lot of resources as this test is done for a checkweigher at four different loads and potentially at two different speeds, multiplying resource savings by a factor of eight.

In order to validate the checkpoint model, 95 datasets from 21 checkweighers at different masses, mass locations, and speeds were collected, all of which passed the classical test with a sample size of 60. Although this test also has a considerable risk of false decision, it is the best estimate for the true result. The following will thus compare the differences between a

![](../figures/fig-p010-01.png)

**Figure 4a:** The portion of instruments for which a final decision has been made after a certain sample size (given on the abscissa) for different worst-case risks for false acceptance and false rejection. The model was configured to make a final decision at a sample size of 60 at most.

**Figure 4b:** The same evaluation for the same data, but with MPME and MPSD at 80 % of their original values. This introduces instruments which should fail the test, visible as the dark blue portion of the bars. Wrong passes and fails are very rare and better viewed in Table 1.

decision based on the checkpoint model with the decision the current, classical approach would have taken.

In order to obtain better statistics, 1 000 unique datasets were generated from each of the 95 datasets by shuffling, resulting in 95 000 datasets. The shuffling changes the order of the data points in the sample, i.e. it simulates a plausible, alternative reality in which the same values were measured, but in a different order. This influences the statistical values computed at the checkpoints. Regarding for example the first checkpoint, each shuffling essentially draws 10 random data points from the original dataset and uses them to evaluate the first checkpoint. The checkpoint model was configured to take a classical decision at a sample size of 60. The results are shown in Figure 4a and Table 1.

Obviously, the tolerable risk (for both false acceptance and false rejection in this case) influences how early decisions are taken and, thus, the average sample size. It goes from 21 at 5 % risk up to 36 at 0.1 % risk, both of which are still significantly less than the sample size of 60 required classically. The ratio of wrong decisions is in all cases very small, always far below the worst-case risk and comprises only wrong fails, which shows a slight bias on the side of caution.

As data for failing instruments were not available, but would be interesting to investigate, the MPME and MPSD were set to 80 % of their real values for a second experiment. The results are shown in Figure 4b and Table 1. As expected, there is now a considerable portion of correct fails. The more complicated decision task increases the average sample size by approximately five, still remaining far below 60. The number of wrong passes stays at zero for all cases, and the portion of wrong fails is, while higher than before, still far below the tolerable worst-case risk.

The investigated data shows no obvious outliers. However, one might still want to investigate the possibility that outliers appear every now and then. If outliers are introduced artificially into the data, the wrong decisions increase depending on the outlier strength and frequency. However, the checkpoint model

Table 1: The ratios of correct and wrong decisions (with respect to the decision at a sample size of 60) based on real data.

| worst-case risk offalse decision | Only passing instruments(Figure 4a) | Passing and failing instruments(Figure 4b) |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| 5.0 % | 1.0 % | 0.1 % | 5.0 % | 1.0 % | 0.1 % |  |
| average n | 21 | 28 | 36 | 26 | 33 | 40 |
| correct passes | 99.800 % | 99.978 % | 99.997 % | 88.430 % | 88.991 % | 89.124 % |
| correct fails | 0.000 % | 0.000 % | 0.000 % | 10.810 % | 10.812 % | 10.811 % |
| wrong passes | 0.000 % | 0.000 % | 0.000 % | 0.000 % | 0.000 % | 0.000 % |
| wrong fails | 0.200 % | 0.022 % | 0.003 % | 0.760 % | 0.197 % | 0.065 % |

Table 2: Tabulated values for acceptance and rejection boundaries for mean error and standard deviation and for different risks and sample sizes. These values can be interpreted as factors for a maximum permissible value (e.g. the MPSD) to yield the acceptance and rejection boundary for that decision task. The boundaries are not generally located symmetrically around the 1 since, for example, the distribution of standard deviations is not symmetric.

| n | mean error | standard deviation |  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| risk = 0.1 % | risk = 1 % | risk = 5 % | risk = 0.1 % | risk = 1 % | risk = 5 % |  |  |  |  |  |  |  |
| acc. | rej. | acc. | rej. | acc. | rej. | acc. | rej. | acc. | rej. | acc. | rej. |  |
| 10 | 0.051 | 1.978 | 0.264 | 1.730 | 0.483 | 1.518 | 0.357 | 1.782 | 0.482 | 1.548 | 0.607 | 1.369 |
| 20 | 0.315 | 1.685 | 0.480 | 1.517 | 0.632 | 1.366 | 0.537 | 1.522 | 0.634 | 1.379 | 0.730 | 1.259 |
| 30 | 0.441 | 1.558 | 0.576 | 1.421 | 0.698 | 1.300 | 0.619 | 1.420 | 0.700 | 1.305 | 0.782 | 1.210 |
| 40 | 0.511 | 1.489 | 0.632 | 1.367 | 0.739 | 1.260 | 0.664 | 1.361 | 0.741 | 1.264 | 0.813 | 1.182 |
| 50 | 0.563 | 1.442 | 0.668 | 1.326 | 0.767 | 1.233 | 0.696 | 1.324 | 0.768 | 1.237 | 0.833 | 1.163 |
| 60 | 0.607 | 1.398 | 0.700 | 1.299 | 0.787 | 1.213 | 0.722 | 1.294 | 0.787 | 1.216 | 0.848 | 1.149 |
| 70 | 0.632 | 1.373 | 0.722 | 1.278 | 0.803 | 1.197 | 0.744 | 1.268 | 0.803 | 1.200 | 0.858 | 1.138 |
| 80 | 0.656 | 1.345 | 0.741 | 1.258 | 0.816 | 1.184 | 0.761 | 1.250 | 0.816 | 1.186 | 0.867 | 1.129 |
| 90 | 0.679 | 1.322 | 0.754 | 1.244 | 0.827 | 1.172 | 0.775 | 1.237 | 0.827 | 1.175 | 0.875 | 1.122 |
| 100 | 0.690 | 1.306 | 0.768 | 1.233 | 0.835 | 1.164 | 0.785 | 1.221 | 0.836 | 1.166 | 0.882 | 1.115 |
| 200 | 0.781 | 1.218 | 0.835 | 1.165 | 0.883 | 1.116 | 0.847 | 1.155 | 0.884 | 1.117 | 0.917 | 1.081 |
| 300 | 0.821 | 1.178 | 0.865 | 1.135 | 0.905 | 1.095 | 0.873 | 1.127 | 0.905 | 1.095 | 0.932 | 1.067 |
| 400 | 0.844 | 1.152 | 0.883 | 1.116 | 0.918 | 1.082 | 0.892 | 1.111 | 0.918 | 1.082 | 0.941 | 1.058 |
| 500 | 0.861 | 1.138 | 0.896 | 1.105 | 0.926 | 1.074 | 0.902 | 1.098 | 0.927 | 1.074 | 0.948 | 1.052 |
| 600 | 0.873 | 1.126 | 0.904 | 1.096 | 0.932 | 1.067 | 0.910 | 1.090 | 0.933 | 1.067 | 0.952 | 1.047 |
| 700 | 0.884 | 1.117 | 0.912 | 1.089 | 0.938 | 1.062 | 0.917 | 1.082 | 0.938 | 1.062 | 0.956 | 1.044 |
| 800 | 0.891 | 1.108 | 0.917 | 1.083 | 0.942 | 1.058 | 0.923 | 1.077 | 0.942 | 1.058 | 0.959 | 1.041 |
| 900 | 0.896 | 1.103 | 0.922 | 1.077 | 0.945 | 1.055 | 0.928 | 1.073 | 0.945 | 1.055 | 0.961 | 1.039 |
| 1000 | 0.901 | 1.098 | 0.926 | 1.074 | 0.948 | 1.052 | 0.931 | 1.069 | 0.948 | 1.052 | 0.963 | 1.037 |

is flexible enough to include the possibility of outliers into its decision-making. This would be very complicated with an analytical approach. But the Monte Carlo simulation can easily be changed to simulate a certain portion of outliers for the worst-case instrument which, in turn, will influence the decision boundaries. It should, however, be kept in mind that the assumption of outliers necessarily makes any decisions less confident and, therefore, increases the average sample size at the final decision.

## Conclusion

Given the problem of testing whether a measured parameter exceeds a certain limit, we have developed a statistical model which iteratively increases the sample size until it can take this decision with enough confidence. Iteratively increasing the sample size ensures that no resources are wasted by taking too many measurements but, at the same time, that the confidence in the result is high enough.

We have validated the model with synthetic and real data and shown that its decisions are almost at par with an approach which makes its decision on the maximum sample size. However, it needs a fraction of the maximum sample size for this kind of performance.

The model is easy to use as it only compares the measured values with two boundaries (acceptance or rejection). These values can be tabulated as factors of the actual error limit as has been done as an example in Table 2. The Monte Carlo simulation used to compute these boundaries is easy to implement and flexible enough to incorporate influences such as outliers which would be difficult analytically. ■

## References

[1] R. D. Morey, R. Hoekstra, J. N. Rouder, M. D. Lee, and E.-J. Wagenmakers, “The fallacy of placing confidence in confidence intervals,” *Psychon. Bull. Rev.*, vol. 23, no. 1, pp. 103–123, Feb. 2016, doi: 10.3758/s13423-015-0947-8.

[2] Y. Tanaka and H. Tanaka, “Development of stepwise tolerances for efficient verification of automatic checkweigher,” *Precis. Eng.*, vol. 72, pp. 568–575, Nov. 2021, doi: 10.1016/j.precisioneng.2021.06.010.

[3] OIML R 51-1:2006 *Automatic catchweighing instruments. Part 1: Metrological and technical requirements - Tests.* https://www.oiml.org/en/publications
