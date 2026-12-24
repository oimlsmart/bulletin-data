---
pubid: OIML Bulletin 1998-04-03
issue: 1998/04
seq: 3
title: Expression of uncertainty in measurements made by calibrated equipment - G.K.N.S.
  Subasinghe
authors: []
lang: en
section: evolutions
kind: article
era: image
pages:
  from: 18
  to: 23
figures: []
source_pdf: oiml-bulletin-oct-1998.pdf
series_continuation: false
---

view, Natl. Bur. Stand. (US) Special Publication
667 (1984)

Level Language for Graphics, Non-linear Fitting,
Data Analysis, and Mathematics, Computer
Graphics 15, 199-213 (1982)

for Graphics, FORTRAN Function Evaluation,
and Linear/Non-linear Fitting, Proceedings of the
Statistical Computing Section of the American
Statistical Association (1977).

technique
About the authors
Thomas W. Bartel is a physicist in the Force Group of the
NIST Manufacturing Engineering Laboratory. Simone L.
Yaniv is the leader of the Force Group and deputy chief of
the Automated Production Technology Division in the
NIST Manufacturing Engineering Laboratory. The
National Institute of Standards and Technology is an
agency of the Technology Administration, US Department
of Commerce.

OIML sButtetin VoLUME XXXIX +» NUMBER 4 + OCTOBER 1998 17

technique
UNCERTAINTY

° ° °
Expression of uncertainty in me

° °

made by calibrated equipment
DR. G.K.N.S. SUBASINGHE , University of Technology, Las
1 Introduction
The revised Guide to the Expression of Uncertainty in
Measurement [1] has been increasingly applied in many
fields of measurement; a common application that
requires attention is the calibration of equipment. It has
been made clear that no measurement is of any worth
unless it is accompanied by a statement of the degree of
its uncertainty. The general procedures for calculating
and reporting the uncertainty of measurement have
been adequately described in the above Guide.

However, in addition to the uncertainties that arise
through direct measurement errors, uncertainties may
also arise through the calibration of the equipment
which is used in the measurement. The method of
estimating the uncertainties arising from the scatter of
data in calibration plots is not clear to most users.

This paper therefore attempts to highlight some
important aspects of calibration plots and the calcula-
tion of uncertainties arising from them.

2 Equipment calibration

It is known that over time and after prolonged use, the

degree of calibration of equipment progressively dimin-

ishes, thus requiring periodic re-calibration. Generally,

this is done by recording the performance of the equip-

ment and comparing it with the performance of a more

reliable piece of equipment under similar operating

*“ DrGKNS. Subasinghe is Senior Lecturer in Mineral Process
Engineering, PNG University of Technology, Lae, Papua New
Guinea and Chairman, Units - Standards and Calibration
Committee (USCC) of the PNG National Institute of Standards and
Industrial Technology (NISIT).

18 OIML BULLETIN VOLUME XXXIX + NUMBER 4 + OcTOBER 1998

asurements
, Papua New Guinea

conditions and covering the full range of measurements
it is capable of measuring. The main aim of this calib-
ration is therefore to establish how accurate and how
precise the equipment in question is. In many cases, the
calibration data is presented in the form of a calibra-
tion plot. The resulting mathematical relationship of
this plot is then used to correct any future measure-
ment made by the calibrated equipment.

Even though this procedure seems simple enough

and has to date been widely used, there are some pitfalls
in its application that are worth clarifying.
3 Application of linear regression techniques
Calibration plots of equipment are commonly presented
as a plot of observed corrections versus reference equip-
ment readings (Fig. 1a) or as a plot of the equipment
readings versus reference equipment readings (Fig. 1b)
obtained under similar conditions. Examples of such
plots using the data given in Table 1 are shown in Figs.
2a and 2b. In both cases, the plots are practically linear
and are suitable for further mathematical processing by
linear regression.

The calibration plots of the latter type described
above (Fig. 1b) are more appropriate than the former
type (Fig. 1a), because:

i) If the resulting calibration plot is to be described by
a linear regression equation, then it is not statistic-
ally correct to plot the equipment readings on the x-
axis as they inherently contain errors;

ii) The correct value of a future measurement made by
the calibrated equipment can be directly read off
such a graph;

iii) Application of linear regression techniques can pro-
vide a convenient means of estimating the uncertainty
arising from the scatter of the calibration plot.

/meenainty of prediction (eq. 4b)
Regression line
MN
= Correction corresponding
Be to the measured reading 2
3 Oo
5
3 3
5 |
& EB
a
&lt;x
Equipment reading x,
Fig. 1a Calibration plot:
Observed correction vs. equipment reading
A future measurement Regression line
Jo
oD
=|
32
es
£8
58
Ez 2 Correct reading
ed corresponding to the
i Uncertainty of measured reading
prediction (eq. 5b)
\
——_
Reference equipment reading i,
Fig. 1b Calibration plot:
Equipment reading vs. reference equipment reading

It must be noted that the uncertainty associated
with a predicted y-value corresponding to a given
x-value is different from the uncertainty associated with
a predicted x-value corresponding to a given y-value.
Although the calculation of the uncertainty in a
predicted y-value for a given x-value has been described
commonly in many standard texts of statistics [2, 3], the
reverse is not common. However, the situation with
regard to calculating the uncertainty of a measured
value using calibrated equipment is similar to the latter
case described above.

Relevant formulae for the calculation of uncertain-
ties of predictions using linear regression are presented
in this section and their use is illustrated with examples
in section 4. Even though these equations may seem
complex, the use of commonly available statistical soft-
ware renders the calculations simple and hence their
use should be encouraged.

technique
3.1 Regression line
Linear regression, which uses the method of least
squares to obtain the best-fitting straight line through
the data, assumes certain conditions in its derivation.
The most important of these is the assumption that the
values of x are error-free, and that all errors are
contained in the y-values only [2].

However in calibration, even the measurements
made by the reference equipment are prone to error. But,
since these errors are smaller than those of the equip-
ment requiring re-calibration, the reference equipment
values need to be plotted on the x-axis giving rise to a
plot as shown in Fig. 1b. The method of obtaining the
regression line and the associated error estimates of its
slope and intercept are described below.

Using the method of least squares, which minimises
the sum of the squares of the y residuals, the slope the
regression line, b, and the intercept, a, are given by:

X {@, - HO, - W)}

b = (1a)
&gt;&gt; @, - y
i
a=y-bk (1b)
where (% and y) represent the centroid of the data
points through which the line passes; y, and x, denote
the readings on the equipment needing correction and
those of the reference equipment, respectively.

The equation of the regression line would then be:
y=artbx (1c)
3.2 Error in slope and intercept

of the regression line
The random errors associated with the slope and inter-
cept of the regression line will determine the confidence
interval of the predicted results. In order to estimate the
errors in the slope and intercept, first the standard
deviation (s) of the points about the regression line
needs to be calculated. This is given by [3]:

» ; - 9) 1?
i
g= {——____ (2)
n-2
where J; is the value of y calculated from the regression
line corresponding to an x; value.
OIML BuLtetiIN VOLUME XXXIX + NUMBER 4 + OcTOBER 1998 19

technique
The standard uncertainty of the slope is then given
by:
s
89° 1/2
De, - x (a
i
and the standard uncertainty of the intercept is given
by:
> ae. 1/2
- i
s=s HL (3b)
‘ ; Y (x, - 5
i
Both s, and s, have (n - 2) degrees of freedom asso-
ciated with them where n is the number of data points
in the regression plot.
3.3 Prediction of an average y value
for a given x value
Corresponding to a given x-value, say x,, a y-value, y,,
could be predicted from the regression equation:
y, =atbx, (4a)
If the aim is to predict the mean y-value corres-
ponding to the given value of x, x,, then the standard
deviation for the prediction may be given as:
1/2
gad ig (4b)
Jy x Om.
' n &gt; (x; ~ x)
i
However, if the aim is to predict a single y-value
corresponding to the given x,-value, its standard devia-
tion is given by:
12
s=si1+i+ ie, - 27 (4c)
Vr 7. UW. c
' n YG, - ¥)
i
If m such predictions are made, then the standard
deviation of their mean is given by:
12
gagdt gl yp aah
od mon (x, - xP
The standard uncertainty s, has (n - 2) degrees of
freedom associated with it. !
20 OIML sutretiIn VoLuME XXXIX + NuMBER 4 + OcTOBER 1998

3.4 Prediction of an average x value

for a known y value
Once the slope and intercept of the regression line have
been determined, it is easy to calculate an x-value, (x,),
corresponding to any measured y,-value, using:

_% - @ :
% = (5a)

The standard deviation associated with such a
calculated x,-value is given by [4]:

_\) «(ya
s-S Jia), , ~¥) one
% h n  b2 d(x _- xy
b mn BY, - ¥)
t
where y, is the given value of y from which the un-
known value x, is to be determined. This is similar to
the situation that commonly arises in practice when
one wants to determine the true reading and its asso-
ciated error estimate from measurements made with
the calibrated equipment.

In some cases an analyst may make several readings
to obtain the value of y,. If there are m such readings,
then the equation for s, becomes:

oO
bsg, 2
_sJ1l i] O, - 7)
5° 5 mon BG. -sP (5c)
LG, - ¥)
t
s, has (n-2) degrees of freedom.
0
3.5 Prediction errors when x-values contain errors
This situation commonly arises when one calibrates
equipment against reference equipment whose meas-
urements themselves are prone to error.
Note: The linear regression model assumes that the
x-values are error-free.

Let e; be the error in y,-values, d; be the error in
x-values with a standard deviation of s, and y = a + bx
be the equation of the regression line. Thus, for a given
data point:
y,=a+b(x, +d) +e,

y, =a + bx; + (e, + bd)

If the errors in y and x, e, and d, are independent,
then [5]:

Var (e; + bd,) = Var (e,) + b? Var (d,)

Thus, the combined standard deviation of y-values
about the regression line, s,, can be approximated by:
sass b’s? (6)
where s is the standard deviation given by equation 2
above.

That is, when random errors in x-values exist, they
can be accounted for by the use of the combined stand-
ard deviation in place of the s in equations 4 and 5 used
for the calculation of standard uncertainties of the
predictions.

4 Examples of application

4.1 Calibration example in the Guide [1]

This example illustrates the use of the method of least
squares to obtain a linear calibration curve and how the
variances associated with its intercept and slope are
used to obtain the standard uncertainty of a predicted
correction based on a calibration curve shown in
Fig. 2a. The data used in the calculations is reproduced
in Table 1 from Table H6 of [1].

Fig. 2a shows a plot of the observed correction b, vs.
the measured temperature t,. The regression equation
Table 1 Thermometer calibration data from [1]

Reading No. (k) | Thermometer reading (t,°C) Ob

1 21.521
2 22.012
3 22.512
4 23.003
5 23.507
6 23.999
7 24.513
8 25.002
ss, 25.503
10 26.010
i1 26.511

technique
y = 0.0022x - 0.2149
ee
i a
© -0.155
ee |
& -0.170 a
O -0.180
15 20 25 30 35
Observed temperature
Fig. 2a Calibration plot:
Observed correction vs. observed temperature
y = 0.9978x + 0.2145
33
o 31
5 29
a 27
€ 25
5
aa 23
asl
5
3B 19
oon
15
15 20 25 30 35
Reference temperature
Fig. 2b Calibration plot:
Observed temperature vs. reference temperature
served correction (b, °C) Reference temp. (tg k aC)
-0.171 21.350
- 0.169 21.843
- 0.166 22.346
- 0.159 22.844
- 0.164 23.343
- 0.165 23.834
~ 0.156 24.357
~ 0.157 24.845
- 0.159 25.344
- 0.161 25.849
- 0.160 26.351
OIML BULLETIN VOLUME XXXIX + NUMBER 4 + OcTOBER 1998 21

technique

reported in [1] for this plot is of the form b(,) = y, +9,

(t,-t,) where y,=-0.1712, y,=0.00218 and

t, is arbitrarily chosen as 20. The standard deviations

associated with y, and y, have been given as:

s(y,) = 0.0029

s(y,) = 0.0067

and the standard deviation about the regression line

s = 0.0035

The predicted correction and its uncertainty corres-
ponding to a temperature measurement of 30 °C have
been given as:

Dap = - 0.1494 °C

and U(b4,) = 0.0041 °C with 9 degrees of freedom.

Thus, the correct temperature corresponding to an
observed temperature of 30 °C is 29.850 °C. Note that
the above correction and the associated uncertainty of
the prediction can be directly obtained from equations
4a and 4b respectively.

It must be noted that in this example, the uncertainty
associated with temperature measurements has been
considered to be negligible. However, the observed temp-
erature measurements obtained by the thermometer
under calibration (t,) contained errors, therefore it is
inappropriate to plot them on the x-axis, for the reasons
discussed above. In that case, the plot shown in Fig. 1b
should be used. Accordingly, Fig. 2b shows the plot
of the Thermometer reading ¢, versus the Reference
temperature fp ,..

The regression equation and the appropriate un-
certainties for this plot can be given as:

t, = +0.21449 + 0.9978 tp

s = 0.00349

s(a) = 0.01589

s(b) = 0.00066

The correct temperature for a measured temperature
of t, equal to 30 °C using the calibrated thermometer
can be obtained from equation 5a above while its stand-
ard deviation is given by equation 5b. It yields:

* For t, = 30°C tp = 29.8512 °C

The standard uncertainty of prediction = 0.0084 °C

with 9 degrees of freedom.

Note: This uncertainty of prediction is considerably
larger than the value obtained from the pro-
cedure reported in [1] of 0.0041 °C with 9 degrees
of freedom.

22 OIML BuLteTin VoLumE XXXIX + NuMBER 4 + OcTOBER 1998

4.2 Calibration of a digital thermometer [6]

This example illustrates the calibration of a digital
thermometer using a platinum resistance thermometer
as the reference.

In [6] the authors have demonstrated the estimation
of the combined standard uncertainty for the reference
standard platinum resistance thermometer by evalu-
ating the Type A and Type B uncertainties. It has been
shown that the combined standard uncertainty of the
reference thermometer is 0.013 °C with 29 effective
degrees of freedom. The data used in the above analysis
has been reproduced from [6] and is shown in Table 2.
Table 2 Thermometer calibration data from [6]

PRT temperature Digital thermometer
350 y = 1.004x - 0.3182

S 300 ¢—________

5 250

8 200 ee

E 150

3 100

2

A 50 a

0 A—&lt;_ a
0 100 200 300 400
PRT Temperature (Reference) (°C)
Fig. 3 Calibration plot: Digital thermometer

If this digital thermometer were to be used to
measure an unknown temperature, then a calibration
graph of the form shown in Fig. 3 needs to be used. The
regression equation of this plot can be given by:
¢ Digital = - 0.318 + 1.004 PRT
¢ with the standard deviation about the regression line

S = 0.4563

If the digital thermometer shows a reading of say,
200 °C, then the corresponding “correct” temperature
shown by the PRT could be calculated using the regres-
sion equation 5a, i.e.:

Predicted temperature = 199.520 °C

Its standard deviation can be calculated by equation
5b. However, in deriving equation 5b, it had been as-
sumed that the errors in the x-values was zero. But in
this example, the reference platinum thermometer used
for the calibration also contained errors with a stand-
ard uncertainty equal to 0.013 °C with 29 degrees of
freedom. The standard deviation of the regression can
be adjusted to incorporate the above errors using
equation 6. The resulting overall standard deviation can
then be used in equation 5b to arrive at the standard
deviation of the unknown temperature.

The combined standard deviation is
= +bs?

= 0.45632 + 1.004? x 0.0132
5, = 0.456486 °C

The standard deviation of the unknown temperature
measured as 200 °C by the digital thermometer is:

12
Sing = 28585 1+ 2 4 (200 - 1227 | = 04714 °C
1.004 21 1.004? x 219867

The best estimate of the unknown temperature is
199.52 °C with a standard uncertainty of 0.471 °C with
19 degrees of freedom.

Note that the uncertainty of the calculated temper-
ature is higher than the individual equipment errors
due to the presence of scatter in the calibration plot.

technique
5 Concluding remarks
In this paper, an attempt has been made to highlight
some important points in using regression analysis on
calibration plots, and demonstrate the correct pro-
cedure in its application. The important points stressed
with regard to applying linear regression to calibration
plots are:
a) The x-axis should be chosen to represent the data
with least errors;
b) The prediction error of an x-value for a given y-value
is different from that of a y-value for a given x-value;
and
c) When the x-values contain errors they should be
combined with those of y-values in order to obtain
the error estimates of a prediction. |
6 References

Analysis and Experimental Design, Marcel Dekker
Inc., NY, 1985

tical models: An Applied Approach, 2™4 Ed., PWS-
Kent Publishing Co., Boston, 1990

Chemistry, 2™4 Edition, Ellis Horwood Series in
Alalytical Chemistry, 1988

Mathematical Statistics and its Applications, 24 Ed.,
Prentice-Hall, NJ, 1986

ainty in Measurement: Examples of Uncertainty
Calculations, OIML Bulletin, Vol. XXXVIII, No.1,
Jan.1997

OIML sBuLtetiIn VoLumE XXXIX + NUMBER 4 + OcTOBER 1998 23

## References

[1] Guide to the Expression of Uncertainty in Measure- ment: Corrected and Reprinted Edition, 1995

[2] Brook R.J. and Arnold G.C.: Applied Regression

[3] Bowermann B.L. and O’Connel R.T.: Linear Statis-

[4] Miller J.C. and Miller J.N.: Statistics for Analytical

[5] Larsen R.J. and Marx M.L.: An Introduction to

[6] De Silva G.M.S.: Guide to the Expression of Uncert-

[10] J. J. Filliben, DATAPLOT—Introduction and Over-

[11] J. J. Filliben, DATAPLOT—An Interactive High-

[12] J. J. Filliben, DATAPLOT—An Interactive System
