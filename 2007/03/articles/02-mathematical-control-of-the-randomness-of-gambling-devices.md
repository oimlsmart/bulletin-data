---
pubid: OIML Bulletin 2007-03-02
issue: 2007/03
seq: 2
title: Mathematical control of the randomness of gambling devices II
authors:
- ErnoGati
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 14
pdf_pages:
  from: 6
  to: 15
figures:
- file: figures/fig-p015-01.png
  page: 15
  bbox:
  - 863.0
  - 1727.0
  - 1197.0
  - 2151.0
  width_px: 278
  height_px: 353
source_pdf: oiml_bulletin_jul_2007.pdf
series_continuation: false
---

Abstract
Three topics are discussed in this paper.
In order to determine the precision of the χ2 test, the
changes caused in the expectation and in the standard
deviation of the random variable:
are examined by substituting the supposed, expected or
prescribed probabilities qj in place of the real, true
probabilities pj into the above formula.
For specific “gambling” purposes, in order to exclude
unnaturally small deviations it is suggested to use the χ2
criteria in the form instead of the
classical criteria .
In the October 1999 OIML Bulletin the author
published a paper entitled “Mathematical control of the
randomness of gambling devices” [1]. This study is
expanded in the present paper. In [1] the method of modulated differences was suggested for testing the randomness
of roulette-type gambling games. In this paper an
appropriate test is adapted for lottery-type games as well.
1 Accuracy of the χ2 test
In order to control the randomness of gambling devices
the 3σ test and the χ2 test are most often used. The latter
serves as a basis for almost all hypothesis tests on
probability distributions, including certain normality
tests. In the case of gambling games, the following are
examined:
• whether the supposed probabilities of given events
can be equal to the real probabilities of the events, and
• in the case of roulette wheels, for instance, whether
the chances of spinning any number are the same (i.e.
whether the hypothesis on uniform distribution is
true).
As a reminder the so called χ2 theorem is cited which
forms the basis of the χ2 tests.
If the random events A1, A2,…, Aj
,…, Av with
probabilities p1, p2,…, pj
,…, pv mutually exclude each
other and constitute a complete system of events, i.e. if
, then the distribution of the random variable:
(1)
formed from the frequencies k1, k2,…, kj
,…, kv, extends
to an χ2 distribution with r = v – 1 degree of freedom if
N →∞. Here the frequencies kj show how many times
the events Aj occurred during N independent
experiments. In proving this theorem, use is made of the
fact that the common distribution of the frequencies kj
is a ν-variable Bernoulli distribution.
Since the expectation of the random variable Y
following an χ2 distribution with r degree of freedom is:
and its variance is:
the standard deviation of the above random variable χ2
extends to the finite constant , independent of
N and of the probabilities pj
, while its expectation equals
exactly ν – 1.
In the case of roulette wheels with a single zero
(ν = 37) the expectation of the above random variable χ2
equals 36 and its standard deviation extends to ,
despite the fact that in the definition of the
variable and during its practical calculation the number
of experiments N is used, which can be arbitrarily large.
The random variable in equation (1) is a theoretical
construction in the sense that in the formula the true,
real-life probabilities pj occur. When the theorem is used
in practice the existing (but not exactly known)
probabilities are substituted by the supposed, expected
or prescribed ones. When the formula is not used with
the real probabilities the above theorem can no longer
be used.
Below we will examine how the characteristics of the
random variable χ2 change when the true probabilities pj
are substituted into equation (1) by the supposed
probabilities qj
, which are not necessarily equal to true
probabilities, while the values of the true probabilities
remain pj
.
(1*)
GAMING
Mathematical control
of the randomness
of gambling devices II
GÁTI ERNO´´
Head of Section, Szerencsejáték ZRt,
(National Lottery), Budapest
5
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007

6
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
(3)
where:
and
The quantity in equation (3), determining the
highest power of N, equals zero only when each quotient
pj / qj is equal, i.e. when pj = qj for all j, otherwise
is always positive. The only point worth
bearing in mind in equation (3) is that σ(χ2) is
proportional to , and is larger when the differences
pj – qj are also large.
So the random variable χ2 of finite expectation and
of finite standard deviation in the case of the true
hypothesis becomes of infinite (proportionally to N)
expectation and of infinite (proportionally to )
standard deviation, if the hypothesis is not true and the
number N of experiments extends to infinity.
Table 1 relates to single zero roulette wheels used in
Hungary, and illustrates the foregoing. The Table is
compiled considering the following suppositions and
conditions:
• Every supposed probability qj is equal:
. In the case of roulette
wheels this supposition is quite logical; the test is even
performed in order to check whether this condition is
fulfilled.
• It is supposed in this simple model that out of the 37
real probabilities pj :
18 values pj equal – ε,
where: , and
If for the simple numbers x1, x2,…, xj
,…, xv (which do
not necessarily represent the possible values of a real
random variable) we use the usual symbolism related to
the expectation and variance of a real random variable,
i.e. if we introduce the following notations:
and
then for the expectation of the random variable χ2
according to (1*):
(2)
can be given, where:
and
Equation (2) returns the value v – 1 only in the case
when each supposed qj exactly equals the real
probability pj
, i.e. when the hypothesis on the
probability distribution is true. In this case the quantity
occurring in the above formula evidently
equals zero, while the value of the quantity is:
Otherwise the quantity is always positive, so
the expectation of the random variable χ2 according to
(1*) reaches infinity in the case of N →∞ instead of
being equal to the finite constant v – 1. It can also be
deduced from equation (2) that this “reaching infinity”
occurs faster when the number N of experiments is high
and the differences pj – qj are large. For the sake of
completeness the variance of the random variable χ2
according to (1*) is also given:

7
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
2 “Confidence interval” for the random
variable χ2
Considering that the random variable χ2 according to
(1*) is “small” with a high probability if the hypothesis
is true and is “large” if not, the test is usually performed
by calculating an upper limit χ2
crit on the basis of the
theorem above, from the condition P = Fv-1(χ2
crit) using
the χ2 distribution with r = v – 1 degree of freedom. The
value of χ2, determined experimentally, must be less
than χ2
crit, with a (high, prescribed) probability P if the
hypothesis is true, i.e. the hypothesis will be retained
when the condition
(4)
is fulfilled, and rejected otherwise.
Considering that the natural lower limit of χ2 equals
zero, the use of the above procedure is similar to when
a measurement result is given by a confidence interval
[0, χ2
crit] of a confidence level P.
Despite the doubtless analogy there are two conspicuous
differences between the confidence intervals usual in
metrology and the above intervals [0, χ2
crit]:
• Giving a measurement result in the form of a
confidence interval is indeed the estimate of the true
value, while the interval [0, χ2
crit] is a prognosis of the
future value of a random variable: χ2 will fall into this
interval with the prescribed probability P, if the
hypothesis is true;
• The metrological confidence interval is created
around the measurement result (symmetrically or
sometimes asymmetrically), the interval [0, χ2
crit] is the
choice from the infinite possible intervals belonging
to the given P, whose lower limit equals zero. Perhaps
there is no example of such a practice in metrology.
Why is the interval [0, χ2
crit] still used in statistics?
Because the upper limit of all the other possible
intervals belonging to the given P is greater than χ2
crit,
and to obtain a clear decision it is evidently necessary
18 values pj equal + ε, and the remaining
one value pj equals exactly.
By this supposition the condition is
fulfilled.
This probability distribution is not a real-life one, but
is very simple and is suited to demonstrating the
effect of the deviations.
• The value of ε changes from 0.001 to 0.006 uniformly,
in steps of 0.001.
• The number of experiments N changes from 10 to
100 000 exponentially.
• The table contains data rounded to the nearest integer.
The columns headed μ give the expectations 〈χ2〉
according to equation (2), and the columns headed σ
give the theoretical standard deviations σ〈χ2〉 calculated
on the basis of equation (3) as a function of the number
of experiments N and of the deviation ε.
In Table 1 the pairs μ, σ are marked by * for which
μ –2σ &lt; 36 ≤μ – σ, by ** for which μ –3σ &lt; 36 ≤μ – 2σ
and by *** for which the inequality μ –3σ≥ 36 is true.
In the latter case the number N of experiments and the
value of ε characterizing the deviation from reality are
big enough for the density functions of χ2 according to
(1) and of χ2 according to (1*) to be separated clearly
enough, so the test will result in a rejection with a high
probability.
The foregoing proves exactly that the χ2 test is indeed
suitable for checking the hypothesis on probability
distributions and is clear-cut when the number of
experiments N is large enough.
For a fixed number N of experiments the hypothesis
can definitely be rejected when the difference between
the hypothesis and reality is large; to ascertain the
smaller deviations (see the first column in Table 1, for
example), sometimes a huge number of experiments N is
necessary.
Table 1 Expectation and standard deviation of the random variable χ2 as a function of the number of experiments N and of the deviation ε
ε 0.001 0.002 0.003 0.004 0.005 0.006
N μσμσμσμσμσμσ
10 6 8 36 8 36 8 36 8 36 8 36 8
100 36 8 37 9 37 9 38 9 39 9 41 10
1000 37 9 41 10 48 11* 57 13* 69 14** 84 16***
10000 49 11* 89 17*** 156 23*** 249 30*** 369 37*** 515 44***
100000 169 25*** 569 47*** 1235 69*** 2167 92*** 3366 114*** 4831 135***

8
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
In the actual case from here
and
(6)
can be given for the lower and upper limits of the
“confidence interval” of minimal length in function of
the width W of the interval. Now the width W of the
interval can be determined from the condition:
(7)
where:
is the distribution function of the χ2 distribution with r
degree of freedom, and the Γ function is defined as:
Applying the lower limit A and the upper limit A+W,
determined on the basis of the relationships (7) and (6),
the criteria of acceptance (4) can implicitly be modified
as follows: the hypothesis will be retained if for the
quantity χ2, determined experimentally, the condition:
(8)
is true, otherwise the hypothesis will be rejected.
If the degree of freedom is large enough, about the
interval [A, A + W] of minimal width, having a
“confidence level” P, the following can be stated:
• A &gt;&gt; 0, i.e. the lower limit of the interval is much
larger than zero. This fact is not unexpected at all,
since the density function f
r
(x) of the χ2 distribution is
negligibly small at values x close to zero. At the 90/5
lottery, for example, where v = 90 and the degree of
freedom r = 89, the density function f
89(x) “behaves”
like the function , so the area under
the density function is negligibly small on the interval
[0, A]; the random occurrence of too small values χ2
is a very improbable event!
• The width W is much less than χ2
crit, consequently the
interval [A, A + W] is much shorter than the interval
[0, χ2
crit]. This fact is a straight consequence of
minimizing.
• The upper limit A+W is only “just” bigger than χ2
crit, so
the use of criteria (8) instead of criteria (4) does not
considerably decrease the “resolution” of the χ2 test!
for the upper limit to be small. However, the issue
(which is unusual in statistics but logical in metrology)
should be raised of how the interval will be changed, if
the condition lower limit = 0 were to be replaced by the
condition: for the interval belonging to the given P to
have a minimal width. To answer this question a simple
theorem (not found in any literature) related to the
intervals of minimal width will be proved. The general
theorem is valid not only in the concrete situation:
• Let Y be a continuous random variable having the
distribution function ΦY(x) and the density function
ϕY(x) with a single maximum, where of course:
. It follows from the definition
of the distribution functions that the equation
P = ΦY(A + W) – ΦY(A) is true for the confidence interval
having a lower limit A, a width W (consequently an
upper limit A+W) and a confidence level P. For the
arbitrary but fixed P and ΦY the above formula can be
considered as being an implicit function giving the
dependence of the width W of the lower limit A.
Let us derive both sides of the above equation
according to A.
The width W, as a function of the lower limit A, can only
be minimal if the relationship is fulfilled. So in the
general case as the condition of the confidence interval
having a minimal width we obtain:
ϕY(A) = ϕY(A + W) (5)
The above relationship can be illustrated as follows.
Let the curve of the density function ϕY(x) be sectioned
by a parallel in line with the X-axis. The intersections of
the curve and the straight line determine the two limits
of a confidence interval of minimal width.
In the case of density functions having a single
maximum, such as the normal or the χ2 distributions,
for instance, equation (5) evidently gives the necessary
and sufficient condition of the confidence interval with
a minimal length.
Let us apply (5) for the density function:
of the χ2 distribution with r degree of freedom:
dW––– dA

9
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
• for the probability of acceptance P = 0.9545 (according
to 2σ) and P = 0.9973 (according to 3σ), necessary for
giving the criteria ,
• the lower limit A of the interval,
• the width W of the interval,
• the upper limit A+W of the interval, and
• the threshold value χ2
crit, necessary for the use of the
criteria .
It is important to note that in the case of draw games
used in Hungary (perhaps the only exception is the game
“Joker”, where the value of ν only equals 10) the degrees
of freedom can be considered as being large enough for
the above statements to be valid, which is also proved by
Tables 2 and 3 in which the following data are given:
• the denomination of the draw game,
• the number ν of the numbers participating in the
draw,
• the degree of freedom r = ν – 2 or r = ν – 1 (see sections
3.2 and 3.6),
Table 2 The parameters of acceptance for different draw games, determined from the conditions
or
P = 0.9545 (2σ) ν r A W χ2
crit A+W
Joker (10/6) 10 9 1.84 15.83 17.21 17.67
Putto (20/8 + 4/1) 20 18 7.11 23.19 29.24 30.30
19 7.78 23.87 30.52 31.64
Scandinavian lottery (35/7) 35 33 17.74 31.89 47.87 49.63
34 18.49 32.39 49.08 50.88
Roulette 37 36 20.00 33.37 51.48 53.37
45/6 lottery 45 43 25.40 36.57 59.82 61.97
44 26.18 37.00 61.01 63.18
Luxor 75 73 49.71 47.93 94.60 97.64
74 50.55 48.26 95.73 98.81
Keno (80/20) 80 78 53.89 49.57 100.28 103.46
79 54.73 49.89 101.42 104.62
90/5 lottery 90 88 62.33 52.70 111.60 115.02
89 63.17 53.00 112.73 116.17
Table 3 The parameters of acceptance for different draw games, determined from the conditions
or
P = 0.9973 (3σ) ν r A W χ2
crit A+W
Joker (10/6) 10 9 0.75 24.68 25.26 25.43
Putto (20/8 + 4/1) 20 18 4.35 35.39 39.17 39.74
19 4.85 36.39 40.63 41.24
Scandinavian lottery (35/7) 35 33 12.89 48.27 60.10 61.16
34 13.52 49.01 61.44 62.53
Roulette 37 36 14.79 50.46 64.10 65.25
45/6 lottery 45 43 19.41 55.22 73.30 74.63
44 20.08 55.87 74.60 75.95
Luxor 75 73 40.92 72.17 111.12 113.10
74 41.68 72.67 112.35 114.35
Keno (80/20) 80 78 44.70 74.62 117.25 119.32
79 45.46 75.11 118.47 120.56
90/5 lottery 90 88 52.36 79.30 129.41 131.66
89 53.13 79.75 130.62 132.89

10
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
suggested to test not only the uniformity of distribution
of the numbers spun but also the randomness of the
sequence of the numbers spun. The following possible
test method was suggested:
• On the basis of the list of numbers available to be
spun xi (i = 1,2,…,N; xi = 0,1,2,…,36) in sequential
order, let us take the differences of the mth neighbors
(m = 1,2,…):
(i = 1,2,…,N – m)
(The upper index m refers to the mth neighbors, and
the quantity yi
(m) was signed by yi,m in [1]).
• Considering that the above differences can be a
negative number or zero, let us form the following
non-negative so-called modulated differences zi
(m):
(The quantity zi
(m) was signed by zi,m in [1]).
• In the case of a roulette wheel the modulated
differences zi
(m) can take values from 0 to 36, the same
as the original data xi
, and among the values zi
(m) all 37
numbers have to occur almost the same number of
times if the roulette wheel operates randomly (i.e.
fairly) so the 3σ and/or the χ2 test also have to be
performed on the modulated differences zi
(m), using
the value N–m instead of N.
In reference [1] the author wrote:
“Because in the case of lottery-type games the
order in which the numbers are drawn is not of
any significance, here it is not reasonable to
perform the χ2 test on the modulated differences
too. The sequence of the results of lottery draws
has not been recorded statistically for several
decades; the numbers drawn are reported only in
increasing order.”
This former opinion has to be reconsidered.
In Hungary the game of bingo used to be authorized
(but was prohibited in 1998). Bingo is evidently a
lottery-type game, since the balls drawn are not returned
to the pot during one drawing process. The number of
balls drawn changes from game to game, since the game
continues until the first player shouts “BINGO!”. It is
important to note that to win, at least two conditions
have to be fulfilled. Firstly the player must indeed have
a winning coupon, and secondly it is also necessary for
the player to actually notice in time that he won,
otherwise the draw will continue until the first person
shouts “BINGO!”. Similarly to roulette, also in bingo the
players are present during the draws. From the above
bingo game rule it follows that the players would have
if yi
(m) ≥ 0
if yi
(m) &lt; 0
What advantages can the interval [A, A + W] of minimal
width have compared to the interval [0, χ2
crit], which is
moreover more “elegant” due to its shortness?
The fact that the use of the criteria
excludes the values of χ2 that are too small! The values
of χ2 according to (1*) can only be very small when the
scatter of the frequencies kj around their expectation is
too small, which is worthy of note considering that
gambling devices are concerned. Nature cannot
spontaneously produce such phenomena. A random
quantity must fluctuate, within limits, of course. The
absence of the expected scatter should be rejected but
conversely too large a scatter should also be rejected: for
example, let us suppose that N = 3700 exactly. In this
case the expectation of each frequency kj equals
3700/37 = 100. The game is acceptable if each kj takes a
value between 70 and 130 (3σ). If one or more frequency
kj is less than 70 or bigger than 130 the game cannot be
accepted since the scatter is too wide, i.e. the deviation
is significantly greater than the expectation. It is not
acceptable either if each frequency kj equals exactly 100
or falls, for instance, between 99 and 101 only.
In reference [1] the extreme example of the roulette
wheel was introduced, which would spin the numbers in
increasing order, so that each number is one higher than
the previous and the number 36 is followed by the
number zero (for example: 35, 36, 0, 1, …). For such a
roulette wheel the frequencies kj of all the ν = 37
numbers would be very close to their common expected
value (in the case of a number N of
experiments divisible by 37, they would equal it exactly),
consequently the value of χ2 would be very close to zero
(or would equal zero exactly). Checking the original data
of this unacceptable roulette wheel either by the 3σ or
by the usual χ2 test, the decision would be acceptance,
despite the fact that the actual “operation” of the
roulette wheel is extremely predictable and not
random at all. Because in this case χ2 would be smaller
then A, the χ2 test using the suggested criteria
instead of the criteria
would evidently result in a rejection!
3 Testing the randomness of the sequence
of numbers drawn for lottery-type games
The game of roulette is played in the presence of the
players, who would be in a privileged position if they
could identify any form of regular pattern in the
sequence of the numbers spun. This is why in [1] it was

11
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
• On the basis of the list available for the tests
containing the original data xi,l, let us take the
differences yi,l
(m) of the mth neighbors belonging to the
same draw:
Here: m = 1,2,…,mmax, i = 1,2,…,N and l = 1,2,…,n–m.
• Considering that the above differences can be
negative, but that the zero cannot occur among them,
let us constitute from them the following positive
modulated differences zi,l
(m):
• The modulated differences zi,l
(m), which are termed
derived data in order to distinguish them from the
original data, can take values 1 to ν – 1, and among
them the ν – 1 possible different numbers have to
occur almost as many times. So the 3σ and the χ2 test
have to be performed on the modulated differences
zi,l
(m) as well.
• The first step of both tests is the determination of the
frequencies kj
(m), where the frequency kj
(m) shows how
many times the number j (j = 1,2,…,ν – 1) occurred
among the modulated differences zi,l
(m).
At roulette-type games the evaluation of both the
original and derived data is performed in the same way
using either the 3σ or χ2 test, because both the original
and derived data are of roulette-type (“with return”). At
lottery-type games the original data and the derived data
have to be evaluated in a significantly different way,
because the original data, of course, are of lottery-type
(“without return”) but the derived data are of roulettetype. Therefore hereinafter the tests suggested for the
case of lottery-type games will be reviewed, and hence
both the original and derived data can be evaluated. For
the sake of better transparency certain parts will be
repeated.
At lottery-type games during one draw out of the
numbers 1 to ν, n different numbers are drawn with the
same required probability, and for the evaluation the
results of N drawing processes are available. These
notations will be used consistently.
3.1 Evaluating the original data for lottery-type
games
• For the evaluation the list is available containing the
original data xi,l, where xi,l = 1,2,…,ν ; i = 1,2,…,N and
l = 1,2,…,n. The number of the data in the list equals
Nn.
if yi,l
(m) &gt; 0
if yi,l
(m) &lt; 0
an advantage if they were able to find any regularity in
the sequence of the numbers drawn.
In the case of computer programs, drawing game
prizes or winning numbers, the possibility of failure of
the random generator or bad programming can arise.
So there are draw-based, lottery-type games where it
can be reasonable to test the randomness of the
sequence of numbers drawn within one drawing
process.
For the case of draws with “balls and pot” the quite
logical requirement of randomness means that each ball
still in the pot could be drawn with the same probability
independently of the numbers already drawn. The above
requirement can be generalized for all lottery-type
games, and evidently does not depend on the concrete
realization of the game.
Before the method “with modulated differences”
(calculated for testing the randomness of roulette-type
“with return” games) can be adapted to lottery-type
“without return” games, the differences between both
types of game have to be taken into account:
• According to present practice for lottery-type games,
the draw is performed out of the numbers 1,2,…,ν, so
the number 0 cannot occur among the numbers
drawn.
• At lottery-type games more than one number is always
drawn during one game, but in roulette, only one
number is ever spun at one time. (This statement is
not valid for all roulette-type games: at the Joker
game, which is evidently of the roulette-type, n = 6
numbers are drawn out of ν = 10, “with return”).
• At lottery-type games all the numbers drawn on one
occasion are different, so when choosing any two of
them the difference between them cannot be zero.
• At roulette-type games the list containing the original
data provided by the client for the tests consists of the
numbers xi
, which can be arranged into a column,
while the list of the original data of lottery-type games
is a matrix, consisting of the numbers drawn xi,l,
where xi,l signifies the l
th number drawn (l
th in time,
and not l
th in line arranged in increasing order!)
during the i
th draw. Here xi,l = 1,2,…,ν; i = 1,2,…,N and
l = 1,2,…,n. In bingo and Luxor the number of
numbers drawn “without return” is not constant, but
there exists a theoretical limit, so that bingo or Luxor
cannot be achieved if the number of numbers drawn
is less than this theoretical limit. In these cases it is
practical to choose this theoretical limit as a value n,
and the lists have to be truncated, for instance so that
the first n numbers of every line are kept and the
remaining numbers are discarded.
For lottery-type games, in order to test the
randomness of the sequence of the numbers drawn in
one game, the following procedure is suggested:

12
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
Fν–1(x) is the distribution function of the χ2 distribution
with r = ν – 1 degree of freedom.
This statement does not follow on from the χ2
theorem, cited above, since the set of the frequencies kj
does not follow a multivariable Bernoulli distribution,
though each frequency kj
, in itself, is of a simple
Bernoulli distribution.
So the procedure of evaluation is:
• Let us determine the value of χ2 on the basis of
equation (9).
• For an arbitrary probability P of acceptance (whose
suggested value equals P = 0.9973, belonging to 3σ, in
order to synchronize this test with the 3σ test), on the
basis of the relationship , let us
determine the threshold value χ2
crit.
• On the basis of the evaluation of the original data, the
operation of the device can be considered as being
random at “confidence level” P, all the numbers
drawn can be considered as being of the same
probability, the device under control can be accepted,
if the condition
is fulfilled. (If the Reader accepts the suggestion
explained in section 2, he or she can also choose the
criteria as well as or instead of the
criteria above).
3.4 Evaluating the derived data for lottery-type
games
• For the evaluation the list containing the modulated
differences zi,l
(m) is available, derived from the mth
neighbors drawn during one game, by the method
shown above, where zi,l
(m) = 1,2,…,ν – 1; i = 1,2,…,N and
l = 1,2,…,n – m.
• A separate list belongs to each value m, and the
evaluation has to be performed for each m separately.
• The possible values of m are m = 1,2,…,mmax.
• The maximal value mmax of m can be chosen
arbitrarily, depending on the farthest neighbors whose
differences it is necessary to examine. The
relationship mmax ≤ n – 1 evidently gives an upper
limit; in the case of n objects located in one line, the
“distance” (even of the farthest neighbors) cannot be
larger than n – 1.
• The list belonging to a given m contains N lines and
n–m numbers in every line. Consequently the total
number of the data in the list equals N (n–m).
• The frequency kj shows how many times the number j
occurred among the original data xi,l. Here: j =
1,2,…,ν.
• Since in the case of lottery-type games any number j
can be drawn at most once during one game, it is true
that kj = 0,1,2,…,N (i.e. any number can occur at most
N times in the list containing the result of N
drawings), and .
• For one drawing act the required probability po of
drawing any number j is po =,
since on one occasion n different numbers are drawn
out of ν. (The index o refers to the original data).
3.2 Evaluating the original data by the 3σ test for
lottery-type games
Each frequency kj
, in itself, is of Bernoulli distribution,
with the expectation:
and with the standard
deviation:
On the basis of the evaluation of the original data the
device under control can be accepted, and the draw of
all ν numbers can be considered as being of the same
probability, if for all frequencies kj the conditions:
are fulfilled.
3.3 Evaluating the original data by the χ2 test for
lottery-type games
In paper [1] it was proved that for lottery-type games the
random variable:
(9)
consisting of the above frequencies kj
, follows an χ2
distribution with r = ν – 1 degree of freedom in the case
of N →∞, that is:
, if N →∞,
where: is the distribution function of the
random variable χ2
o, and
n
–––
ν

13
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
3.6 Evaluating the derived data by the χ2 test for
lottery-type games
The random variable:
(10)
consisting of the frequencies kj
(m) follows an χ2
distribution with r = ν – 2 (!) degree of freedom in the
case of N →∞, i.e.:
, if N →∞
where: is the distribution function of the
random variable χ2
d, and
is the distribution function of the χ2
distribution with r = ν – 2 degree of freedom.
This statement is a direct consequence of the χ2 theorem
cited above.
Because of the conditions for the original
data, and for the derived data, the
degree of freedom is one less than the number of the
possible values of j. When the draw is performed out of
the numbers 1,2,…,ν, i.e. when the number of possible
values equals ν, the degree of freedom equals: r = ν – 1.
Among the derived data only the numbers 1,2,…,ν –1
can occur, so the degree of freedom equals: r = ν – 2.
The evaluation procedure is:
• On the basis of equation (10) let us determine the
value of χ2
d.
• For an arbitrarily chosen probability P of acceptance,
(it is useful to choose the same value as in the case of
the original data, in order to ensure uniform
handling), on the basis of the relationship
let us determine the threshold
value χ2
crit of the acceptance.
• On the basis of the evaluation of mth modulated
differences the sequence of the numbers drawn by the
given device can be considered as being random at a
“confidence” level P, and the device is acceptable, if
the condition
is fulfilled.
• The frequency kj
(m) shows how many times the
number j occurred among the derived data zi,l
(m). Here
j = 1,2,…,ν – 1, because between the numbers
1,2,…,ν the largest possible (modulated) difference
equals ν – 1.
• The number j can occur several times in the lines of
the list containing the modulated differences zi,l
(m), in
contrast to the list containing the original data! It is
possible for a line to contain the same numbers only,
and it cannot be excluded either, at least in principle,
for the whole matrix to consist of the same numbers j.
(If the lottery numbers of a week were 5, 12, 19, 26, 33,
drawn in this order exactly, the number 7 would occur
only in the line of the list containing the differences of
the adjacent numbers, while in the list of second
neighbors the number 14 would occur only).
Consequently for the frequencies kj
(m) the relationships
kj
(m) = 0,1,2,…,N(n–m) and are
valid.
• In the case of a device drawing randomly, all the
probabilities pj must be the same:
where pj signifies the probability of the event that for
an element chosen randomly in the matrix zi,l
(m), to be
equal to the number j. (The index d refers to derived
data).
3.5 Evaluating the derived data by the 3σ test for
lottery-type games
In the case of a device drawing randomly, the set of
frequencies kj
(m), determined on the basis of matrices
zi,l
(m), follows a (ν – 1)-variable Bernoulli distribution,
where the expectation of all frequencies is:
and their
common standard deviation is:
On the basis of evaluating the mth modulated
differences, the sequence of the numbers drawn by the
device can be considered as being random, and the
device can be accepted, if for all frequencies kj
(m) (j =
1,2,…,ν – 1) the conditions:
are fulfilled.

14
technique
OIML BULLETIN V OLUME XLVIII • N UMBER 3 • J ULY 2007
contribute during certain draws or presentation of the
draw lists, it may be practical to exclude the too
“regular” lists at which the fluctuations are too small.
Therefore instead of or as well as the above criteria, the
criteria is suggested, which is based
on the interval of minimal width. If the degrees of
freedom are big enough, the latter criteria excludes the
too small values of χ2 so that the sharpness of the test
does not decrease to a significant extent.
In the case of certain lottery-type (“without return”)
games it also may be reasonable to check whether the
sequence of the numbers drawn can be considered as
being random. The simple, demonstrative method,
previously elaborated for roulette-type games, was
adapted for lottery-type games as well. The original data
of the lottery-type games are, of course, of lottery-type
while the derived data are of roulette-type, so the
original data and the derived data have to be evaluated
in a different way. In this paper the 3σ and the χ2 tests
were introduced for both the original and the derived
data of lottery-type games.
Reference
[1] Gáti Erno´´: Mathematical control of the randomness
of gambling devices, OIML Bulletin, October 1999.
4 Summary
All three topics discussed in this paper belong to the
field of mathematical statistics. The three problems are
inter-connected by the use of the χ2 distribution and by
examining their applicability focusing on gambling
games.
It was examined how the expectation and the standard
deviation of the random variable
change, if the supposed, expected or prescribed
probabilities qj
, different from the probabilities pj
, are
substituted into the formula instead of the real
probabilities pj
. By means of a simple model, elaborated
in this case for roulette wheels, the well-known fact was
demonstrated and also proved in an exact way, that for
a fixed number N of experiments the χ2 test results in a
rejection with a high probability, when the differences
between the supposed and the real probabilities are
large. If these differences are relatively small, the
number N of experiments must be large.
To check the hypothesis on a given probability
distribution the χ2 test is usually used so that it is
examined whether the inequality is fulfilled
between the quantities χ2 determined experimentally,
and χ2
crit calculated theoretically. Considering the
idiosyncrasies of gambling games, i.e. that persons

![](../figures/fig-p015-01.png)
