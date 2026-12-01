---
pubid: OIML Bulletin 2009-04-02
issue: 2009/04
seq: 2
title: Statistical tools for evaluating measurement uncertainty
authors:
- Teuvo Lammi
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 17
pdf_pages:
  from: 6
  to: 18
figures:
- file: figures/fig-p007-01.png
  page: 7
  bbox:
  - 384.0
  - 524.0
  - 855.0
  - 748.0
  width_px: 392
  height_px: 186
- file: figures/fig-p007-02.png
  page: 7
  bbox:
  - 1173.0
  - 927.0
  - 1727.0
  - 1090.0
  width_px: 462
  height_px: 136
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 966.0
  - 1191.0
  - 1700.0
  - 1302.0
  width_px: 612
  height_px: 93
- file: figures/fig-p011-01.png
  page: 11
  bbox:
  - 275.0
  - 1523.0
  - 950.0
  - 1740.0
  width_px: 563
  height_px: 181
- file: figures/fig-p013-01.png
  page: 13
  bbox:
  - 310.0
  - 284.0
  - 1010.0
  - 992.0
  width_px: 584
  height_px: 590
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 776.0
  - 1998.0
  - 1107.0
  - 2420.0
  width_px: 275
  height_px: 352
source_pdf: oiml_bulletin_oct_2009.pdf
series_continuation: false
---

Summary
In this study particular emphasis is laid on the use of
statistical tools when measurement uncertainty is
evaluated for a single measured value, an arithmetic
mean, or for a sum of values, the individual
uncertainties of which are known. The uncertainty
evaluated is used to judge the quality of the
measurement being investigated.
1 Introduction
Nowadays, the uncertainty of measurement is evaluated
by following the instructions given in the Guide to the
expression of Uncertainty in Measurement (GUM) [1],
which additionally includes the definitions of the
uncertainty and types of its components, statistical
tools, etc.
In this study, particular emphasis is laid on these
tools and their use. A special review is given in Section 2
and their use is considered in connection with the
treatment of the following subjects:
 An analogy between a physical quantity and certain
components of the uncertainty (Section 3).
 The uncertainty 1) for a single measured value and 2)
for an arithmetic mean (Section 4).
 Confidence levels associated with the intervals
defined by the above values 1) and 2) ± their
respective measurement uncertainties (Section 5).
 The uncertainty of a sum as a function of the
individual uncertainties of its terms (Section 6).
 How the quality of measurement can be judged by the
measurement uncertainty (Section 7)?
Section 2 is based on textbooks of statistics [2] to [4]
and the first part of Section 4 the GUM. The second and
last parts of Section 4 as well as Sections 3, 5 and 6 use
the tools and the concepts of Section 2, e.g. the normal
distribution, various formulae of the standard deviation
and the concept of random variables and estimates. In
Section 7 the quality of the measurement is considered.
Therefore, the measurement uncertainty, reference
values and additional statistical tools are used.
The terminology does not fully conform to that used
in the GUM. For example, here the ‘combined standard
uncertainty’ uc (the square root of the sum of variances
and covariances) is called the ‘combined standard
deviation’ Sc, and the word ‘uncertainty’ is used only for
the term ‘measurement uncertainty’.
2 Concepts and formulae
2.1 Random variable
The measured values of physical and other quantities
are realizations of random variables denoted, for
example, by x, y, ¯¯x and s. Their realizations are x, y, x¯¯
and s respectively. The word ‘random’ refers, e.g., to the
fact that all the existing influences (influence quantities)
and their causes cannot be controlled sufficiently when
the measured values are being determined.
2.2 Population, sample and population distribution
The population is an aggregate of all the conceivable
observations (realizations of the random variable under
investigation) that could be made. From the population
a sample (here a random sample) can be drawn for an
analysis to yield estimates (2.3) of parameters describing
the whole population.
The population distribution of all the above
observations in the population is a basis for the
treatment processing of data. In many applications the
population distribution is a normal distribution (2.5.2).
2.3 Estimator, estimate and variations of these
a) An estimator can be regarded as a formula for a
sample characteristic (2.4) and an estimate as its
numerical value [2]. An arithmetic mean obtained
from a sample is, say, an estimate and a kind of
statistical image of the corresponding population
mean or the so-called ‘true’ value/result.
b) An estimate can be a point estimate (a single value)
or an interval estimate (e.g. a measured value ± its
measurement uncertainty). The so-called confidence
interval, the end points of which are only given, is
UNCERTAINTY
Statistical tools for
evaluating measurement
uncertainty
TEUVO LAMMI
The Finnish Association of Technology
for Weighing, Helsinki, Finland
5
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009

also an interval estimate. It covers the ‘true’ result of
a measured value with a chosen ‘reliability’ or
confidence level (cf. Figure 1), whereas a point
estimate covers this ‘true’ result with a zero
‘reliability’ [5].
Example: Let us deal with a rectangle A. Draw a vertical line
through a point on its base and thus, divide it into rectangles
B and C. The areas of B and C are to be determined. If the
location of the above point is defined by a measurement the
result of which is a single measured value ± its uncertainty (an
interval estimate), then both the single measured value and its
uncertainty have to be used when the areas of B and C are
determined. As a result of this interval estimates of the areas
of B and C are obtained with positive ‘reliabilities’. If only the
single measured value (a point estimate) was used, then point
estimates of the areas of B and C are obtained with zero
‘reliabilities’.
c) If a formula is given for a point or an interval
estimate, then the formula is a point or an interval
estimator respectively.
2.4 Sample characteristics
2.4.1 Arithmetic mean, standard deviation, variance
and covariance
a) The arithmetic mean ¯¯ of n values x ( x x1, x2, …, xn) is
¯¯ = 1/n x Σx
b) The standard deviation s of the n values x is defined
by
s2 = 1/(n – 1) Σ (x – x¯¯ )2 (1)
s2 or sx
2 is the variance of the values x. Similarly, sy
2 is
the variance of the values y (y1, y2, …, yn).
c) The covariance sxy is a measure of the association
between the above x and y. It is defined as
sxy = 1/(n – 1) Σ (x – x¯¯) (y – y¯¯) (1’)
where y¯¯ = 1/n Σy is the arithmetic mean of the values
y(y1, y2, …, yn). Note that if y = x, then sxy = sx
2.
6
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
2.4.2 Standard deviation sx + y of n values of the sum
x + y (x1 + y1, x2 + y2, … , xn + yn )
sx + y of the above n values x + y can be defined by sx
(from x1, x2, … , xn), sy (from y1, y2, … , yn) and sxy as
s2
x + y = sx
2 + sy
2 + 2 sxy (2)
It is obtained from (1) by replacing 1) x with x + y,
2) x¯¯ with x + y ¯¯¯¯¯¯¯¯ = x¯¯ + y¯¯ and 3) by taking into account (1’).
To obtain an equivalent formula to (2) consider a vector
the magnitude of which is sx + y [3]. Its two components
are the vectors with magnitudes sx and sy separated by
an angle φ (see Figure 2). Determine s2
x + y using the
cosine rule (Figure 2):
s 2
x + y = sx
2 + sy
2 – 2 sx sy cos (180° – φ) = sx
2 + sy
2 + 2 sxsy
cos φ (2’)
2.4.3 The correlation coefficient of x and y
a) Comparing the last terms in (2’) and (2) with each
other we see that sxy = sxsy cos φ. (Note. sxsy cos φ is
the scalar product of the vectors with magnitudes sx
and sy.) cos φ = sxy/sxsy is known as the correlation
coefficient which is usually denoted by r or rxy. If y =
x and sxy = sx
2, then cos φ = rxx = 1 between two equal
x’s.
b) If the correlation coefficient between x and y is
influenced by a third variable z, then z can make the
correlation coefficient rxy = sxy/sxsy spurious [4].
Especially, this is the case if there is a causal
relationship between x and z and y and z. The
harmful effect of z can be eliminated if the so-called
significant (partial) correlation coefficient rxy.z [4] is
used (cf. 6.3.1).
rxy.z = (rxy
– rxz r
yz) / [(1 – rxz2)(1 – ryz
2)]1/2 (3)
where rxz and ryz are the correlation coefficients between
x and z and y and z respectively. An example
demonstrating the effect of z, the nature of rxy and rxy.z is
given as follows.
Example: At different ambient temperatures z1 &lt; z2 &lt; …&lt; zn
and suitable conditions of humidity let us deal with the
lengths x of a beam of steel and with the water contents y of a
specimen of porous material. Let the values of y be weighing
results of the specimen indicating changes of its water
contents. Let x and y take on the values x1 &lt; x2 &lt; …&lt; xn and
y1 &gt; y2 &gt; …&gt; yn at z1 &lt; z2 &lt; …&lt; zn respectively.
Plot the points the locations of which are defined by the values
of xi and yi (i = 1, 2, …, n) on an xy-plane. Seemingly, these
Figure 1. Imagine a long series of independent samples 1, 2, …, ν,
… of the same size drawn from the same population. Determine
an interval estimate (a vertical segment) for each sample.
The end points of the intervals (segments) are realizations of
random variables. The line ‘‘true’ result’ and a segment may have
a common point the location of which is unpredictable. The
frequency of cases in which a segment and the above line have a
common point is approximately the confidence level.
Figure 2. Using the cosine rule Sx+y can be expressed in terms
of sx and sy separated by an angle φ [3].

![](../figures/fig-p007-01.png)

![](../figures/fig-p007-02.png)

7
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
2.4.5 Special values of the variance s2
Σ of Σxi with some
constant angles φij (0° ≤ φij ≤ 90°)
a) If xi and xj (i; j = 1, 2,…, m; i &gt; j) are pairwise
uncorrelated, then φij between si and sj is 90° (cf.
Figure 2) and cos φij = 0. According to (4)
s2
Σ = Σsi
2 (i = 1, 2,…, m; if m = 2; s2
Σ = s2
x + y = sx
2 + sy
2) (5)
i
cos φij = 0 means that no linear relationship exists
between xi and xj
. Other relationships are still possible.
b) If xi and xj (i; j = 1, 2,…, m; i &gt; j) are pairwise
correlated, then φij ≠90° and cos φij ≠0. For example
if:
φij ≈ 75.52° and cos φij ≈ 1/4, then 2Σsi sj cos φij ≈ 1/2Σsi sj
.
According to (4)
s2
Σ ≈Σ si
2 + 1/2Σ si
sj i i&gt; j
(i; j = 1, 2,…, m; i &gt; j; if m = 2; s2
Σ = s2
x + y ≈ sx
2 + sy
2 + 1/2sxsy) (6)
φij = 60° and cos φij = 1/2, then 2Σsi sj cos φij = Σsi sj
.
According to (4)
s2
Σ = Σsi
2 + Σsi
sj i i &gt;j
(i; j = 1, 2,…, m; i &gt; j; if m = 2; s2
Σ = s2
x + y = sx
2 + sy
2 + sxsy) (7)
φij ≈ 41.41° and cos φij ≈ 3/4, then 2Σsi sj cos φij ≈ 3/2Σsi sj
.
According to (4)
s2
Σ ≈Σsi
2 + 3/2Σsi
sj ii &gt; j
(i; j = 1, 2,…, m; i &gt; j; if m = 2; s2
Σ = s2
x + y ≈ sx
2 + sy
2 + 3/2sxsy) (7’)
φij = 0o and cos φij = 1, then 2Σsi sj cos φij = 2Σsi sj
.
According to (4)
s2
Σ = Σsi
2 + 2Σsi sj =(Σsi
)2
i i &gt; j i
(i; j = 1, 2,…, m; i &gt; j; if m = 2; s2
Σ = s2
x + y = sx
2 + sy
2 + 2sxsy = (sx + sy)2) (8)
cos φij = 1 means that xi and xj have a linear relationship.
Using this, values xj1, xj2, ..., xjn of xj can be deduced from
xi1, xi2, ..., xin of xi known, e.g. from measurements. This
is the opposite of the above case a) and that called
‘random’ in 2.1.
c) Notes on sΣ
2 for x – y and x1 –x2 + x3 the terms of
which are pairwise correlated (these sΣ
2 ’s are not
used in Sections 3 to 7).
s2
Σ = s2
x – y for x – y is obtained from (2’) by changing the
sign of 2sxsy cos φ (or by replacing φ with180° – φ in (2’)
or Fig. 2).
s2
Σ for x1 – x2 + x3 is obtained from s2
Σ = Σsi
2 + aΣ si sj (a =
1/2, 1, 3/2 or 2, i.e., a = 2cos φij in (6), (7), (7’) or (8)) as
follows. If xi and xj (i; j = 1, 2, 3; i &gt; j) have the same
signs, then the corresponding term asi
sj is positive in
aΣsi
sj
, otherwise negative. Thus s2
Σ for x1 – x2 + x3 is s2
Σ =
s1
2 + s2
2 + s3
2 – as2 s1 + as3 s1 – as3 s2 (s2
Σ = (s1 – s2 + s3)2 if
a = 2).
points indicate values yi with reference to xi
. Because yi
’s are
decreasing, so the correlation coefficient rxy calculated from
the values xi and yi is &lt; 0. This rxy as well as xi and yi depend
on the values zi
. Thus, rxy can be regarded as a total correlation
of the values xi
, yi and zi
. Therefore rxy does not necessarily
give information about the correlation of xi and yi
. Their
correlation is zero because xi and yi are independent and thus
uncorrelated. This zero correlation is achieved with the aid of
rxy.z (3) which is obtained by eliminating the effect of the
values zi from rxy.
c) Two tests of significance of the correlation
coefficient r of x and y are dealt with in 1) and 2)
below. Suppose that r is obtained from a sample of
size n (n pairs of values of x and y) drawn from
normal distributions and that x and y are not
influenced by the above-mentioned third variable z.
1) Insert the values of r and n in the following formula
of t [4]
t = [r /(1 – r2)1/2] (n – 2)1/2
If ⎟t⎟≤ tP where tP is the 95 % fractile of Student’s tdistribution with n – 2 degrees of freedom (cf. 2.6.2),
then the ‘true’ value of the correlation coefficient r could
be regarded as zero.
2) Insert the values of r, n and a given correlation
coefficient ρ in the following formula of λ [4]
λ = 1.1513{log10 [(1 + r)/(1 – r)] – log10 [(1 + ρ)/(1 – ρ)]} (n – 3)1/2
If ⎟λ⎟ ≤ λP where λP is the 95 % fractile of the normal
distribution (2.5.2), then there are reasons to regard r as ρ.
2.4.4 Standard deviation sΣ of n values of the sum Σxi
with m terms (Σxi1 = x11 + x21 + … + xν1 + … + xm1 ;
Σxi2 = x12 + x22 + … + xν2 + … + xm2 ; ... ;
Σxin = x1n + x2n + … + xνn + … + xmn)
s2
Σ for m &gt; 2 is analogous to s2
x + y for m = 2 (2’) and is
s2
Σ = Σsi
2 + 2 Σ si
sj cos φij (i; j = 1,2, …, m; i &gt; j ) (4) i i &gt; j
obtained from (1) by replacing 1) x with Σxi
, 2) x¯¯ with
Σ
–
xi = Σ ¯¯xi (x¯¯i = 1/n (xi1 + xi2 + ... + xin)) and 3) by using si
sj
cos φij (2.4.3 a) as the covariance sxi
xj (1’) of xi and xj
from Σxi (i and j run from 1 to m and are used so that
i &gt; j for φij and for each si and sj and xi and xj
). si and sj
are standard deviations (1) from the νth terms xν1, xν2, ...,
xνn of the values Σxi1, Σxi2, …, Σxin of Σxi so that si is
obtained if ν = i and sj if ν = j. cos φij is the correlation
coefficient of xi and xj (2.4.3 a) and φij an angle
separating si and sj (cf. φ in 2.4.2). More information
about the terms of (4) is received from the square array
[3] of points (i, j) in Figure 3.
Figure 3. A square array of points (i, j). Both i and j run from 1 to m.

8
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
confidence interval for μ (2.3 b) can be obtained with the
aid of xo and σ as follows:
from xo – λσ to xo + λσ (11)
with a confidence level P. λ is a fractile of the normal
distribution according to P. For example, P and λ can be
P = 0.95 and λ = 1.96 or P = 0.997 and λ = 3.00.
2.6.2 Confidence interval for μ with the aid of x¯¯, s and
a fractile of Student’s t-distribution
Suppose a sample of n values x is drawn from a normal
population N(μ, σ) with unknown (μ, σ). With the aid of
their x¯¯ and s (2.4.1) a confidence interval (2.3 b) can be
obtained for μ. It is
from x¯¯ – tP s/√n to x¯¯ + tP s/√n (12)
with a confidence level P. tP is a fractile of Student’s tdistribution according to the sample size n (or the
number of degrees of freedom n – 1) and P. Examples of
the correspondence between n, P and tP are given in
Table 1.
2.6.3 Confidence interval for σ with the aid of s and the
χ2-distribution
Let us deal with five samples drawn from the same
normal population N(μ, σ) with unknown parameters
(μ, σ). The sample sizes are n = 4, 6, 11, 21 and 31 (the
numbers of degrees of freedom are n – 1). Using s of the
values x of each sample and the corresponding χ2-
distribution (χ2/(n – 1) = s2/σ2) [2,4] five confidence
intervals (2.3 b) for σ are determined with the
confidence level P = 0.95 = 95 %. They are:
from 0.57 s to 3.73 s (n = 4 ), from 0.61 s to 2.45 s (n = 6),
from 0.70 s to 1.75 s (n = 11), from 0.76 s to 1.44 s (n = 21),
from 0.80 s to 1.34 s (n = 31).
3 Moment of inertia and certain components of
the uncertainty U
According to the GUM the components of the
uncertainty U are the so-called Type A and B variances.
Type A variances are obtained from series of
observations with the aid of (1) ((2) or (4)). The Type B
variances, on which we concentrate in the following, are
regarded as moments similar to the moments of inertia
of cross-sections B of different kinds of rigid bodies.
2.5 Population parameters and normal distribution
2.5.1 Location and scale parameters and probability
density function
The parameters μ and σ of normal and other
distributions (for which μ and σ exist) are the constants:
μ = ∫ x ϕ(x)dx the mean, the location parameter (9’)
σ2 = ∫(x – μ)2 ϕ(x)dx the variance, the square of the scale
parameter σ (9)
ϕ(x) (cf. ϕ(x) in 2.5.2) is a non-negative function defined
for every real x and is called the probability density or
the frequency function. ϕ(x)dx is the probability that
x falls within (x, x + dx) and ∫ϕ(x)dx = 1.
2.5.2 Normal distributions N(0, 1) and N(μ, σ), their
frequency curves and distribution functions
The normal (frequency) curve of the distribution N(0, 1)
is given by ϕ(x) = 1/(√⎯2π) exp(–x2/2) (μ = 0, σ = 1). It is
obtained from the derivative of the normal probability
distribution function x
Φ(x) = 1/(√⎯2π) ∫ exp(–t2/2)dt (10) –∞
Φ(x) gives the probability that realizations of the normal
random variable x with μ = 0 and σ = 1 are ≤ x.
x satisfying Φ(x) = 0.95 is called the 95 % fractile.
The normal curve of the distribution N(μ, σ) is given by
ϕ(x) = 1/(√⎯2π σ) exp[–(x – μ)2/2σ2]. It is obtained from
the derivative of the probability distribution function
Φ[(x – μ)/σ] (cf. (10)).
2.5.3 Values x drawn from the distribution N(μ, σ),
their x¯¯ and the distribution of ¯¯x
Let xi (i = 1, 2,…, n) denote n independent values drawn
from N(μ, σ). Their arithmetic mean x¯¯ (2.4.1) is a
realization of the random variable ¯¯x having the
distribution N(μ, σ/√n) [2, 4].
σ/√n of N(μ, σ/√n) can be obtained by regarding each xi
(i = 1, 2,…, n) as a realization of the random variable xi
having the distribution N(μ, σ). So the variance of each
xi is σ2 and the variance of Σxi is nσ2. The standard
deviation of ¯¯ = x 1/nΣxi is obtained using the fact that the
variance of 1/n Σxi equals 1/n2(the variance of Σxi
). So
the standard deviation of ¯¯x = (the variance of ¯¯x)1/2 = {1/n2
(the variance of Σxi
)}1/2 = (1/n2 nσ2)1/2 = (σ2/n)1/2 = σ/√n .
2.6 Confidence intervals for the parameters
μ and σ of N(μ, σ)
2.6.1 Confidence interval for μ with the aid of a single
measured value xo and a known σ
Suppose xo is randomly drawn from a normal
population N(μ, σ). Let σ be known and μ unknown. The
Table 1. The correspondance between n, P and tp

9
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
But also the Type A variances depending on
measured values (c.f. (1), (2) or (4)) are random
variables. Thus U (4.1.2 and 4.2.2) which consists of the
sum of Type A and B variances is a random variable.
Note that a single Type B variance σ2
B can sometimes be
obtained without measurements (cf. σ2
B = 1/12 min2 in
3.2.4). But this does not change the nature of the sum of
Type A and B variances for U.
3.2.3 Use of isosceles triangles
Let B be an isosceles triangle (Figure 4). The values x at
its base b are concentrated about μB so that their density
ϕ(x) has a ‘peak’ at x = μB. This kind of ‘peak’ can exist,
e.g., when inaccuracy in reading the indication of an
analog instrument is dealt with. μB corresponds to the
indication read and the length of b can sometimes only
be guessed. Now the Type B variance is σ2
B = (b/2)2/6 =
b2/24 (note that an isosceles triangle with base 2b is
dealt with in the Gum).
3.2.4 Use of rectangles
If B is a rectangle with base b and height h (bh = 1), then
the distribution of the values x on b is uniform and the
probability that x falls within (x, x + dx) is hdx (ϕ(x) = h)
for all x on b (2.5.1). The Type B variance is σ2
B =
(b/2)2/3 = b2/12 (note that a rectangle with base 2b is
dealt with in the Gum).
The uniform distribution lacks a point about which
the values x on b would be concentrated. Therefore the
uniform distribution is non-informative. Informative
distributions, e.g., both the normal distribution and that
in Figure 4 have such points, namely, the mean μ and μB
respectively.
To illustrate the use of the uniform distribution let us
deal with the digital rounding errors of a digital watch
displaying only full minutes. If the display shows 9:00,
then due to the digital rounding errors the exact time x
can be anything from 9:00 to just before 9:01. This is the
base b of the rectangle which is ‘exactly’ 1 min. So the
Type B variance arising from the digital rounding errors
of this watch is σ2
B = (1/2)2/3 min2 = 1/12 min2 which is
obtained without any measurements.
3.1 Moment of inertia of cross-sections B
Consider the cross-section B the outline of which is, e.g.,
a circle, a triangle or a truncated normal frequency
curve together with its base. The moment of inertia of B
is
∫y2dB (13)
where dB is an infinitesimal horizontal element of B and
y the distance between dB and the center of gravity of B.
3.2 Type B variances
3.2.1 Cross-sections B with bases which are
segments of lines
a) The cross-section B to be dealt with shall have a
segment of a line as its base. This is denoted by b and
is a part of the x-axis defined by the range of a
quantity x giving rise to a Type B variance for a
certain U. This range is determined and thus b is
obtained for B. An analogous moment to (13) is
∫(x – μB)2 dB = σ2
B (14)
where dB is an infinitesimal vertical element of B with
base b and x – μB the distance between dB and a point μB
on b (cf. Figure 4). μB is defined as
μB = ∫x dB (14’)
b) The area of B shall be 1 and there shall be a fit
between the outline of B and the density or
frequency curve ϕ(x) (2.5.1) of the distribution of the
values of the quantity x (values x on b). Use dB =
ϕ(x)dx (cf. Figure 4) and carry out the integration of
(14) with respect to x over b. So the Type B variance
σ2
B arising from the quantity x is obtained. This σ2
B
is similar to (9). Correspondingly, use dB = ϕ(x)dx for
(14’). This leads to a mean similar to (9’). Usually
(14’) is an ‘auxiliary’ term, however, an exception to
this is in 3.2.3.
c) For one U different Type B variances with different
outlines of B are often used. But frequently B’s of
some simple shapes can be common for different U’s.
These can be, e.g., similar to those given in 3.2.3 to
3.2.5 (cf. the Gum).
3.2.2 Nature of σ2
B and μB and their influence on the
uncertainty U
Frequently, b is obtained from measurements. So σ2
B
depending on this b is a random variable (2.1) and
cannot equal the constant σ2 (9). Similarly, μB (14’)
cannot equal the constant μ (9’).
Figure 4. B is an isosceles triangle with base b and area bh/2 = 1.
A ‘small’ b means a ‘small’ σ2
B = b2/24 but because of bh/2 = 1 it also
means a ‘large’ h or a ‘large’ probability hdx at μB (2.5.1) and thus
an almost ‘correct’ μB.

![](../figures/fig-p010-01.png)

10
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
Let the corrected indication near the maximum of
the measuring range be xo. We begin to evaluate the
uncertainty U for this xo which is a result of a single
measured value in 4.1 and an arithmetic mean in 4.2.
The components of U or the Type A and B variances
(Section 3 and notes in 5.1.2) for the indication xo of the
above instrument are arising a) from the measuring
process of xo, b) from the uncertainty of the standard
used for xo and c) from various properties of the
instrument at xo (at the point of the measuring range at
which xo is obtained). Note that if the so-called
repeatability test is performed for the instrument at xo,
then the results of this test can be used to give a Type A
variance for the above case a).
4.1 Uncertainty U for xo which is a single measured
value
4.1.1 The population from which xo is drawn
Suppose the single value xo is drawn from a normal
population N(μ, σ) with unknown μ and σ.
4.1.2 Steps 1) to 5) and U for xo
1) Values of Type A and B variances arising from the
above cases a), b) and c) are determined.
2) The sum of these variances is formed and it is
denoted by Sc
2.
3) Regard Sc as the combined (sample) standard
deviation of the single measured value xo.
4) The absolute value of the uncertainty U for xo is kSc
where k is the coverage factor 2 or 3 (Gum).
5) The interval estimator (2.3 c) covering the ‘true’ value
of xo is
from xo – kSc to xo + kSc (from xo – U to xo + U) (15)
with a confidence level given in 5.2.3. An interval
estimator for a corrected indication xo’ differing from xo
is obtained from (15) by using xo’ instead of xo and Sc is
evaluated for xo’ in the same way as for xo.
4.2 Uncertainty U for xo which is an arithmetic mean x¯¯
4.2.1 The population from which x¯¯ is drawn
Let xo1, xo2, …, xon denote n independent values drawn
from N(μ, σ). Their arithmetic mean is the corrected
indication x¯¯ (= xo) which is a realization of the random
variable ¯¯x having the distribution N(μ, σ/√n) (2.5.3).
Therefore, let us say x¯¯ is drawn from N(μ, σ/√n) with
unknown μ and σ.
3.2.5 Use of a combination of two triangles
In Figure 5 the cross-section B consists of two rightangled triangles with a common base b = p + q.
The common area of the triangles is ph1/2 + qh2/2 =
α/2 + β/2. The area is 1 if α and β are selected so that
α + β = 2, e.g., α = 3/2 and β = 1/2 or α = 0 and β = 2. σ2
B
(14) and μB (14’) are
σ2
B = 1/4(αp2 + βq2) + 1/2 μB
2(α + β) + 2/3 μB (αp – βq)
μB = 1/3(– αp + βq)
Let us deal with the compressive strengths of
cylindrical test specimens of a certain material (e.g.
stone or cast iron). Therefore, a load is applied to both
ends of each specimen and the load should act
symmetrically about the midpoint O of the ends.
Sometimes, however, the load can act eccentrically, i.e.
the action point deviates slightly and randomly from O.
This may cause eccentric errors giving rise to a Type B
variance.
Suppose the above eccentric point can be P or Q on
a line on either side of O. Let O be at ‘zero’, P on the (-)
side and Q on the (+) side. Now let the eccentric error be
at most p on the (-) side and q on the (+) side. These are
characterized by the bases of the triangles in Figure 5
where (O), (P) and (Q) are the images of the above O,
P and Q respectively. Together p and q give rise to a Type
B variance obtained using the formula of σ2
B given
above. If, e.g., q is q = 0.5p and α = 4/3 and β = 2/3, then
the Type B variance is σ2
B = 0.26 p2 (μB = –1/3p).
4 Uncertainty U for a single measured value
and for an arithmetic mean
Let us deal with the calibration of a measuring
instrument which is performed 1) by reading indications
of the instrument at different points of its measuring
range and 2) by comparing the indications with the
corresponding values of appropriate standards. 3)
Corrected indications are determined from the results of
1) and 2) and the uncertainties of these indications are
evaluated.
Figure 5. B is a combination of two right-angled triangles with
base b = p + q and area 1. The probability that eccentric errors
influence the testing results of the above specimens is zero at (O),
h1dx at (P) and h2dx at (Q).

![](../figures/fig-p011-01.png)

11
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
5.1.2 neff associated with Sc for (15)
neff is a conceivable number associated with Sc (cf. νeff in
Annex G of the GUM) and is similar to n in s (1), but the
way how neff is associated with Sc and how neff can
exactly be obtained are unknown. However, some
factors influencing the value of neff are given in the
following notes.
Notes: The components of U = kSc where k = 2 or 3 (4.1.2) are
Type A and B variances (Section 3). Using (1) ((2) or (4)) Type
A variances are determined from measured values, the
numbers n of which are known. The sum of these n’s is one
part of neff. The other part consists of information about Type
B variances. Their effect on neff may be crucial because Sc may
consist of quite a lot of Type B variances. For example, most of
variances are Type B in a), b) and c) in step 1) (4.1.2). To
obtain them distributions are used (3.2). If the distribution is
normal, then special information (3.2.4) is available and its
effect on neff can be significant. If the distribution is uniform
(3.2.4), then less information and less effect on neff is possible.
How this information can be converted into a number for neff
is unknown. Here a guess of neff for Sc is given and it is from
11 to 31 (in fact neff – 1 from 10 to 30).
5.1.3 Procedures in the form of steps which are to be
taken to arrive at a confidence level of (15)
1) Use neff = 11, 21 and 31. Consider the confidence
intervals of σ with n = 11, 21 and 31 in 2.6.3. Replace
their s with Sc and n = 11, 21 and 31 with neff = 11, 21
and 31 respectively and write the following
confidence intervals: 0.70Sc to 1.75Sc (neff = 11),
0.76Sc to 1.44Sc (neff = 21) and 0.80Sc to 1.34Sc (neff =
31). Regard them as intervals covering the ‘true’ Sc or
the scale parameter σ of the population N(μ, σ) from
which xo is drawn (4.1.1) with a ‘reliability’ &gt;&gt; 50 %.
2) Use values from the largest to the smallest values
within each of the above intervals. These values are
used as possible σ’s for normal curves ϕ(x) = 1/(√⎯ ⎯2πσ)
exp [–(x – μ)2/2σ2] (2.5.2).
3) Let μ of all the above curves be μ = xo.
4) Determine the area under each curve ϕ(x) between
the limits xo ± k Sc (15) for k = 2 and 3. Each area
depending on σ of ϕ(x) is a possible P of (15) (cf.
Figure 6) and a point estimate covering the ‘true’ P of
(15) with a zero ‘reliability’(2.3 b). If the largest and
the smallest possible σ’s (step 2) of each interval
(step 1) are used, then two curves ϕ(x) are obtained
for each interval. Areas under them between the
limits xo ± k Sc (15) are used as end points of intervals
of P’s which cover the ‘true’ P of (15) with the same
‘reliability’ &gt;&gt; 50 % as given in step 1).
4.2.2 Steps 1) to 5) and U for x¯¯
1) Let s2 (1) be the variance of the above values xoν (ν =
1, 2, …, n). Assign s2 to each single xoν and form the
sum ns2 (cf. nσ2 in 2.5.3). It is a Type A variance
arising from the measuring process of the n values
xoν (cf. a) in step 1) of 4.1.2). The other variances
(Type A or B) for x¯¯ (= xo) are n times those in b) and
c) in step 1) of 4.1.2.
2) The sum of the above variances is formed and is
denoted by nSc
2 (this Sc
2 ≈ Sc
2 in step 2) of 4.1.2).
3) Regard nSc
2 as the combined (sample) variance of
Σxoν , Sc
2/n as that of x¯¯ = 1/nΣxoν and Sc/√n as the
combined (sample) standard deviation of x¯¯ (cf. nσ2 of
Σxi and σ2/n and σ/√n of ¯¯ x in 2.5.3).
4) The absolute value of the uncertainty U for x¯¯ is
kSc/√n. The coverage factor k and n of x¯¯ shall be k = 2
and n ≥ 4 or k = 3 and n ≥ 6 (5.3.1 to 5.3.4).
5) The interval estimator (2.3 c) covering the ‘true’
value of x¯¯ (= xo) is
from x¯¯ – k Sc/√n to x¯¯ + k Sc/√n (from x¯¯ – U to x¯¯ + U) (16)
with a confidence level given in 5.3.4. An interval
estimator for an arithmetic mean x¯¯ (= xo’) differing from
¯¯ (= x x o) is obtained from (16) by using x¯¯ (= xo’) instead
of x¯¯ (= xo) and Sc/√n is evaluated for x¯¯(= xo’) in the same
way as for x¯¯(= xo).
5 Confidence levels used together with (15)
and (16)
5.1 Tools to build up the confidence level P of (15)
5.1.1 A replacement
Consider (11) and replace σ with Sc (4.1.2) and λ with
either k = 1.96≈2 or k = 3. In this way (15) is obtained
from (11). According to 3.2.2 the uncertainty U = kSc as
well as Sc are random variables. Thus the replacement of
the constant σ (2.5.1) with this Sc , which is random in
its nature, does not make it feasible to introduce a
confidence level P from (11) into (15).
One way to achieve P of (15) is to find more
information about the above Sc. Therefore a number neff
is defined in 5.1.2. This makes it possible to receive the
information. Using this together with the procedures in
5.1.3 intervals of P’s can be obtained. These cover the
‘true’ confidence level P of (15) with a ‘reliability’ &gt;&gt; 0
and lead to a practical P of (15) in 5.2.3.

12
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
In order to compile Table 2 apply Φ[(x – μ)/σ] (10)
and use the following values of x, µ and σ. Choose the
coordinates so that μ = xo = 0 (5.1.3). Thus xo ± kSp
becomes 0 ± kSc. Use the value x = kSc. For neff = 31 σ
equals δSc and δ can be, e.g., 0.80, 0.90, 1.00, 1.10, 1.24
and 1.34. For each δ determine a value σ = δSc. Insert
each σ together with x = kSc and µ = 0 in ⎨Φ[(x – μ)/σ] –
Φ[(–x – μ)/σ]⎬. This results in a possible confidence level
P of (15) or an area under the normal curve with µ = 0
and σ = δSc between 0 ± kSc (0.80 ≤δ≤ 1.34, neff = 31):
P = Φ(kSc/δSc) – Φ(–kSc/δSc) = Φ(k/δ) – Φ(–k/δ)
(k = 2 or 3 and 0.80 ≤δ≤ 1.34) (A)
5.2.2 neff = 11 and 21 and intervals of P’s for (15)
If similar tables to Table 2 are compiled for neff = 11 and
21 (step 1) in 5.1.3), then their first columns include
possible values of σ which according to neff can be found
in Column I) of Table 3, and the other columns headed
with k = 2 and 3 include P’s which according to k and neff
can be found in Column II) of Table 3. (Using formula
(A) in 5.2.1 and inserting k = 2 or 3, 0.70 ≤δ≤ 1.75 for
neff = 11 and 0.76 ≤δ≤ 1.44 for neff = 21 in (A), P’s
belonging to the intervals of P’s are obtained. Let these
intervals be the interval estimates covering the ‘true’ P of
(15) with a ‘reliability’ &gt;&gt; 50 %.)
5.2.3 Practical confidence level of (15) on condition that
neff ≥ 11
a) Consider Table 3 and its Column II), k = 2 and the
intervals of P’s in which each P is &gt; 0.7. Let the
description ‘practically with a high confidence’
replace all these P’s.
b) Similarly, consider the same table and column, k = 3
and the intervals of P’s in which each P is &gt; 0.9. Let
the description ‘almost certainty’ replace all these P’s.
c) Regard these descriptions as practical confidence
levels of (15) and thus, the interval (15) covers the
‘true’ value of xo practically with a high confidence if
k = 2 and almost certainty if k = 3.
5.2 Confidence level P of (15)
5.2.1 neff = 31 and interval of P’s for (15)
Consider Table 2 and its first column which gives
possible values of σ (step 2) above). These are from the
interval 0.80 Sc to 1.34 Sc (neff = 31; step 1). For each σ
there is an area (step 4) or a possible confidence level P
of (15) for both k = 2 and k = 3 (the second and third
columns). With the aid of the lowest and highest values
of these P’s two intervals of P’s of (15) are obtained, They
are from 0.86 to 0.98 for k = 2 and from 0.974 to 0.999
for k = 3. Their ‘reliabilities’ are &gt;&gt; 50 % (step 1) and 4)
and they are used as interval estimates of the ‘true’ P of
(15) when neff = 31.
Figure 6. a) The normal curve ϕ(x) (step 2) with μ = xo and σ = Sc
and b) that with μ = xo and σ = 1.24 Sc (σ = Sc and σ = 1.24 Sc are
possible values of σ from 0.80 Sc to 1.34 Sc; neff = 31). The areas
(step 4) under both these curves between the limits xo ± 2 Sc (15) are
possible P’s of (15) the values of which are given in the rough
sketches a’) and b’).
Table 2. Possible confidence levels P of (15) for k = 2 and 3 (neff = 31). A possible
value σ = δSc (0.80 ≤δ≤ 1.34) corresponds to a possible value of P for k = 2 and 3.
Table 3. Intervals of P’s for (15) according to neff and k.

![](../figures/fig-p013-01.png)

13
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
and n = 4 for x¯¯ or k = 3 and n = 6 for x¯¯ (step 1)). These
areas will be the lower limits of two intervals of P’s
which cover the ‘true’ P of (16) with the same
‘reliability’ &gt;&gt; 50 % as in step 2).
5.3.2 Numerical values of the lower limits of intervals
of P’s
In 5.3.3 it is shown that if k = 2 and n = 4 (step 1 above)
the lower limit of the interval of P’s covering the ‘true’ P
of (16) is ≈ 0.72 (step 5). If k = 3 and n = 6, then the lower
limit is ≈ 0.997. If k = 2 and n &gt; 4, or k = 3 and n &gt; 6, then
the lower limits are respectively higher than 0.72 or
0.997 and vice versa. For example, if k = 2 and n = 5, the
limit is ≈ 0.88 but if k = 2 and n = 3, it is ≈ 0.42. This may
show that n = 3 is not fair to use for n of x¯¯ in (16) when
k = 2.
5.3.3 The determination of P ≈ 0.72 and 0.997
a) k = 2 for (16) and n = 4 for x¯¯
Consider the interval from 0.57Sc/√n to 3.73Sc/√n (n = 4)
of step 2) in 5.3.1. Write it in the form
from 0.29 Sc to 1.86 Sc (n = 4)
Insert the upper limit δ = 1.86 of this interval and k = 2
in formula (A) of P (5.2.1). This results in ≈ 0.72.
b) k = 3 for (16) and n = 6 for x¯¯
Consider the interval from 0.61Sc/√n to 2.45Sc/√n (n = 6)
of step 2) in 5.3.1. Write it in the form
from 0.25 Sc to 1.00 Sc (n = 6)
Insert the upper limit δ = 1.00 of this interval and k = 3
in formula (A) of P (5.2.1). This results in ≈ 0.997.
5.3.4 Practical confidence level of (16)
a) If k = 2 and n = 4, then according to 5.3.2 and 5.3.3
a) the lower limit of the interval of P’s covering the
‘true’ P of (16) is ≈ 0.72. If k = 2 and n &gt; 4, the limit
is &gt; 0.72. Suppose these and higher P’s can be
replaced with the description ‘practically with a high
confidence’.
b) If k = 3 and n = 6, then according to 5.3.2 and 5.3.3
b) the lower limit of the interval of P’s covering the
‘true’ P of (16) is ≈ 0.997. If k = 3 and n &gt; 6, the limit
is &gt; 0.997. Suppose these and higher P’s can be
replaced with the description ‘almost certainty’.
c) Regard these descriptions as practical confidence
levels of (16) and thus, the interval (16) covers the
‘true’ value of x¯¯ practically with a high confidence if
k = 2 and n ≥ 4 and almost certainty if k = 3 and n ≥ 6.
5.3 Confidence level P of (16)
5.3.1 Tools to build up P of (16)
a) Consider (12) and replace s/√n with Sc/√n (4.2.2) and
tP (≈2 or 3) with k. In this way (16) is arrived at. Next,
consider n of x¯¯ which is common to both (12) and
(16). This n is related to s of (12) (cf. (1)) but a
relation between n and Sc of (16) cannot be given. So
(12) and (16) may differ from each other in such a
way that it is hardly possible to introduce P of (12)
into (16).
b) Rewrite (16) in the form x¯¯ – k Sc/√n ≤ μ ≤ ¯¯ + k S x c/√n
(μ = the ‘true’ value of x¯¯). This is equivalent to – k ≤
√n (x¯¯ – μ)/Sc ≤ k. Denote √n(x¯¯ – μ)/Sc by t which thus
depends on Sc. Because a number neff similar to neff
in 5.1.2 can be associated with Sc, so t is also
associated with neff. In order that this t could be a
Student’s t [2,4] with the aid of which a confidence
level P of (16) could be obtained, then x¯¯ (an
estimator of μ) should be x¯¯ = 1/neff Σxoν. But now the
estimator for μ is x¯¯ = 1/nΣxoν and thus the Student’s
t with x¯¯ = 1/neff Σxoν cannot be used here.
c) According to 4.2.1 x¯¯ is drawn from a normal
population N (μ, σ/√n). Thus P of (16) could be
estimated using the procedures of 5.2. However,
these are to be changed so that neff of 5.2 is replaced
with n of x¯¯, σ with σ/√n of N (μ, σ/√n) and Sc with
Sc/√n (4.2.2). In the following steps 1) to 5) (cf. 5.1.3)
suitable values of n of x¯¯ are selected and intervals of
P’s covering the ‘true’ P of (16) are given but so that
only their lower limits are dealt with and made
known.
d) Steps 1) to 5):
1) If k is 2 in (16), then the smallest value of n is 4 for x¯¯
and if k is 3, this n is 6.
2) Consider the confidence intervals of σ with n = 4 and
6 in 2.6.3. Rewrite these replacing s with Sc/√n in the
form 0.57Sc /√n to 3.73Sc /√n (n = 4) and 0.61Sc /√n to
2.45Sc /√n (n = 6). Suppose they cover respectively
σ/√n of the populations from which x¯¯ with n = 4 and
6 are drawn (4.2.1) with a ‘reliability’ &gt;&gt; 50 %.
3) Consider two normal curves ϕ(x) = 1/(√2πσ/√n)
exp[–(x – μ)2/2(σ/√n)2] with n = 4 and 6. When n = 4
the parameter σ/√n of ϕ(x) assumes the upper limit
3.73Sc/√n of the first interval in step 2) and when
n = 6 the parameter σ/√n assumes the limit 2.45Sc/√n
of the second interval.
4) Let μ of both the above curves be μ = x¯¯.
5) Determine the areas under the above two normal
curves ϕ(x) between the limits x¯¯ ± kSc/√n (16) (k = 2

14
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
6.2.2. The terms of the sum Σxi are pairwise correlated
(cosφij &gt; 0 between xi and xj
; i; j = 1, 2,… ; i &gt; j)
a) Let cos φij = 1/4 (φij = 75.52°). Use formula (6) and
multiply it by k2. So its left side becomes (ksΣ)2.
Denote it by UΣ
2. Its right side includes (ksi
)2 and ksi
ksj but by carrying out the replacement in 6.1 it
includes (kSci)2 and kSci kScj or (kSci/√n)2 and kSci/√n
kScj/√n. Both kScν and kScν/√n (ν = i or j) are denoted
by Uν . So the right side becomes ΣUi
2 + 1/2ΣUi Uj
.
Write UΣ
2 = ΣUi
2 + 1/2ΣUi
Uj
. Thus
UΣ = (Σ Ui
2 + 1/2 ΣUi Uj
) 1/2 (if m = 2, UΣ = Ux + y = (Ux
2 + Uy
2 + 1/2 Uy Ux )1/2) (18) i i&gt;j
b) Let cos φij = 1/2 (φij = 60o). Use formula (7). Follow
the same procedures as in a). So
UΣ = (ΣUi
2 + ΣUi Uj
)1/2 (if m = 2, UΣ = Ux + y = (Ux
2 + Uy
2 + Uy Ux )1/2) (19) i i&gt;j
c) Let cos φij = 3/4 (φij = 41.41o). Use formula (7’). Follow
the same procedures as in a). So
UΣ = (ΣUi
2 + 3/2 ΣUi Uj
)1/2 (if m = 2, UΣ = Ux + y = (Ux
2 + Uy
2 + 3/2 Uy Ux )1/2 ) (20) i i&gt;j
d) Let cos φij = 1 (φij = 0°). Use formula (8) and multiply
it by k2. So its left side becomes (ksΣ)2 . Denote it by
UΣ
2. Its right side includes ksi but by carrying out the
replacement in 6.1 it includes kSci or kSci/√n. Both
are denoted by Ui
. So the right side becomes (ΣUi
)2.
Write UΣ
2 = (ΣUi
)2. Thus
UΣ = ΣUi (if m = 2, UΣ = Ux + y = Ux + Uy) (21) i
6.3 Use of the formulae for UΣ
6.3.1 An estimate of cosφij determined from calibration
results
According to 6.1 and 6.2 cos φij is the correlation
coefficient of the working standards xi and xj (i, j = 1, 2,
…; i &gt; j) and assumes a value 0, 1/4, 1/2, 3/4 or 1. Let xi
and xj be obtained respectively from the results xi1, xi2,
…, xin and xj1, xj2, …, xjn (2.4.4) of calibrations against
appropriate reference standards z. So xi and xj as well as
an estimate (from the above results) rxi xj of cos φij
depend on z. But according to 2.4.3 b) the use of this
estimate can lead to problems. To get rid of these, use
formula (3) replacing its x with xi and y with xj
.
Determine rxi
xj
.z which is used instead of rxi xj
. But if
1) the values of xi and xj can be determined using the
same standard z, or 2) the correlation coefficients
between xi and z (rxi z) and xj and z (rxj z) are ‘small’ in
(3), then rxi
xj
.z ≈ rxi xj ≈ 0, 1/4, 1/2, 3/4 or 1 (to confirm
that rxi
xj ≈ 0, 1/4, 1/2, 3/4 or 1 use the test of significance
for r in 2.4.3 c).
6 Uncertainty UΣ of Σxi in terms of the
individual uncertainties Ui of xi
(i = 1, 2, …)
6.1 Formulae for SΣ (5) to (8) and the uncertainty
UΣ of Σxi
Suppose 1) xi
’s (i = 1, 2, …) are working standards, 2) the
individual uncertainties Ui of xi
’s are known and 3) the
sums Σxi of two or more xi
’s are working standards as
well. Let the uncertainty UΣ of Σxi depend on the
individual Ui
’s of the terms in Σxi and on the correlation
coefficients cos φij between each xi and xj in Σxi (i; j = 1,
2, …; i &gt; j). Each of these cos φij’s in one and the same
sum Σxi is supposed to assume a value 0, 1/4, 1/2, 3/4 or
1. In (5) to (8) sΣ includes this cos φij = 0, 1/4, 1/2, 3/4 or
1 and is presented in terms of the standard deviations si
and sj (cf. 2.4.4 and 2.4.5). As is explained below and in
6.2 it is possible to determine UΣ using these sΣ, si and sj
.
Form ksΣ by introducing the coverage factor k into sΣ
in (5) to (8). This ksΣ can be presented in terms of ksi and
ksj (6.2). Now ksi and ksj
 are replaced respectively with
kSci and kScj or kSci/√n and kScj/√n. Scν (ν = i or j) refers
to the (combined) standard deviation Sc for xo (4.1.2)
and Scν/√n to the standard deviation Sc/√n for x¯¯ (4.2.2).
Thus kSci and kScj or kSci/√n and kScj/√n are respectively
individual uncertainties Ui and Uj either for xo or x¯¯. Ui
and Uj are obtained from calibration certificates of xi
’s.
The uncertainty UΣ of a sum Σxi (Σxi can be 1) a sum of
single values xo, 2) arithmetic means x¯¯ or sometimes
3) both of these) is obtained from ksΣ which, on the basis
of the above replacements, can be presented in terms of
the above Ui and Uj (cf. 6.2). (Note that if Σxi is the above
sum of single values xo and arithmetic means x¯¯, then
both the individual uncertainties of xo and x¯¯ are thought
of being weighted with the same ‘weight’ 1, and used as
being equivalent with the same coverage factor k.)
The case where m = 2 (2.4.2) is also dealt with as
follows. Therefore, use the notations UΣ= Ux + y, U1 = Ux
and U2 = Uy.
6.2 Formulae for UΣ
6.2.1 The terms of the sumΣxi are pairwise uncorrelated
(cosφij = 0 between xi and xj
; i; j = 1, 2,… ; i &gt; j)
Because cos φij = 0 (φij = 90°) use formula (5) and
multiply it by k2. So its left side becomes (ksΣ)2. Denote
it by UΣ
2. Its right side includes (ksi
)2 but by carrying out
the replacement in 6.1 it includes (kSci)2 or (kSci/√n)2.
Both are denoted by Ui
2. So the right side becomes ΣUi
2.
Write UΣ
2 = ΣUi
2. Thus
UΣ = (ΣUi
2 )1/2 (if m = 2, UΣ = Ux + y = (Ux
2 + Uy
2)1/2) (17) i

15
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
Consider the quotients of U1, U2, U3, UΣ and the
maximum permissible errors (MPEs) of the
corresponding weights. The MPEs are
 for the individual weights: MPE (50 kg) = 2500 mg
and MPE (10 kg) = 500 mg
 for the sum 110 kg (MPE (110 kg) and MPE *(110
kg)): MPE (110 kg) = 5500 mg (2500 mg + 2500 mg +
500 mg) and MPE *(110 kg) = 3570 mg [(2500 mg) 2 +
(2500 mg) 2 + (500 mg) 2]1/2.
The greatest quotient U/MPE is U1 (50 kg)/MPE
(50 kg) = 0.316. UΣ/MPE(110 kg) = 0.168 and UΣ/MPE*
(110 kg) = 0.258. Thus, all the values of U/MPE,
UΣ/MPE(110 kg) and UΣ/MPE*(110 kg) are &lt;1/3.
Ex. 2) Let cos φ21 = cos φ31 = cos φ32 = 1. Thus use (21).
UΣ is
UΣ = 790 + 460 + 130 = 1380 mg
U1 U2 U3
This is 457 mg (≈U2 (50 kg)) greater than UΣ in Ex. 1)
and is a combination without the cancellation explained
in 6.3.2 b).
UΣ/MPE (110 kg) = 0.250 but UΣ/MPE*(110 kg) = 0.386
and thus &gt;1/3.
Ex. 3) Let cos φ21 = cos φ31 = cos φ32 = 1/4. Thus use (18).
UΣ is
UΣ = {7902 + 4602 + 1302 + 1/2 x (460 × 790 + 130 × 790 + 130 × 460)} = 1056 mg
U1
2 U2
2 U3
2 U2 U1 U3 U1 U3 U2
This is a value between UΣ in Ex. 1) and UΣ in Ex. 2)
and both the values UΣ/MPE(110 kg) and UΣ/MPE*
(110 kg) are &lt;1/3. The subjective opinion of the author is
that UΣ = 1056 mg is a suitable value for the sum x1 +
x2 + x3 = 110 kg and thus, cos φij = 1/4 could be the
correlation coefficient between the values of the above
weights.
7 Quality of measurement
Consider the quality of measurement as a function of
the uncertainty U of the measurement being
investigated, a reference value f, certain limits
connected to the coverage factor k of U and additional
statistical tools. The case k = 2 is dealt with here
(comments are made about k = 3).
7.1 A good measurement and notes on uncertainty U
a) The measurement is a good one if by means of a
simple comparison
 its error is found to be equal to or smaller than a given
maximum tolerable error f, and
 using an indicator (7.4) it is possible to show that the
corresponding ‘true’ error is likely ≤ f.
6.3.2 Notes on formulae (17) to (20) (0 ≤ cos φij &lt; 1)
a) If cos φij = 0, then (17) is an obvious choice but if cos
φij &gt; 0, then the formula to be used can be either (18),
(19) or (20). If (17) is used irrespective of the value of
cos φij, then at least a first approximation of UΣ is
obtained.
b) In the formulae of 6.2 the individual uncertainties Ui
or Uj are absolute values (4.1.2 and 4.2.2). However,
in applications both their positive and negative
values are used (e.g. both the end points of (15) or
(16)). To be consistent with this, UΣ should be a
combination of the individual uncertainties with
some cancellation of their positive and negative
values. This can take place if the formulae in (17) to
(20) are used (cf. examples in 6.3.4).
6.3.3. Notes on formula (21) (cos φij = 1)
a) If (21) is used although cos φij = 1 is not met, then an
upper limit of UΣ is obtained without the cancellation
mentioned in 6.3.2 b).
b) The validity of cos φij = 1 between xi and xj can be
checked as follows. 1) Use the known measured
values xi1, . …, xin of xi
. 2) Because cos φij = 1 is
supposed to be met, so use the clause following (8) in
2.4.5 and deduce values of xj from xi1, …, xin using a
linear relation. Let this result in the values of xj1, …,
xjn of xj
. 3) If the values of xj were experimentally
determined, then they could be, e.g., xj1’, …, xjn’.
4) The question is: do the values xj1, …, xjn and xj1’,
…, xjn’ really match with each other from a
metrological point of view. If they do, then cosφij =1
could be met and there are reasons to use (21),
otherwise not.
6.3.4 Examples of the application of (17) to (21)
Let us deal with three weights x1 = 50 kg, x2 = 50 kg and
x3 = 10 kg of OIML class M1. Thus their sum x1 + x2 + x3
is 110 kg. The uncertainty UΣ is to be determined for
x1 + x2 + x3.
Let the individual uncertainties be U1 (50 kg) =
790 mg, U2 (50 kg) = 460 mg and U3 (10 kg) = 130 mg and
the correlation coefficients cos φij (i; j = 1, 2, 3; i &gt; j)
cos φ21, cos φ31 and cos φ32. Their numerical values are
given in Ex.1) to Ex.3).
Ex. 1) Let cos φ21 = cos φ31 = cos φ32 = 0. Thus use (17).
UΣ is
UΣ = (7902 + 4602 + 1302)1/2 = 923 mg
U1
2 U2
2 U3
2
This is a combination with the most radical
cancellation of the positive and negative Ui
’s (6.3.2 b).

16
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
7.3 Quality classes
On the basis of the condition U/f &lt; 1 (k = 2) define the
quality classes of the measurement as
Class 1) if 1/2 ≤ U/f &lt; 1
Class 2) if 1/3 ≤ U/f &lt; 1/2
Class 3) if 0 &lt; U/f &lt; 1/3
Instead of U/f use f/(f + U). The reason for this will be
clear from 7.4. Using f/(f + U) the above classes can be
defined as
Class 1) if 0.5 &lt; f/(f + U) ≤ 0.67 equivalent to 1/2 f ≤ U &lt; f
Class 2) if 0.67&lt; f/(f + U) ≤ 0.75 equivalent to 1/3 f ≤ U &lt; 1/2 f  (22)
Class 3) if 0.75 &lt; f/(f + U) &lt; 1 equivalent to 0 &lt; U&lt; 1/3 f
7.4 Statistical angle and good measurements
7.4.1 Interpretation of the values of f/(f + U)
Each value of f/(f + U) in (22) and its reduced value
f/(f + U) – 2 sf/(f + U) defined in 7.4.2 and 7.4.3 is thought
of being a probability that the measurement in Class 1),
2) or 3) is a good one.
Motivation. For a certain f let f/(f + U) assume a ‘large’ value,
i.e., U is ‘small’. So the error of the measurement can
‘accurately’ be known. If this error is ≤ f, then in practice the
corresponding ‘true’ error can also be ≤ f, and there is a fair
chance of arriving at a good measurement (7.1a). But if
f/(f + U) is ‘small’, i.e., U is ‘large’, and the error mentioned is
≤ f, then it is difficult to judge the ‘true’ error to be ≤ f. One
could say that there is only a slight chance of a good
measurement. Thus f/(f + U) as well as its reduced value
f/(f + U) – 2 sf/(f + U) assume values from &gt; 0 to &lt; 1. These
approximate the frequency (probability) of appearance of a
good measurement.
7.4.2 The standard deviation of f/(f + U)
According to 7.1 a) a good measurement is arrived at if
its error is ≤ f and the corresponding ‘true’ error is likely
to be ≤ f. To show the last-mentioned condition, use
f/(f + U) (a random function because its variable U is
random in its nature (3.2.2)) and the standard deviation
sf/(f + U) of f/(f + U). An approximate formula of sf/(f + U) [4]
and some example values of sf/(f + U) are given in Table 4
in the case where U assumes values close to its upper
limit f, 1/2f or 1/3f in Class 1), 2) or 3) (22) respectively.
b) The primary method to evaluate an uncertainty U is
to determine the Type A and B variances explained in
Section 3 and Notes of 5.1.2. U is then evaluated on
the basis of these variances.
If the question is, e.g. of working standards, then their
uncertainties can be approximated in connection with
the determination of their values as follows:
 The values are determined by means of measurements
under certain conditions of use. Both the measurements and the conditions of use are standardized.
 The uncertainties are approximated using statistics on
uncertainties obtained from similar working standards
as those being investigated. Several statistics are
needed and each of them consists of uncertainties of
working standards with the same accuracy and
nominal values. The uncertainties for each statistic are
evaluated using the above primary way b).
If the uncertainty is approximated for identical
working standards, then only one statistic is needed.
It consists of uncertainties of working standards with
the same accuracy and nominal values as those of the
standards being investigated. An upper limit is
determined from the uncertainties in the statistic. This
is the uncertainty U of the identical standards. In front
of this U the symbol (≤) is necessary. Without it the
uncertainty would be misleading.
7.2 Quotient U/f
Use the uncertainty U and the maximum tolerable error
f (7.1 a) for the measurement in question. Form the
quotient U/f (U/f corresponds to U/MPE in 6.3.4; both U
and f are absolute values).
If U/f meets the condition U/f &lt; 1 (the limit 1 is for
k = 2; it should be &lt; 1 if k = 3), then the quality classes
of the measurement can be defined as given in 7.3.
Another limit 0.6 (for k = 2) is chosen in 7.4. With its aid
a value is connected with the measurement classified
into one of the classes in 7.3. This value tells about the
quality of the measurement. Note that the above limits 1
and 0.6 for k = 2 can be different for different kinds of
measurements. Here 1 and 0.6 are used as example
limits.
Table 4. sf/(f + U)≈[f/(f + U)2] sU. sU is the standard deviation of U and f/(f + U)2 the absolute value of the derivative of f/(f + U)

17
technique
OIML BULLETIN V OLUME L • N UMBER 4 • O CTOBER 2009
Example: The calibration of two weights x1 and x2 of 50 kg is
performed and the quality of this calibration is to be judged.
Let the uncertainties U of the weights x1 and x2 be 460 mg and
1160 mg respectively and let the errors of x1 and x2 be
≤ f = 2500 mg (cf. 6.3.4; note that the weight x2 is not an OIML
weight).
Weight x1:
f/(f + U) = 2500/(2500 + 460) = 0.84 and according to (22) the
question is of Class 3). On the basis of b) the calibration is a
good one.
Weight x2:
f/(f + U) = 2500/(2500 + 1160) = 0.68 and according to (22) the
question is of Class 2). f/(f + U) – 2 sf/(f + U) = 0.68 – 2 × 0.044 =
0.59. Thus on the basis of c) the calibration is an almost good
one.
References
[1] “Guide to the Expression of Uncertainty in
Measurement”, BIPM, IEC, IFCC, ISO, IUPAC,
IUPAP, OIML. (1995 corrected and reprinted
edition) 1992.
[2] Casella, G & Berger, R.L: Statistical Inference,
Duxbury Advanced Series. Second Edition,
Thomson Learning, 2001.
[3] Lindgren, B.W: Statistical Theory. Second Edition.
Macmillan Publishing Co., INC. New York, 1968.
(Variance of a Sum: § 2.3.4).
[4] Hald, A: Statistical Theory with Engineering
Applications, Wiley & Sons, Inc. London, 1952,
printed by Toppan Company, LTD, Tokyo. (Test of
significance of the correlation coefficient: §19.12;
significant (partial) correlation coefficient: § 19.13
and § 20.1).
[5] Lammi, T: Inferences based on the examination of
statistical data. OIML Bulletin. Volume XLVII.
Number 4 October 2006.
7.4.3 Use of f/(f + U) and f/(f + U) – 2sf/(f + U)
a) On the basis of the value of f/(f + U) in (22) determine
the quality class of the measurement.
b) If both the error of the measurement is 10) ≤f and 20)
f/(f + U) – 2sf/(f + U) &gt; 0.6, then the ‘true’ error is
regarded as ≤ f and the measurement as a good one
(7.1 a). The limit 0.6 refers to k = 2 (it should be &gt; 0.6
if k = 3). To be on the safe side an upper limit of
sf/(f + U) is used in 20). This is obtained from Table 4
according to the quality class in question.
Suppose the above condition 10) is met for all the
measurements to be dealt with as follows. Therefore,
only the fulfilment of condition 20) has to be checked.
This is done in order of importance of the quality classes
in the following:
Class 3). Insert the lower limit 0.75 of f/(f + U) (22) in 20).
This leads to 0.75 – 2 × 0.037 = 0.68 &gt; 0.6 and proves that
all Class 3) measurements meet 20) and the
measurements are good ones.
Class 2). If f/(f + U) ≥ 0.70, then 20) is met (0.70 inserted
in 20) leads to 0.70 – 2 × 0.044 = 0.61 &gt; 0.6). So these
Class 2) measurements are also good ones (cf. the case
f/(f + U) &lt; 0.70 in c).
Class 1). The condition 20) cannot be met for Class 1)
measurements and therefore these are less good ones
except for a special case in d).
c) If for a Class 2) measurement the value of f/(f + U) is
&lt; 0.70 or f/(f + U) equals approximately the lower
limit 0.67 for Class 2), then 0.67 inserted in 20) leads
to 0.67 – 2 × 0.44 = 0.58. This 0.58 &gt; 0.5 is regarded
as quite a large probability (7.4.1) and thus the
measurement is regarded as an almost good one.
d) If for a Class 1) measurement the value of f/(f + U)
equals approximately the upper limit 0.67 for
Class 1), then 0.67 inserted in 20) leads to 0.67 – 2 ×
0.05 = 0.57. This 0.57 &gt; 0.5 is regarded as quite a
large probability (7.4.1) and the measurement is
regarded as an almost good one.
TEUVO LAMMI

![](../figures/fig-p018-01.png)
