---
pubid: OIML Bulletin 1997-03-05
issue: 1997/03
seq: 5
title: Analysis and optimization of vortex flow meters with acoustical clamp-on vortex
  detection
authors:
- B. Menz
lang: en
section: technique
kind: article
era: image
pages:
  from: 24
  to: 30
figures:
- file: figures/fig-p026-01.png
  page: 26
  bbox:
  - 186.0
  - 318.0
  - 887.0
  - 682.0
  width_px: 1232
  height_px: 640
- file: figures/fig-p026-02.png
  page: 26
  bbox:
  - 341.0
  - 1905.0
  - 720.0
  - 2300.0
  width_px: 667
  height_px: 695
- file: figures/fig-p027-01.png
  page: 27
  bbox:
  - 274.0
  - 302.0
  - 1278.0
  - 791.0
  width_px: 1765
  height_px: 860
- file: figures/fig-p028-01.png
  page: 28
  bbox:
  - 163.0
  - 1208.0
  - 1061.0
  - 1750.0
  width_px: 1578
  height_px: 953
- file: figures/fig-p028-02.png
  page: 28
  bbox:
  - 974.0
  - 300.0
  - 1877.0
  - 894.0
  width_px: 1588
  height_px: 1045
- file: figures/fig-p028-03.png
  page: 28
  bbox:
  - 976.0
  - 1925.0
  - 1873.0
  - 2417.0
  width_px: 1577
  height_px: 865
- file: figures/fig-p029-01.png
  page: 29
  bbox:
  - 112.0
  - 296.0
  - 1010.0
  - 801.0
  width_px: 1579
  height_px: 888
- file: figures/fig-p029-02.png
  page: 29
  bbox:
  - 115.0
  - 1102.0
  - 1006.0
  - 1611.0
  width_px: 1567
  height_px: 895
- file: figures/fig-p029-03.png
  page: 29
  bbox:
  - 114.0
  - 1889.0
  - 994.0
  - 2394.0
  width_px: 1548
  height_px: 888
- file: figures/fig-p000-03.png
  page: 0
  bbox:
  - 984.0
  - 298.0
  - 1888.0
  - 789.0
  width_px: 1589
  height_px: 863
- file: figures/fig-p000-04.png
  page: 0
  bbox:
  - 985.0
  - 1095.0
  - 1891.0
  - 1603.0
  width_px: 1592
  height_px: 893
- file: figures/fig-p000-05.png
  page: 0
  bbox:
  - 982.0
  - 1887.0
  - 1884.0
  - 2392.0
  width_px: 1586
  height_px: 888
- file: figures/fig-p001-02.png
  page: 1
  bbox:
  - 119.0
  - 287.0
  - 980.0
  - 790.0
  width_px: 1514
  height_px: 884
- file: figures/fig-p001-03.png
  page: 1
  bbox:
  - 124.0
  - 1076.0
  - 1019.0
  - 1576.0
  width_px: 1573
  height_px: 879
- file: figures/fig-p001-04.png
  page: 1
  bbox:
  - 667.0
  - 1846.0
  - 1004.0
  - 2274.0
  width_px: 592
  height_px: 753
- file: figures/fig-p001-05.png
  page: 1
  bbox:
  - 1090.0
  - 1854.0
  - 1425.0
  - 2274.0
  width_px: 589
  height_px: 739
- file: figures/fig-p002-03.png
  page: 2
  bbox:
  - 169.0
  - 290.0
  - 496.0
  - 713.0
  width_px: 575
  height_px: 743
source_pdf: oiml-bulletin-jul-1997.pdf
series_continuation: false
---

B. MENZ and M. DITTES, Institute of Measurement and Control, University of Karlsruhe, Germany

## Abstract

Vortex flow meters with acoustical clamp-on vortex detection can be described by a simple model of signal formation and signal analysis which is derived in this article. The relevant parameters of the system that are specific to the ultrasonic sensor principle are the phase fluctuation of the ultrasonic wave and the amplitude of the signal of interest. The phase fluctuation which increases with the growing width of the bluff body depends linearly on the Reynolds number. To a large extent it is independent of the inner pipe diameter, as well as of the axial distance between the sensors and the bluff body. The effect of ultrasonic disturbances which are propagating through the pipe wall and of multiple reflections in the fluid are suppressed by appropriate demodulation procedures. Additionally, they reduce the sensitivity to external disturbances (such as vibrations of the pipe) at the same time.

By an appropriate choice of the sensor parameters and adapted signal processing, it is possible to set up flowmeters with acoustical vortex detection with a dynamic range and accuracy comparable to conventional vortex meters. The clamp-on principle prevents direct contact between sensors and fluid and enables replacement of the sensors without direct intervention in the process.

## 1 Introduction

Flow meters applying the vortex principle utilize a bluff body located in the fluid in order to produce vortex shedding, the frequency of which is assumed to be proportional to the volumetric flow within a certain range of the Reynolds number.

Vortex meters, which in 1993 only occupied a 5.3 % share of the market, are expected to increase by about 12 % annually [1]; thus they belong to the group of flow gauges with the highest growth rate. Since they work independently of the electrical conductivity of the fluid, they supplement magnetic inductive flowmeters (which are restricted to conducting fluids).

The relevant parameters of a vortex meter are the geometry of the bluff body in combination with the flow area, as well as the principle which is applied to detect the vortex frequency. The shape of the bluff body has to be optimized in order to achieve stationary vortex shedding down to small Reynolds numbers. The distinctive measuring principles used to estimate the vortex frequency are based on the measurement of pressure or velocity, which are modulated by the vortices behind the bluff body. Acoustical vortex detection, if realized using the clamp-on technique, possesses the unique advantage that it enables a measurement to be made without direct contact with the fluid, which is an essential advantage when measuring the flow of corrosive fluids. Besides this, the simple and robust sensors can be exchanged without dismantling the meter, which avoids expensive interruptions of the process [2,3].

## 2 Measurement principle

The harmonically excited transmitter T emits an ultrasonic cw-signal into the fluid (Fig.1). The vortices which are induced by the bluff body B within the streaming fluid lead to a phase modulation of the ultrasonic wave. With gaseous fluids an additional amplitude modulation occurs; this results from density gradients induced by the vortices leading to time and

![](../figures/fig-p026-01.png)

Fig.1 Acoustical vortex detection applying ultrasound

space dependent diffraction effects as well as alternations of the absorption coefficient. Concerning liquids, which are considered in this article, this effect can be neglected due to their small compressibility.

The phase modulated signal detected by the receiver R is being coherently phase-demodulated (PD). Subsequently, the frequency of the phase modulation which corresponds with the wanted vortex frequency $ f_{\mathrm{v}}^{*} $ is estimated (FE). With $ f_{\mathrm{v}}^{*} $ , the known Strouhal number St, the width of the bluff body b and the flow area A the volumetric flow $ Q^{*} $ can be determined:

$$
Q ^ {*} = \frac {A b}{S t} f _ {\mathrm {v}} ^ {*}
$$

The dimensionless Strouhal number St describes the influence of the shape of the bluff body and of the remaining flow area on the vortex frequency.

## 2.1 Signal formation

Once the sensors are connected using the clamp-on technique, the transmitted wave, which in the following is described by the exciting signal $ u_{1}(t) $ , has to be emitted into the fluid passing through the pipe wall (see Fig. 2).

![](../figures/fig-p026-02.png)

Fig.2 Clamp-on principle and sound propagation

Due to the discontinuity of the impedances between pipe and fluid, a part of the ultrasonic signal propagates

circumferentially within the pipe. Thus the received signal $ u_{2} ( t ) $ is built by the phase-modulated fluid component $ u_{2 1} ( t ) $ and the unmodulated pipe component $ u_{2 2} ( t ) $:

$$
u _ {1} (t) = \bar {u} _ {1} \sin \omega_ {0} t
$$

$$
u _ {2} (t) = \bar {u} _ {2 1} \sin \left(\omega_ {0} t + \varphi_ {0} + \varphi_ {\mathrm {v}} (t)\right) + \bar {u} _ {2 2} \sin \left(\omega_ {0} t + \varphi_ {2}\right)
$$

$ \varphi_{0} $ is the phase shift resulting from the acoustical path between transmitted and received waves; it depends on the distance between transmitter and receiver as well as on the sound velocities in the pipe wall $ c_{\mathrm{pipe}} $ and the fluid $ c_{\mathrm{fluid}} $ . With the assumption of a harmonical modulation the phase shift $ \varphi_{\mathrm{v}}(t) $ which is caused by the vortices can be described as

$$
\varphi_ {\mathrm {v}} (t) = \bar {\varphi} \sin \omega_ {\mathrm {v}} t
$$

where $ \overline{\varphi} $ represents the amplitude of the phase modulation and the radian frequency of the vortex shedding $ \omega_{v}=2\pi f_{v} $ is the required value.

With little expense, the ratio between the amplitudes of the signal of interest $ \bar{u}_{2 1} $ and the unwanted signal $ \bar{u}_{2 2} $ can be increased by acoustically matching the thickness $ d_{\mathrm{pipe}} $ of the pipe wall between the transducers and the fluid to the acoustical wave length in the pipe $ \lambda_{\mathrm{pipe}} $ With an effective thickness of

$$
d _ {\mathrm {p}} \approx n \frac {\lambda_ {\mathrm {p i p e}}}{2} = n \frac {c _ {\mathrm {p i p e}}}{2 f _ {0}}, n \in N
$$

the pipe acts as an acoustical matching layer, resulting in an experimentally proved increase in the effective signal amplitude by a factor of 8-10 [4]. Since with common pipe materials and practically relevant ultrasonic frequencies $ ( f_{0}=0. 5-5 $ MHz), $ d_{\mathrm{p}} $ takes minimal values （ n=1 ） of 0.5-5 mm; this matching can easily be realized by slightly reducing the thickness of the pipe wall or by attaching additional thin matching layers.

The sound propagation, illustrated in Fig. 2, represents a rough simplification of the real situation. The limitation of the acoustical absorption in the pipe wall leads to a circulating wave propagation in both circumferencial directions, which partially results in standing waves. Multiple reflections within the fluid at the pipe wall lead to similar phenomena. In order to examine the effects of these complex superpositions on the measuring system, one can make use of their strong frequency sensitivity: after multiple reflections within the fluid and multiple propagations through the pipe wall respectively, the wave components are solely superimposed constructively with a discrete ratio between the length of the acoustical path and the

![](../figures/fig-p027-01.png)

Fig.3 Normalized received signal amplitude $ \bar{u}_{2} / \bar{u}_{2,\max} $ dependent on the transmitted frequency $ f_{0} $

wavelength. If the transmitted frequency $ f_{0} $ is varied, the magnitude of this effect changes and the same happens with the received signal amplitude (see Fig. 3). With Plexiglas pipes the difference in the acoustical impedances between fluid and pipe wall is relatively small $ (Z_{0},_{\mathrm{Plexiglas}}/Z_{0},_{\mathrm{water}} \approx 2. 2 $ with $ T=20^{\circ}\mathrm{C} $ ). Thus a substantial part of the ultrasonic wave intensity propagates directly from the transmitter through the fluid to the receiver and the received signal amplitude contains a non-frequency-sensitive direct component on which is superimposed the frequency-dependent component resulting from the indirect propagation. The experimentally determined difference between the frequencies with maximum amplitudes corresponds with the theoretical differences $ \Delta f_{0} $ in consideration of the inner pipe diameter d and it is independent of the pipe material:

$$
\Delta f _ {0} = \frac {c _ {\mathrm {f l u i d}}}{2 d}
$$

In contradiction to the assumptions published so far, which assume a dominant propagation of unwanted signals through the pipe wall, through this the high influence of the reflections within the fluid is verified. Due to the high difference of the impedances with metal pipes (e.g. $ Z_{0} $ $ \mathrm{Z}_{0} $ $ \mathrm{Z}_{0} $ $ \mathrm{water} $ $ \approx $ 24.7 with $ T=20 $ $ ^{\circ}\mathrm{C} $ ） the non-frequency-sensitive component is smaller. $ \bar{u}_{2} $ shows significant maxima with the differences in frequency as described by equation (6) but the periodicity is disturbed by the increasing component of the propagation through the pipe wall, which is additionally damped less in comparison to a Plexiglas pipe $ (\alpha_{\mathrm{brass}} / \alpha_{\mathrm{Plexiglas}} \approx 0.08). $

By applying the following realistic assumptions, the description of this complex wave propagation can be reduced to the signal model presented in Fig. 2.

Notes:

- Signals circulating once or several times within the pipe wall are not phase-modulated and therefore they can be described by the signal $ u_{2 2} ( t ). $

- The reflected component of a signal propagating in the fluid in a radial direction is being modulated once more while crossing the vortices. The technical relevant flow rates are very small in comparison to the speed of sound in the fluid and therefore the reflected component crosses approximately the

same vortices as the incident wave. As a result, the amplitudes of two successive phase modulations are nearly identical, their signs are inverted and by neglecting the sound attenuation, the effects of the two propagations eliminate each other. Thus a signal reflected once or several times that arrives at the receiver, possesses the same phase modulation as the signal propagating directly from the transmitter to the receiver.

Consequently, the multiple reflections and propagations, which are not exactly known in practical applications of the flow meter, do not essentially violate the assumption within the modeling of equation (3).

## 2.2 Signal processing

In order to estimate the flow rate using equation (1) the vortex frequency $ f_{v}^{*} $ has to be derived from the phase-modulated high frequency signal. The required phase demodulation, which transforms $ u_{2}(t) $ to the low-frequency range of the vortex frequency, is considered exemplary by an analog demodulation: the received signal $ u_{2}(t) $ is multiplied with a reference signal proportional to $ u_{1}(t): $

$$
u _ {\mathrm {m}} (t) = k u _ {1} (t) u _ {2} (t)
$$

By applying an addition formula one obtains with equations (2) and (3)

$$
\begin{array}{l} u _ {\mathrm {m}} (t) = c _ {1} \cos \left(\varphi_ {0} + \varphi_ {\mathrm {v}} (t)\right) + c _ {2} \cos \varphi_ {2} - c _ {1} \cos \left(2 \omega_ {0} t + \varphi_ {0} + \right. \\ \varphi_ {\mathrm {v}} (t)) - c _ {2} \cos \left(2 \omega_ {0} t + \varphi_ {2}\right) \\ \end{array}
$$

with $ c_{1}=\frac{\bar{u}_{1}\bar{u}_{21}}{2} k $ and $ c_{2}=\frac{\bar{u}_{2}\bar{u}_{22}}{2} k $

By means of a bandpass filter the common and high frequency components are suppressed and the demodulated signal obtained is

$$
\begin{array}{l} u _ {\mathrm {d}} (t) = c _ {1} \cos \left(\varphi_ {0} + \varphi_ {\mathrm {v}} (t)\right) \\ = c _ {1} \cos \left(\varphi_ {0} + \bar {\varphi} \sin \left(\omega_ {\mathrm {v}} t\right)\right) \\ \end{array}
$$

As the phase demodulation eliminates the influence of the non-modulated components, the unwanted signals resulting from the sound propagation in the pipe wall do not disturb the measurement. At the same time low-frequency disturbances of the installation, which do not result in a phase modulation of the ultrasonic wave (e.g. relatively slow mechanical vibrations of the pipe), are rejected.

In order to estimate the vortex frequency from the spectrum of the demodulated signal, $ u_{\mathrm{d}}(t) $ must possess a sufficiently high amplitude, which is achieved by strong phase fluctuations $ \overline{\varphi} $ and a high sensitivity of the cosine function of equation (9) according to $ \varphi_{\mathrm{v}}(t). $

![](../figures/fig-p028-01.png)

![](../figures/fig-p028-02.png)

Fig.4 Sensitivity of the phase demodulation with analog multiplication

Fig. 5 Amplitude spectrum of the phase-demodulated signal

signal $ u_{1}^{*} $ which is applied for the demodulation and the received signal $ u_{2}(t) $ to a given value by controlling the reference signal frequency. Independence of the working point is realized by I/Q-demodulation, in which the received signal is multiplied by the reference signal $ u_{1}^{*}(t) $ and at the same time in another channel by the reference signal which was shifted by $ \pi/2 $ . Thus the sensitivities of these two channels are also shifted by $ \pi/2 $ and by adequate combination a constant sensitivity is achieved [5].

The following frequency estimation determines the vortex frequency from the spectrum of $ u_{\mathrm{d}}(t) $ . This operation (which has to be realized within every vortex meter) can be implemented by a gated counter, by a Fourier transformation with an estimation of the maximum or by a PLL which is tuned to the lowfrequency range of the vortices $ f_{\mathrm{v}} $ [6].

In order to achieve high sensitivity an operation near the optimum working point $ \varphi_{0,\mathrm{opt}} $ is required (see Fig. 4), otherwise the sensitivity decreases severely. With a distance of $ \pi/2 $ from $ \varphi_{0,\mathrm{opt}} $ , the sensitivity is at a minimum and additionally a frequency doubling occurs, which would lead to an erroneous measurement with the estimation of twice the vortex frequency (see Fig. 5).

As a result of the strong dependency of the phase $ \varphi_{0} $ on the pipe geometry, as well as on the speed of sound within the pipe and the fluid, $ \varphi_{0} $ is a priori unknown. This makes it necessary to track the working point or to apply a demodulation principle, which works independently of the working point. Automatic tracking is realized by a phased locked loop (PLL) which has to be tuned to the high ultrasonic frequency $ f_{0} $ . The PLL adjusts the phase difference between the reference

![](../figures/fig-p028-03.png)

Fig.6 Dependency of the phase shift amplitude $ \bar{\varphi} $ on the relative bluff body width $ \varepsilon $ （ $ d=50 $ mm)

![](../figures/fig-p029-01.png)

Fig.7 Dependency of the phase shift amplitude $ \bar{\varphi} $ on the inner pipe diameter d $ \left( \varepsilon=0.3 \mathrm{~mm} \right) $

![](../figures/fig-p029-02.png)

Fig. 8 Dependency of the phase shift amplitude $ \bar{\varphi} $ on the relative axial distance between bluff body and transducers $ \Delta L / d $ $ \varepsilon=0.3 $ mm, $ d=50 $ mm)

![](../figures/fig-p029-03.png)

Fig. 9 Estimated vortex frequency $ f_{v}^{*} $ dependent on the relative bluff body

## 3 Phase fluctuation

As it is evident from equation (9), the relevant factors which influence the ultrasonic system are the amplitudes of the effective signal $ ( c_{1} ) $ and of the phase fluctuation $ (\overline{\varphi}) $ . A strong effective signal is attainable by means of an acoustical matching. In the following, the influence of different parameters on $ \overline{\varphi} $ is demonstrated by the results of a variety of measurements.

The dependency on the phase fluctuation on the Reynolds number Re is shown in Fig. 6. With a given ratio $ \varepsilon $ of bluff body width and inner pipe diameter, $ \overline{\varphi} $ increases nearly linearly with Re. The corresponding gradient rises with increasing $ \varepsilon $ , resulting in substantially higher phase fluctuations. As the remaining cross-sectional area of the flow decreases with the increasing bluff body width (which results in a higher flow resistance of the flow meter) $ \varepsilon $ can not be enlarged to an unlimited extent.

The modification of the inner pipe diameter d (with $ \varepsilon= $ constant) has almost no effect on the gradient of the function $ \overline{\varphi}(Re) $ (see Fig. 7), which results from two distinctive phenomena: while d decreases, the acoustical path of the effective signal in the fluid becomes smaller. At the same time, the velocity of the vortices increases and consequently the phase shift per unit length rises. The two effects compensate each other, resulting in an almost unchanged phase fluctuation.

By varying the normalized distance from the bluff body to the sensors $ \Delta L / d $ the amplitude of the phase fluctuation essentially does not change (see Fig. 8). Thus in contrast to other principles of ultrasonic flow measurement [7], this method is proved to be very insensitive to inaccuracies of the sensors' position.

## 4 Accuracy

In the following, the dependency on the achievable accuracy of the presented flow meter on relevant parameters will be demonstrated by the influence of the relative bluff body width $ \varepsilon $ and the inner pipe diameter $ d. $

The plot in Fig. 9 of the detected vortex frequency $ f_{\mathrm{v}}^{*} $ over the Reynolds number Re (measurement time 800 ms) shows the linear dependency which is specific to the vortex principle, and the slope of which decreases with increasing $ \varepsilon $ . With large bluff body widths $ (\varepsilon\geq 0.2) $ the vortex frequency $ f_{\mathrm{v}}^{*} $ is additionally influenced by the remaining cross-sectional area of the flow and thus the slope does not increase further. The relative deviations $ \Delta K $ of the measured values from the regression line describe the error of the flow measurements if a

constant Strouhal number is assumed and if equation (1) is applied (see Fig.10, mean value of 5 measurements per Reynolds number). Applying the optimum bluff body width of $ \varepsilon=0. 2 $ a relative error of $ \pm0. 7 5 \% $ can be achieved within a measuring range down to $ Re_{\mathrm{min}}=8 7 2 0 $ . Assuming that the dependency on the Strouhal number on Re is known, the systematic deviations of the linearity can be eliminated easily by applying a calibration table. The remaining errors result from stochastic fluctuations of the measurement. The corresponding variation coefficients $ \rho $ (which are the standard deviations related to the corresponding mean value) dependent on the relative bluff body width $ \varepsilon $ are plotted in Fig.11. With sufficiently high $ \varepsilon $ , the variation coefficients down to small Reynolds numbers are within an error tolerance of $ \pm0. 7 5 \% $ .

The high deviations from the linearity within very small Re result from the increasing variations of the Strouhal number with decreasing Re and thus they are specific to the vortex principle.

The high variation coefficients, which occur with small $ \varepsilon $ and very small Re, can be explained by the instationarities of the vortex shedding, and so they are also a result of the principal limit of vortex meters [8].

If pipes with constant thickness are considered, with decreasing inner pipe diameter and constant $ \varepsilon $ the ratio between the cross section of the pipe wall and the flow area enlarges and the difficulties of the clamp-on principle, which are generally considered to be the coupling of the ultrasound to the fluid, as well as the propagation through the pipe wall, should increase. In contradiction to this, Figs. 12-14 do not show a significant decrease in accuracy with a declining inner pipe diameter. The expected disturbances are suppressed by effective coupling and appropriate signal processing.

Assuming that the measuring system is optimized to the parameters derived in section 2, the measuring range and accuracy are entirely limited by quantities which are generally specific to the vortex principle. Thus it is demonstrated that by applying acoustical vortex detection, the accuracy and dynamic range of conventional vortex meters is achievable.

Since with comparable expense of manufacturing a high operational robustness and minimum maintenance problems are achieved, this is a competitive alternative to conventional detection principles.

## 5 References

![](../figures/fig-p000-03.png)

Fig.10 Relative deviation from the linearity $ \Delta K=(f_{\mathrm{v}}^{*}-f_{\mathrm{lin}})/f_{\mathrm{lin}} $ dependent on the

![](../figures/fig-p000-04.png)

Fig.11 Variation coefficient $ \rho $ dependent on the relative bluff body $ \varepsilon $ （ $ d=50 $ mm)

![](../figures/fig-p000-05.png)

Fig.12 Estimated vortex frequency $ f_{\mathrm{v}}^{*} $ dependent on the inner pipe diameter $ d $

![](../figures/fig-p001-02.png)

Fig.13 Relative deviation from the linearity $ \Delta K=(f_{\mathrm{v}}^{*}-f_{\mathrm{lin}})/f_{\mathrm{lin}} $ dependent on

![](../figures/fig-p001-03.png)

Fig.14 Variation coefficient $ \rho $ dependent on the inner pipe diameter d $ \left( \varepsilon=0.3 \mathrm{~mm} \right) $

[2] Menz, B.: An Intelligent Flowmeter Fusing Vortex Frequency and Vortex Transit Time Measurements, accepted for publication: XIV IMEKO World Congress 1997, Finland

[3] Lynnworth, L. C.: Ultrasonic Measurement for Process Control, Academic Press Inc. San Diego 1989.

[4] Gatke, J.: Probleme der Schwingerankopplung bei akustischen Durchflußmessern in Clamp-on-Ausführung; Messen-Steuern-Regeln (msr) 56 (1991) 5,211-217.

[5] Stadler, E.: Modulationsverfahren, Vogel Verlag Würzburg 1993.

[6] Bluschke, F.; Meyr, H.: Parametrische Frequenzschätzung zur Auswertung von Vortex-Signalen, Technisches Messen (tm) 56 (1989) 12, 470-476.

[7] Fiedler, O.: Strömungs- und Durchflußmeßtechnik, Oldenburg Verlag München 1992.

[8] Gatzmanga, H.; Breier, A.: Untersuchung zur Parameterabhängigkeit des Durchfluß-Frequenzverhaltens bei Vortex-Zahlern; Technisches Messen (tm) 61 (1994) 9, 359-364.

## Contact address:

Dipl.-Ing. Bernhard Menz, P. O. Box 6980, 76128 Karlsruhe, Germany.

Tel.:+497216083602 Fax:+49721661874;

E-mail: menz@mrt.mach.uni-karlsruhe.de

![](../figures/fig-p001-04.png)

Bernhard Menz

![](../figures/fig-p001-05.png)

Markus Dittes

Institut für Mess- und Regelungstechnik

Universität Karlsruhe, Germany

![](../figures/fig-p002-03.png)
