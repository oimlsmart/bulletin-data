---
pubid: OIML Bulletin 1998-02-16
issue: 1998/02
seq: 16
title: Practical issues encountered in using simulation for EMS testing of fuel dispensers
  - K. Brown
authors: []
lang: en
section: null
kind: article
era: image
pages: null
figures:
- file: figures/fig-p021-01.png
  page: 21
  bbox:
  - 692.0
  - 1646.0
  - 1024.0
  - 2071.0
  width_px: 583
  height_px: 747
- file: figures/fig-p021-02.png
  page: 21
  bbox:
  - 1070.0
  - 1648.0
  - 1405.0
  - 2070.0
  width_px: 589
  height_px: 742
- file: figures/fig-p022-02.png
  page: 22
  bbox:
  - 180.0
  - 1805.0
  - 1602.0
  - 2480.0
  width_px: 2500
  height_px: 1187
- file: figures/fig-p023-04.png
  page: 23
  bbox:
  - 261.0
  - 295.0
  - 1021.0
  - 851.0
  width_px: 1336
  height_px: 977
- file: figures/fig-p023-05.png
  page: 23
  bbox:
  - 1071.0
  - 297.0
  - 1831.0
  - 827.0
  width_px: 1336
  height_px: 932
- file: figures/fig-p023-06.png
  page: 23
  bbox:
  - 1072.0
  - 926.0
  - 1831.0
  - 1472.0
  width_px: 1334
  height_px: 960
- file: figures/fig-p025-03.png
  page: 25
  bbox:
  - 352.0
  - 999.0
  - 1739.0
  - 1690.0
  width_px: 2438
  height_px: 1215
- file: figures/fig-p025-04.png
  page: 25
  bbox:
  - 349.0
  - 1841.0
  - 1739.0
  - 2527.0
  width_px: 2443
  height_px: 1206
- file: figures/fig-p026-07.png
  page: 26
  bbox:
  - 168.0
  - 315.0
  - 1437.0
  - 962.0
  width_px: 2231
  height_px: 1137
- file: figures/fig-p026-08.png
  page: 26
  bbox:
  - 168.0
  - 1076.0
  - 1444.0
  - 1765.0
  width_px: 2244
  height_px: 1211
- file: figures/fig-p026-09.png
  page: 26
  bbox:
  - 154.0
  - 1838.0
  - 1434.0
  - 2527.0
  width_px: 2250
  height_px: 1212
- file: figures/fig-p026-10.png
  page: 26
  bbox:
  - 1528.0
  - 456.0
  - 1864.0
  - 883.0
  width_px: 591
  height_px: 750
- file: figures/fig-p026-11.png
  page: 26
  bbox:
  - 1523.0
  - 1214.0
  - 1858.0
  - 1640.0
  width_px: 588
  height_px: 749
- file: figures/fig-p026-12.png
  page: 26
  bbox:
  - 1517.0
  - 1981.0
  - 1850.0
  - 2412.0
  width_px: 585
  height_px: 757
source_pdf: oiml-bulletin-april-1998.pdf
series_continuation: false
---

The problem of inter-state movement in India due to changes in latitude and altitude is also highlighted, and a special problem encountered in using Class I weighing instruments as self-indicating instruments is explored.

The principles of indication and adjustment of weighing scales are mentioned, and practical hints are suggested for adjusting scales manufactured in one place but used in another.

In addition it is recommended that the place at which adjustment may be carried out is specified by every

manufacturer - this should be such that a seal of a competent authority may be affixed to the instrument, whereby no adjustment is possible without conspicuously mutilating the seal.

## 1 Introduction

There is a group of weighing instruments in which gravitational forces, acting both on the body to be weighed and on another standard body of known mass, are compared; the mass of the body to be weighed is calculated or displayed in terms of the mass of the standard body. All weighing instruments using the principle of levers such as equi-arm double-pan or unequi-arm single-pan balances, self- or semi-self-indicating counter-type weighing instruments, platform weighing scales, weigh bridges etc. belong to this group. Such weighing instruments are not affected by acceleration due to gravity or its variation. They can therefore be transported from one place to another without their accuracy being affected.

In another group of weighing instruments, output is directly proportional to the gravitational force acting on the body to be weighed. Weighing instruments using strain gauges of any type, principles of electromagnetic force compensation or changes in inductance, capacitance or frequency, belong to this group. The output is generally voltage or current, which is electronically processed and directly displayed in the form of a digital indication in terms of mass units. Such instruments are called electronic balances/weighing instruments or systems. Their indications (output) are directly proportional to the value of g at the place of use.

Hence such instruments are affected by the value of g and its variation. Mechanical spring balances also fall in this category.

The error due to changes in the value of g (which varies in line with latitude and altitude), the mpe of

nonautomatic weighing instruments, the criterion for the significant error due to a change in g as regards the mpe, errors affecting weighing instruments of various classes due to changes in latitude and altitude together with methods to overcome this problem, are subjects discussed below.

## 2 Error $ E_{\mathrm{g}} $ due to changes in g

As an example, take a balance which has been adjusted to give a correct indication I at a geographical location where $ g=g_{1} $ , when loaded with a body of mass n.e (where n is a natural number and e is the value of the verification scale interval in the mass unit):

$$
n \cdot e \cdot g _ {1} = \mathrm {K}. I
$$

(K is a constant of proportionality).

If the same balance is then taken to a place where $ g=g_{2} $ and it requires a mass $ n\cdot e-E_{\mathrm{g}} $ to give the same indication I, then:

$$
\left(n \cdot e - E _ {\mathrm {g}}\right) \cdot g _ {2} = \mathrm {K}. I
$$

Eliminating I from (1) and (2) gives:

$$
E _ {\mathrm {g}} = n \cdot e \cdot \left(g _ {2} - g _ {1}\right) / g _ {2}
$$

$ E_{\mathrm{g}} $ is the error due to the change in the value of g which may be positive or negative depending upon the sign of $ ( g_{2}-g_{1} ) $ . The relative error $ F E_{\mathrm{g}} $ (i.e. the error divided by the load) is given by:

$$
F E _ {\mathrm {g}} = E _ {\mathrm {g}} / n \cdot e = \left(g _ {2} - g _ {1}\right) / g _ {2}
$$

## 3 Change in the value of g

## 3.1 Value of g in terms of latitude $ \varPhi $

The value of $ g_{\Phi} $ (in m/s $ ^{2} $ ) at a place having $ \varPhi^{\circ} $ latitude, as given in [1], is:

$$
\begin{array}{l} g _ {\Phi} = 9. 7 8 0 3 1 8 \left\{1 + 0. 0 0 5 3 2 4 \sin^ {2} (\Phi) - \right. \\ - 0. 0 0 0 0 5 9 \sin^ {2} (2 \Phi) \} \\ \end{array}
$$

Using the above equation, $ g_{\Phi} $ values have been calculated for latitudes from 0-70 $ ^{\circ} $ in steps of $ 1^{\circ} $ . The fractional change $ (g_{\Phi}-g_{\Phi-1})/g_{\Phi} $ for each latitude and their cumulative changes have also been calculated (see Tables 1A and 1B).

Table 1A Value of g for latitudes from $ 0^{\circ} $ to $ 35^{\circ} $ in steps of $ 1^{\circ} $

<table><tr><td>No.</td><td>°Lat.</td><td>Value of gm/s2</td><td>Fractional change/°</td><td>Cumulative change</td></tr><tr><td>1</td><td>0</td><td>9.780318</td><td>——</td><td>——</td></tr><tr><td>2</td><td>1</td><td>9.780333</td><td>1.607E-06</td><td>1.607E-06</td></tr><tr><td>3</td><td>2</td><td>9.780381</td><td>4.821E-06</td><td>6.429E-06</td></tr><tr><td>4</td><td>3</td><td>9.780459</td><td>8.029E-06</td><td>1.445E-05</td></tr><tr><td>5</td><td>4</td><td>9.780569</td><td>1.122E-05</td><td>2.568E-05</td></tr><tr><td>6</td><td>5</td><td>9.780710</td><td>1.441E-05</td><td>4.009E-05</td></tr><tr><td>7</td><td>6</td><td>9.780882</td><td>1.757E-05</td><td>5.767E-05</td></tr><tr><td>8</td><td>7</td><td>9.781085</td><td>2.072E-05</td><td>7.840E-05</td></tr><tr><td>9</td><td>8</td><td>9.781318</td><td>2.384E-05</td><td>1.022E-04</td></tr><tr><td>10</td><td>9</td><td>9.781581</td><td>2.693E-05</td><td>1.291E-04</td></tr><tr><td>11</td><td>10</td><td>9.781875</td><td>2.999E-05</td><td>1.591E-04</td></tr><tr><td>12</td><td>11</td><td>9.782198</td><td>3.301E-05</td><td>1.922E-04</td></tr><tr><td>13</td><td>12</td><td>9.782550</td><td>3.600E-05</td><td>2.282E-04</td></tr><tr><td>14</td><td>13</td><td>9.782931</td><td>3.894E-05</td><td>2.671E-04</td></tr><tr><td>15</td><td>14</td><td>9.783340</td><td>4.183E-05</td><td>3.089E-04</td></tr><tr><td>16</td><td>15</td><td>9.783777</td><td>4.467E-05</td><td>3.536E-04</td></tr><tr><td>17</td><td>16</td><td>9.784242</td><td>4.746E-05</td><td>4.011E-04</td></tr><tr><td>18</td><td>17</td><td>9.784733</td><td>5.019E-05</td><td>4.513E-04</td></tr><tr><td>19</td><td>18</td><td>9.785250</td><td>5.285E-05</td><td>5.041E-04</td></tr><tr><td>20</td><td>19</td><td>9.785793</td><td>5.546E-05</td><td>5.596E-04</td></tr><tr><td>21</td><td>20</td><td>9.786360</td><td>5.800E-05</td><td>6.176E-04</td></tr><tr><td>22</td><td>21</td><td>9.786952</td><td>6.046E-05</td><td>6.780E-04</td></tr><tr><td>23</td><td>22</td><td>9.787567</td><td>6.286E-05</td><td>7.409E-04</td></tr><tr><td>24</td><td>23</td><td>9.788205</td><td>6.517E-05</td><td>8.061E-04</td></tr><tr><td>25</td><td>24</td><td>9.788865</td><td>6.741E-05</td><td>8.735E-04</td></tr><tr><td>26</td><td>25</td><td>9.789546</td><td>6.957E-05</td><td>9.431E-04</td></tr><tr><td>27</td><td>26</td><td>9.790248</td><td>7.164E-05</td><td>1.014E-03</td></tr><tr><td>28</td><td>27</td><td>9.790969</td><td>7.362E-05</td><td>1.088E-03</td></tr><tr><td>29</td><td>28</td><td>9.791708</td><td>7.552E-05</td><td>1.163E-03</td></tr><tr><td>30</td><td>29</td><td>9.792465</td><td>7.732E-05</td><td>1.241E-03</td></tr><tr><td>31</td><td>30</td><td>9.793239</td><td>7.903E-05</td><td>1.320E-03</td></tr><tr><td>32</td><td>31</td><td>9.794029</td><td>8.064E-05</td><td>1.400E-03</td></tr><tr><td>33</td><td>32</td><td>9.794834</td><td>8.216E-05</td><td>1.483E-03</td></tr><tr><td>34</td><td>33</td><td>9.795653</td><td>8.358E-05</td><td>1.566E-03</td></tr><tr><td>35</td><td>34</td><td>9.796484</td><td>8.489E-05</td><td>1.651E-03</td></tr><tr><td>36</td><td>35</td><td>9.797328</td><td>8.610E-05</td><td>1.737E-03</td></tr></table>

In Table 1A, values of $ g_{\Phi} $ its fractional change per degree and cumulative change for latitudes 0-35 $ ^{\circ} $ have been covered - this may cater for the needs of India, Sri Lanka, Burma, East and far East countries such as Indonesia, Thailand, Vietnam, Malaysia, the Philippines and part of China, Africa and Australia. African countries such as Zaire, Tanzania, Zambia, Rhodesia, Botswana, Zimbabwe, Mozambique, Namibia and South Africa lie between latitudes 0-35 $ ^{\circ} $ S, whereas Ethiopia, Somalia, Egypt, Libya, Uganda, Gabon, Cameroon, Nigeria, Niger, Algeria, Sudan, Mauritania Chad, Tunisia and Morocco etc. lie between latitudes

0-35° N. Kenya lies almost equally to either side of the equator, and Australia is between latitudes 15-35° S.

Table 1B (latitudes 35-70 $ ^{\circ} $ ) covers Europe, Canada, Russia and surrounding countries; Japan lies between parallels 30-45 $ ^{\circ} $ N. It has been observed that no major country lies beyond latitude $ 70^{\circ} $ .

Table 1B Value of g for latitudes from $ 3 5^{\circ} $ to $ 7 0^{\circ} $ in steps of $ 1^{\circ} $

<table><tr><td>No.</td><td>°Lat.</td><td>Value of gm/s2</td><td>Fractional change/°</td><td>Cumulative change</td></tr><tr><td>1</td><td>35</td><td>9.797328</td><td>8.610E-05</td><td>——</td></tr><tr><td>2</td><td>36</td><td>9.798183</td><td>8.721E-05</td><td>8.721E-05</td></tr><tr><td>3</td><td>37</td><td>9.799047</td><td>8.821E-05</td><td>1.754E-04</td></tr><tr><td>4</td><td>38</td><td>9.799920</td><td>8.910E-05</td><td>2.645E-04</td></tr><tr><td>5</td><td>39</td><td>9.800801</td><td>8.988E-05</td><td>3.544E-04</td></tr><tr><td>6</td><td>40</td><td>9.801689</td><td>9.056E-05</td><td>4.449E-04</td></tr><tr><td>7</td><td>41</td><td>9.802582</td><td>9.112E-05</td><td>5.361E-04</td></tr><tr><td>8</td><td>42</td><td>9.803480</td><td>9.158E-05</td><td>6.276E-04</td></tr><tr><td>9</td><td>43</td><td>9.804381</td><td>9.192E-05</td><td>7.196E-04</td></tr><tr><td>10</td><td>44</td><td>9.805285</td><td>9.215E-05</td><td>8.117E-04</td></tr><tr><td>11</td><td>45</td><td>9.806190</td><td>9.227E-05</td><td>9.040E-04</td></tr><tr><td>12</td><td>46</td><td>9.807095</td><td>9.228E-05</td><td>9.963E-04</td></tr><tr><td>13</td><td>47</td><td>9.807999</td><td>9.217E-05</td><td>1.088E-03</td></tr><tr><td>14</td><td>48</td><td>9.808901</td><td>9.195E-05</td><td>1.180E-03</td></tr><tr><td>15</td><td>49</td><td>9.809800</td><td>9.162E-05</td><td>1.272E-03</td></tr><tr><td>16</td><td>50</td><td>9.810694</td><td>9.118E-05</td><td>1.363E-03</td></tr><tr><td>17</td><td>51</td><td>9.811583</td><td>9.062E-05</td><td>1.453E-03</td></tr><tr><td>18</td><td>52</td><td>9.812466</td><td>8.996E-05</td><td>1.543E-03</td></tr><tr><td>19</td><td>53</td><td>9.813341</td><td>8.918E-05</td><td>1.633E-03</td></tr><tr><td>20</td><td>54</td><td>9.814208</td><td>8.830E-05</td><td>1.721E-03</td></tr><tr><td>21</td><td>55</td><td>9.815065</td><td>8.731E-05</td><td>1.808E-03</td></tr><tr><td>22</td><td>56</td><td>9.815911</td><td>8.621E-05</td><td>1.894E-03</td></tr><tr><td>23</td><td>57</td><td>9.816746</td><td>8.501E-05</td><td>1.979E-03</td></tr><tr><td>24</td><td>58</td><td>9.817568</td><td>8.370E-05</td><td>2.063E-03</td></tr><tr><td>25</td><td>59</td><td>9.818376</td><td>8.229E-05</td><td>2.145E-03</td></tr><tr><td>26</td><td>60</td><td>9.819169</td><td>8.079E-05</td><td>2.226E-03</td></tr><tr><td>27</td><td>61</td><td>9.819947</td><td>7.918E-05</td><td>2.305E-03</td></tr><tr><td>28</td><td>62</td><td>9.820707</td><td>7.747E-05</td><td>2.383E-03</td></tr><tr><td>29</td><td>63</td><td>9.821451</td><td>7.567E-05</td><td>2.459E-03</td></tr><tr><td>30</td><td>64</td><td>9.822175</td><td>7.378E-05</td><td>2.532E-03</td></tr><tr><td>31</td><td>65</td><td>9.822881</td><td>7.180E-05</td><td>2.604E-03</td></tr><tr><td>32</td><td>66</td><td>9.823566</td><td>6.973E-05</td><td>2.674E-03</td></tr><tr><td>33</td><td>67</td><td>9.824230</td><td>6.758E-05</td><td>2.741E-03</td></tr><tr><td>34</td><td>68</td><td>9.824872</td><td>6.534E-05</td><td>2.807E-03</td></tr><tr><td>35</td><td>69</td><td>9.825491</td><td>6.302E-05</td><td>2.870E-03</td></tr><tr><td>36</td><td>70</td><td>9.826087</td><td>6.063E-05</td><td>2.930E-03</td></tr></table>

Differentiating (5) with respect to $ \varPhi $ , we obtain:

$$
\left(d g _ {\Phi} / d \Phi\right) = 9. 7 8 0 3 1 8 \left[ \mathrm {a . s i n} \left(2 \Phi\right) - 2 \mathrm {b . s i n} \left(4 \Phi\right) \right]
$$

showing that $ d g_{\Phi}/d \varPhi $ is zero at $ \varPhi=0. $

Here a=0.005324,b=0.000059.

Differentiating again with respect to $ \varPhi $:

$$
\left(d ^ {2} g _ {\Phi} / d \Phi^ {2}\right) = 9. 7 8 0 3 1 8 \left[ 2 a. \cos \left(2 \Phi\right) - 8 b. \cos 4 \Phi \right]
$$

From (7), it may easily be seen that the maximum change in $ g_{\Phi} $ with respect to the latitude will be around $ 45^{\circ} $ . Calculation of the maximum change in $ g_{\Phi} $ per degree latitude gives 9.228 in $ 10^{5} $ at $ 46^{\circ} $ . (The whole of central Europe lies in between $ 44^{\circ} $ and $ 54^{\circ} $ N).

## 3.2 Variation in g due to altitude

Let $ R= $ the radius of the earth; $ M= $ the mass of the earth; $ D= $ the mean density of earth, and $ G= $ constant of gravitation.

At a point P in space h meters above mean sea level (msl), $ g_{\mathrm{h}} $ is expressed as:

$$
g _ {\mathrm {h}} = G M / (R + h) ^ {2} = \left(G M / R ^ {2}\right) \left[ 1 - 2 h / R \right] = g _ {\mathrm {e}} \left[ 1 - 2 h / R \right]
$$

where $ g_{\mathrm{e}}=GM/R^{2}. $

But the point P is on a plateau, so there would be an additional acceleration of gravity, as given in [2]:

G.2 $ \pi d h $

To eliminate $ M,g_{\mathrm{e}} $ may be expressed as:

$$
g _ {\mathrm {e}} = \left(G 4 \pi / 3 \cdot R ^ {3} \cdot D\right) / R ^ {2} = G \cdot 4 \pi R D / 3
$$

Substituting the value of G from (10) in (9), the additional acceleration becomes:

$$
g _ {\mathrm {e}} (3 / 2) \cdot (h / R) \cdot (d / D)
$$

Roughly, the mean density d of matter on a plateau is half the mean density D of earth, so (11) becomes:

$$
g _ {\mathrm {e}} \left(3 h / 4 R\right)
$$

so the effective value of $ g_{\mathrm{h}} $ at a point P,h meters above msl on a plateau is given as:

$$
g _ {\mathrm {h}} = g _ {\mathrm {e}} \left[ 1 - 2 h / R + 3 h / 4 R \right] = g _ {\mathrm {e}} \left[ 1 - 5 h / 4 R \right]
$$

Taking R=6378136 m as given in [3], the change in the value of g due to altitude is:

$$
- g _ {\mathrm {e}} \cdot 5 h / 4 R \cong - 2 \cdot 1 0 ^ {- 7} \cdot h \cdot g _ {\mathrm {e}}
$$

The fractional change in the value of g due to the change in altitude (only) is then given as:

$$
- 2 \cdot 1 0 ^ {- 7} \cdot h \mathrm {(a p p r o x i m a t e l y)}
$$

## 4 Mpe of nonautomatic weighing instruments

As per OIML R 76 [4] and the Seventh Schedule Heading B of the Standards of Weights and Measures (General) Rules, 1987, Government of India, all nonautomatic weighing instruments have been grouped in four Classes I-IIII. Grouping is based on n (the maximum number of verification scale intervals) and e (the value of the verification scale interval). The mpe values depending on the load are as follows:

$$
\begin{array}{l l} \mathrm {a d} \mathrm {v a l u e} \mathrm {i n} \mathrm {t e r m s} \mathrm {o f} e & \mathrm {m p e} \mathrm {i n} \mathrm {t e r m s} \mathrm {o f} e \\ n _ {\min } &lt; n &lt; n _ {1} & 0. 5 \\ n _ {1} &lt; n &lt; n _ {2} & 1. 0 \\ n _ {2} &lt; n &lt; n _ {\max } & 1. 5 \end{array}
$$

The values for $ n_{\min} $ $ n_{1} $ $ n_{2} $ and $ n_{\max} $ for various Classes are given in Table 2.

Table 2

<table><tr><td>Class</td><td>nmin</td><td>n1</td><td>n2</td><td>nmax</td></tr><tr><td>IIII</td><td>10</td><td>50</td><td>200</td><td>1000</td></tr><tr><td>III</td><td>20</td><td>500</td><td>2000</td><td>10000</td></tr><tr><td>II</td><td>50</td><td>5000</td><td>20000</td><td>100000</td></tr><tr><td>I</td><td>100</td><td>50000</td><td>200000</td><td>no limit</td></tr></table>

The fractional mpe, i.e. the mpe divided by the maximum load at the change points, is given as:

For Class IIII 1 in $ 1 0^{2} $ , 2 in $ 1 0^{3} $ , 1.5 in $ 1 0^{3} $

For Class III 1 in $ 1 0^{3} $ , 2 in $ 1 0^{4} $ , 1.5 in $ 1 0^{4} $

For Class II 1 in $ 1 0^{4} $ , 2 in $ 1 0^{5} $ , 1.5 in $ 1 0^{5} $

For Class I 1 in $ 1 0^{5} $ , 2 in $ 1 0^{6} $ , 1.5 in $ 1 0^{6} $

The maximum load for Class I weighing instruments has been taken as $ 1 0^{6} \cdot \mathrm{e}. $

The fractional mpe at maximum load has been calculated on the assumption that each weighing instrument has a maximum permitted number of verification scale intervals, according to the Class it belongs to.

## 5 Criterion for significant error due to a change in g

The OIML has recommended that the error tolerable in the standard weights for verification [5] should not be larger than 1/3 of the mpe allowed for the weighing instrument. Following this principle, $ E_{\mathrm{g}} $ (the error due

to the change in g) which could be taken as significant should be 1/3 of the mpe of the weighing instrument. From (15), it may be seen that the fractional mpe is minimal at the maximum load. So, if the relative error $ F E_{\mathrm{g}} $ due to the change in g is acceptable at the maximum load, then it will automatically be acceptable at all other loads. Furthermore $ F E_{\mathrm{g}} $ based on (4) is equal to the fractional change in the g value; the value of the latter which would cause a significant error in weighing instruments of different Classes would be as follows:

$$
\begin{array}{l l l} \mathrm {F o r C l a s s I I I I} & 5 \mathrm {i n} 1 0 ^ {4} \\ \mathrm {F o r C l a s s I I I I} & 5 \mathrm {i n} 1 0 ^ {5} \\ \mathrm {F o r C l a s s I I I I} & 5 \mathrm {i n} 1 0 ^ {6} \\ \mathrm {F o r C l a s s I I} & 5 \mathrm {i n} 1 0 ^ {7} \end{array}
$$

This, in absolute terms, means an error equal to half the value of the verification scale interval at maximum load.

## 6 Discussions

For the purpose of discussing the allowable variation in g, it has been assumed that each weighing instrument has a maximum number of verification scale intervals permitted for the Class to which it belongs.

## 6.1 Error due to change in latitude

## 6.1.1 With reference to India

It may be noted from Table 1A (column 4) that when a Class I or II instrument is transported from one place to another differing by $ 1^{\circ} $ in latitude, the error at maximum load varies from 24-85 verification scale intervals for Class I and 2-8 for Class II. Hence there appears to be no option but to adjust and verify all Class I and II instruments on site. (India lies roughly in between latitudes $ 8-40^{\circ} $ N).

Furthermore it can be seen that the fractional change in the g value per degree change of latitude varies from 2.38 in $ 1 0^{5} $ at $ 8^{\circ} $ (i.e. at Kanniya Kumari) to 8.49 in $ 1 0^{5} $ at $ 3 4^{\circ} $ (at Srinagar). This means that all Class III weighing instruments are affected even for a change in latitude of $ 1^{\circ} $ from Srinagar $ (3 4^{\circ}) $ to Hyderabad $ (1 7^{\circ}) $ However the situation at the Southern tip is better as the errors for Class III scales will remain within significant limits even for a $ 2^{\circ} $ difference in latitudes.

Even Class IIII instruments cannot be transported all over the country without exceeding the significant errors fixed in section 5. For example, a Bombay based manufacturer which adjusted its Class IIII scales at its

factory can supply them from Kanniya Kumari to Lucknow or to cities having latitudes between $ 8-2 7^{\circ} $ Similarly a Class IIII scale verified in Srinagar is to be re-verified if it travels southwards below latitude $ 2 7^{\circ} $

For general guidance, extreme values of latitudes are given in Table 3, where Class IIII instruments adjusted by the manufacturer based in various cities such as Bangalore $ (13^{\circ}) $ , Hyderabad $ (17^{\circ}) $ , Bombay $ (19^{\circ}) $ , Bhubaneswar $ (21^{\circ}) $ , Ahmedabad or Calcutta $ (23^{\circ}) $ , Lucknow or Jaipur $ (27^{\circ}) $ , Delhi $ (29^{\circ}) $ remain within the significant error.

Table 3

<table><tr><td>Manufacturer&#x27;s base</td><td></td><td>Extreme parallels of latitude</td></tr><tr><td>Bangalore</td><td>South:7°North:22°</td><td>all places in Southern IndiaBaroda,Bhavnagar,Billaspur</td></tr><tr><td>Hyderabad</td><td>South:7°North:25°</td><td>all places in Southern IndiaBhagalpur,Gaya,Rewa,Udaipur</td></tr><tr><td>Bombay</td><td>South:7°North:27°</td><td>all places in Southern IndiaLucknow,Jaipur,Gangtok,Agra,Darjeeling</td></tr><tr><td>Bhubaneshwar</td><td>South:10°North:28°</td><td>Alleppy,MaduraiAlwar,Mathura,Shahajahanpur</td></tr><tr><td>Ahmedabador Calcutta</td><td>South:14°North:29°</td><td>Cuddapaha,Delhi,Rampur</td></tr><tr><td>Lucknowor Jaipur</td><td>South:20°North:33°</td><td>Aurangabad,NasikAmritsar</td></tr><tr><td>Delhi</td><td>South:22°North:34°</td><td>Baroda,Bhavnagar,BillaspurAll places in North India</td></tr></table>

It may be mentioned that a Bombay based manufacturer may supply Class IIII instruments to countries such as Saudi Arabia, Oman, Kuwait, Qatar and Yemen without incurring a significant error due to a change in g resulting from a change in latitude.

## 6.1.2 For places having latitudes more than $ 3 6^{\circ} $

The rate of change in the value of g with respect to latitude is nearly 9 in $ 1 0^{5} $ for latitudes from $ 4 0-5 7^{\circ} $ (see Table 1B column 4).

Any north-south displacement of Class I weighing instruments by 0.5 km or of Class II instruments by 5 km will cause a significant error for instruments loaded to maximum capacity. It may be mentioned that a 1 $ ^{\circ} $ latitude change means 111 km on the surface of the earth in a north-south direction.

The error at maximum load due to a change in the g value will be around 1e per degree of latitude even for Class III. A significant error at maximum load will occur in Class IIIII instruments if these are moved between places which differ in latitude by $ 5^{\circ} $

These remarks are important since within the aforementioned latitudes lie Japan, Northern China, the whole of central Europe, a major portion of industrialized Canada and adjoining States of the USA such as Minnesota, North & South Dakota, etc. Among these countries, specially those sharing common markets, the flow of trade (including weighing instruments) is almost unrestricted.

## 6.2 Error due to change in altitude alone

The change in altitude h (in meters) which will cause a significant error in various classes of weighing instruments - as calculated from (13)- is given below:

<table><tr><td>Weighing instrument</td><td>Height h(m)</td></tr><tr><td>Class IIII</td><td>2500m</td></tr><tr><td>Class III</td><td>250m</td></tr><tr><td>Class II</td><td>25m</td></tr><tr><td>Class I</td><td>2.5m</td></tr></table>

The above values show that a Class IIII instrument is normally not affected by a change in altitude only. However, a Class III weighing instrument found to be correct at Madras (latitude $ 1 3^{\circ} $ - altitude 6 m) which is moved to Bangalore (same latitude - altitude 920 m) will, at maximum load, show an error almost equal to the value of two verification scale intervals, far exceeding its mpe.

Incidentally, a Class II scale cannot be moved even from the ground floor to the top floor of an 8-storey building without incurring an extra error of half the value of its verification scale interval at maximum load.

Similarly a significant error will occur in a Class I weighing instrument if it is moved from one floor to the next in the same building.

Moving a weighing instrument from a valley to a hill will cause a change in the indication for two reasons:

(i) a decrease in the g value will cause the indication to decrease, and

(ii) a decrease in air density will decrease air buoyancy and will hence increase the indication.

However, the errors due to these two reasons are not equal, hence they do not compensate each other. Kochsiek and Wunsche [6] reported that the air buoyancy effect is almost one order of magnitude lower than that of the change in the g value.

## 6.3 Problems with Class I weighing instruments

The error $ F E_{\mathrm{g}} $ which can be tolerated in Class I instruments is 5 in $ 10^{7} $ which may occur due to a latitude change of the order of $ 0.01^{\circ} $ (which corresponds to only 1 km), hence these instruments are to be verified at the place of use only. Furthermore, the standard weights used for their verification should not have errors of more than 5 in $ 10^{7} $ , which corresponds to the mpe of Class $ \mathrm{E}_{1} $ weights [8]: for example 0.5 mg is the mpe for a 1 kg Class $ \mathrm{E}_{1} $ weight. But the highest class of weights normally provided to legal metrology services are of Class $ \mathrm{E}_{2} $ , having an mpe of 1.5 in $ 10^{6} $ , i.e. 1.5 mg for a 1 kg weight; this question also needs to be addressed. One method is to use the actual mass values of the standard weights employed in their verification. In that case the requirement is to calibrate these weights to an uncertainty less than 5 in $ 10^{7} $ . This accuracy requirement is normally achievable in most national metrology laboratories.

Any change in altitude of more than 2.5 m will entail an error of 5 in $ 1 0^{7} $ . Even temporal changes in the g value at a given place may be of the order of 5 in $ 1 0^{7} $ Hence maintenance of weighing accuracy of Class I instruments (if used as fully self-indicating instruments) will always be a problem, and so it is strongly advised that Class I weighing instruments should be used only as comparators.

## 7 Adjustment at the manufacturer's premises before transportation

## 7.1 Principle of adjustment

For a given indicating device, the indication I will be the same if (and only if) a fixed current i passes through it. Normally this current is made to pass through the indicating device via a micro potentiometer, which itself is fed by the current produced by the gravitational force mg, the weight of the body placed on the load receptor. For a body of same mass, the current produced by the force mg may vary due to a change in the g value, but by manipulating the micro potentiometer, it should be possible to allow the same current i to pass through the indicating device.

Let $ i_{1} $ and $ i_{2} $ currents respectively be produced and fed to the resistor R of the micro potentiometer when forces $ mg_{1} $ and $ mg_{2} $ act on the load receptor. By choosing resistances $ R_{1} $ and $ R_{2} $ of the potentiometer, the current i is made to pass through the indicating device, such that:

$$
R _ {1} \cdot i _ {1} = i \cdot r \mathrm {a n d} R _ {2} \cdot i _ {2} = i \cdot r
$$

$$
\mathrm {s o}, i = R _ {1} \cdot i _ {1} / r = R _ {2} \cdot i _ {2} / r, i _ {1} = i \cdot r / R _ {1} \mathrm {a n d} i _ {2} = i \cdot r / R _ {2}
$$

But $ i_{1} $ and $ i_{2} $ currents are respectively produced by $ mg_{1} $ and $ mg_{2} $ forces, giving:

$$
m g _ {1} = \mathrm {k}. i _ {1} = \mathrm {k}. i. r / R _ {1} = \mathrm {K}. I / R _ {1}
$$

Similarly:

$$
m g _ {2} = \mathrm {k}. i _ {2} = \mathrm {k}. i. r / R _ {2} = \mathrm {K}. I / R _ {2}
$$

Combining the two gives:

$$
m = \mathrm {K}. I / g _ {1} \cdot R _ {1} = \mathrm {K} \cdot I / g _ {2} \cdot R _ {2}
$$

where k and K are constants of proportionality.

It may be noted that each of $ R_{1} $ and $ R_{2} $ is less than R. Also to obtain the same indication for the given mass at two different places with different values of g, it is necessary that:

$$
g _ {1} \cdot R _ {1} = g _ {2} \cdot R _ {2}
$$

So by manipulating the micro potentiometer it is possible that a weighing instrument gives correct results at two different places with different values of $ g $

Let us consider a situation where a weighing instrument is manufactured at a place A where $ g=g_{1} $ and is to be used at another place B where $ g=g_{2} $ . If we wish to adjust it at place A to give a correct result at place B, the correct resistance $ R_{2} $ may be chosen by observing the indication only, in the manner described below.

Note that every time the micro potentiometer is adjusted or the g value changes, the zero of the indicating device will also change.

Let the current be fed to the indicating device by applying it across resistance $ R_{2} $ carrying the current $ i_{1} $ produced by the gravitational force $ mg_{1} $ at place A. The new current $ i^{\wedge} $ through the indicating device will be such that:

$$
\begin{array}{l} i ^ {\wedge} \cdot r = R _ {2} \cdot i _ {1} = i _ {1} \cdot R _ {1} \cdot g _ {1} / g _ {2} = i \cdot r \cdot g _ {1} / g _ {2} \\ \mathrm {g i v i n g} \quad i ^ {\wedge} = i \cdot g _ {1} / g _ {2} \\ \end{array}
$$

But I is strictly proportional to the current passing through the indicating device, hence the new indication $ I+\delta I $ by the modified current $ i^{\wedge} $ will be:

$$
\begin{array}{l} I + \delta I = I \cdot \left(g _ {1} / g _ {2}\right) = I \left[ 1 - \left(g _ {2} - g _ {1}\right) / g _ {2} \right], \mathrm {g i v i n g} \\ \delta I = - \left(g _ {2} - g _ {1}\right) \cdot I / g _ {2} \\ \end{array}
$$

Here the values of $ g_{2}, $ $ g_{1} $ and I are known, so the potentiometer may be adjusted in such a way that the indication is $ I+\delta I $ instead of I when the weighing instrument is adjusted at a place A (where $ g=g_{1} $ ）and used at place B (where $ g=g_{2} $ ). $ \delta I $ is approximated in terms of 0.5e.

It may further be noticed that $ \delta I $ is positive if $ g_{2}&lt;g_{1} $ and negative if $ g_{2}&gt;g_{1} $ . Therefore, the weighing instrument is advanced if the value of g is lower in the place of operation than in the place of manufacture and vice versa.

## 7.2 Practical hints for adjustment

## 7.2.1 Advancing by 0.5e

Load the weighing instrument to near maximum capacity with a standard load nominally equal to I, adjust the micro potentiometer such that I just changes by one verification scale interval, i.e. fluctuates between I and $ I+e $ . The value of P (indication prior to rounding) is given as:

$$
P = I + 0. 5 e
$$

giving the error E as:

$$
E = + 0. 5 e
$$

In other words the weighing instrument is advanced by half the value of the verification scale interval.

Now if such a weighing instrument is taken to a place where the effective g value is lower such that the error due to it is 0.5e, then the indication will be I when a standard load nominally equal to I is placed on it, thus compensating for the change in the value of g.

## 7.2.2 Retarding by 0.5e

If the weighing instrument is to be taken to a place with a higher value of g then it is initially adjusted to give a negative error (i.e. retarded). In this case the micro potentiometer is adjusted in such a way that the indication decreases by one verification scale interval value, or fluctuates between I and I-e, making $ \mathrm{P}=I-0. 5 e $

## 7.2.3 Error-free adjustment

It may be noted that for error-free adjustment of the weighing instrument, the load nominally equal to $ I+0. 5 e $ is placed on the load receptor and the micro potentiometer is so adjusted that the indication fluctuates between I and I+e.

## 7.2.4 Advancing or retarding by 1e

In order to retard the weighing instrument by one verification scale interval, the micro potentiometer is to be

adjusted in such a way that the indication fluctuates between I and I-e. To advance it, the indication should fluctuate between I+e and I+2e respectively. In each case, the load will remain nominally equal to I+0.5e.

## 8 Conclusions

The fractional rate of change in g per degree of latitude varies from 1.6 in $ 1 0^{6} $ at $ 0^{\circ} $ to 9.3 in $ 1 0^{5} $ at $ 4 6^{\circ} $ (maximum value reached at $ 4 6^{\circ} $ ). The fractional rate of change in g with respect to altitude h, in meters, is around 2 parts per ten million.

Electronic weighing instruments of all classes are affected by changes in latitude and altitude. The error due to a change in latitude depends upon the value of the latitude, and an error equal to 1/3 mpe at maximum load is taken as being significant.

A significant error will develop for every change of:

Class I: $ 0.01^{\circ} $ in latitude;

Class II: $ 0. 1^{\circ} $ at places with latitudes around $ 1 1^{\circ} $;

Class III: $ 1^{\circ} $ at latitudes 17-34 $ ^{\circ}. $

Class IIII instruments are therefore least affected by changes in latitude, however their movements are restricted and depend on the latitude of the place at which they were manufactured. For example Calcuttabased $ (23^{\circ}) $ manufactures can send their instruments to all places lying between latitudes 14-28 $ ^{\circ} $ without any significant error occurring.

For Class III instruments although the height of buildings may be ignored, altitudes of hill stations are to be taken in account. Class II scales may develop errors due to changes in height of &gt; 25 m, and Class I weighing instruments are more susceptible to changes in heights. A height change of 2.5 m may cause a significant error in Class I weighing instruments.

It has been established that it is difficult to maintain the accuracy of Class I instruments under normal environmental conditions if they are used as fully selfindicating devices.

Inter-state movement of Class III instruments is to be regulated due to changes in latitudes and altitudes.

From the above discussions it is apparent that an adjustment facility should be provided with each instrument, however fraudulent use of such a facility is to be eliminated. Firstly it should not be external. In some cases it has been observed that by placing a standard weight on the instrument and pushing a button, the instrument is automatically set to the nominal value of the weight, which led to fraudulent use since any substandard weight may be used and the instrument simply advanced. The place from where (or button by which) adjustment may be carried out is to be specified

by every manufacturer and should be such that a proper seal of a competent authority can be affixed. It should be such that without conspicuously mutilating the seal no adjustment is possible.

An adjustment facility may include any selfcalibration, auto-calibration device, program for adjustment or any other similar device which is intended for adjusting the indication. It is essential that any such device should not be employed to defraud or cheat the consumer.

## 9 References

[2] Loney, S. L.: Statics, Macmillan & Co., London, p. 319 (1912)

[3] The New Encyclopedia Britannica, Vol. 17, p. 539 (1988), Encyclopedia Britannica Inc., London

[4] OIML Recommendation R 76 (1993) Nonautomatic weighing instruments

[5] OIML Recommendation R 47 (1979) Standard weights for testing of high capacity weighing instruments

[6] Kochsiek, M. and Wunsche, W.: Testing of weighing machines dependent on the acceleration due to gravity, OIML Bulletin No. 80 (1980) p. 10

[7] Government of India, Standards of Weights and Measures (Enforcement) Act 1985, No.54

[8] OIML Recommendation R 111 (1994) Weights of classes $ E_{1}, $ $ E_{2}, $ $ F_{1}, $ $ F_{2}, $ $ M_{1}, $ $ M_{2} $ and $ M_{3} $

Authors' note:

The views expressed in this paper are those of the authors, and not those of the Government of India.

![](../figures/fig-p021-01.png)

S. V. Gupta

![](../figures/fig-p021-02.png)

P. A. Krishnamoorthy

# Calibration of compact heat meters by electrical energy measurement

T. KOVACS, T. MAGYARLAKI, G. SZILAGYI, National Office of Measures, Hungary

## Traditional measurement of heat energy

For measuring heat in a heat-exchange circuit, different types of heat meters are used and the measured energy can be expressed by the following equation:

$$
E _ {\mathrm {h}} = V \cdot \Delta T \cdot K
$$

where:

$ E_{\mathrm{h}}=\mathrm{the~measured~energy~(MJ)}; $

$ V^{"}= $ the volume of the energy-conveying liquid $ \mathrm{(m^{3})}; $

$ \Delta T= $ the temperature difference of the liquid before and after heat exchange (K);

$ K $ = the actual heat coefficient of the liquid (MJ/m $ ^{3}. $ K).

For calibration of a heat meter, these three parameters must be checked individually, their maximum permissible errors being given in OIML Recommendation R 75 Heat meters. The calibration procedure requires much more precise sub-assemblies than a single-

parameter method. To perform such calibration, the authors developed an apparatus with absolute energy measurement.

## Basic principle of the measurement

Measurement of certain physical quantities by substitution of electrical energy is a well-established concept, for example microwave, optical or radioactive radiation.

By absorption of these radiations a temperature rise occurs on the target; this temperature difference can also be produced by using a measurable electrical heating energy. In this way the measurement of unknown energy can be converted into an electrical energy measurement with high sensitivity. The accuracy of the procedure depends on the quality of substitution.

In the case of heat meter calibration the primary parameter is the measured electrical energy that is

![](../figures/fig-p022-02.png)

Fig.1 Measurement circuit

![](../figures/fig-p023-04.png)

Fig. 2 The first experimental apparatus for energy metering

transformed into heat energy. The transformer is a heat flux compensated boiler with electrical heating. The boiler is protected against heat loss in two ways: firstly by thermal insulation and secondly by means of an active compensation using a heat flux sensor with a compensation heater. The heat loss on the boiler wall can theoretically be zero if the heat flux sensor reads "0" W/m $ ^{2} $

## Arrangement of the measurement circuit

From the 380 V, 50 Hz network the boiler heater uses 1,2 and 3 kW electrical power. As shown in Fig.1, this will be integrated in time and measured as electrical energy by an electricity meter standard (2). The boiler is the part of the water circuit that has a well protected area, free of heat loss (3).

The immersion tubes for $ \Delta T $ temperature sensors of calibrated heat meters (5) are also placed in the protected area. The further part of the water circuit is indifferent from the point of view of heat loss. The flow meter part of calibrated heat meters (4), the pump (6), the flow stabilizer (7) and the cooler (8) can be mounted outside the strictly protected area. There are two different flow directions: the direction of water flow, i.e. the water circulation, and the direction of energy flow from the heater towards the cooler. This $ E_{\mathrm{e}} $ energy flow is measured electrically and compared with the individual $ E_{\mathrm{h}} $ registered heat energy by compact heat meters to be calibrated.

## Measurement process

During water circulation the electric heater is switched on until thermal equilibrium is reached. The temperature increase in the boiler $ \left( \Delta T \right) $ depends on the

![](../figures/fig-p023-05.png)

Fig. 3a The completed apparatus for heat energy calibration

![](../figures/fig-p023-06.png)

Fig. 3b The equipment in service

electrical power. The average water temperature can be achieved by regulating the cooling power. The example below shows the applied working points for calibration.

Nominal parameters of compact heat meters:

$$
Q _ {\mathrm {n}} = 1. 5 \mathrm {m} ^ {3} / \mathrm {h}
$$

$$
t _ {\max } = 9 0 ^ {\circ} \mathrm {C}
$$

Working points:

<table><tr><td>Q[l/h]</td><td>ΔT[K]</td><td>t1[°C]</td></tr><tr><td>140</td><td>3</td><td>70</td></tr><tr><td>57</td><td>15</td><td>70</td></tr><tr><td>57</td><td>30</td><td>70</td></tr><tr><td>860</td><td>3</td><td>70</td></tr></table>

$$
\Delta T = t _ {1} - t _ {2}
$$

These working points fulfill the requirements of 1,2 and 3 kW power. In the case of thermal equilibrium an energy comparison between the $ E_{\mathrm{e}} $ [kJ] electric and $ E_{\mathrm{h}} $

[kJ] heat energy is performed. The energy accumulation requires about 10 minutes. The calibration error is expressed as:

$$
E = \frac {E _ {\mathrm {h}} - E _ {\mathrm {e}}}{E _ {\mathrm {e}}} \times 100 \%
$$

where:

E = the relative error of calibrated compact heat meters in %;

$ E_{\mathrm{e}} $ = the electric energy integrated during the calibration time period in kJ or kWh;

$ E_{\mathrm{h}} $ the energy increase on compact heat meters during the calibration time period in kJ or kWh.

## Experimental assembled apparatus

Figure 2 shows the first experimental apparatus built for testing the measurement principle.

The cooler was a radiator that overheated the test lab area. The boiler (as a heat exchanger) was protected only by passive insulation and this assembly was suitable to determine the main parameters.

## Construction of the heat energy standard

The improved apparatus can be seen in Fig. 3. The heat loss prevention consists of heat flux compensation and the heat energy is dissipated by water cooling. A flow generator creates stable water flow.

Parameters of the energy standard:

<table><tr><td>Max. electric heating power</td><td>3kW</td></tr><tr><td>Flow range</td><td>30-1000l/h</td></tr><tr><td>Nominal diameters</td><td>1.2&quot;;3/4&quot;</td></tr><tr><td>Temperature range</td><td>30-90℃</td></tr><tr><td>Temperature difference</td><td>1-30K</td></tr><tr><td>Uncertainty</td><td>better than0.4%</td></tr><tr><td>Working pressure</td><td>1.6bar</td></tr><tr><td>Max. number of measured compact heat meters</td><td>5</td></tr><tr><td>Units applied at calibration</td><td>MJ,kWh</td></tr></table>

Uncertainty budget of the energy meter:

The expanded uncertainties of components with k=2 are as follows:

Electric energy U=0.2%

Heat loss under heat

flux compensation U=0.1%

Static error at

$$
U = 0. 3 \% (0. 0 1 \mathrm {K} \mathrm {a t} \Delta T = 3 \mathrm {K})
$$

$$
\text{Time measurement} U = 0. 2 \% (\mathrm {at} 1 0 \mathrm {minutes})
$$

Expanded uncertainty of energy measurement:

$$
U = \sqrt {0. 2 ^ {2} + 0. 1 ^ {2} + 0. 3 ^ {2} + 0. 2 ^ {2}} = \sqrt {0. 1 8} = 0. 4 2 \cong 0. 4 \%
$$

This estimated uncertainty is calculated for the worst case of working point combination at the comparison:

$$
t _ {1} = 7 0 ^ {\circ} \mathrm {C}
$$

$$
\Delta T = 3 \mathrm {K}
$$

$$
P = 1 \mathrm {k W}
$$

## Testing program

The authors were unable to realize a comparison on another energy standard, and were therefore obliged to find a proper comparison with the traditional calibration standards for a compact heat meter. This is the relative method using the reported traditional parameters such as temperature, temperature difference, flow measurement and enthalpy correction. Five calibration laboratories (Clorius, Ista, Kamstrup-Metro, Slovak Institute of Metrology and the OMH) took part in this program and calibrated their compact heat meters in their laboratories with the highest care. The calibrated meters were transferred to the National Office of Measures (OMH) for energy calibration. The deviations between the energy calibration of participants (home) and the OMH are given in Diagrams A-E, in line with different parameters.

## Conclusions

1 The compact heat meters fulfill the accuracy requirements of OIML R 75 both for the home and the OMH calibrations.

2 The average deviation between home and OMH calibration is 0.24 % (Diagrams A-E).

3 From the diagrams, the conclusion is drawn that in the production process of the heat meters the $ \Delta T $ calibration is the critical point, much more so than the flow meter calibration.

## Advantages of the application of the heat energy standard

- This kind of energy calibration does not require the K-value to be known (the enthalpy and density correction of water);

- There is no trouble with the calibration of the $ \Delta T $ sensor pair;

- Unknown sources of error can be revealed, e.g. the static error of the temperature sensor built into the body of the flow meter;

- The K-value of unknown conveying liquid can be determined from the measured energy;

- During the calibration process the flow meter operates at the real working temperature.

## Recommendation

On the occasion of the revision of OIML R 75 it may be appropriate to complement the calibration process with the direct energy measurement and its deduced variant, the energy simulation, as an option in the future.

The traditional calibration, producing single parameters for sub-assemblies, is economically reasonable. However the energy calibration of compact heat meters at control can assure higher efficiency.

![](../figures/fig-p025-03.png)

![](../figures/fig-p025-04.png)

![](../figures/fig-p026-07.png)

![](../figures/fig-p026-08.png)

![](../figures/fig-p026-09.png)

![](../figures/fig-p026-10.png)

T. Kovacs

![](../figures/fig-p026-11.png)

T. Magyarlaki

![](../figures/fig-p026-12.png)

G. Szilagyi

IN-DEPTH FEATURE

# An efficient metrological infrastructure benefit for industry and society

M. KOCHSIEK $ ^{*} $ and A. ODIN, Physikalisch-Technische Bundesanstalt, Braunschweig, Germany

## 1 Introduction

In all countries, a highly developed metrology system is one of the most important prerequisites for consumer protection in the fields of health, labor and the environment. It is also a precondition for trade/industry and science/technology to function efficiently.

After the Convention du Mette was founded in 1875, many industrialized countries established national metrology institutes (NMI), e.g. PTB (Germany) in 1887, Mendeleev Institute (Russia) in 1893, NPL (United Kingdom) in 1900, and NBS (USA) in 1901.
