---
pubid: OIML Bulletin 2012-02-07
issue: 2012/02
seq: 7
title: Uncertainty analysis of custody transfer operations with upright cylindrical
  tanks
authors:
- Luiz Gustavo do Val and Abdullah Saleh Al-Hijji
lang: en
kind: article
era: digital-pdf
figures: []
source_pdf: oiml_bulletin_apr_2012.pdf
series_continuation: false
---

# Uncertainty analysis of custody transfer operations with upright cylindrical tanks

**Luiz Gustavo do Val and Abdullah Saleh Al-Hijji**

## 1 Abstract

Tank gauging is one of the methods used to determine the quantity of a hydrocarbon contained in a storage tank. Many tank gauging operations are performed daily around the world, often involving large amounts of money in custody transfer operations. In each transaction there is a risk of money loss for the buyer or seller and this risk may be quantified by the uncertainty analysis of the transferred volume. The uncertainty analysis will show for the buyer and seller the necessity to accept the risk for each transaction. It can also show a possible need for change in the measurement process, e.g., in-line measurement. This paper discusses a number of issues associated with the uncertainty of volume measurement in upright cylindrical tanks with floating roofs. It includes the analysis and discussion of the process of determining tank volumes and the overall uncertainty of the transferred volume with upright cylindrical tanks. It also includes a discussion of the influence and relevance of each measurement variable on the overall uncertainty of the transferred volume, to provide the tank operators with insight in determining the most important variables in the process of transferring volume by a tank. Finally, the uncertainty analysis is validated by the Monte Carlo method since there are many correlated uncertainties in the process of transferring volume by a tank. The results show that, when the correlated uncertainties are considered in the modeling, the final uncertainty of the transferred volume is reduced drastically. A value of ±0.10 % (k = 2) can be achieved. Therefore, a tank can also be used as a standard to verify metering systems of OIML R 117 accuracy class 0.3 and 0.5.

## 2 Introduction

The use of upright cylindrical tanks for storing liquid petroleum products is a very common practice among petroleum companies around the world. To determine the volume of liquid in these tanks, these companies have installed many different types of tank volume measurement systems. The volume can be determined either by manually gauging the tank or by using an automatic gauging system installed on the tank. These different approaches have driven the industry to establish standard volume measurement calculation methodologies for petroleum products, for example, API MPMS 12.1.1, [1]. This standard describes the procedures and standardizes the volumetric and mass calculation of crude oil, petroleum products, and petrochemical products that are stored in tanks.

The methodologies for measurement of the transferred volumes are based on complex calculations with numerous variables that many times are correlated through the use of the same instrument during the opening and closing measurements. These include, for example: the height measurement, the tank’s volumetric table, the temperature measurement, the use of the same correlation to calculate the effect of liquid temperature, and so on. The resulting transferred volume measurement is a function of all these variables, and the associated uncertainty of the measurement is a function of the uncertainty of each variable associated with their correlations.

## 3 Methodology

### 3.1 Calculation procedures to determine the net

standard volume (NSV) The methodologies to determine the tank volume are typically based on the American Petroleum Institute (API) standards, more specifically here, the “API MPMS Chapter 12 – Calculation of petroleum quantities – Section 1: Calculation of static petroleum quantities – Part 1: Upright cylindrical tanks and marine vessels” [1]. In the field, the desired volumetric quantity to be determined is the net standard volume (NSV) of liquid in a tank. Its determination is based on data from online tank instrumentation or manual measurements, along with data from tank strapping tables. The base temperature to be utilized in the calculations may be 60 °F, 15 °C or 20 °C.

The process of determining the NSV is outlined:

1. Determination of gross observed volume (GOV):

a. Determination of total observed volume (TOV).

b. Determination of free water (FW) and sediments.

UNCERTAINTY Uncertainty analysis of custody transfer operations with upright cylindrical tanks LUIZ GUSTAVO DO VAL, Metering Engineer, Saudi Aramco, P&CSD/ PASD/CMU ABDULLAH SALEH AL-HIJJI, Mechanical Engineer, Saudi Aramco, CRDD/ ED/TSU 24

25 a correction factor is determined to account for the volumetric effects of tank steel expansion or contraction due to temperature. CTSh can be calculated by eq. (3):

(3) where:

a = linear coefficient of expansion per °C of tank shell material. = 0.000 011 2 for mild carbon steel (Table 4 in API MPMS Chapter 12.1.1) or may be obtained from the strapping table.

DT may be calculated by eq. (4):

(4) TSh, may be determined by eq. (5):

(5) where:

TL = tank liquid average temperature (in °C), determined by measurement.

Ta = ambient air temperature around tank (in °C), determined by measurement.

Tb = tank base temperature (in °C), from the strapping table = 15 °C.

d) FRA (in liters) is the floating roof adjustment. This is the volumetric adjustment made to the GOV based on the displacement of liquid due to roof weight.

FRA may be determined by eq. (6). Floating roof correction will be less accurate if the liquid level falls inside the floating roof’s critical zone. So, operation in this zone is avoided. Roof corrections are not applicable for volumes below the critical zone.

(6) where:

MROOF = the mass of the roof in kg, from the strapping table or tank vendor data.

r15 = the density of the product at 15 °C. In this paper the density is considered constant during the opening and closing readings of the tank.

CTL = correction for temperature of the liquid. It corrects for a volume at an observed temperature to a standard temperature. This is the same as VCF. The equation can be found in API MPMS 11.1, [2].

### 3.1.2 Volume correction factor (VCF or CTL)

The API method of determining the VCF or CTL is by using tables published in the API MPMS Chapter 11.1: c. Determination of the correction factor for the effect of temperature on the shell of the tank (CTSh).

d. Determination of the floating roof adjustment (FRA).

2. Determination of volume correction factor (VCF or CTL).

3. Determination of gross standard volume (GSV).

4. Determination of the correction for sediment and water (CSW).

5. Determination of NSV.

### 3.1.1 Gross observed volume (GOV)

The API equation for GOV (in liters) is given by eq. (1): (1) where:

a) TOV is the observed volume that is derived with the level instrument measurement, using linear interpolation of the strapping table level and volume values from the tank table (strapping table). TOV (in liters) is given by eq. (2):

(2) where:

LM = the measured level (actual level in meters).

VTTB = volume value from tank table below measured level (in liters).

VTTA = volume value from tank table above measured level (in liters).

LTTA = level value from tank table above measured level (in meters).

LTTB = level value from tank table below measured level (in meters).

b) FW (in liters) is the adjustment for the presence of free water and tank bottom sediment. It is determined by performing a free water level measurement, and utilizing the TOV equation and tank strapping table to determine FW volume. In this paper this adjustment will be considered zero assuming the tank has been drained before the official transfer.

c) CTSh is the correction factor for the effect of temperature on the shell of the tank. The tank steel temperature is approximated by using both the temperature of the liquid inside the tank and the outside ambient air temperature. The resulting tank steel temperature is compared to the tank steel reference temperature (from the strapping table) and

26

### 3.2 Calculation procedures to determine the

transferred volume (TV) The quantity to be determined is the transferred volume (TV) of the tank. This transferred volume (in liters) or the displacement volume can be calculated by eq. (12) or eq. (13):

(12) (13) where:

CL = closing reading.

OP = opening reading.

The values of NSV and GSV may be calculated through equations eq. (9) or eq. (11) applied to closing or opening reading.

### 3.3 Uncertainty analysis techniques

Whenever a measurement of volume (or displaced volume) is made, the value obtained is simply the best estimate that can be obtained of the volume or quantity. In practice, the volume or quantity could be slightly greater or less than this value and the uncertainty characterizes the range of values within which the volume or quantity is expected to lie with a specified confidence level.

The Guide to the Expression of Uncertainty in Measurement (GUM) [3], is the authoritative document on all aspects the evaluation of uncertainty and should be referred to in any situation where other international standards do not provide enough depth or detail. In particular, Annex F to the GUM gives guidance on evaluating uncertainty components.

The implementation of the GUM starts with the analysis of the mathematical model of measurement (the measurement equation itself) that includes all contributions relevant to the test or calibration. The overall uncertainty is then estimated by the law of uncertainty propagation, following the identification and quantification of individual uncertainty of influence factors.

The Joint Committee for Guides in Metrology (JCGM) recently published a supplement to the GUM presenting a Monte Carlo method for uncertainty analysis [4]. This is an alternative method that was not covered when the GUM was first launched in 1993. With the computing power available nowadays, even in personal computers, it has become feasible to perform an uncertainty analysis directly by a Monte Carlo simulation for a result that is a function of multiple Determination of volume correction factors. Table 54B contains volume correction factors for the product analyzed with densities in kg/m3 and tank liquid temperature in °C. The volume correction factor in the table that corresponds to these two values is used as the CTL in the calculation of the floating roof adjustment and gross standard volume. The CTL can also be calculated by eq. (7):

(7) where:

aT = thermal expansion coefficient of the liquid (1/°C). It can be determined by eq. (8):

(8) where:

K0, K1, K2 = constants, depending on the type of product. In this paper the following values are used: K0 = 186.969 6, K1 = 0.486 2, K2 = 0.

### 3.1.3 Gross standard volume (GSV)

The GSV (in liters) can be calculated by eq. (9):

(9)

### 3.1.4 Correction for sediment and water (CSW)

The CSW can be calculated by eq. (10):

(10) where:

S&W % = percentage of sediment and water in the liquid.

### 3.1.5 Net standard volume (NSV)

The NSV (in liters) can be calculated by eq. (11):

(11) The NSV represents the total volume of all liquid, excluding sediment and water and free water, corrected by the appropriate volume correction factor (CTL) for the observed temperature to a standard temperature of 15 °C. In this paper, CSW is assumed to be one based on the type of product analyzed. Therefore, NSV is equal to GSV.

27 uncertainty (for an input estimate obtained by other means), in accordance with the GUM. If the uncertainty of the input quantity xi is given as an expand uncertainty, U(xi ), this expanded uncertainty may be converted to a standard uncertainty by dividing with the coverage factor, k, eq. (14):

(14) For example, if U(xi ) is given at a 95.45 % confidence level, and a normal probability distribution is used, k = 2. If the confidence level is 100 %, and a rectangular probability distribution is used, k = 1.73.

5. Evaluating the covariance in association with input estimates that are correlated, in accordance with the GUM. For two input quantities xi and xj , the covariance is given, by eq. (15), as:

(15) where the degree of correlation is characterized by r(xi ,xj ), the correlation coefficient between xi and xj (with i ≠ j and abs(r(xi ,xj )) ≤ 1.

The value of r(xi ,xj ) may be determined by engineering judgment or based on simulations or experiments.

The value is a number between –1 and +1,where r(xi ,xj ) = 0 represents uncorrelated quantities, and abs(r(xi ,xj )) = 1 represents fully correlated quantities.

In this paper it is assumed that r(xi ,xj ) = 1 for all correlated input quantities.

6. The result of the measurement is to be calculated in accordance with the GUM, i.e. the estimate y is to be calculated from the functional relationship, f, using for the input quantities the estimates xi obtained in step 3.

7. The combined standard uncertainty, uc(y), of the measurement result (output estimate), y, is evaluated from the standard uncertainties and the covariances associated with the input estimates, in accordance with the GUM. uc(y) is given as the positive square root of the combined variance u2 c, given by eq. (16):

(16) where N is the number of input estimates xi , i = 1, … , N.

8. The expanded uncertainty U is determined by multiplying the combined standard uncertainty, uc(y), by the coverage factor, k, according eq. (17): (17) on the basis of the level of confidence required for the uncertainty. Normally, the confidence level adopted is 95.45 % with k = 2 for a normal distribution and for variables. This method is not limited to simple expressions but can also be used for highly complicated experimental data reduction equations or for numerical solutions of advanced simulation equations. Another important utility of the Monte Carlo simulation is the ability to validate the calculations performed by the method of the GUM. The law of uncertainty propagation proposed by the GUM can operate fully in most cases. However, it is complex to quantify the effects of the approaches involved, such as non-linearity of the mathematical model, inapplicability of the WelchSatterthwaite formula and the non-normal distribution of the output quantity.

The concept of propagation of distributions used by the Monte Carlo simulation consists primarily of assigning appropriate probability distributions (as uniform, normal, triangular, etc.) for uncertainty sources of the test or calibration. These distributions are then propagated through the measurement equation and the mean and standard deviation of the results are estimated. The uncertainty of the test or calibration is calculated according to a certain desired level of confidence (typically 95.45 %), after a large number of repetitions performed [4].

### 3.4 Procedure for evaluating and expressing

uncertainty The procedure used here for evaluating and expressing uncertainty is the procedure recommended in the GUM.

1. The assumptions inherent in uncertainty analysis include that the spurious errors have been eliminated. Errors of this type should not be included as part of the uncertainty of the measurement.

Spurious errors can reveal that the measurement process is not under control. An example of a spurious error is a valve that should be closed and is leaking during the transferred volume of the tank.

2. Establishing the mathematical function (the relationship) expressed between the measurand, y, and the input quantities, xi , on which y depends: y = f(x1, x2, … , xM), where M is the number of input quantities. The function, f, shall contain all input quantities, including all corrections and correction factors, that can contribute significantly to the uncertainty of the measurement result.

3. Determining the input quantities xi .

4. Estimating the standard uncertainty u(xi ) of each input estimate xi . This can be done either as a Type A evaluation of standard uncertainty (for an input estimate obtained from a statistical analysis of observations), or as a Type B evaluation of standard

28 Developing the tank’s and uncertainty’s equations. The equations can be found in Section 3.

Determining the strapping table information and modeling constants. The strapping table information can be found in the Table 2. The constants were described in this text.

Determining the values of the input quantities and the associated uncertainty values for each input quantity. This can be found in Table 3.

For the purposes of this paper, an existing representative tank (Tank AAA) has been chosen as the base example for the uncertainty analysis process. Tank “AAA” has the following construction characteristics: Tank type: upright cylindrical tank.

Roof type: floating roof.

Level measurement: automatic gauging.

Temperature measurement: automatic multiple spot average thermometers.

Strapping reference temperature: 15 °C.

Table 1 outlines some tank strapping data obtained from its strapping table.

Table 2 outlines the specific levels and volumes from the strapping table to be used in the calculation process. With this information, the transferred volumes and their uncertainties are calculated for two base cases, as described below.

Case 1: Transferred volume from the maximum operation fill height (MOH) to the mid-level of the tank (MLT).

Case 2: Transferred volume from the MOH to the lowest operation level (LOL) of the tank.

Table 3 outlines the values of the variables to be used in the calculation of the transferred volumes and their associated uncertainties. All the uncertainties presented in this table are expanded uncertainties, U(xi ), evaluated as Type B, and are given with their coverage factor k. The level measurement uncertainty was estimated based on [5]. The strapping table volume measurement uncertainty was estimated based on [6]. The tank liquid temperature uncertainty was estimated to be U = ±1.0 °C (rectangular distribution) considering that there is a temperature gradient in the tank, which was not measured by the multiple point thermometers. This value is the double of the value presented [7], when verifying as a system (in the field) the multiple point thermometers against the portable thermometer (U = ±0.5 °C). This verification is realized when the tank is nearly full, with all temperature elements submerged. The ambient (air) temperature uncertainty was obtained [1], and the tank liquid average density uncertainty was obtained [8].The roof’s mass uncertainty was estimated to be U = ±1.0 % of its mass considering a rectangular distribution. The uncertainty of the correlation utilized effective degrees of freedom of uc(y) that has a significant size.

9. Finally, the result of the measurement (the output estimate), y, is to be reported, together with its expanded uncertainty, U and its confidence level.

## 4 Modeling of the transferred volume

As shown above, the calculation process for determining the transferred volume from the measured values and the strapping table information is quite demanding, and requires the use of multiple variables. Many of the variables used in the calculations have uncertainties associated with them. For example, each measuring instrument has an uncertainty. Determining the uncertainty of the transferred volume requires an indepth analysis of the mathematical model for tank volume measurement. Based on the equations in Section 3, a model can be built for the transferred volume, according eq. (12) or eq. (13). These equations may be built into a spreadsheet to calculate the uncertainty of transferred volume. The partial derivatives of eq. (16) may be calculated numerically by calculating the effect of a small change in the input variable, xi , on the output value, y.

The construction of the model includes:

Choosing an existing representative tank to be a base example for the uncertainty analysis. The tank’s data can be found in Table 1.

Table 1: Tank strapping data Table 2: Strapping table parameters used to calculate the transferred volumes and their uncertainties

29 a) Case 1: Transferred volume from the MOH to the MLT.

b) Case 2: Transferred volume from the MOH to the LOL of the tank.

As can be seen in Table 4, case 2 presents the lowest uncertainty, U = ±0.13 %. This means that we shall transfer as great a quantity of liquid as possible from the tank, which is, from highest level (MOH) to the lowest level (LOL). Also, the range of uncertainty is from ±0.13 % to ±0.21 %. Most of this range is inside the acceptable limit for custody transfer [9], which is the metering regulation of the United Kingdom. This regulation establishes a typical uncertainty in mass flow rate measurement of ±0.25 % for custody transfer systems. The range of uncertainty from ±0.13 % to ±0.21 % was achieved due to the addition of correlated terms in the uncertainty analysis model. Otherwise, to calculate the CTL was obtained [2]. Finally, the uncertainty of the linear coefficient of expansion of the tank shell was estimated to be U = ±10 % of the value reported considering a rectangular distribution. The last column of Table 3 presents with the index “C” the quantities that are considered correlated.

## 5 Results

The primary results of the transferred volumes and their uncertainties are presented in Table 4 characterizing the “base cases” for the two cases. The input data and uncertainty values of each variable are those shown in Tables 2 and 3.

The two base cases considered here for analysis in this paper are:

Table 3: Input quantities *Just the uncertainty of the instrument is considered correlated.

30 almost 1.5 times higher than case 2. For case 2, the principal factor for the reduction of the uncertainty is due to the reduction of the first term of eq. (16) as previously discussed.

These results show us that if we decrease the uncertainty of the liquid temperature to the level of the uncertainty of the temperature probe, the uncertainty of the transferred volume will decrease and will be constant and not a function of the transferred volume. This sensitivity analysis is presented in the next section where the temperature uncertainty is reduced to ±0.5 °C. The uncertainty reduction can be achieved through the installation of more probes around the tank, and therefore decreasing its temperature gradient. So, special attention shall be given to the liquid temperature measurement, mainly in an attempt to reduce the influence of the temperature gradient in the liquid inside the tank.

Table 5 presents the comparison results of the uncertainties for the base cases between the GUM method and the Monte Carlo method [4]. As can be seen both methods present the same results, which permits us to validate the GUM method used in this paper. Also,

[10] presents an experimental comparison between the transferred volume that has passed through a turbine meter and the volume obtained using an upright cylindrical tank for a given batch. The difference between turbine meter and tank gauge readings has been 0.05 %, considering the tank as the “true value”. This difference is smaller than the smallest uncertainty of Table 4, or in order words, the normalized error is smaller than 1. So, this comparison may also be used to validate the uncertainty calculations presented here. using just the first term of eq. (16), a value of ±0.16 % or ±0.30 % is achieved for cases 1 and 2, respectively. This shows the importance of considering correlated terms during the volume transfer processes.

The major parameter that contributes to the final uncertainty of the transferred volumes of cases 1 and 2 is the uncertainty of the temperature of the liquid. If we assume that the uncertainty of the temperature of the liquid is now reduced to the uncertainty of the thermometers, ±0.5 °C, the uncertainty of the transferred volumes (U) will be around ±0.10 % for both cases. The reduction in the final uncertainty of case 1 is due to two factors: (a) the reduction of total uncertainty of the liquid temperature from ±1.0 °C to ±0.5 °C, thereby reducing the first term of eq. (16) and, (b) a higher percentage contribution of the second term of eq. (16) over the final uncertainty of the transferred volume when compared with case 2. This higher contribution is due to the higher quantity of liquid remaining in the tank (MLT) after the transfer. This contribution is Table 4: Transferred volumes and associated uncertainties Table 5: Comparison between the GUM and Monte Carlo methods Table 6: Sensitivity analysis of case 1

31 So, with the results of Tables 6 and 7, we can conclude that the uncertainty values presented in Table 3 are more than sufficient to meet the uncertainty levels required for custody transfer measurements.

## 6 Conclusions and recommendations

This paper has discussed a number of issues associated with the uncertainty of the transferred volume in upright cylindrical tanks with floating roofs. It included the analysis and discussion of the process of determining tank volumes and the overall uncertainty of the transferred volume of one particular tank used to measure diesel fuel. It also included a discussion of the influence and relevance of each measurement variable on the overall uncertainty of the transferred volume, to provide the tank operators with some insight in determining the most important variables in the process of transferring volume by a tank.

Table 3 outlines the typical input quantities of the variables to be used in the calculation of the transferred volumes and their typical associated uncertainties. For the liquid temperature it has been assumed that there is gradient that was not measured by the multiple point thermometers. So, an uncertainty of U = ±1.0 °C was estimated for liquid temperature measurement. This uncertainty is two times larger than the accuracy specified in [7] to calibrate the multiple point

### 5.1 Sensitivity analysis of the uncertainty

of the transferred volume Presented here are the results of a sensitivity analysis of the uncertainty of the transferred volumes for cases 1 and 2. For each case, the uncertainty of each quantity of Table 3 will be halved while keeping constant the other quantities, and therefore, analyzing the final result of the uncertainty of transferred volume.

This analysis will show the influence and relevance of each measurement variable on the overall uncertainty of the transferred volume, to provide to the tank operators some insight in determining the most important variables in the process of transferring volume by a tank.

Table 6 presents the results of the sensitivity analysis for case 1. Each line of Table 6 presents the quantity at which the uncertainty was halved with the others kept constant. As can be seen, the only quantity that impacted the final uncertainty of transferred volume was the liquid temperature. The other quantities did not impact the final result of the uncertainty of transferred volume.

Table 7 presents the results of the sensitivity analysis for case 2. Each line of Table 7 presents the quantity at which the uncertainty was halved with the others kept constant. As can be seen again, the only quantity that impacted the final uncertainty of transferred volume was the liquid temperature. The others did not impact the final result of the uncertainty of transferred volume. Table 7: Sensitivity analysis of case 2

32

## 7 References

[1] API MPMS, Chapter 12: Calculation of petroleum quantities – Section 1: Calculations of static petroleum quantities – Part 1: Upright cylindrical tanks and marine vessels, February 2008.

[2] API MPMS, Chapter 11: Physical properties data – Section 1: Temperature and pressure volume correction factors for generalized crude oils, refined products, and lubricating oils, May 2004.

[3] BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML, Evaluation of measurement data – Guide to the expression of uncertainty in measurement – GUM 1995 with minor corrections, JCGM 100:2008 (Published by the OIML as OIML G 1-100:2008, corrected version 2010, and available for download at: http://www.oiml.org/publications).

[4] BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML, Evaluation of measurement data – Supplement 1 to the “Guide to the expression of uncertainty in measurement” – Propagation of distributions using a Monte Carlo method, JCGM 101:2008 (Published by the OIML as OIML G 1-101:2008 and available for download at:

http://www.oiml.org/publications).

[5] API MPMS, Chapter 3: Tank gauging – Section 1B:

Standard practice for level measurement of liquid hydrocarbons in stationary tanks by automatic tank gauging, Reaffirmed October 2006.

[6] ISO 7507-1, Petroleum and liquid petroleum products – Calibration of vertical cylindrical tanks – Part 1: Strapping method, 2nd edition, Switzerland, 2003.

[7] API MPMS, Chapter 7: Temperature determination, Reaffirmed March 2007.

[8] API MPMS, Chapter 9: Density determination – Section 1: Standard test method for density, relative density (specific gravity), or API gravity of crude petroleum and liquid petroleum products by hydrometer method, Reaffirmed October 2005.

[9] DTI, Department of Trade and Industry, Guidance notes for petroleum measurement, Issue 7, U.K., December 2003.

[10] Mencke, D., OIML R 117: Application – Liquid flow measuring systems on pipelines, OIML Bulletin, Volume XLV, Number 4, October 2004.

thermometers. With the typical values of Table 3, it is expected to have an uncertainty range of the transferred volumes from ±0.13 % to ±0.21 % for the tank levels analyzed in this paper. The smallest uncertainty was obtained for case 2, where there was the most quantity of liquid transferred. So, it is recommended to transfer the greatest quantity of liquid possible from the tank to have the smallest uncertainty of transferred volume, here, ±0.13 %. This recommendation is only valid if there is suspicion that the liquid temperature gradient cannot be corrected by temperature probes.

Tables 6 and 7 outline the results of the sensitivity analysis of each measurement variable on the overall uncertainty of the transferred volume. The uncertainty of each variable has been reduced by half to see the variation of the final uncertainty of the transferred volume. For both cases analyzed, the only variable that has impacted the final uncertainty of the transferred volume was the liquid temperature. These results show that if we decrease the uncertainty of liquid temperature to the level of the uncertainty of the temperature probe, the uncertainty of transferred volume will decrease more than the base cases analyzed. In both cases the uncertainties were the same and were not a function of the transferred volume. A value of around ±0.10 % was obtained; so, special attention must be given to the liquid temperature measurement, mainly in an attempt to reduce the temperature gradient of the liquid inside the tank. For each tank it is recommended to evaluate this temperature gradient to plan the necessity of the installation of more probes around the tank, and therefore reduce this temperature gradient. It is useful to remember that if there is a temperature gradient larger than that mentioned in this paper, a larger uncertainty than calculated here will be achieved.

Additional calculations were made with a smaller tank used to measure kerosene. With the uncertainty values of Table 3, values of ±0.17 % and ±0.30 % were achieved for the uncertainty of the transferred volume of cases 1 and 2, respectively. With the reduction of the uncertainty of the liquid temperature to the level of the uncertainty of the temperature probe, an uncertainty of ±0.10 % was also achieved for both cases. The same methodology of section 3 above has been applied to these calculations.

Finally, with the uncertainty levels achieved in this paper, the use of a tank gauge may be proposed to the legal metrology authorities as a field standard to verify dynamic metering systems of accuracy class 0.3, 0.5 and so on, on periodic verification in the field. It is well known that there are many dynamic metering systems in the field, operating without a prover beside them [10]. Normally, these dynamic metering systems are linked together with existing tanks in the field that are already calibrated, according to the frequency required by international standards. -
