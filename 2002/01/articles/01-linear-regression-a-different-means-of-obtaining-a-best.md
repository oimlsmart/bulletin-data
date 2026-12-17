---
pubid: OIML Bulletin 2002-01-01
issue: 2002/01
seq: 1
title: LINEAR REGRESSION A different means of obtaining a best fit line
authors:
- JOSÉ BRENES ANDRÉ
lang: en
kind: article
era: digital-pdf
figures:
- file: figures/fig-p001-01.png
  page: 1
  bbox:
  - 1026.0
  - 857.0
  - 1647.0
  - 1343.0
  width_px: 784
  height_px: 612
  extraction_method: embedded_xobject
  pixel_width: 784
  pixel_height: 612
  effective_dpi: 300.05
  source_pixel_width: 784
  source_pixel_height: 612
  source_dpi: 300.05
- file: figures/fig-p002-01.png
  page: 2
  bbox:
  - 238.0
  - 889.0
  - 1006.0
  - 1360.0
  width_px: 963
  height_px: 555
  extraction_method: embedded_xobject
  pixel_width: 963
  pixel_height: 555
  effective_dpi: 300.22
  source_pixel_width: 963
  source_pixel_height: 555
  source_dpi: 300.22
source_pdf: oiml_bulletin_jan_2002.pdf
series_continuation: false
---

OIML BULLETIN V OLUME XLIII • N UMBER 1 • J ANUARY 2002 5
technique
The best fit line is a common tool in metrological analysis,
fundamentally during the calibration process at any level.
It is regularly used by assuming that all the uncertainties
can be loaded onto the independent variable, a practice
that can now be considered as the standard method for its
widespread use. A way to derive the least square fit is
presented, and applied to several special cases. A comparison between the results thus obtained and those
predicted by the ordinary least square are discussed.
Ordinary Least Square (OLS) from a
physical point of view
The Ordinary Least Square (OLS) procedure is usually
presented in a rather mathematical way, whereby the
sum of the squares of the uncertainties of each point
S(m,b) = Σ (y – mx – b)2 is set to a minimum by the right
choice of the slope m and the intercept b of a straight
line, considered as the best fit line, i.e. the appropriate
derivatives are taken and set equal to zero:
If ∆ = (y – mx – b) is considered as a deformation of
a spring of constant unity, it would play the role of a
force acting in an externally fixed predefined direction,
the y direction in this case. Then the two conditions
Σ∆ = 0 and Σ x ∆ = 0 are recognized as the translational
and the rotational conditions for a body to be in equilibrium. Based on these ideas the author has built a
mechanical device that shows these analogies, which act
as an analogue computer.
Derivation of Least Normal Squares (LNS)
This method can also be applied to deduce the best fit
line obtained by the LNS method, and eventually
expanded to deduce the structural line, which includes
the other best fit methods as special cases.
To do that let us start by making the translation
u = x – X and v = y – Y where (X,Y) are the coordinates
of the centroid. Because of the translational equilibrium
condition the best fit line in the (u,v) plane has to pass
through the origin, and hence passes through the
centroid Y = mX + b.
Using Fig. 1 in the special case ϕ + β = π/2 we can
deduce, by simple geometrical arguments, the lever arm
and the torque respectively for each data point (u,v),
which correspond to a rotation. This is the starting point
the author used in the paper Uncertainty of measurements of calibrated equipment to deduce the LNS equation
from other points of view.
The translational equilibrium condition gives, as
expected:
This is another way of saying that the intercept in the
(u,v) plane is the origin. The rotational equilibrium condition gives Σ (u sinϕ – v cosϕ) (v sinϕ + u cosϕ) = 0 in
turn, from which one easily finds:
LINEAR REGRESSION
A different means of
obtaining a best fit line
JOSÉ BRENES ANDRÉ,
Escuela de Fı´sica, University of Costa Rica
Figure 1

![](../figures/fig-p001-01.png)

The inversion property of the LNS can also be
deduced from physical arguments. By definition, we
took the force to be the distance from the data point to
the best fit line. Hence we can define a force along the u
axis Fu and another along the v axis Fv . This is the λ =1
case, which allows the best fit line to be inverted, a
property very useful from the metrological point of view.
Figure 2 shows that the components of both forces
along the perpendicular to the best fit line have to be
equal, and hence (taking note of the directions):
from which m0 m1 = 1.
We now apply the main ideas to the most general
ϕ + β≠π/2 case, for which lo = w + z, v = w sinϕ and
l = u – w cosϕ .
Translational equilibrium requires:
Σ l sinϕ = Σ (u sinϕ – v cosϕ) = 0 as obtained in the
special case of LNS, whereas rotational equilibrium
leads to Σ l
o l sinϕ = 0.
Since this is a general deduction, the equation z = lω
is introduced, where ω is a factor to be defined
afterwards. With the help of this equation one finds:
A little algebraic manipulation leads to:
Aside from having an impressive form, this equation
includes the factor ω which still has to be defined. We
can give it a more “friendly” form by defining:
and re-write equation (1) as:
where tanϕ is the required slope.
At this point it may be interesting to look back at the
OLS case. Let us start with the relationship
tanϕ = Σ v2 / Σ uv = r σy / σx and use it to calculate:
which is a quadratic that needs to be solved for tan ϕ.
Not surprisingly the root with the plus sign reproduces
r σy / σx, but that for the minus sign gives – σx / rσy ,
which is the slope of the best fit if we take the y axis as
having null uncertainty.
Statistics behind equation (4)
Although this is a more friendly looking formula one still
has the problem of how λ (or ω for that matter) relates
to the statistical part of the problem. To overcome this
objection one can, following and using Kendall´s notation and numbering [1], start with:
ξi = xi + δi
ηi = yi + εi (29.12)
yi = αo + α1 xi (29.13)
(a) E(ξ) = µ
(b) E(η) = αo + α1 µ (29.19)
(c) sξ
2 = σδ
2 + σx
2
(d) sη
2 = σε
2 + α1
2 σx
2
(e) α1 σx
2 = sξη
Kendall, using maximum likelihood arguments and
restricting σ2 to be non-negative, obtained the set of six
inequalities (29.20), from which he finds (29.21):
(sη
2 – σε
2 ) = α1 sξη α1 (sξ
2 – σδ
2) = sξη
6 OIML BULLETIN V OLUME XLIII • N UMBER 1 • J ANUARY 2002
technique
Figure 2

![](../figures/fig-p002-01.png)

These correspond to equations (1) and (2) in
Madansky´s [2] paper, who warns the reader that
“neither (1), (2), (3), nor (4) are maximum likelihood
estimates of β”. It is interesting to read that “If σδ
2 is
known then: α1 = sξη / (sξ
2 – σδ
2 )”. Note these are different
values obtained depending if one knows σε
2 or λ. But
how does mathematics know which case is involved?
Dividing the numerator and the denominator of
equation (3) by N, the number of data, one can
associate:
Because α2 – λ ≠ 0 equation (4) can be re-written as:
Several alternatives are possible. For instance if:
one finds the usual definition of λ, for which case equation (4) turns into:
α1
2 sξη + α1(λsξ
2 – sη
2 ) – λ sξη = 0 and α1 σx
2 = sξη
If on the other hand σε
2 = R α1
2 σx
2 and σx
2 = R σx
2 , then
α1 σx
2 (1 + R) = sξη , no definition of λ is possible and
α1
2 = σε
2 / σx
2 , which is equation (4) of Lindley [3],
obtained from maximum likelihood arguments (and
heavily objected to by him).
Several comments can now be made referring to the
way in which the structural equation are deduced here.
First, equation (4) was obtained from physical and geometrical arguments, without imposing any restrictions
on any of the estimators used, avoiding the objection
posed by Kendall (equation 29.8), Lindley [3], and Solari
[4] that “in fact no maximum likelihood solution exists
for this problem” (Robertson [5], page 357). Second,
there is no need to study all the different possibilities
between the estimators, as was to objected by Kendall
(equation 29.17) and by Birch [6]. Third, rather than be
amazed as Birch was for cases (v) and (vi) of his paper
where he writes “It is notable that the formula for α1 is
the same as that for α1 in case (i)”, with this derivation
it is only natural that it has to be so.
Last but not least, the fact that equation (29.27) can
only be obtained from geometrical considerations, that
(29.19) (c) and (d) leads to (29.19) (e) and to an
expression for λ, suggests that the structural line has a
deeper meaning than initially supposed.
Several special cases are reproduced if one uses
geometry to find the value of ω, equation (2) to find the
value of λ, and equation (5) to evaluate σ. Such three
special cases are presented in Table 1.
It is worth noting that Lindley writes: “In many
applications it will be known that the two errors (in x
and y) are about the same order of magnitude. This
might imply that λ lies between k-1 and k for suitable k,
when quite strong results about the posterior distribution of θ can be made by the methods of Section 4”,
which seems to be in the line of ω, which in turn is
related to λ.
Comparison of both methods
The author has applied both methods to several sets of
points, and compared the results predicted by each of
them. Although he grants from the start that the sets
used are very unlikely to appear in any real measurement, the two methods do not have any in-built supposition that prevent us from applying them to such point
distribution.
Four distributions will be studied, composed of the
following points:
Case A (1,1) (–1,1)
Case B (1,–1) (1,1)
Case C (1,1) (–1,1) (–1,–1) (1,–1)
Case D (1,2) (1,–2) (–1,–2) (–1,2)
The distributions are presented in Table 2 showing
the intermediate values necessary to calculate tan 2ϕ,
ϕ of the LNS, as well as the value of the slope m obtained
by the OLS.
OIML BULLETIN V OLUME XLIII • N UMBER 1 • J ANUARY 2002 7
technique
Description ωλ σ Tan ϕ
OLS along y-axis 1/ cosϕ∞ σε
2 = 0 Σ uv /Σ u2
LNS, lines perpendicular Cosϕ 1 σδ
2 = σε
2
OLS along x-axis 0 0 σδ
2 = 0 Σ v2 /Σ uv
Table 1
Case Σu2 Σv2 Σuv ϕ m
A 20 0 0 0
B 02 0 π/2 0/0
C 4 4 0 0/0 0
D 16 4 0 π/2 0
Table 2

It can be seen that for Case A both methods give the
expected null slope of a horizontal line.
Should we deal with a vertical line (Case B) the
ordinary method gives an undefined value, rather than
the expected ∞, obtained by the LNS.
For the four corners of a square (Case C) the
ordinary method gives a null slope, not recognizing the
symmetry of the distribution, put in evidence by the
LNS result of 0 / 0.
If the square is deformed to a rectangle with its
larger side on the horizontal (not shown), both methods
give a null slope, as expected. But if its larger side is
vertical (Case D) this difference is not accounted for by
the ordinary method (m = 0 again) as it is by the LNS
(ϕ = π/2).
Conclusion and proposal
Due to the fact that the structural equation seems to give
more reasonable results than the OLS method commonly
used, the author would like to propose that the LNS
method be considered as an alternative method to carry
out line fitting. To further support this claim, he would
like to draw attention to the odd situation that occurs
when the OLS is used: mainly, that two different results
for the slope are obtained when the OLS method is used
(see for example [7]), which can be avoided if the LNS
method is used from the start, for it intrinsically allows
for inversion.
Although there exists some contradiction between
studies done by Lakshminarayanan and Gunst [8] who
suggest that some 200r data points are required to
obtain slope values within 1 % (r = number of times
every point is replicated), and Robertson [5] who writes
“We see from these results that for sensible parameter
values n does not need to be large to make the first-order
approximations good enough for practical purposes”,
the fact is that today it is very common to take the data
points digitally with the help of a given (and probably
not very expensive) interface with a PC. Hence the
number of data points may not now be a problem even
in small laboratories in developing countries. K
References
[1] Kendall, M.G. and Stuart,A. The advanced theory
of Statistics, 2, Chap 29, London: Griffin.
[2] Mandansky, A. The fitting of straight lines when
both variables are subject to error, Am. Statis. Ass.
J. 54 (1959) 173–205
[3] Lindley, D.V. and El-Syyad, G.M. The Bayesian
estimation of a linear functional relationship, J.
Roy. Statis.Soc 30 (1968) 190–202
[4] Solari, M. The Maximum likelihood solution of the
problem of estimating a linear functional
relationship, J. Roy Statis. Soc 31 (1969) 372–375.
[5] Robertson, C. Large-sample theory for the linear
structural relation, Biometrika (1974), 61, 2, pp.
353–359
[6] Birch, M.W. A note on the maximum likelihood
estimation of a linear structural relationship, Am.
Statis.Ass. J. 59, (1964) 1175–1178
[7] Berkson, J. Are there two regressions?, J. Am.
Statis. Ass. 45 (1950) 164–180.
[8] Lakshminarayanan, M and Gunst, R. Estimation
of parameters in linear structural relationships:
Sensitivity to the choice of the ratio of error
variances, Biometrika (1984) 71, 3, pp. 569–573
The author may be contacted by e-mail:
jbrenes@cariari.ucr.ac.cr
8 OIML BULLETIN V OLUME XLIII • N UMBER 1 • J ANUARY 2002
technique
