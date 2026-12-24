---
pubid: OIML Bulletin 1998-04-07
issue: 1998/04
seq: 7
title: ■ update
authors: []
lang: en
section: null
kind: article
era: image
pages: null
figures:
- file: figures/fig-p022-01.png
  page: 22
  bbox:
  - 982.0
  - 294.0
  - 1728.0
  - 772.0
  width_px: 1312
  height_px: 840
- file: figures/fig-p022-02.png
  page: 22
  bbox:
  - 1008.0
  - 1016.0
  - 1727.0
  - 1580.0
  width_px: 1264
  height_px: 992
- file: figures/fig-p023-01.png
  page: 23
  bbox:
  - 1092.0
  - 1958.0
  - 1840.0
  - 2476.0
  width_px: 1315
  height_px: 911
source_pdf: oiml-bulletin-oct-1998.pdf
series_continuation: false
---

## 4 Examples of application

This example illustrates the use of the method of least squares to obtain a linear calibration curve and how the variances associated with its intercept and slope are used to obtain the standard uncertainty of a predicted correction based on a calibration curve shown in Fig. 2a. The data used in the calculations is reproduced in Table 1 from Table H6 of [1].

## 4.1 Calibration example in the Guide [1]

Fig. 2a shows a plot of the observed correction $ b_{\mathrm{k}} $ vs. the measured temperature $ t_{\mathrm{k}} $ . The regression equation

![](../figures/fig-p022-01.png)

Fig.2a Calibration plot: Observed correction vs. observed temperature

![](../figures/fig-p022-02.png)

Fig. 2b Calibration plot: Observed temperature vs. reference temperature

Table 1 Thermometer calibration data from [1]

<table><tr><td>Reading No.(k)</td><td>Thermometer reading($t_{\mathrm{k}}^{\circ}\mathrm{C}$)</td><td>Observed correction($b_{\mathrm{k}}^{\circ}\mathrm{C}$)</td><td>Reference temp.($t_{\mathrm{R,k}}^{\circ}\mathrm{C}$)</td></tr><tr><td>1</td><td>21.521</td><td>-0.171</td><td>21.350</td></tr><tr><td>2</td><td>22.012</td><td>-0.169</td><td>21.843</td></tr><tr><td>3</td><td>22.512</td><td>-0.166</td><td>22.346</td></tr><tr><td>4</td><td>23.003</td><td>-0.159</td><td>22.844</td></tr><tr><td>5</td><td>23.507</td><td>-0.164</td><td>23.343</td></tr><tr><td>6</td><td>23.999</td><td>-0.165</td><td>23.834</td></tr><tr><td>7</td><td>24.513</td><td>-0.156</td><td>24.357</td></tr><tr><td>8</td><td>25.002</td><td>-0.157</td><td>24.845</td></tr><tr><td>9</td><td>25.503</td><td>-0.159</td><td>25.344</td></tr><tr><td>10</td><td>26.010</td><td>-0.161</td><td>25.849</td></tr><tr><td>11</td><td>26.511</td><td>-0.160</td><td>26.351</td></tr></table>

reported in [1] for this plot is of the form $ b ( t_{\mathrm{k}})=y_{1}+y_{2} $ $ ( t_{\mathrm{k}}-t_{\mathrm{o}}) $ where $ y_{1}=-0.1712 $ $ y_{2}=0.00218 $ and $ t_{\mathrm{o}} $ is arbitrarily chosen as 20. The standard deviations associated with $ y_{1} $ and $ y_{2} $ have been given as:

$$
s \left(y _ {1}\right) = 0. 0 0 2 9
$$

$$
s \left(y _ {2}\right) = 0. 0 0 6 7
$$

and the standard deviation about the regression line $ s=0.0035 $

The predicted correction and its uncertainty corresponding to a temperature measurement of 30 $ ^{\circ} \mathrm{C} $ have been given as:

$$
b _ {3 0} = - 0. 1 4 9 4 ^ {\circ} \mathrm {C}
$$

and $ U ( b_{3 0} )=0. 0 0 4 1 \mathrm{~} ^ {\circ} \mathrm{C} $ with 9 degrees of freedom.

Thus, the correct temperature corresponding to an observed temperature of $ 3 0 \mathrm {^o C} $ is $ 2 9. 8 5 0 \mathrm {^o C} $ . Note that the above correction and the associated uncertainty of the prediction can be directly obtained from equations 4a and 4b respectively.

It must be noted that in this example, the uncertainty associated with temperature measurements has been considered to be negligible. However, the observed temperature measurements obtained by the thermometer under calibration $ \left(t_{\mathrm{k}}\right) $ contained errors, therefore it is inappropriate to plot them on the x-axis, for the reasons discussed above. In that case, the plot shown in Fig. 1b should be used. Accordingly, Fig. 2b shows the plot of the Thermometer reading $ t_{\mathrm{k}} $ versus the Reference temperature $ t_{\mathrm{R,k}}. $

The regression equation and the appropriate uncertainties for this plot can be given as:

$$
t _ {\mathrm {k}} = + 0. 2 1 4 4 9 + 0. 9 9 7 8 t _ {\mathrm {R}}
$$

$$
s = 0. 0 0 3 4 9
$$

$$
s (\mathrm {a}) = 0. 0 1 5 8 9
$$

$$
s (\mathrm {b}) = 0. 0 0 0 6 6
$$

The correct temperature for a measured temperature of $ t_{\mathrm{k}} $ equal to $ 30^{\circ}\mathrm{C} $ using the calibrated thermometer can be obtained from equation 5a above while its standard deviation is given by equation 5b. It yields:

- For $ t_{\mathrm{k}}=30^{\circ}\mathrm{C}\to t_{\mathrm{R}}=29.8512^{\circ}\mathrm{C} $

- The standard uncertainty of prediction = 0.0084 $ ^{\circ} \mathrm{C} $ with 9 degrees of freedom.

Note: This uncertainty of prediction is considerably larger than the value obtained from the procedure reported in [1] of 0.0041 $ ^{\circ} \mathrm{C} $ with 9 degrees of freedom.

## 4.2 Calibration of a digital thermometer [6]

This example illustrates the calibration of a digital thermometer using a platinum resistance thermometer as the reference.

In [6] the authors have demonstrated the estimation of the combined standard uncertainty for the reference standard platinum resistance thermometer by evaluating the Type A and Type B uncertainties. It has been shown that the combined standard uncertainty of the reference thermometer is $ 0. 0 1 3 \, ^ {\circ} \mathrm{C} $ with 29 effective degrees of freedom. The data used in the above analysis has been reproduced from [6] and is shown in Table 2.

Table 2 Thermometer calibration data from [6]

<table><tr><td>PRT temperature reading</td><td>Digital thermometer reading</td></tr><tr><td>-0.003</td><td>-0.08</td></tr><tr><td>-0.002</td><td>-0.08</td></tr><tr><td>-0.003</td><td>-0.08</td></tr><tr><td>25.172</td><td>25.09</td></tr><tr><td>25.161</td><td>25.10</td></tr><tr><td>25.161</td><td>25.13</td></tr><tr><td>51.212</td><td>51.34</td></tr><tr><td>51.221</td><td>51.37</td></tr><tr><td>51.261</td><td>51.37</td></tr><tr><td>103.541</td><td>103.45</td></tr><tr><td>103.497</td><td>103.43</td></tr><tr><td>103.518</td><td>103.43</td></tr><tr><td>155.581</td><td>155.36</td></tr><tr><td>155.587</td><td>155.38</td></tr><tr><td>155.569</td><td>155.36</td></tr><tr><td>207.461</td><td>207.37</td></tr><tr><td>207.495</td><td>207.37</td></tr><tr><td>207.528</td><td>207.42</td></tr><tr><td>309.717</td><td>311.39</td></tr><tr><td>309.726</td><td>311.37</td></tr><tr><td>309.734</td><td>311.28</td></tr></table>

![](../figures/fig-p023-01.png)

Fig. 3 Calibration plot: Digital thermometer

If this digital thermometer were to be used to measure an unknown temperature, then a calibration graph of the form shown in Fig. 3 needs to be used. The regression equation of this plot can be given by:

- Digital = -0.318+1.004 PRT

- with the standard deviation about the regression line $ s=0.4563 $

If the digital thermometer shows a reading of say, 200 $ ^{\circ} \mathrm{C} $ , then the corresponding "correct" temperature shown by the PRT could be calculated using the regression equation 5a, i.e.:

$$
\mathrm {P r e d i c t e d t e m p e r a t u r e} = 1 9 9. 5 2 0 ^ {\circ} \mathrm {C}
$$

Its standard deviation can be calculated by equation 5b. However, in deriving equation 5b, it had been assumed that the errors in the x-values was zero. But in this example, the reference platinum thermometer used for the calibration also contained errors with a standard uncertainty equal to $ 0.013^{\circ} \mathrm{C} $ with 29 degrees of freedom. The standard deviation of the regression can be adjusted to incorporate the above errors using equation 6. The resulting overall standard deviation can then be used in equation 5b to arrive at the standard deviation of the unknown temperature.

The combined standard deviation is

$$
s _ {\mathrm {c}} ^ {2} = s ^ {2} + b ^ {2} s _ {x} ^ {2}
$$

$$
= 0. 4 5 6 3 ^ {2} + 1. 0 0 4 ^ {2} \times 0. 0 1 3 ^ {2}
$$

$$
s _ {\mathrm {c}} = 0. 4 5 6 4 8 6 ^ {\circ} \mathrm {C}
$$

The standard deviation of the unknown temperature measured as 200 $ ^{\circ} \mathrm{C} $ by the digital thermometer is:

$$
s _ {2 0 0} = \frac {0 . 4 5 6 5}{1 . 0 0 4} \left\{1 + \frac {1}{2 1} + \frac {(2 0 0 - 1 2 2) ^ {2}}{1 . 0 0 4 ^ {2} \times 2 1 9 8 6 7} \right\} ^ {1 / 2} = 0. 4 7 1 4 ^ {\circ} \mathrm {C}
$$

The best estimate of the unknown temperature is $ 1 9 9. 5 2 \mathrm{~} ^ {\circ} \mathrm{C} $ with a standard uncertainty of 0.471 $ ^{\circ} \mathrm{C} $ with 19 degrees of freedom.
