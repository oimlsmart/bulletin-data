---
pubid: OIML Bulletin 2015-01-02
issue: 2015/01
seq: 2
title: Testing of exponential sweep signals with the aid of Hilbert transform
authors:
- Ingolf Bork
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 5
  to: 7
pdf_pages:
  from: 6
  to: 8
figures:
- file: figures/fig-p006-01.png
  page: 6
  bbox:
  - 961.0
  - 1641.0
  - 1883.0
  - 2366.0
  width_px: 768
  height_px: 605
- file: figures/fig-p008-01.png
  page: 8
  bbox:
  - 159.0
  - 277.0
  - 920.0
  - 903.0
  width_px: 635
  height_px: 521
- file: figures/fig-p008-02.png
  page: 8
  bbox:
  - 158.0
  - 1241.0
  - 920.0
  - 1617.0
  width_px: 635
  height_px: 313
- file: figures/fig-p008-03.png
  page: 8
  bbox:
  - 157.0
  - 2003.0
  - 921.0
  - 2380.0
  width_px: 637
  height_px: 314
source_pdf: oiml_bulletin_jan_2015.pdf
series_continuation: false
---

# Testing of exponential sweep signals with the aid of Hilbert transform

**Ingolf Bork**

## Abstract

Exponential sweep signals are used for various measurements whenever a broadband excitation is required for supplying constant energy in frequency bands of constant relative bandwidth. A method is described which enables the detection of inaccurate exponential frequency increase with time by submitting the test signal to a Hilbert transform. This mathematical procedure furnishes the time dependence of amplitude as well as the instantaneous frequency. The capability of this method is demonstrated on a 1/3 octave filter bank which should be tested by an exponential swept sine according to the standard IEC 61260. Due to the detected stepwise linearized exponential frequency increase of the generator under test, by using this generator, a correct filter bank erroneously indicates level differences of several dBs in adjacent bands.

## Introduction

For the spectral analysis of acoustic or vibration signals, for example on sound level meters, filter banks with constant relative bandwidth are used. These are, typically, octave and third octave band filters. For checking the time invariance of such filters, the standard IEC 61260 [1] recommends a sweeping sinusoidal sound signal with an exact exponential frequency increase as a test signal. With constant amplitude, this signal subsequently provides the same energy to all individual filters of the filter bank, and, therefore, all filters should indicate the same level value. This is the case if no input data are lost during signal processing (time invariant operation) and if the frequency of the test signal increases exponentially with a constant sweep rate and amplitude. A method for checking the required properties of the test signal is described below.

Swept sine signal The sweep starts at time Tstart with frequency f start and ends with frequency f end at time Tend. The frequency will therefore be:

f(t) = f start ∙ exp(r(t – Tstart )) (1) Thus, at the end of the sweep:

f end = f start ∙ exp(r(Tend – Tstart )) (2) The exponential sweep rate r, assumed to be a constant, is therefore:

(3) For the ideal exponential swept sine signal:

x(t) = A sin[ 2p —r (f(t) – f start )] (4) where f(t) is given by eq. (1) and plotted in Figure 1 for a signal of 10 s duration.

FREQUENCY Testing of exponential sweep signals with the aid of Hilbert transform INGOLF BORK Working Group 1.63 “Noise Measuring Technology”, Physikalisch-Technische Bundesanstalt, Braunschweig, Germany 5 Figure 1 Logarithmic representation of the instantaneous frequency (10 Hz ... 20 kHz) with respect to time of an exponential sweep signal (eq.(1))

![](../figures/fig-p006-01.png)

6 When applying the Hilbert transform to the signal x(t) (eq.(4)) some minor artifacts occur due to the start and stop process of the sweep in the Fourier transform which are discussed in [2] in more detail. In the following, an example is given of how a deviation from these requirements can be detected and to which extent the application of an inaccurate exponential swept sine x(t) can lead to a wrong judgement of a correct working filter bank.

Check of a generator sweep In practice, signal generators are still in use which generate the exponential sweep by piecewise linear approximation. Figure 2 shows the result of calculation of the instantaneous frequency of such a generator signal (generator: HP3325A). For a better identification of the linear sections, the frequency axis here is linear scaled.

To show the influence of the test signal, a comparison was made by applying different exponential swept sine signals to a correct time invariant 1/3 octave filter bank in a sound level meter (Norsonic NOR131). Applying a pure exponential swept sine with constant input amplitude corresponding to sound pressure level of 106 dB, a constant filter output level should be indicated. For the first generator (B&K 1051) the result is shown in Figure 3. The level displayed on the sound level meter only varies within the limits of the display resolution between 105.9 dB and 106 dB. This is the expected result for a correct exponential sweep. In contrast, using the generator with linearized exponential sweep (HP3325A), the same filter bank shows significant deviations from the expected constant values as shown in Figure 4. The use of such an inaccurate test signal inevitably leads to an incorrect assessment of a filter bank.

Discussion Although the use of exponential swept sine test signals is very common today, for example in room acoustics or electroacoustics, until now no method has been presented for verifying the validity of such measurements. The given example shows that the error in the final result is significant, when fractional octave band filters are used in connection with erroneous exponential swept sine signals. Also for other measurements using linearized exponential sweep signals for excitation, it is obvious that the energy is not equally Applying such a signal to the input of the filter bank should display a constant level for all filters after an averaging process including the complete calculation time which, especially for very low frequency bands (&lt; 10 Hz), is necessary because here the averaging requires much more time than the excitation.

A prerequisite for the validity of such a filter check is that the applied exponential sweep signal fulfills the following requirements:

the amplitude of the signal has to be constant over the whole measured frequency range;

the sweep rate r (eq.(3)) should also be constant for all frequencies.

Only if both conditions are met, the energy of the signal within each fractional-octave-filter band will be constant. To check these conditions, the properties of the Hilbert transform proved to be an appropriate means.

Hilbert transform First, the test signal has to be digitized by an AD converter. The digital time signal will be submitted to a Hilbert transform [3]–[6]. This mathematical procedure is based on the Fast Fourier transform (FFT) and provides a complex time function for the signal under test, the real part of which is the input signal x(t). Together with the calculated imaginary part of the Hilbert transform x’(t), an envelope and, thus, a timerelated amplitude signal |z(t)| (magnitude) can be generated. The complex signal z(t) is called the analytical signal:

z(t) = x(t) + j x’(t) = |z(t)| exp(f(t)) (5) The envelope |z(t)| is given by:

|z(t)| = (6) The instantaneous phase is defined as:

f(t) = arctan(x’(t)/x(t)) (7) The instantaneous frequency f inst (t) can be calculated from (7) as a function of time using:

f inst (t) = . (8) Equations (6) and (8) provide the required timedependent quantities magnitude |z(t)| and instantaneous frequency f inst (t).

7 distributed on a logarithmic frequency scale, which for example is necessary for evaluations in fractional octave band filters.

In modern FFT analyzers or signal processing systems the Hilbert transform is often implemented but unfortunately, the properties of the instantaneous frequency are hardly exploited. If the imaginary part x’(t) of the analytic signal (eq. (5)) is available, it is possible to calculate the instantaneous frequency applying equations (7) and (8). See [6] for applications in musical acoustics.

## Conclusion

The Hilbert transform algorithm is able to calculate the instantaneous frequency of exponential sweep signals for fractional octave band filters and can detect inaccurate exponential characteristics of generators. Further, the simultaneous calculation of the magnitude (envelope) vs. time enables a precise check to be made of the required properties of swept sine test signals. The example presented shows that a check of exponential swept sine test signals to be used should be mandatory. This text is an excerpt from a recently published paper [2]. -

## References

[1] IEC 61260(2014) Electroacoustics – Octave-band and fractional octave-band filters

[2] I. Bork: “Exponential Sweep Check Using Hilbert Transform”, Acta Acustica united with Acustica, Vol.100(2014) pp. 659–666

[3] N. Thrane: “The Hilbert Transform”, Technical Review No. 3, 1984, Brüel & Kjaer, BV 0015

[4] J.S. Bendat: “The Hilbert Transform and Applications to Correlation Measurements”, Brüel & Kjaer, 1985, BT0008

[5] A.V. Oppenheim, R.W. Schafer: “Discrete-time signal processing”, Prentice-Hall 1989

[6] I. Bork, T. Elfrath: “Momentanfrequenzmessung mit Hilbert-Transformation”, Acustica 67, (1988), pp. 149–151 Figure 2 Measured instantaneous frequency of a piecewise linearized exponential sweep, plotted on a linear frequency scale Figure 3 Correct result of a filter bank in a sound level meter excited with a pure exponential sweep signal (generator B&K 1051) Figure 4 Incorrect result of the same filter as in Figure 3 by using a linearized exponential sweep signal (generator HP 3325A) 0 0.5 1 1.5 2 2.5 3 0.2 0.4 0.6 0.8 1 1.2 1.4 1.6 1.8 2 x 104 t / s f(t) / H z

![](../figures/fig-p008-01.png)

![](../figures/fig-p008-02.png)

![](../figures/fig-p008-03.png)
