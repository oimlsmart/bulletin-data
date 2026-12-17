---
pubid: OIML Bulletin 2006-04-02
issue: 2006/04
seq: 2
title: Inferences based on the examination of statistical data
authors:
- Teuvo Lammi
lang: en
kind: article
era: digital-pdf
figures:
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 975.0
  - 464.0
  - 1735.0
  - 879.0
  width_px: 950
  height_px: 519
  extraction_method: scan_native_render
  pixel_width: 950
  pixel_height: 519
  effective_dpi: 300.0
  source_pixel_width: 950
  source_pixel_height: 519
  source_dpi: 300.0
- file: figures/fig-p014-01.png
  page: 14
  bbox:
  - 187.0
  - 1353.0
  - 1390.0
  - 2106.0
  width_px: 1504
  height_px: 941
  extraction_method: scan_native_render
  pixel_width: 1504
  pixel_height: 941
  effective_dpi: 300.0
  source_pixel_width: 1504
  source_pixel_height: 941
  source_dpi: 300.0
source_pdf: oiml_bulletin_oct_2006.pdf
series_continuation: false
---

Summary
Statistical data may consist, for instance, of repeated
observations of the value of a certain physical quantity.
The number of these observations will be small
compared with all the conceivable observations that
might have been made under the given conditions. From
the observations on hand, sample parameters are
evaluated with the aid of which inferences can be drawn
about the value of the quantity. An uncertainty is
associated with this value.
The sample parameters can be given either as a
specific value or as an interval. How both forms can be
used as a basis for inferences about the value of the
quantity and its uncertainty is considered in this paper.
1 Introduction
The data to be dealt with may consist, for example, of 1)
repeated observations of the value of a certain physical
quantity or 2) results of testing similar discrete units of
a lot of an industrial product for the purpose of quality
control. In real situations the number of observations in
1) and 2) is quite small compared with the number of all
the conceivable observations that might have been made
under the given conditions. The observations on hand
are the statistical data. Their treatment results in values
which include uncertainties.
Frequently, the so-called sample parameters, e.g. the
well-known arithmetic mean and standard deviation,
are used to treat the statistical data. Necessarily uncertainties exist in their values so inferences based on them
are made under conditions of partial ignorance.
Examples of this are given in Sections 3 and 4. Section 2
presents some concepts together with examples of some
special inferences.
Section 5 gives notes on the reasons why the
probability distribution of observations such as those
above can be normal or sometimes non-normal.
References are made to publications on the
application of statistical methods, but mainly to
textbooks on statistics represented here by [3]. The
examples in Section 2 and an analogy in Section 3 are
taken from some lectures and discourses on the
rudiments of statistics and are not included in the
References.
2 Concepts, examples of inferences and
interpretations
2.1 Population
In order to discuss the meaning of the statistical data the
concepts of population and sample (2.2) are considered.
The population comprises all the conceivable
observations/results (realizations of the random variable
to be inspected) that could be made under the given
conditions. If they were actually known, then the values
of the population parameters, i.e. the “true” values of the
corresponding sample parameters without uncertainties, could be determined and with their aid the
population would be fully known. But this rarely occurs
because the number of all the conceivable results is
usually very large and may even be infinite if a physical
quantity is being considered. The data in the population
are not statistical.
If a lot comprising a large number of similar discrete
units of an industrial product is considered, then the
population containing all the conceivable results of
testing these units is quite often regarded as indefinitely
large. This is an approximation that simplifies the
treatment of the values of the units. The treatment is
frequently based on the population distribution which is
a model. In many applications it is the normal
distribution (Note in 4.2 and Section 5) defined within
−∞ to + ∞.
2.2 Sample
2.2.1 Random sample
As mentioned above, usually it is not feasible to determine the values of the population parameters. Therefore
instead of the whole population, a sample (a small
collection of data drawn from the population) is
investigated and with its aid inferences about the
population are drawn. The data in the sample are
statistical.
STATISTICS
Inferences based
on the examination
of statistical data
TEUVO LAMMI, The Finnish Association of
Technology for Weighing, Helsinki, Finland
5
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006

6
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
value, a practical final result, within it. Both types of
interval estimates should cover the “true” final result
with quite a high “reliability” or confidence level.
Note: If a formula of the final result is given and it is for
the calculation either of a point or an interval
estimate, then the formula is respectively either a
point or an interval estimator. Examples of this
are given in 4.3.
2.4 Inferences about:
2.4.1 The final result obtained from a small sample
In the following a slightly diverting example is given. It
concerns the influence of a medicine on a small group of
patients.
Example A medicine was administered to four patients.
Three of them could confirm that they
recovered with the aid of the medicine. An
erroneous inference: the medicine is effective in
75 % of all cases.
An established empirical fact is that no regularity
can be found if only a small number of observations is
available. But if their number is increased some
evidence of a stable value may be recognized. So if
several groups of four patients were observed and the
same medicine were used, then for each group different
recovery percentages (final results) could be recorded.
The percentages would vary around a stable, “true”,
value.
If this “true” value of the effect of the medicine in the
above example is unknown, then the final result of the
experiment could be only a report on what has been
done and the supplement of 2.3.1 an explanation of the
previous empirical fact.
2.4.2 Samples of different sizes
In order to acquire more exact knowledge of the effect of
the sample size, consider the length of a confidence
interval (2.3.2).
Frequently, a confidence interval is used to estimate
an unknown population parameter. In 4.3.1 the
formulae (3), (4) and (5) give the confidence intervals
(interval estimators) of the population standard deviation σ of a normal distribution. Their confidence level is
95 %. They are obtained with the aid of the sample
standard deviations s (point estimators of σ) from
samples of sizes n = 6, 11 and 31.
Only samples drawn at random are dealt with here.
This means, e.g. that the selection of an individual result
for the sample must not depend on its value or on the
discretion of the investigator treating the results.
2.2.2 Nature of samples and estimators/estimates
Imagine that several samples are drawn from the same
population containing an infinite number of possible
results - realizations x1, x2, x3, … of a random variable x.
If the values of the sample parameters, say, the arithmetic mean x_
and the standard deviation s, are evaluated
for each sample, then their values would vary from one
sample to another, i.e. x_ and s are respectively realizations of the random variables x
_ and s. The uncertainties
of x_ and s can be summarized by suitable distributions
induced by the population distribution of the random
variable x.
The sample parameters are estimators of the
corresponding population parameters, and their
numerical values are estimates. The difference between
the estimator and the estimate can be described
respectively by the formula and the numerical value of
the corresponding sample parameter [3].
2.3 Final result
2.3.1 Point estimates (numerical values)
and a supplement
The final result may be, for example, the value of an
arithmetic mean, another sample parameter or that of a
formula when the appropriate values of the sample
parameters are substituted in it. So, the final result
obtained from sample parameters/estimates is an
estimate, too. If the final results and in general, the
estimates are single values, then they are called point
estimates.
A point estimate needs to be supplemented, e.g. by a
purpose-calculated uncertainty [1], the result of an error
analysis or in some cases by explanations such as is
given in the examples in 2.4.
2.3.2 Interval estimates (numerical values)
The combination of the final result and the uncertainty,
e.g., the value of the “final result ± uncertainty” is called
an interval estimate. Another type of interval estimate -
confidence interval - consists of an interval specified by
its upper and lower limits but without giving a single

7
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
gator may need to make some interpretations as actually
was done in 2.4.3. The interpretations resulting from
human thought cannot be replaced by any formula,
calculated or measured value. The following typical
example may confirm this.
Example Calculate the mean and the mean error of 1, 2
and 3 (the mean error is the standard deviation
divided by √n, in this case n = 3).
Clearly the question is of the population 1, 2 and 3
(not statistical data (2.1)). The population mean is 2 and
thus the mean error is zero. Only if the question were of
a sample 1, 2 and 3 (statistical data (2.2.1)) drawn from
a larger population, the formula s/√n is used and its
value likely differs from zero.
3 Notes on statistical methods, their nature
and application
3.1 An analogy
With the aid of the following analogy an important
feature of the results obtained by means of statistical
methods can roughly be described. Examples are given
in 3.2.4 and 4.5.2.
Analogy Statistical methods can be compared with a
street lamp. Leaning against it is easy but it does
not shed light very far.
3.2 An application of statistical methods to
quality control
3.2.1 Example problem
Let us deal with some basics of the statistical quality
control in the case where “inspection by variables” [2] is
applied. Consider a factory producing commodities for
retail stores. Commodities of a certain nominal weight
produced during one day constitute the lot to be inspected. Suppose their number is “large” (2.1) and their
weights are normally distributed. The aim is 1) that the
average of the weights in the lot is equal to or greater
than the nominal weight and 2) that only a “small”
proportion of the individual weights in the lot would be
below that nominal weight.
Problem The quality of the above lot is to be inspected in
accordance with the preceding aims 1) and 2)
using a sample drawn from the lot. The weights
of the commodities in the sample are determined
and treated as follows.
From them, one can see that the larger the sample
size the shorter the confidence interval. For example, the
length of the confidence interval (3) obtained when the
sample size is n = 6 is about 3.4 times that of (5)
obtained when the sample size is n = 31. On the other
hand, the shorter the interval is the better the information obtained and the more reliable the inferences that
can be drawn from it.
Another example of the effect of the sample size is in
3.2.3 where some risks can be more effectively avoided
by using larger sample sizes.
2.4.3 The correlation coefficient (the covariance divided
by the product of standard deviations)
With the aid of the following example a characteristic
that can make the correlation coefficient between two
variables spurious is dealt with.
Let one of the two variables be the number of
complications (skin disease, indisposition, etc.) suffered
by people and caused by the temperature and the sun
during different summers. The other variable is the
consumption of ice cream during the same periods.
Example Compare the number of complications x
caused by the temperature and the sun and the
consumption y of ice cream during different
summers. The calculated correlation coefficient
between x and y is quite large and positive. An
erroneous inference: there is a relationship
between x and y.
Both x and y increase, the higher the temperature
and the more sunshine during the summer. However, x
and y are separate events without any causal
relationship and thus their real correlation coefficient
should be zero although the calculated one is &gt; 0.
The calculated coefficient &gt; 0 between x and y is due
to the fact that there exists a third variable z (the
temperature and the effect of the sun) and that both x
and y depend on z. To obtain the real correlation
coefficient between x and y the effect of z should be
eliminated using partial correlation coefficients.
However, in this case a moment’s reflection will show
that the real correlation between x and y is zero and thus
the process of eliminating z is unnecessary.
The supplement of 2.3.1 should include an explanation of the third variable z being the reason for the
calculated positive and spurious correlation between x
and y.
2.5 Tasks of the investigator
In order to arrive at the correct inferences the investi-

8
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
3.2.4 References to 2.3.1 and 3.1
The final result of problem 3.2.1 is either acceptance or
rejection of the lot. This result is such that the
supplement of 2.3.1 could only be the information on
the probabilities of the risks in 3.2.3.
The coefficient k for condition (1) can be adopted
from tables and standards. If the investigator is used to
working with them, then k is easy to obtain and this can
be compared with an “easy leaning against the street
lamp” in 3.1, otherwise not. Due to the risks one cannot
be one hundred per cent sure that the final result (either
acceptance or rejection) is fully correct. This could be
equivalent to the event that the “street lamp does not
shed light very far”.
4 What can happen if for practical reasons x_
and s are regarded as deterministic?
4.1 Deterministic values and example problems
4.1.1 Deterministic values
Consider the arithmetic mean x_ and the standard deviation s obtained from the results in a sample. For
practical reasons they are sometimes used as if they
were non-stochastic, deterministic, without uncertainties. However, this can very likely be misleading. In the
following this is investigated.
4.1.2 Problems A) and B) the solutions of which show
consequences of the deterministic interpretation
A). As in 3.2.1 the population comprising the results of
the units of a lot is investigated with regard to a
practical lower limit. Instead of L the lower limit is
now the limit L’ below which there is a certain
proportion of the results in the population, e.g.
0.025 or 0.10. On the other hand, the proportion
equals the probability, e.g. 0.025 that there are
results below L’.
Consider L’ for the lot of the commodities in 3.2.1. If
L’ ≥ L and if the proportion below L’ equals po in 3.2.2,
then the lot should be accepted and L’ ≥ L could be
compared with (1). But the problem is to determine L’.
This is dealt with in connection with the following
problem A) for the case when the proportion/probability
below L’ is 0.025.
Determine the arithmetic mean x_ and the standard
deviation s of the weights in the sample. From them a
difference x_ – ks is determined. The following condition
is used:
x
_ – ks ≥ L (1)
where L is the nominal weight (a practical lower limit of
the weights). The coefficient k depends on the sample
size n and on two “method” parameters. They are (3.2.2)
the proportion p of individual weights below L in the
lot/population and a probability P(p; n).
If (1) is met, the lot is accepted and marketed,
otherwise it is rejected.
3.2.2 Finding k and the “good” and the “bad” lot
Let n be given. Select the values po and p1 of p so that
po &lt; p1 and the corresponding probabilities P(po; n) and
P(p1; n) as explained in 1) to 3) below. With their aid k
can be found, e.g. in [4] or in the US Military Standard
MIL-STD 414 the main idea of which is presented in [2].
1) If the value of p is in the range 0 to po, then the lot is
defined to be a “good” one. Such a lot should be
accepted with a large probability P(po; n) ≥ 1 – α, α is
“small”. (The probability P(p; n) when 0 ≤ p ≤ 1 and n is given is a
continuously decreasing ordinate of the so-called OC-characteristic
(the operating characteristic curve). The ideal OC-characteristic
would be a step curve which takes on the value 1 when 0 ≤ p ≤ po and
0 when p &gt; po).
2) If p ≥ p1 (p1 &gt;po), then the lot is defined to be a
“bad” one. A “bad” lot can be accepted but only with
a quite small probability P(p1; n) ≤β.
3) The coefficient k can be obtained so that it corresponds to the given n, the values po and p1 and the
probabilities P(po; n) and P(p1; n). Only if n is
sufficiently large, then P(po; n) ≥ 1 – α and P(p1; n) ≤
β, and β &lt; P(p; n) &lt; 1 – α when po &lt;p&lt;p1 and
P(p; n) &lt; β when p &gt; p1.
3.2.3 Risks
Condition (1) is based on the estimators x_ and s which
include uncertainties. Therefore, the risks of erroneous
acceptance or rejection can exist [2]. According to 1) to
3) above the risks are:
a) The producer’s risk: a “good” lot (p ≤ po) is rejected.
b) The consumer’s risk: a “bad” lot (p ≥ p1) is accepted
and marketed.
c) Only if n is large enough the probability of the risk is
≤α in a) and ≤β in b).

9
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
The ideal solution to Problem B) is 95 % (this equals
the area 0.95 under the normal curve between
μ± 1.96σ).
4.3 Realistic solution for Problem A) obtained
by means of simplified methods
4.3.1 Point and interval estimator of the ideal solution
L’ = μ – 1.96σ
The point estimator is:
x
_ – 1.96s (2)
It is arrived at by replacing the parameters μ and σ of
the normal population in L’ = μ – 1.96σ with x_ and s
(n = 11) respectively.
In order to obtain the interval estimator a confidence
interval of σ (2.4.2) is employed. It is determined by
means of s and the Chi squared (χ2) distribution [3].
Some notes on χ2 are given in Note A).
Note A) χ2 = (n – 1)s2/σ2 and σ2 = (n – 1)s2/χ2 and the confidence interval
of σ is obtained from √n–1 s/χP2 ≤ σ ≤ √n–1 s/χP1 (χ2
P is the
P-fractile of χ2). Here P1and P2 are selected so that P1 = 0.025
and P2 = 0.975. Thus P2 – P1 = 0.95 = 95 %.
Problem A) Estimate the above limit L’ (0.025) with the
aid of x
_ and s obtained from a sample of size
n = 11 drawn from a normal population.
B). Draw a sample from a population and calculate x_
and s. With their aid determine x_ ± as. The
coefficient a is an arbitrary constant chosen here to
be a = 1.96. The problem is:
Problem B) Estimate a confidence level indicating the
proportion of the population that is within
the limits x
_ – 1.96s and x
_ + 1.96s. The
arithmetic mean x
_ and the standard deviation s are obtained from a sample of size
n = 11 drawn from a normal population.
Realistic although approximate solutions for
Problems A) and B) are presented in 4.3 and 4.4.
Conclusions about the deterministic interpretation are
separately drawn in 4.5.
4.2 Ideal solutions for Problems A) and B)
The ideal solutions are given in order to obtain a starting
point and objects of comparison for the realistic solutions in 4.3 and 4.4.
The ideal solutions are obtained supposing that the
population mean μ and standard deviation σ of the
normal distribution/population are known. The main
features of the normal distribution [3] are briefly given
in the following note, Figure 1 and Table 1.
Note The density of the normally distributed results (on the x-axis) can
be described by the normal curve (the graph of the probability
density function of the normal distribution, Figure 1). The
maximum density of the results corresponds to the maximum of
the normal curve. The density decreases continuously from the
maximum down to both the symmetrical tails of the curve.
The location of the normal curve on the x-axis is defined by the
population mean μ. With the aid of the population standard
deviation σ, the normal curve can either be stretched (σ assumes
“large” values) or compressed (σ assumes “small” values).
Compression means that the maximum height of the curve is
increased while the tails seemingly become shorter, and the
stretching that the height is decreased while the tails seemingly
become longer. μ and σ are respectively the location and the scale
parameters of the normal distribution/population.
Consider the symmetrical limits μ± kσ in Figure l.
Let k assume values from 0.95 to 3.23. The correspondence between k and the area under the normal
curve between the limits is given in Table 1. This area
equals the probability P that the results in the
population are within these limits. P approaches 1 as k
increases, say, k &gt; 3.23.
The ideal solution to Problem A) is L’ = μ – 1.96σ
(below it the area of the tail of the normal curve, the
probability is 0.025).
Figure 1 The normal curve N(μ, σ) and the limits μ ±kσ. The
area under the curve between the limits equals the
probability P that the results in the population are
within the limits.
Table 1 The correspondence between k of μ ±kσ and the
probability P
k 0.95 1.12 1.29 1.96 2.37 2.80 3.23
P 0.66 0.74 0.80 0.95 0.98 0.995 0.999
μ – kσμ μ + kσ x→

![](../figures/fig-p010-01.png)

10
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
4.3.2 Length of (x
_ – 3.43s) to (x
_ –1.37s) and the
quantitative part Qp
At first sight it might be thought that the interval
(x
_ – 3.43s) to (x_ – 1.37s) (6) indicates the qualities such
as inaccuracy, ambiguity or uncertainty of the solution
of Problem A). This is due to the length of (6). The
quantitative part of the solution - a single value which
should sometimes be accessible for further treatment
and calculation - can be found only if special steps are
taken. For example, the steps can be as follows.
If n &gt; 3, then the probable value of χ2 (Note A), 4.3.1)
or the abscissa of the maximum of the density curve of
the χ2 - distribution is n – 3. Use σ2 = (n – 1) s2/χ2 and
replace χ2 with n – 3. This leads to σ2 = [(n – 1)/(n – 3)] s2
and σ = √(n – 1)/(n – 3) s. Insert this σ and μ = x_ (which
is a rough approximation) in μ – 1.96σ. The quantitative
part Qp of (6) can be defined as:
Qp = x_ – 1.96 √(n – 1) /(n – 3) s or Qp= x_ – 2.19 s for n = 11 (7)
Qp is a point estimator. According to 2.3.1 it needs to
be supplemented. This is done in 4.3.3.
Note that an interval estimator with a positive confidence level always has a certain length. Only if the
confidence level is zero is a point estimator with zero
length obtained. However, this zero confidence level
means no “reliability”.
4.3.3 Uncertainty of Qp
The uncertainty of Qp is the interval (6) covering Qp with
the confidence level associated with (6). Qp should be
presented together with the limits of the uncertainty
interval. They could be, e.g. Qp + Δ1 and Qp – Δ2 where
Δ1 + Δ2 is the length of (6). When n = 11 and
Qp = x – 2.19s (7) Δ1 and Δ2 assume the values Δ1 = 0.82s
and Δ2 = 1.24s.
4.3.4 Consequences of deterministic interpretation
If x_ and s were deterministic (4.1.1), then (2) would
equal the ideal solution of Problem A) in 4.2. But this is
contrary to the fact that x_
, s and (2) are estimators
(2.2.2) which include uncertainties. However, if the
estimator (2) the confidence level of which is zero were
used instead of the interval estimator (6) or (7) together
with its uncertainty, negative effects would arise. These
effects could be as follows:
1) The zero confidence level of (2) would mean no
“reliability”;
Examples of the confidence interval of σ (confidence
level P2 – P1 = 95 %) for sample sizes n = 6, 11 and 31
are given below. For each sample n = 6, 11 and 31 drawn
from the same normal population a standard deviation s
is obtained. With their aid the confidence intervals of σ
are as follows:
from 0.62 s to 2.45 s (n = 6 ) (3)
from 0.70 s to 1.75 s (n = 11) (4)
from 0.80 s to 1.34 s (n = 31) (5)
Consider the confidence interval (4) with the limits
0.70s and 1.75s. Rewrite μ – 1.96σ replacing μ with x_
and
σ with 0.70s and 1.75s so that x_ – 1.96 × 0.70s = x_ – 1.37s
and x_
– 1.96 × 1.75s = x_
– 3.43s are obtained. Use them to
form the interval
from (x_ – 3.43s) to (x_ – 1.37s) (6)
This is an interval estimator for L’ = μ – 1.96σ and a
solution for Problem A) although a deficient one. More
about this is in the following notes B), C) and D).
A confidence level can also be introduced into (6). In
this case it is approximately the same as the confidence
level of the confidence interval of σ and thus, it is
approximately 95 %.
Notes B), C) and D)
Note B) explains a reason why the solution (x_ – 3.43s) to (x_ – 1.37s) is
deficient. Note C) outlines a method with the aid of which the solution of
Problem A) is obtained without simplifications. Therefore, a special
distribution is used. Note D) gives an example of the distribution of the
combination of x_ and s. It is a special case of the distribution in Note C).
Both are induced by the normal population distribution with the
(unknown) parameters μ and σ.
B) In (x_ – 3.43s) to (x_ – 1.37s) the variations of x_ from one sample to
another (2.2.2) are not taken into account. This is the reason why (6) is
deficient and the confidence level of (6) is only approximately known.
C) Consider the difference between x_ and a parameter (related to
μ – 1.96σ) divided by s/√n. It is a random variable the distribution of
which is the non-central t-distribution [4]. With its aid a confidence
interval of μ – 1.96σ can be determined. The 95 % confidence interval of μ
–1.96σ, without giving details of how it is obtained, is
from (x_ – 3.67s) to (x_ – 1.18s) (6’)
It is the correct solution for problem A). If (6’) is compared with (6), then
one can conclude that the mean error s/√n ≈ 0.3s (n = 11) of x_ reduced by
0.1s is possible to use to correct (6) approximately. This is done adding
0.2s to – 1.37s (of (6)) and subtracting 0.2s from – 3.43s. Nevertheless, the
uncorrected value of (6) is used in the following discussions.
D) Let the random variable be the difference between x_ and the mean μ
divided by s/√n. Its distribution is the central t-distribution or Students’
t-distribution [3]. Frequently, it is used to obtain a confidence interval for
μ. For example, let x_ ± t s/√n (t is a coefficient of Students’ t-distribution)
be the 95 % confidence interval of μ. x
_ – ts/√n is the lower limit of the
interval in which μ lies. This does not answer the question: which is the
estimator of μ – 1.96σ?

11
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
So two values PI = 99.5 % and PII = 74 % corresponding respectively to the lower and upper limits of the
interval (4), are obtained. PI and PII are confidence
levels. Regard the interval between them
from 74 % to 99.5 % (8)
as the solution of problem B). The “reliability” which
can be associated with (8) is approximately the same as
the confidence level of the confidence interval of σ (4).
Thus, the “reliability” of (8) is approximately 95 %.
4.4.3 Errors caused by μ = x_
Let us deal with an error Δ of x_
. With its aid μ of the
normal curves in 4.4.1 could be found within x_ ±Δ.
Suppose the error Δ of x_ is the mean error s/√n ≈ 0.3s
(n = 11) of x_
(see the end of Note C) in 4.3.1) and also the
error caused by the use of μ = x_
. The limits of (8) should
be corrected for this error Δ = 0.3s. The corrected limits
are 73 % and 99 %. How they are obtained is explained
in the Annex.
4.4.4 Consequences of deterministic interpretation
If a single confidence level from (8), say, 95 % (the ideal
solution of Problem B) in 4.2) were used, then 95 %
which can be obtained regarding x_ and s as deterministic (4.1.1) would very likely include errors. They
could equal the differences between 95 % and the limits
of (8). They are approximately from 4 % to 21 %;
|95 % – 99.5 % |≈ 4 % and |95 % – 74 %| = 21 %.
4.5 Conclusions
4.5.1 Point and interval estimators for Problem A)
and B)
If x_ and s are interpreted deterministic (4.1.1), the
solution of Problem A) would be the point estimator
x
_ – 1.96s (2) and the confidence level of Problem B)
would be 95 %. However, these solutions are very likely
misleading due to the fact that:
1) The confidence level or the “reliability” which can be
associated with x_ – 1.96s and 95 % is zero.
2) The errors including in x_ – 1.96s and 95 % can be
considerable according to 4.3.4 and 4.4.4.
2) The estimator (2) would include errors of at least 0.6s
to 1.5s (n = 11); that is the absolute values of the
differences between 1.95s of (2) and 1.37s and 3.43s
of (6);
3) The use of (2) would be misleading due to the facts in
1) and 2).
4.4 Realistic but approximate solution
for Problem B)
4.4.1 Assumptions and the normal curves
to be investigated
According to 4.1.2 B) the confidence level which can be
used together with the interval bounded by the random
limits x_ ± 1.96s (n = 11) should be estimated. Therefore:
1) Use the confidence interval (4) of σ and both its
limits 0.70s and 1.75s. Suppose they are the values of
σ of the two following normal curves to be investigated.
2) For the time being suppose that the means μ for both
the following normal curves are μ =x_ (x
_ is random
including errors. Therefore, instead of μ = x_
the relation μ ≠ x
_
is usually
met and the use of μ = x_ may cause errors which can be taken into
account as explained in 4.4.3 and the Annex).
Consider two normal curves N(μ, σ = 0.70s) and
N(μ, σ = 1.75s). Limits similar to μ± kσ in Figure 1
should be given for both these curves. They are obtained
from x_ ± 1.96s. From σ = 0.70s and σ = 1.75s
(assumption 1)) solve s = σ/0.70 and s = σ/1.75. Use both
these values of s and assumption 2) in x_ ± 1.96s and
write the following limits I) and II):
limits I) = x_ ± 1.96s = μ± 1.96 ×σ/0.70 = μ± 2.80σ for
the curve N(μ, σ = 0.70s) and
limits II) = x_ ± 1.96s = μ± 1.96 ×σ/1.75 = μ± 1.12σ for
the curve N(μ, σ = 1.75s).
4.4.2 Interval of confidence levels
Consider the normal curve N(μ, σ = 0.70s) and the area
PI under this curve between the limits I) = μ± 2.80σ.
Write k = 2.80. On the basis of Table 1 in 4.2 the area PI
between these limits is 0.995 = 99.5 %.
Consider the normal curve N(μ, σ = 1.75s) and the
area PII under this curve between the limits II)
= μ± 1.12σ. Write k = 1.12. On the basis of Table 1 the
area PII between these limits is 0.74 = 74 %.

12
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
cannot be too short because the weight must make
contact with the plate. But it may be too long since the
weight may be tilting at the moment it contacts the plate
so that the measuring tape is out of the vertical. So
results that are too long can be observed. But this means
that the distribution of the results is skewed, with the
density curve of the distribution having a “long” tail to
the right but a very “short” tail to the left.
Note The population distribution is a mathematical-statistical model
which should give a satisfactory description of how the results are
distributed in the population. The distributions of the sample
parameters are induced by the population distribution (2.2.2 and
Notes B), C) and D) in 4.3.1). So there are more than one reason
why the model should be a correct one. The correctness can usually
be tested by various known methods.
Sometimes the correctness of the model is confirmed on the basis of
a graphical analysis of the observed data. If the model is the normal
distribution, then a special graph paper, probability paper, can be
used. However, such methods have many shortcomings and they
should be applied only if other more powerful methods have proved
impracticable.
References
[1] “Guide to the Expression of Uncertainty in Measurement”, BIPM, IEC, IFCC, ISO, IUPAC, IUPAP, OIML
(1995 corrected and reprinted edition) 1992.
[2] Juran, J.M: Quality Control Handbook, Third
Edition, McGraw-Hill Book Company.
[3] Casella, G & Berger, R.L: Statistical Inference,
Duxbury Advanced Series. Second Edition,
Thomson Learning, 2001.
[4] Resnikoff, G.J & Lieberman, G.J: Tables of the NonCentral t-distribution, Stanford University Press,
1959.
ANNEX
Corrected limits of (8)
According to 4.4.3 the error caused by the use of μ =x_
(assumption 2) in 4.4.1) equals the mean error
s/√n ≈ 0.3s (n = 11) of x_
. How it influences the limits of
(8) in 4.4.2 is dealt with as follows.
The error 0.3s is regarded as the displacement
Δ = 0.3s of the mean μ of the normal curves
N(μ, σ = 0.70s) and N(μ, σ = 1.75s) (4.4.1). As a result of
the displacement Δ both μ + Δ and μ – Δ should be used
instead of μ in the curves. The areas under the curves
A pertinent way to express the solutions is in the
form of interval estimators, i.e. the interval (6) or the
value in (7) together with its uncertainty for Problem A)
and (8) for Problem B).
4.5.2 References to 2.3.1 and 3.1
An advantage in using an interval estimator is that it
includes the supplement of 2.3.1 automatically. A disadvantage is that a practical single value of the solution is
not usually available.
The realistic solutions for Problems A) and B) cannot
be obtained simply enough. So the “easy leaning against
the street lamp” in 3.1 does not characterize the way of
obtaining the solutions. However, the final result in the
form of an interval estimator which covers the “true”
final result with a confidence level &lt; 100 % can be
compared with the fact that the street lamp “does not
shed light very far”.
5 Normality and non-normality
In many applications the population distribution is
normal or at least approximately normal. The reason for
this is the Central Limit Theorem [3] that states that the
distribution of the sum of n independent random
variables tends to the normal distribution as n →∞.
Conditions for the validity of the theorem are, e.g. that
the variance (the square of the standard deviation) of
each variable is small compared with that of the sum.
For example, an error of a measured value will very
likely have a normal distribution because the error can
be regarded as the sum of many “small” independent
elementary errors.
Sometimes the normal distribution can be arrived at
after some mathematical transformations. For example,
although the measured values are not normally distributed their logarithms may be [3].
However, in some cases the normal distribution is
not the correct one. Reasons for that can be skewness
(a lack of symmetry), kurtosis (a peaked or flat shape of
the maximum of the density curve which deviates from
that of the normal curve) or heterogeneity (the density
curve consists of more than one local maximum).
An example of skew distributed measured values
could be as follows. Imagine that the depth of the liquid
in a cistern is measured using a measuring tape at the
end of which is a conical weight with a nib. The weight
is gradually allowed to fall vertically until the nib just
makes contact with a plate fixed at the bottom of the
cistern. The depth is then read. Usually, the result

13
technique
OIML BULLETIN V OLUME XLVII • N UMBER 4 • O CTOBER 2006
under the normal curve N(μ, σ) between the limits
(μ + Δ) ± kσ (k = 2.80 or 1.12). This is applied in 1o) and
2o) below.
1o) Consider the normal curve N(μ, σ = 0.70s) and the
limits (μ + Δ) ± kσ (k = 2.80). Because s = σ/0.70 the
displacement Δ = 0.3s ≈ 0.43σ. With its aid the limits
can be written in the form (μ + 0.43σ) ± 2.80σ or
μ – 2.37σ and μ + 3.23σ (2.37 and 3.23, see Table 1).
The area under this normal curve between the limits
μ – 2.37σ and μ + 3.23σ is 0.9905 ≈ 99 %. This is the
upper limit of (8) corrected for Δ = 0.3s.
2o) Consider the normal curve N(μ, σ = 1.75s) and the
limits (μ + Δ) ± kσ (k = 2.12). Because s = σ/1.75 the
displacement Δ = 0.3s ≈ 0.17σ. With its aid the limits
can be written in the form (μ + 0.17σ) ± 1.12σ or
μ – 0.95σ and μ + 1.29σ (0.95 and 1.29, see Table 1).
The area under this normal curve between the limits
μ – 0.95σ and μ + 1.29σ is 0.73 = 73 %. This is the
lower limit of (8) corrected for Δ = 0.3s.
with σ = 0.70s between the limits I) = μ± 2.80σ (4.4.1)
and those under the curves with σ = 1.75s between the
limits II) = μ± 1.12σ should be determined. Because of
the symmetry of the normal curves the areas under the
curves with σ = 0.70s between the limits I) are the same
irrespective of the mean μ + Δ or μ – Δ. The same is met
for the areas under the curves with σ = 1.75s and
between the limits II). Thus, it is sufficient to deal e.g.
only with μ + Δ and the curves to be dealt with are:
a) N(μ + Δ, σ = 0.70s) and b) N(μ + Δ, σ = 1.75s).
Write the above limits in the form μ± kσ (k = 2.80 or
1.12). The areas under both the curves a) and b) between
the appropriate limits μ± kσ is now denoted by PΔ&gt;0.
Part A) in Figure 2 illustrates PΔ&gt;0. If PΔ&gt;0 is determined
using the curve a) between the limits with k = 2.80, then
an upper limit of PΔ&gt;0 is obtained (it corresponds to PI
(Δ = 0) in 4.4.2). If PΔ&gt;0 is determined using the curve b)
between the limits with k = 1.12, then the question is of
a lower limit of PΔ&gt;0 (it corresponds to PII (Δ = 0) in
4.4.2). They are the corrected limits of (8).
As will be clear from Part B) in Figure 2 the above
area PΔ&gt;0 can also be obtained considering the area
Figure 2
Part A). Let the location of the normal curve N(μ, σ) change from μ to μ + Δ. Thus, the normal curve N(μ + Δ, σ) is
achieved. The area under this curve between the limits μ± kσ is PΔ&gt;0.
Part B). The previous area PΔ&gt;0 can also be obtained under the curve N(μ, σ) between the limits (μ + Δ) ± kσ.
Normal curve N(μ, σ)
Normal curve N(μ + Δ, σ)
μ –kσ (μ + Δ)–kσμ μ + Δμ + kσ (μ + Δ) + kσ

![](../figures/fig-p014-01.png)
