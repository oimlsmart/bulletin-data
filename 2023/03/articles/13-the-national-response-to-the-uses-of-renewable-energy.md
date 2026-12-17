---
pubid: OIML Bulletin 2023-03-13
issue: 2023/03
seq: 13
title: The national response to the uses of renewable energy calibration techniques
  and their efficiency in Vision 2030 Talaat Abdul Kadder Al-Rahali
authors: []
lang: en
section: evolutions
kind: article
era: digital-pdf
pages:
  from: 75
  to: 77
pdf_pages:
  from: 53
  to: 53
figures: []
source_pdf: 2023-03_oiml_bulletin_july_2023_part1.pdf
series_continuation: false
---

# The national response to the uses of renewable energy calibration techniques and their efficiency in Vision 2030 Talaat Abdul Kadder Al-Rahali

50 calibration equipment to calibrate the current and voltage in the charging piles, the current and voltage measurement errors in the charging pile are known, and the estimated values of the current and voltage measurement errors of the electric vehicle BMS system can be calculated.

If the electric vehicle uses another uncertified charging pile for the next charging, the current and voltage error estimates of the uncertified charging cycle can be obtained after the data in the charging process is obtained. Thus, the charging behavior of the electric vehicle can be used to transmit the standard value to each uncertified charging pile, so as to achieve an estimation of the measurement error of the current and voltage of the uncertified charging pile.

## 4 Practice

According to the technical implementation plan, a mandatory verification management platform for electric vehicle charging piles in Shenzhen, China (hereinafter referred to as the “measurement management platform”) was built. A mathematical equation was established to realize the function of real-time online measurement data verification of charging piles. The combination of online measurement data verification and supervision spot check verification was used to realize the innovation of the mandatory verification management mode, and this was applied to 7 corporations of electric vehicles charging and 24 typical charging stations for measurement pilot demonstration. By combining the verification of the measurement data, offline verification and simulation experiments for pilot verification, the supervision mode of “measurement data verification + spot check verification” is feasible.

## 5 Improving the remote measurement

methods The information data of the charging stations in Shenzhen have been sorted and summarized, and the data of the charging stations are connected to the metering management platform to further expand the data access of the charging stations. The remote DC and AC metering modules have been installed gradually, and the consistency among the data provided by the operators and the data displayed by the users is checked and confirmed, which serves to improve the effectiveness of metering data verification. process and the resulting data. Charging piles and electric vehicles are also charged in accordance with the national standard GB/T 27930-2015 (electric communication between the machine and the battery management system) for data interaction.

During the charging process of electric vehicles and charging piles, a very large charging network will be formed. If some of the charging piles used frequently are calibrated to obtain the standard pile, the charging behavior of electric vehicles can be used to transfer the standard value from standard piles to uncertified charging piles. In Figure 2, one of the lines between the vehicle and the charging pile means the electric vehicle was charged once by the charging pile, and the direction of the arrow indicates the transfer direction of the standard value.

The remote metering system of non-vehicle chargers uses existing charging process data to estimate the measurement error model of the charging machine, and obtains the error estimate and estimation uncertainty. Assuming that in an error calculation, the relative error estimate is δ, the standard uncertainty of this estimate is s, and the error limit of the charging pile is δmax, then the conclusion can be drawn. If δ + s≤ δmax, the verification is qualified. If δ – s≥ δmax, the verification is unqualified, and if δ – s≤ δmax ≤ δ + s, the result is uncertain, so solving the uncertainty evaluation in the evaluation process is the key to the system.

In this article, the error of one measurement system relative to another measurement system can be estimated by using the measured difference of the same physical quantity between the two in the charging process data. If the error of one measurement system is known, the error of another measurement system can be determined. At present, the majority of charging piles use smart meters, which can wirelessly transmit charging process data to the database in the cloud.

Therefore, this paper proposes to use charging process data uploaded in the database to remotely estimate the error of electric energy measurement of the unverified charging pile, so as to achieve satisfactory remote monitoring.

After obtaining the charging process data, if the current and voltage measurement values of the electric vehicle BMS are compared with the measured current and voltage values of the charging piles at the same time, the current and voltage measurements error of the electric vehicle BMS system relative to the charging pile at each time can be obtained. If a suitable mathematical model is established for the current and voltage errors, and the parameters of the model are estimated using the current and voltage measurement error data of the electric vehicle BMS system relative to the charging pile each time, the current and voltage measurement error estimate of the electric vehicle BMS system relative to the charging pile can be obtained. After using the
