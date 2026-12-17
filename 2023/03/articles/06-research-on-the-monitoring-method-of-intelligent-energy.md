---
pubid: OIML Bulletin 2023-03-06
issue: 2023/03
seq: 6
title: Research on the monitoring method of intelligent energy meter operation status
  based on big data analysis technology Liu Jing, Yu Haibo, Chen Tianyang, Chen Hao,
  Gao Bo
authors: []
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 34
  to: 41
pdf_pages:
  from: 37
  to: 44
figures:
- file: figures/fig-p039-01.png
  page: 39
  bbox:
  - 62.0
  - 1679.0
  - 1015.0
  - 2430.0
  width_px: 794
  height_px: 626
- file: figures/fig-p040-01.png
  page: 40
  bbox:
  - 264.0
  - 262.0
  - 1695.0
  - 1031.0
  width_px: 1192
  height_px: 641
source_pdf: 2023-03_oiml_bulletin_july_2023_part1.pdf
series_continuation: false
---

# Research on the monitoring method of intelligent energy meter operation status based on big data analysis technology Liu Jing, Yu Haibo, Chen Tianyang, Chen Hao, Gao Bo

## Abstract

Energy meters are the most common and widely distributed operating equipment in the power system. As a legal measuring instrument for trade settlement, their accurate and reliable operation has attracted close attention from governments around the world. China adopts the method of “first time verification and expiration rotation” to ensure the accurate and reliable measurement of smart meters. Every year, over 70 million electricity meters need to be dismantled and replaced by new ones, requiring investment of tens of billions of yuan and nearly ten thousand manpower. To promote the green and high-quality development of the economy, this article proposes a method for evaluating the operational status of intelligent energy meters based on the principle of energy conservation in the substation area, which can effectively monitor the operational status of intelligent energy meters in real-time and remotely. The effectiveness of this method has been demonstrated through simulation environment verification and on-site verification.

Through pilot and comprehensive promotion and application, the transformation of intelligent energy meters from “periodic replacement” to “state replacement” has been achieved, assisting in the transformation of China’s legal management system for measuring instruments, contributing to the OIML’s improvement of the international electricity meter quality supervision system, improving the production quality and operation and maintenance efficiency of low-voltage measuring devices in the substation area, and playing an important supporting role in serving society and people’s livelihoods and the strategy of building a strong country with high service quality.

## 1 Introduction

The measurement accuracy of electricity meters is directly related to the interests of both parties in trade settlement, and governments around the world attach great importance to the management of electricity meters. Most international supervision methods for electricity meters use spot checks and supervision methods, which judge the operation status of the entire batch of energy meters based on the results of the sampling inspection. The OIML’s “Subsequent verification of civilian instruments in use using sampling method” suggests that “if the sampling inspection is qualified, the validity period can be extended by 50 %”. Among them, the United States adopts three sampling schemes, namely periodic fixed ratio, variable ratio, and statistical sampling of electricity meters. Germany stipulates that electricity meters should be sampled by 5 % starting from the 16th year after installation, and then sampled by another 5 % every year thereafter. If qualified, they should continue to be used. According to UK regulations, electricity meters are sampled starting from the 8th year after installation, and sampled once every 5 years. According to data from the Electrical Innovation Research Institute, as of the end of 2022, the coverage rate of smart electricity meters for residents in the United States has reached 75 %, and the coverage rate of smart electricity meters in 27+3 countries in the European Union has exceeded 56 %; According to the statistics of Natural Resources Canada, the coverage of smart meters for Canadian residents exceeds 82 %. The regulatory method for electricity meters in China is “first time verification, expiration rotation”, and currently the coverage rate of smart electricity meters in China exceeds 99.99 %. According to the regulations of JJG596-2012 “Electronic AC Energy Meters” [1], the verification period is “generally not more than 8 years”. Energy meters that have been in use for 8 years must be replaced regardless of their actual measurement performance. This regulatory approach ensures the accuracy and reliability of metrological verification, and ensures the fairness and impartiality of both trading parties.

With the advancement of manufacturing technology and quality level of electric energy meters, the practice of periodic inspection and replacement not only increases a series of heavy tasks such as dismantling and processing old meters, and purchasing and installing new meters, but also wastes financial resources. This ENERGY METERS Research on the monitoring method of intelligent energy meter operation status based on big data analysis technology LIU JING, YU HAIBO, CHEN TIANYANG, CHEN HAO, GAO BO China Electric Power Research Institute, P.R. China 34

35

## 2 Basic principles

### 2.1 Basic model

For low-voltage substation areas, a substation area is an area powered by a transformer, usually corresponding to a substation area master meter and multiple user meters. The metering point at M0 in the substation area master meter provides energy input for the metering points at M1,M2,…Mn for the next level of user meters. Currently, most research on measurement point anomalies is based on this topology [7-9], as shown in Figure 1.

Based on the subordinate relationship of household transformers in the substation area and the law of energy conservation [10-11], the total and partial electricity consumption relationship can be obtained, which is “the total meter power supply in the substation area = the sum of actual electricity consumption in each sub meter + line loss + fixed loss in the substation area”. The mathematical relationship is expressed as follows: (1) Where y(i) represents the total meter power supply measurement value for the measurement period i; Φj (i) represents the electricity consumption measurement value of sub meter j for the measurement period i; ej represents the estimated measurement error of measurement point j; p represents the total number of sub meters in the substation area; LL(i) represents the line loss within the metering period i of the substation area; e0 represents the fixed loss in the substation area. can also cause a large amount of waste of accurately measured energy meters, which is not conducive to resource conservation. In addition, failure to detect damage to the operating energy meter in a timely manner also affects fair trading.

In October 2020, the China State Administration for Market Regulation printed and distributed the “Announcement of the State Administration of Market Supervision on Adjusting the Catalogue of Measuring Instruments Subject to Compulsory Management”, which proposed to change the regulation on the verification cycle of electric energy meters from “all periodic verification” to “domestic electric energy meters, first time mandatory calibration, limited use, expiration rotation or extension based on meter status”. The research direction of this article complies with Chinese laws and regulations and with the requirements for electricity meter quality supervision, and is an important reference for the transformation of China’s intelligent electricity meter supervision mode.

At present, China has built the world’s largest electricity consumption information collection system [2-3], making it possible to remotely evaluate and diagnose the status of smart electricity meters. This article proposes a method for evaluating and replacing the operating status of smart energy meters based on real-time collected user electricity consumption data, which is based on big data analysis technology. The method monitors the operating status of smart energy meters in real time, promotes “on-line monitoring, accurate analysis and judgment, status evaluation, and inaccurate replacement” of smart energy meters, establishes a mechanism of “enterprise self-control, user supervision, and government supervision”, and provides a new legal monitoring mode for measuring instruments. Not only has it saved energy meter replacement costs for China, but it has also effectively reduced electronic waste pollution [4-6].

Figure 1: Schematic diagram of the total and part relationship in the substation area

36 to Kirchhoff’s law in the figure, and it is assumed that all users in the substation area are resistive loads.

Next, we will derive the line loss of the substation area as shown in Figure 2. Assuming the time period t is very short, the line loss LL generated in the schematic substation area of Figure 2 during this period is:

(3) Due to the large fluctuations in current and the small fluctuations in voltage and power factor, the current is written as follows:

(4) Substitute formula (4) into formula (3) to obtain:

(5) Wherein, αjk represents the equivalent resistance of each branch in the substation area and is an undetermined constant. Due to the fact that (1–ej )(1–ek)αjk is a constant, so its entirety is denoted as βjko. In summary, for a substation area with P user meters, the line loss within time period t should be: (6) When this period t is the frequency of HPLC highfrequency collection for 15 minutes, the line loss LL(i) on the day i of the substation area is equal to the sum of the line losses generated by 96 15-minute periods on the day i. Applying the above expression (6) to each 15-minute period, the line loss expression for a general substation area can be obtained as follows:

(7) The measurement value of the total meter power supply y(i) and sub meter electricity consumption Φj (i) are known quantities, and the measurement error ej and fixed loss e0 are undetermined constants. The expression of line loss LL(i) is the most crucial part of this equation and is also the focus of various studies [7-8,12]. In reference [7], the line loss LL(i) is expressed as the product of the power supply y(i) and the line loss rate ey, where the line loss rate ey is an undetermined constant, expressed in mathematical equation as:

(2) Reference [8] regards line loss as system noise and uses filtering methods to filter it out reasonably. In reference [12], the line loss in the model is treated as an implicit variable, and various variables in the model are estimated through iterative calculations based on the maximum likelihood estimation rule.

### 2.2 Optimization of line loss estimation

Due to the frequent and drastic changes in low voltage substation area line losses under actual operating conditions, especially when there are significant changes in substation area power supply, significant changes in electricity consumption characteristics of electricity users, or large electricity users at the edge of the substation area, the assumed condition in formula (2) that “the line loss rate in the substation area is a stable constant” deviates significantly from reality. Since formula (1) is based on the law of energy conservation in the substation area, if the line loss fitting is not accurate, it will inevitably affect the error solution of the user meters in the model [8-9,12-17].

At present, the high-frequency data collection capability of HPLC can achieve the collection of electricity meter operation data every 15 minutes, which means there are 96 points of data per day, which is conducive to further optimizing the estimation of line losses. This article is based on high-frequency data acquisition and Kirchhoff’s law to optimize the modeling of substation area line losses, which is represented as a physical quantity related to the quadratic term of user electricity consumption. Specifically, this paper deduces the line loss term LL(i) from the tree structure topology diagram of the substation area shown in Figure 2, and summarizes the line loss expression form of the general substation area, where U0 represents the voltage at the total meter of the substation area, U1, U2 and U3 represent the voltage at the three sub meters, and R represents the line impedance. The current relationship of each branch has been marked according

![](../figures/fig-p039-01.png)

37 tion platform, the accuracy of model calculations under various operating conditions on site, such as different electricity load characteristics, different substation area line losses, different current fluctuations, different accuracy of total meters, different scale and type of substation areas, were fully simulated. The applicability of the model was verified in the simulation environment. This simulation verification includes a total of 303 substation areas, covering various typical electricity consumption environments. Based on the real highfrequency data of these substation areas, the simulation data of the substation areas are simulated and generated. By adjusting the metering value of the electricity meter by simulation and conducting blind testing verification of the adjusted electricity consumption at each metering point (blind testing:

increasing or decreasing the electricity consumption at a certain metering point to simulate the out of tolerance), the error of the electricity meter is calculated.

### 3.1.1 Simulation data design

Based on the topology and real high-frequency data of the 303 substation areas mentioned above, simulate the simulation data of the pilot substation areas in the simulation laboratory. The specific simulation process is as follows:

(1) Set the substation area topology and line parameters (which can be substituted for on-site verification of topology structure, phase, and line parameters, or specified from a typical topology library);

(2) Recalculate the operating data of the substation area by assuming conditions (such as zero measurement error, completely consistent collection clock, and constant user load in the collection area). Based on the simulated physical topology of the substation area and user electricity consumption, recalculate and generate the highfrequency electricity data of the substation area total meter:

Once the power supply topology of the substation area is determined, the resistance of each branch in the substation area has been determined, so it is reasonable to establish a system of equations for solving with this βjk as an undetermined constant.

In summary, substituting equation (7) into equation

(1) we can obtain the expression of the energy conservation equation for the i-th day under general substation areas as follows:

(8) Where Φj (im), U(im) and cosφj (im) respectively represent the actual electricity consumption, voltage, and power factor of the j-th user within the m-th 15 minutes of the i-th day. By accumulating highfrequency operating data of the total table and user sub meters for N days, a system of N equations can be established, which is a linear equation system that can be solved using commonly used linear regression methods.

## 3 Model validation

This article verifies the effectiveness of the model through simulation verification and on-site measurement.

### 3.1 Simulation environment verification

This article describes corresponding experiments through laboratory equipment, scientifically sets up various influencing factors involved in the model, configures different parameter files, and efficiently simulates the electricity consumption behavior of different users under different working conditions in the low-voltage substation area. By constructing a simulaFigure 2: Topological diagram of the tree structure in the low voltage substation area

![](../figures/fig-p040-01.png)

38

### 3.2.1 Disassembly detection verification

(1) Verify the selection of electricity meters This article comprehensively considers factors such as installation time, operating environment, and meter type, and conducts verification work on disassembled meters. Among them the installation time covers all installation years, and the operating environment covers typical extreme environments such as high cold, high damp heat, high altitude, and high salt mist. The meter type covers multiple aspects such as single three-phase, different communication methods, different accuracy levels, and manufacturers.

(2) Verification of electricity meter detection According to the verification regulation of JJG596-2012 “Electronic AC Energy Meters”, the basic error of the electric energy meter is verified [1]. Since the model calculates the error generated by the actual load of the electric energy meter during operation, referring to the error calculation method for operation quality inspection in Section 8.4 of DL/T448-2016 “Technical Management Regulations for Electric Energy Measurement Devices” [18], three points are selected as the load points for error calibration: Imax, Ib, and 0.2 Ib with a power factor of 1.0. The error values of each calibration point are weighted and averaged as the error of the electric energy meter, namely:

(9)

(3) Evaluation of validation results The disassembled electricity meter shall be tested according to the above method, and take “the missing detection rate of the evaluable electricity meter shall not exceed 0.1 %” as the verification passing standard.

Missing detection rate = number of electricity meters mistakenly judged as qualified due to non-conformity/ number of evaluable electricity meters participating in validation * 100 %. Based on the current verification regulations, measuring points with a long-term average daily load less than 0.1 Ib will not be evaluated temporarily. Once there is a stable load greater than

### 0.1 Ib, they can be included in the evaluation range of

operating error after running for a certain period of time.

(4) Disassembly verification results A total of 20 053 electricity meters were dismantled and verified, including electricity meters from all installation years from 2010 to 2019. Among them, a total of 5 126 (2.1) Copy the high-frequency active and reactive power data of all sub meter users in the substation area, and copy the high-frequency voltage data of the total meter in the substation area;

(2.2) Replace the simulated current of the user with the average value obtained from the calculation of active and reactive power under the aforementioned assumed conditions;

(2.3) In the set substation area topology, calculate the comprehensive current of each phase line to obtain the line loss value of each branch and the voltage value of each sub meter;

(2.4) Obtain the high-frequency electricity consumption simulation data of the total meter from the line losses of each branch and the electricity consumption of each sub meter.

### 3.1.2 Simulation data validation

According to the simulation experiment, a total of 12 415 meters from 303 substation areas were simulated, and the electrical load was not less than 0.1 Ib (according to the regulations of DL/T448-2016 “Technical Management Regulations for Electric Energy Measurement Devices” [18], Ib is the rated current value, and most residential users can reach a load of 0.1 Ib). Among them, the user meter in the low-voltage substation area is usually a level 2 meter (with an error of ± 2 %). Set small amplitude out of tolerance of ± 3 % and ± 5 % for blind testing to verify the effectiveness of the model. The statistical results are detailed in Table 1. The validation results indicate that for electricity meters with a power load greater than 0.1 Ib, the model can achieve full detection when the out of tolerance is ±5 %; For meters with a power load greater than 0.3 Ib, the model can achieve full detection when the out of tolerance is ± 3 %, indicating the effectiveness of the model.

### 3.2 Field measurement and verification

The on-site verification adopts a combination of disassembly detection verification and blind sample inspection verification (i.e. installing a known out of tolerance meter in the actual substation area) to verify the applicability of the model in large-scale engineering applications in this article.

39 verification results, and the model has a zero missing detection rate for evaluable energy meters.

### 3.2.2 Blind sample hanging verification

Blind sample hanging verification is the process of installing an energy meter with known out of tolerance into the substation area participating in verification as a “blind sample”. By identifying the blind sample energy meter, the applicable conditions for the engineering application of the model are verified. 68 substation areas were selected for this blind sample hanging validation, with one blind sample meter installed in each substation area. The error limits of the blind sample meter were ± electricity meters were installed before 2012, accounting for 25.56 % of the total, covering the top ten manufacturers in terms of market share and various typical extreme operating environments. There are 12 629 electricity meters that can be evaluated by the model, accounting for 62.98 % of all verified electricity meters. Among them, the calculation results of the error on-line monitoring model are 12 407 normal meters and 222 abnormal meters. The laboratory calibration error of two single-phase electricity meters is unqualified. By monitoring model calculation and evaluation, all model outputs are out of tolerance meters. Refer to Table 2 for details.

By comparing the verification results of the dismantled energy meter with the model calculation output results, the model output is consistent with the Table 1: Summary of simulation model validation results Table 2: Comparison of output between electric energy meter calibration out-of-tolerance meter and model Table 3: Statistics of blind sample hanging detection results

40 “expiration verification” mode of smart energy meters. It can quickly calculate the operation error of smart energy meters without power outage, achieve on-line monitoring and accurate judgment of smart energy meters, and change “periodic verification” to “state replacement”.

By the end of 2022, 25 provincial-level market supervision and management departments in China have issued local regulations related to the evaluation of the status of smart energy meters. A total of 91.4938 million smart energy meters have been delayed in use.

Calculated based on the unit price of smart energy meters of about 300 yuan (purchase cost of 200 yuan, disassembly cost of 100 yuan), the cumulative savings in replacement funds are about 27.4 billion yuan. According to the calculation of approximately 200 g of electronic waste generated when each electric energy meter is scrapped, a cumulative reduction of 18 300 tons of electronic waste has been achieved, promoting resource intensive utilization, avoiding transaction disputes, effectively ensuring fair and just measurement, improving the quality of power supply services, and enhancing customer satisfaction.

### 4.2 Future outlook

In recent years, the technological progress and rapid development of the power industry and smart grid have driven the prosperity of the electricity metering market, and the smart energy meter market has shown a rapid growth trend. The intelligent energy meter operation quality monitoring technology proposed in this article, as an effective technology for on-line supervision of power supply networks, can technically achieve realtime monitoring and evaluation of the performance of intelligent energy meters throughout their entire life cycle, thereby providing data support and guidance for the production, installation, operation, maintenance and other aspects of intelligent energy meters.

According to PR Newswire data, the global smart energy meter market will be about $11.4 billion in 2022, and is expected to reach $15.2 billion by 2026, with a compound annual growth rate of 6.7 %. The global smart energy meter coverage will further increase, which will increase the possibility of global promotion of smart energy meter operation status monitoring methods based on big data analysis, and have positive significance and value for the construction of the global smart grid. This can be used as a reference for the OIML to improve the quality supervision system of electricity meters, and provide an effective means of support for the global low-carbon economy and green energy.

5 % and ± 3 %, and the installation conditions were that the daily average load was ≥ 0.1 Ib. The statistical analysis of the blind sample results is shown in Table 3. From Table 3 it can be seen that the model can detect all ±3 % of the blind sample meters when the daily average electricity consumption is above 0.3 Ib; and is capable of detecting all ± 5 % of the blind sample meters at an average daily electricity level of 0.1 Ib or above. The verification results of the blind sample meter installation are consistent with the simulation results.

### 3.3 Summary

Through large-scale dismantling and verification of electricity meters and blind sample verification, it has been shown that the intelligent electricity meter status evaluation technology based on remote on-line monitoring and big data analysis has engineering practicality conditions, and its evaluation results meet the standard of evaluable electricity meter missing detection rate not exceeding 0.1 %.

## 4 Applications and prospects

With the advancement of energy meter component technology and manufacturing processes, the quality level and actual lifespan of smart energy meters have significantly improved. By implementing supervision through the operation quality monitoring technology of smart energy meters, the quality and service brought by extending the operation time of energy meters can be effectively controlled.

### 4.1 Application situation

Since 2019, the State Grid Corporation of China Limited has established an intelligent energy meter status evaluation system. Based on the technology of intelligent energy meter status evaluation and replacement, a closed-loop management process and vertical maintenance system for abnormal alarm, analysis, dispatch, handling, and evaluation have been constructed, ensuring the timeliness of abnormal disposal.

So far, this technology product has covered 28 provinces (autonomous regions, municipalities directly under the Central Government) in China, achieving daily monitoring of the status of 550 million smart energy meters, and greatly improving the original

41

[10] ZHENG Xiaoping, HAN Xiaojun, XU Yong, ZENG Xianyou, ZHAO Yantao. Research on Error Selfmonitoring Technology Based on Operating Electricity Meter[J]. Electrical Measurement and Instrumentation, 2022, 59(08): 187-195.

[11] LIU Fangxing, LIANG Chengbin, HE Qing. Remote Malfunctional Smart Meter Detection in Edge Computing Environment[J]. IEEE Access, 2020, 8:67436-67443.

[12] CHEN Hao, DU Xingang, GE Dehui, YU Haibo.

A Novel Error Estimation Methodology for Power Meters Based on the Expectation-maximization Algorithm[J]. China Measurement &Test, 2023, 49(03): 47-52.

[13] Du Xingang, Zhao Bing, Ge Dehui, Li Yajie. Abnormal user identification in substation area based on restricted ridge regression model [S], World Scientific, 2023, 17(02):17-21.

[14] LU Da, LIN Fantao, BAI Jingfen. Synchrophasor Estimation Using Three-Quarter Fundamental Period Least Squares[J]. Power System Technology, 2015, 39(04): 1139-1145.

[15] LI Ning, ZHANG Wei, GUO Zelin, YUAN Tiejiang, HAN Xinlei. Fault prediction of intelligent electricity meter based on multi- classification machine learning model[J]. Electrical and Energy Management Technology, 2022, 0(02): 6-11.

[16] LI Guangzhen, LIU Wenying, YUN Huizhou, GAO Yuhua. A New Date Preprocessing Method for Bus Load Forecasting[J]. Power System Technology, 2010, 34(02): 149-154.

[17] DIAO Yinglong, SHENG Wanxing, LIU Keyan, HE Kaiyuan, MENG Xiaoli. Research on Online Cleaning and Repair Methods of Large-Scale Distribution Network Load Data[J]. Power System Technology, 2015, 39(11): 3134-3140.

[18] Technical administrative code of electric energy metering. DL/T448-2016: National Energy Administration, 2016.

## 5 References

[1] Electrical Meters for Measuring Alternating-current Electrical Energy. JJG 596-2012: General Administration of Quality Supervision, Inspection and Quarantine of the People’s Republic of China, 2012.

[2] YANG Chunbo, LING Song. Smart Grid Analysis and Visualization Based on Big Data Framework[J]. Chinese Journal of Electron Devices, 2020, 43(05): 1004-1009.

[3] BAO Fu, HUANG Zuyuan. Intelligent Analysis Method for Energy Consumption of Large Customers Based on Stream Computing[J]. Power System Protection and Control, 2021, 49(11): 148-154.

[4] JIN Yangxin. Electrical Power Meter Error Overproof Calculation Model Based on Fuzzy Neural Network[J].

Power System Technology,2019,43(06):1962-1968.

[5] WU Wei. Market capacity forecast and prospect analysis of international smart meter industry [J]. Market Research, 2015 (01): 43-45.

[6] GE Xiaoxu, ZHANG Yu. Development Prospect Analysis and Market Capacity Prediction of Internet Plus Smart Meters[J]. Heilongjiang Electric Power, 2020, 42(01): 56-60.

[7] QIU Huadong, WANG Weifeng, CHEN Hao, LIU Jing, SHUAI Jinrong, LI Qinqin, QIAN Gensheng. Study on Remote Diagnosis Model of Anomaly About Measurement Point Based on AMI Data[J]. Power System Technology, 2018, 42:1-6.

[8] KONG Xiangyu, MA Yuying, LI Ye, WANG Chengshan, ZHAO Xin. Remote Estimation Method for Measurement Error of Smart Meter Based on Limited Memory Recursive Least Squares Algorithm[J].

Proceedings of the CSEE, 2020, 40(07): 2143- 2151+2394.

[9] CHEN Hao, QIAO Yanan, LIU Jing, LI Yang, YANG Ting. Analysis Method for Operation Error of Smart Meter Considering Ill-Conditioned Model[J]. Electric Power Construction, 2020, 41(02): 94-100.

Liu Jing Yu Haibo Chen Tianyang Chen Hao Gao Bo The Authors
