---
pubid: OIML Bulletin 2018-02-10
issue: 2018/02
seq: 7
title: 'OIML Systems: OIML-CS, Basic and MAA Certificates registered by the BIML,
  2017.12–2018.02'
authors: []
lang: en
section: update
kind: news
era: digital-pdf
pages:
  from: 33
  to: 39
pdf_pages:
  from: 21
  to: 21
figures: []
source_pdf: oiml_bulletin_april_2018_part1.pdf
series_continuation: false
---

# OIML Systems: OIML-CS, Basic and MAA Certificates registered by the BIML, 2017.12–2018.02

20 This standard deviation comprises the errors of the measurement standard, the errors of the measuring System, the nonlinearity of the tank deformation due to the liquid pressure, other nonlinear characteristics, etc. The uncertainty evaluations of the System parameters are calculated by the equations:

(18) where Qjj are the diagonal terms of the matrix inverted to the matrix of the normal equations from (13).

The parameters of the System are the biases calculated from the decision based on the equations above. The biases must be introduced into the System and so must the corrections. The mathematical model during operation must be identical to the mathematical model in calibration. The mathematical model (equations (3) and (4)) corrected during operation gives: (20) where:

rt is the liquid density which was measured by the System (calculated from the right part of equation (19)); HGt is the liquid level which was measured by the System (calculated from the right part of equation (20)); t is the measurement number of the mass of the liquid in the tank.

Equations (19) and (20) differ from (3) and (4). The parameters of the System that were obtained from calibration and the measurement results by the automatic level gauge and pressure transmitter are entered in the right part of equations (19) and (20). In the left part of the equations (19) and (20) are the measurement results by the System.

In [1] and [5] are the simplified a priori models for evaluating the measurement uncertainty of the mass of the liquid. These models do not take into account the System calibration results and the correlation between the System parameters and their measurement results, but are considered in the new model.

As the first step it is necessary to evaluate the measurement uncertainties of the liquid level and density which are calculated using equations (19) and (20). After that the measurement uncertainties of the liquid mass may be evaluated. For this purpose, it is necessary to obtain the covariance matrix of the liquid The system of the normal equations is: Ndt + L =0 where N = BTWUB is the square matrix of the normal equations coefficients, and L = BTWU l is the vector of the constant terms of the normal equations.

The normal equations are solved by the formulas:

dt = –N–1 ⋅ L = –Q ⋅ L (13) where N–1 =Q is the inverse matrix of the normal equations.

The normal equations are solved under the main condition of the LSM:

UTWU U = min or VTWV = min (14) where W is the weights matrix of the measurements that consist of blocks inversed to qi .

After solving the normal equations, the corrections to the measured values are calculated:

(15)

## 6 Uncertainty evaluation by LSM

The value VTWV in the numerator of the right part of equation (17) is calculated using equation (16):

(16) In [4] the simplest case for evaluation of the measurement results uncertainty is described. The uncertainty evaluation using the LMS is a more difficult case, but it is only adequate for mathematical models (3) and (4).

The uncertainty evaluation using LSM starts with the evaluation of the standard deviation weight unit su by the equation:

(17) The standard deviation su is a deviation of a measuring value, the weight of which is equal to one: (19)
