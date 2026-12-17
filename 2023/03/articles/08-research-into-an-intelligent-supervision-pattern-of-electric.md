---
pubid: OIML Bulletin 2023-03-08
issue: 2023/03
seq: 8
title: Research into an intelligent supervision pattern of electric vehicle charging
  pile metering Shaohui Chen, Ruiheng Chen, Di Zhou
authors: []
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 48
  to: 51
pdf_pages:
  from: 51
  to: 53
figures: []
source_pdf: 2023-03_oiml_bulletin_july_2023_part1.pdf
series_continuation: false
---

# Research into an intelligent supervision pattern of electric vehicle charging pile metering Shaohui Chen, Ruiheng Chen, Di Zhou

## 1 Abstract

Traditional measurement methods have been unable to resolve the trade fairness issues caused by the surge in the number of charging piles. Therefore, the City of Shenzhen, P.R. China, has organized the exploration of and research into the compulsory verification management method of electric vehicle charging piles. Based on a number of criteria, it was decided that the research direction is the “combination of on-site verification and big data analysis”, “online measurement data verification, offline verification qualification judgment”, “measurement data verification + spot check verification” supervision mode. The supervision mode is employed not only to achieve comprehensive supervision, but also to carry out real-time monitoring to ensure the fairness of charging transactions.

## 2 Introduction

With the growing popularity of new energy vehicles, charging piles (as the main source of energy supply for new energy vehicles) have become particularly important for trade settlement. Charging piles, as measuring instruments that must be verified in China, are of great significance for trade fairness and to ensure measurement accuracy. At present, the usual verification method is that the authorized personnel of the legal metrology institute take the equipment to the scene, and carry out mandatory verification of the charging piles one by one.

However, because of the scattered locations of the charging piles, high costs are incurred during on-site verification. In this context, research into and application of remote measurement technology becomes particularly important. Online metering can transmit and monitor the metering data of charging piles in real time throughout the network, which not only improves the efficiency and effectiveness of supervision, but also helps the administrative departments to carry out more targeted metering supervision of charging piles.

Therefore, in order to adapt the rapid development of the new energy vehicle market and promote the rapid development of the new energy vehicle industry, various localities have carried out research and pilot projects. This paper focuses on the measurement supervision model of “measurement data verification + spot check verification” to research the pilot reform of mandatory verification management of electric vehicle charging piles, and introduces the specific methods, models, practices and economic benefits of the pilot work.

## 3 Remote metering method of charging piles

Currently, there are globally two mainstream electricity meter verification methods.

The first method is a remote calibration method based on physical standards. Ji Honggang et al.

proposed a remote verification method for the metering devices of DC electric vehicle charging piles. This method not only improved the traditional on-site verification of the device, it also achieved remote control of the device by multi-channel switching to remote verification of multiple chargers [1]. Z. Chen et al. developed a metering device that can be embedded in the charging connector to achieve remote calibration of the DC metering device of electric vehicles [2]. Yang Lu et al. innovatively used multi-channel synchronous remote calibration to achieve intelligent switching between the detection and the electrical cycle of smart meters [3]. Jebroni Zakariae et al. proposed a new structure of smart meters with integrated calibration cards, which included a reference voltage independent of the grid, and which then wirelessly transmitted the test results to the server through the data transmission module in order to perform the verification process remotely [4,5].

The second method is based on the data-driven measurement accuracy verification method. Liu Fangxing et al. proposed a smart meter error estimation method, which constructed an instrument data matrix with data sets of different energy consumption behaviors and calculated the instrument error from the solution obtained from the matrix equation to achieve EV CHARGING Research into an intelligent supervision pattern of electric vehicle charging pile metering SHAOHUI CHEN, RUIHENG CHEN, DI ZHOU Shenzhen Academy of Metrology & Quality Inspection National Electric Vehicle Industry Measurement Center, P.R. China 48

49 estimation of the instrument and the meter, and finally realize AC charging remote metrological assessment of facilities.

### 3.2 Off-board charger

Select a charging pile from an installation address as the metering standard in order to assign the error elimination to the BMS (Battery Management System) of the electric vehicle by the charging process, and take the BMS of the electric vehicle as the standard value dissemination. Carry out the value transfer of the charging piles, use the online charging process data analysis to screen abnormal stations. At the same time, install some remote metering devices at different installation addresses in order to ensure the reliability of the online data.

Because the chargers may be accessed by many users, a single electric vehicle may be charged using multiple chargers, and similarly the same charging pile will doubtless also be used by multiple electric vehicles. At the same time, in order to meet the charging requirements, charging operation companies use charging pile data platforms to record the charging the purpose of remote verification [6]. The method introduced in this paper is mainly based on collecting interactive charging data on the charging data platform to further estimate the electric energy measurement error of the charging pile to achieve the purpose of remote metering.

### 3.1 AC charging pile

According to the principle of conservation of energy, the big data remote metering method of AC charging piles is studied, which comes from the online metering method of smart electric energy meters.

In a tree structure, install a main meter and several sub-meters. At the same time, without considering the line loss, the electric energy passing through the main meter is equal to the electric energy flowing into all the sub-meters; the electric energy flowing into the main meter is equal to the sum of electric energy flowing into the sub-meters, and a mathematical equation can be established based on this relationship. An equation can be established by using the data of multiple measurements, and the error of the meter can be obtained by solving this equation. For the problem of line loss, use the method of data analysis to complete the error Figure 1: Schematic diagram of the big data remote metering method Figure 2: Schematic diagram of remote metering based on mesh charging data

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
