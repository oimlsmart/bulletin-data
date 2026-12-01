---
pubid: OIML Bulletin 2006-03-02
issue: 2006/03
seq: 2
title: Averaging results of single substitution weighing
authors:
- Arend Helms
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 9
pdf_pages:
  from: 6
  to: 10
figures:
- file: figures/fig-p009-01.png
  page: 9
  bbox:
  - 1065.0
  - 643.0
  - 1820.0
  - 1206.0
  width_px: 629
  height_px: 469
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 1103.0
  - 2061.0
  - 1383.0
  - 2472.0
  width_px: 233
  height_px: 343
source_pdf: oiml_bulletin_july_2006.pdf
series_continuation: false
---

5
technique
OIML BULLETIN V OLUME XLVII • N UMBER 3 • J ULY 2006
Abstract
In substitution weighing the weighing process is carried
out in substitution cycles. From every substitution cycle
a value for the mass difference between two objects is
obtained. To secure the reported result the cycles are
repeatedly processed. The final mass difference results
from averaging the individual cycle differences. A
sequence of substitution cycles also defines the experimental standard deviation, which is used for the determination of the type A standard uncertainty [1], [2].
Generally, substitution procedures are necessary to
eliminate the impact of drift. A different kind of weighing pattern is used in substitution weighing, and the
single and double substitution procedures are very
common. From the statistical point of view, however, it
is also important to focus on the individual readings
within the substitution cycles. It must be anticipated
that the deviations of the readings from their ideal
values are treated as equivalent incidental events, which
are independent from each other. In a double substitution procedure the cycle differences would also comply
with such a statistical condition, which is why averaging
the cycle differences in this case through the arithmetic
mean would be correct. This study shows that for single
substitution, however, arithmetic means are not
applicable.
This paper focuses on correlated substitution cycles,
as the problem of averaging depends on the correlations
between the cycle differences. A typical example for
correlating cycles is the common single substitution,
because due to the S T S pattern adjacent cycles contain
the same reading for the standard. Correlations between
substitution cycles have already been examined before;
however, the approach of this contribution may
complete the results of past studies [3], [4], [5], [6], [7],
[8].
Introduction
In substitution weighing every cycle difference is
determined by the individual readings (observations).
For conventional mass values the weighing equation per
cycle i is
The left side of the weighing equation describes the
change of the load on the receptor of the mass
comparator. The material densities ρA and ρB are known
parameters. Per cycle the densities ρai of the air are
considered as constant, because for every cycle average
values are used. On the right side of the equation i = 1,
2, …, n are the cycle differences ΔYi to be measured [1].
To facilitate the mathematical approach for this data set,
vector denotation will be used in this paper. For the load
differences on the left side of the weighing equations one
obtains
The load difference vector ΔL varies with variations
of the vector ρa of air densities. On the right side of the
weighing equation are the observations defined by the
vector ΔY of the cycle differences. In vector denotation,
the set of weighing equations is simply expressed by
ΔL = ΔY
Regardless of which substitution pattern is in use,
between the cycle differences and the individual
readings there is a linear relationship. This relationship
is the substitution pattern and is defined by the pattern
matrix Xp. It combines the cycle differences with the
readings by
ΔY = XPY
Example
In the special case of two single substitution cycles
the pattern matrix is
As there are 5 readings the vector Y comprises 5
elements. The vector ΔY of the cycle differences
comprises 2 elements. Carrying out the matrix multiplication yields the commonly known single substitution
cycle differences
WEIGHING
Averaging results of single
substitution weighing
DR.-ING. DIPL.-PHYS. AREND HELMS
MSE-Systems GmbH, Germany

6
technique
OIML BULLETIN V OLUME XLVII • N UMBER 3 • J ULY 2006
Variances and co-variances
To determine the type A uncertainty resulting from the
incidental variations of the readings, the variances of the
average cycle differences will be examined. This requires
some care, because depending on the substitution
process the cycle differences can be correlated. For that
reason not only the variances but also the co-variances
of the cycle differences must be taken into account [5],
[6]. At the end a relationship is expected between the
variance of the average cycle difference and of the
observation. As the average cycle difference results from
the application of the weighting vector to the vector of
cycle differences, its variance is
The symbol E denotes that expectation values are
considered here. The introduction of the expectation
values applies to all elements of the covariance matrix
ΔYΔYT. For this reason the expectation values are also
characterized by a covariance matrix. In the case of
correlations between cycle differences, this covariance
matrix would contain non-zero elements. It is exactly
the pattern matrix Xp that defines whether there are covariances of the cycle differences or not.
In any case at first it must be clear that the readings
obtained are statistically independent from each other.
Then their incidental deviations from their expectation
values are defined by a single variance σ2. All covariances are 0. Therefore the expectation values of the
elements of the covariance matrix YYT are
E(Y YT) = σ2I
Here the matrix I is the identity matrix. This
statistical condition and the application of the pattern
matrix yield an expression for the variance of the
average cycle difference:
This expression is the base to calculate the variance
of the cycle difference. It can be used to determine the
relationship between uncertainties obtained from
different substitution patterns [5], [6], [8]. However, in
the past the same weighting factors were applied. Now
the correct weighting factors will be elaborated [8].
The principle of least variance
In general, best estimates for a variable to be measured
are in compliance with the principle of least variance.
In the case of more than 2 cycles the dimension of
the pattern matrix must be increased accordingly using
the elements – 1/2, 1 and 0.
To include the possibility of different patterns during
a substitution sequence the individual rows of the
pattern matrix can be structured differently. Thus for
example a double substitution cycle can be combined
with a single substitution cycle. In any case using the
pattern matrix establishes the relationship between the
load differences and the individual readings by
ΔL = XPY
On the left side of this equation is the unknown
conventional mass value mB to be determined. The air
densities that can be determined through measurement
of their parameters [1]. Constant parameters are the
material densities ρA and ρB. Further there is the
conventional mass value mA of the reference. Of course,
this equation expresses just the same calibration
formula commonly in use. However, for the next
consideration this mathematical form for the weighing
equations will be rather useful. At the end a solution for
mB is expected from this set of equations.
To find a solution, principally from a set of readings
the average is calculated. The resulting value is a linear
function of the readings. Thus using vector denotation
the average cycle difference can be expressed in form of
The coefficients of the differences are the
components of the vector w. This is the weighting vector
for averaging. The attachment of the T symbolizes that
here the components of the weighting vector are
arranged horizontally. Through transposition a vertical
arrangement can be changed to a horizontal arrangement and vice versa.
In the case of an arithmetic mean the components of
the weighting vector are known to be 1/n, because the
same weighting factor would be applied to every cycle
difference [1]. It will be examined, however, whether the
arithmetic mean is generally applicable to cycle
differences. This study will provide the weighting factors
dependent on the substitution pattern and the number
of cycles.

7
technique
OIML BULLETIN V OLUME XLVII • N UMBER 3 • J ULY 2006
Designing the solution vector
The solution vector cannot be expressed through a
single formula, because it comprises more than one
element and depends on all elements of the pattern
matrix. However, to design the solution vector using
spreadsheet calculation is easy. Proceed as follows [8]:
1 Design the pattern matrix Xp according to the
intended substitution weighing procedure. Check the
number n of cycles.
2 Transpose the pattern matrix and calculate XpXp
T.
Check if the dimension of this matrix is n.
3 Expand XpXp
T by one row and one column.
4 For the additional diagonal element enter 0.
5 For the other additional elements enter 1. Now you
have obtained the normal matrix
6 Invert the normal matrix (Should this not be possible
your pattern contains a logic error).
7 Extract the elements of the last column from the
normal matrix inverse, but omit the last element.
8 Realize that the extracted elements compose the
weighting vector:
9 You may check the normalization. The sum of the
elements must be 1.
Examples
a) Double substitution
All weighting elements are 1/n as expected.
b) Single substitution
The following table shows the results that you
obtain for the weighting factors
For example in the case of uncorrelated observations the
result of the mathematical application of this principle
would be the arithmetic mean of the obtained readings.
Also the application of the least square method is
nothing else than the realization of the principle of least
variance. For this reason the parameters that contribute
to the cycle difference average must be chosen in
compliance with the minimum variance.
As already elaborated the variance of the average
cycle difference depends on the weighting vector. The
mathematical relationship is parabolic. The actual
mathematical task is finding a solution for the weighting
vector w dependent on the pattern matrix Xp so that the
variance of the average cycle difference is at minimum.
A zero vector as a trivial solution, however, is not
applicable. To exclude the trivial solution a further
condition is required. This is elaborated below.
The initial definition of the weighted cycle average
must also comply with the ideal case that all readings do
not vary from their expectation value and that the
resulting average is not different from its expectation
value:
Then the definition of the weighted average is to be
completed by the condition of normalization, which is
wTd = 1.
Here the vector d comprises elements 1 only
(diagonal vector). Thus a linear equation for the
weighting vector has been established. This equation
ensures that the solution from the least variance is
normalized. The mathematical task to find the
minimum of the variance under the condition of
normalization can now be solved.
The method of Lagrange multipliers will be used to
find the solution. The variance of the average cycle
difference is completed by a restraint in the form of
The function F varies with variations of the
weighting vector w and the multiplier λ. In case the
variance of the average cycle difference is at minimum
and the weighting vector complies with the restraint, the
gradient of the function F must be 0:
This is the necessary condition for a minimum of the
variance, also including the restraint. It establishes the
equation for the weighting vector. The solution ensures
a minimum variance of the average cycle difference [8]. Weighting factor w for the cycle differences j = 1, …, 5 in substitution sequences with nc = 2, …, 5 cycles

8
technique
OIML BULLETIN V OLUME XLVII • N UMBER 3 • J ULY 2006
large quantities of objects are to be calibrated, the issue
of best handling is of importance. It appears that single
substitution is better accepted by those involved in
practical calibration work. As a result software has been
compiled based on correctly averaging cycle differences.
After examining the application of single substitution in
a first experimental phase INSCO will now expand its
calibration procedures accordingly.
Up to now the new procedure is used for manually
operated calibrations only. In detail the operations are:
1 The mass comparator is loaded subsequently by the
standard S and the calibration object T according to
the substitution pattern S T S T S …
2 From every weighing after stability of the instrument
a reading is obtained. The weighing value is
transferred to the computer using the print function
of the comparator.
3 Simultaneously the actual values for pressure,
temperature and relative humidity are recorded.
4 For every cycle S T S the cycle difference of the
readings is calculated.
5 For every cycle also the average values of the air
density parameters are calculated.
6 Per cycle the average air density is calculated from the
average values of the air density parameters.
7 The minimum number of cycles to be carried out per
calibration depends on the class of the calibration
object. For class E2 the minimum number of cycles
is 3.
8 Using the correct weighting factors the weighted cycle
differences are calculated.
9 The same weighting factors are used to calculate the
average air density during the complete set of cycles.
10 Finally the conventional mass of the calibrand is
calculated.
For 2 cycles the arithmetic mean applies. Only in
that case there is no difference to the common practice.
Of course, due to symmetry another solution would not
be possible. However, for 3 cycles and more the
arithmetic mean is not applicable.
The examples show the impact of correlations on the
average cycle difference. It is good to realize that using
individual weighting factors for the cycle differences
would not much affect the work load in calibration. In
the case of single substitution it is recommended to just
use the factors listed in the table.
As far as the type A uncertainty is concerned it would
be convenient also to base the calculation on cycle
differences [7]. Then the uncertainty would be derived
directly from the weighted cycle differences. Principally
this method is an approximation, but it is sufficient [8].
For this reason the uncertainty budget of the
conventional mass of the test object would not be
affected much through the use of weighting factors.
The remaining question finally concerns the
buoyancy correction.
Solution for the conventional mass
The correct buoyancy correction results from the
weighing equation. Now the air densities obtained per
cycle can be averaged by applying the weighting factors:
When the weighing equation is multiplied with the
weighting vector one obtains
The average air density now is
So also with regard to the air density, the correct
weighting factors must be applied. Thus the form of the
common weighing equation for conventional mass does
not really change:
Application
The calibration laboratory INSCO Metrology, Miami,
USA bases its calibration procedures on OIML R 111.
During the past years the double substitution pattern
was used.
After the achievement of a solution regarding the
problem of correlated cycle differences INSCO has
started using the single substitution pattern as well. As
Single substitution on a 10 g – mass comparator of d = 0.1 μg

![](../figures/fig-p009-01.png)

9
technique
OIML BULLETIN V OLUME XLVII • N UMBER 3 • J ULY 2006
In the case of double substitution there is no change
to common practice. Single substitution, however,
requires non equal weighting factors dependent on the
total number of cycles and their position in the
substitution sequence. The values are reported in this
paper.
References
[1] International Recommendation OIML R 111-1
Edition 2004 (E): Weights of classes E1, E2, F1, F2,
M1, M1-2, M2, M2-3 and M3
[2] Kochsiek, M.(Hrsg.): Handbuch des Wägens,
Friedr. Vieweg, Braunschweig, 1989
[3] Lira, I.: Evaluation of cycles of comparison
measurements by a least-squares method, Meas.
Sci. Technol. 12 (2001) 1167-1171
[4] Sutton, C.M., Clarkson, M.T.: A general Approach
to Comparisons in the Presence of Drift, Metrologia
1993/94, 30, 487-493
[5] Gläser, M.: Cycles of comparison measurements,
uncertainties and efficiencies, Meas. Sci. Technol.
11 (2000) 20-24
[6] Gläser, M.: Uncertainty and efficiency of correlated
measurement cycles with periodically varying
patterns, Meas. Sci. Technol. 14 (2003) 433-438
[7] Guide to the Expression of Uncertainty in
Measurement, first edition, 1993, corrected and
reprinted 1995, International Organization for
Standardization (Geneva, Switzerland)
[8] Helms, A.: Lösungen zum Problem der Drift bei der
Massebestimmung durch Substitutionswägung,
Universitäts-Bibliothek der TU Braunschweig, 2005
Of course, the procedure for double substitution is
not much different. However, the application to single
substitution compared to double substitution is
advantageous for the following reasons:
a) Every new cycle in a weighing sequence requires just
2 more readings instead of 4. This makes the decision
for the number of cycles to be carried out easier. In
the end fewer weighings will be needed per
calibration.
b) Generally the elimination of drift is based on the
assumption of a linear progress of weighing data per
cycle. As the single substitution procedure is based
on 3 readings per cycle instead of 4 it better fits to
changes of the drift [8].
c) The incidental deviations of the weighing values of
the cycles from linearity define the type A
uncertainty. For this reason in general from single
substitution a smaller uncertainty can be expected.
The advantages of the single substitution pattern
generally are well known. On the other hand because of
the problem of correlated cycles this pattern was not
well accepted. Now, after solving the problem of
correlation, the advantages of single substitution
dominate, so that calibration laboratories may
reconsider their procedures.
Summary
In the case of correlated substitution cycles, particular
weighting factors are to be applied when averaging the
cycle differences.
The calculation of the weighting factors is based on
the pattern matrix that represents the substitution
process.
Author contact details
Dr.-Ing. Dipl.-Phys. Arend Helms
MSE-Systems GmbH
Alte Uslarer Str. 28e
D-37181 Hardegsen
Germany
Tel. +49 5505 509928
Fax +49 5505 509969
consulting@msesystems.de

![](../figures/fig-p010-01.png)
