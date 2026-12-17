---
pubid: OIML Bulletin 2022-03-04
issue: 2022/03
seq: 3
title: 'Data science meets legal metrology: inspiring trust in the processing and
  dissemination of measurement data'
authors:
- Federica Gugole
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 17
  to: 20
pdf_pages:
  from: 18
  to: 21
figures: []
source_pdf: oiml_bulletin_july_2022.pdf
series_continuation: false
---

# Data science meets legal metrology: inspiring trust in the processing and dissemination of measurement data

**Federica Gugole**

## Abstract

Data science is entering into metrology. An increasing number of applications in metrology and legal metrology incorporate substantial contributions from this relatively new field of science. Data science combines statistical concepts and algorithms with computer science techniques to extract knowledge from measurement data. Especially in areas where large volumes of data are collected, approaches of data science are useful in the reduction of data and the extraction of the information of interest to, for example, operate energy grids or to assess the concentration levels of air pollutants for compliance with regulatory limits. VSL’s new Data Science and Modelling group is dedicated to the research and development of data science applications in metrology. The application of these more sophisticated techniques for the processing of data and the transmission of measurement results is essential to meet, for example, the challenges of the energy transition and climate change as shown by recent research projects. However, current regulations do not cover the usage of such novel techniques. Therefore supplementary regulations are needed to meet the climate targets.

## Introduction

In many traditional areas of metrology small data sets are obtained to, for example, evaluate the standard deviation of a series of indications, or to obtain a model for describing the calibration data of a thermometer or a reproducibility effect in the calibration of an instrument (see annex H of [1]). There is, however, an increasing number of applications in metrology, such as in energy metering and in the manufacturing industry where much larger volumes of data are becoming available. These data are often collected to control and optimize the processes that generate them as well as, for example, for custody transfer. In this article, we introduce data science and its contribution to the energy transition. In particular, we outline how data science contributes to the management and evaluation of data from electricity and gas grids, and from air quality sensor networks. In these examples we also highlight the challenges that are brought to legal metrology by the usage of modern data science techniques. VSL’s newly established Data Science and Modelling Group is a response to the increased need for mathematical, statistical and computational expertise in calibrations and in research and development.

Data science and the energy transition Data science is an interdisciplinary field focused on the extraction of valuable knowledge from sets of data.

It uses techniques and theories from mathematics, statistics, computer science, information science and domain knowledge. A data scientist is thus someone who develops models, writes programming code, and combines it with statistical knowledge to create insights from the data. Advanced techniques with great potential come from the fields of machine learning (ML) and artificial intelligence (AI), which are closely related to data science. ML is dedicated to understanding and building methods that leverage data to improve performance on some selected tasks. AI instead is the study of systems that perceive their environment and take actions to maximize the chance of achieving the goal (these systems are also known as intelligent agents). The fourth industrial revolution (“Industry 4.0”) is about smart automation and increasing connectivity.

Data science plays a key role in Industry 4.0. Since the advent of computers in the third industrial revolution, more and more data are generated and stored. Thus, it became easier to use these data to, for example, find interrelationships between different events and optimize the process to, for example, reduce undesired events and increase revenue. Process automation, already introduced during the third industrial revolution, is another key component of Industry 4.0. In fact, the overall target of Industry 4.0 is to combine automation and data science to develop a system that continuously MEASUREMENT DATA Data science meets legal metrology: inspiring trust in the processing and dissemination of measurement data FEDERICA GUGOLE, GERTJAN KOK AND ADRIAAN VAN DER VEEN VSL, Thijsseweg 11, 2629 JA, Delft, The Netherlands 17 Correspondence to:

Federica Gugole (fgugole@vsl.nl)

18 advantages and shortcomings of the different data science techniques when applied to the problem at hand. This will ultimately lead to the development of guidelines and regulations covering the new challenges brought about by the energy transition. The fact that the OIML recently established a Digitalisation Task Group

[7] is a sign that the OIML, also, is aware of the impact that Industry 4.0 may have on legal metrology.

Hydrogen in gas grids The injection of hydrogen into gas grids is another example where additional challenges are presented to transmission and distribution system operators (TSOs and DSOs). When blending hydrogen and natural gas, the blended gas has (depending on the relative volume of hydrogen injected) a substantial difference in calorific value and Wobbe index [8]. The resulting fluctuations are rather large and they affect metering performance, as well as the totalization of volume or energy delivered. There are growing concerns among TSOs and DSOs that the current measurement and computational infrastructure is inadequate for dealing with large variations in supply and demand, and in gas properties. Current models for the totalization of volume and energy (e.g. OIML R 140 [9] and ISO 15112 [10]) assume independence of the measurement results, and ignore the effects of the frequency of measurement. Furthermore, the total is approximated by a sum rather than computed by an integral, and temporal effects in data are neglected. Hence, a comprehensive approach, based on realistic assumptions concerning the data collected and the conditions in the hydrogen supply line is lacking. The measurement uncertainty is therefore likely to be severely underrated. Models and techniques from data science will help in improving the models, thus ensuring that the results computed from these measurement systems meet the requirements of TSOs, DSOs and governments, and conform to international regulations, such as OIML R 137 [11] and OIML R 140 [9]. In the project “Metrology for the hydrogen supply chain”, research is carried out into the magnitude of these effects and better models are being developed. The aim is to improve the evaluation of measurement uncertainty in fiscal metering by applying methods from, for example, data science, flow metering and the calculation of gas properties.

Sensor networks for air quality Another example of a modern application involving metrology and data science, and having a legal aspect is given by geographically distributed sensor networks that and automatically monitors assets and processes in real time and takes decisions according to the data that it receives.

Data science is a key player also in the energy transition towards a more sustainable economy and environment. The introduction of energy from renewable sources presents new challenges where data science can contribute to a solution. Data may be used to, for example, forecast the amount of energy supplied to and withdrawn from grids, thereby contributing to the stability of operation of those grids as well as to accurate billing. Data science can also help in retrieving pieces of information that are necessary to policy makers, e.g. to reduce pollutant emissions and improve air quality. Data science thus offers tools that enable the energy transition. However, misuse of these techniques may lead to the incorrect actions being taken and to the introduction of mistrust.

Smart electricity grids The regulation of active electrical energy meters has been internationally established in OIML R 46 [2]. The first essential requirement of these electricity meters is that they measure the electrical energy consumption correctly within the applicable maximum permissible errors (MPEs) [3,4]. However, these smart meters can also transmit information about energy consumption and generation, and instantaneous voltage, current and power levels at a high frequency (potentially up to every second) to the grid operator. In the framework of the energy transition this information is becoming of fundamental importance for the balance of the grid.

With the rapid increase of renewable sources of electricity such as solar panels at the generation side and large consumers such as electric vehicles at the consumption side the grid is becoming more congested, and rapid fluctuations at both the supply and demand side add an additional layer of complexity in operation and billing. In order to keep the grid running stably, advanced data science techniques and autonomous steering algorithms will become essential. Initial work optimizing the sensor network topology with a limited number of meters has already been carried out [5].

However, it is foreseeable that additional problems in the grid will arise in the near future, that more measurements will be needed, and that more regulatory recommendations will be necessary. This may involve both the smart meters performing the measurements, and the post-processing of their data used, for instance, to determine the stability of the electricity distribution network [6]. Therefore, it is necessary to establish groups of experts with domain knowledge both in metrology and in data science who can research the

19 measurement uncertainty is described in the Guide to the expression of uncertainty in measurement suite of documents (OIML G 1-1xx GUM) [1][18][19][20]. The use of statistical methods is most prominently visible in type A evaluations of measurement uncertainty, and OIML G 1-100 [1] describes the calculation of the mean, variance (standard deviation), and covariance from series of observations.

In principle, the GUM allows for a much wider application of statistical methods in the evaluation of measurement uncertainty. The first reflection that a much wider family of models can be contemplated to describe measurement data is in OIML G-1-GUM 6 [20], which describes the development and use of measurement models [21]. The models described intend to give an impression of the possibilities, rather than very specific guidance on what to use. The use of frequentist and Bayesian statistical methods in metrology for evaluating the uncertainty of input quantities is well covered in the literature [22][23][24] [25][26]. Bayesian methods, for instance, are particularly helpful in cases where there is substantive prior knowledge (i.e. knowledge about parameters before the measurement) to be combined with measurement data.

An interesting example where the choice of the type A method makes a substantial difference is in the evaluation of the uncertainty of the temperature of a water bath (OIML G-1-GUM 6, 11.7.3 [20]). Modelling the readings using a time series analysis provides a standard uncertainty that is about three times larger than the naive evaluation using OIML G 1-100, 4.2 [1], which treats the observations as mutually independent. In this respect, OIML G-1-GUM 6 forms a bridge between the GUM framework for measurement uncertainty and data science and provides a mechanism to include advanced models and techniques from data science, machine learning, and artificial intelligence in the GUM framework.

## Conclusions

New, more advanced data science techniques developed in fields such as machine learning and artificial intelligence are entering metrology. Especially in areas where large amounts of data are generated and collected, these approaches are valuable tools to extract knowledge and optimize operations. Here we have presented a non-exhaustive list of examples where data science could play a crucial role and speed up the energy transition towards a more sustainable economy and environment. In recent research projects on electrical grids [5], electricity meters [3] and the factory of the future [27] the need to use data science techniques are used for environmental monitoring. The data of such a network can be used to track how air temperature and the emissions of pollutants have been fluctuating in time and detect the presence of increasing or decreasing trends. These pieces of information might then be used by policy makers to take informed decisions regarding the type of measures to take to improve air quality and to meet the climate targets. An appropriate analysis of the measurement data that takes into account, for instance, the type of the sensors, their geographical distribution, calibration and uncertainty information of the individual sensors (possibly supplemented by information regarding the weather) can contribute to the extraction of new and more reliable insights.

A correctly performed data analysis can thus assist policy makers in the decision process. However, an erroneous data processing may lead to insufficient conclusions that can result in erroneous decisions, which may have serious societal consequences.

The OIML has published a number of Recommendations related to measuring pollutants: OIML R 143 [12] and OIML R 144 [13] deal with the continuous measurement of SO2, CO and NOx in stationary source emissions, while OIML R 82 [14] is dedicated to Gas chromatographic systems for measuring the pollution from pesticides and other toxic substances, and OIML R 83 [15] to Gas chromatograph/mass spectrometer systems for the analysis of organic pollutants in water. Additionally, the performance assessment of single nodes of an air quality sensor network measuring gaseous pollutants in air is described in the Technical Specification CEN/TS 17660-1:2021 [16] recently published by CEN. However, a specification that addresses the analysis of the data of the sensor network as a whole does not seem to exist. Since emission measurements are achieved by a combination of sensor network measurements and mathematical modelling, a written standard addressing the data analysis for such networks with regulatory impact would be desirable, in particular when considering the increasing attention in monitoring the air quality and in regulating pollutant emissions. Currently such issues are dealt at the national level, although a harmonized international standard would be beneficial.

Data science and measurement uncertainty The evaluation of measurement uncertainty is an essential part of legal metrology work. Measurement results are often used to assess compliance with regulatory limits, and the decision rules applied often take the measured value and the associated expanded uncertainty as inputs [17]. The evaluation of

20

[9] OIML R 140:2007, Measuring systems for gaseous fuels.

[10] ISO 15112:2018, Natural gas — Energy determination.

[11] OIML R 137:2012, Gas meters.

[12] OIML R 143:2009, Instruments for the continuous measurement of SO2 in stationary source emissions.

[13] OIML R 144:2013, Instruments for the continuous measurement of CO and NOx in stationary source emissions.

[14] OIML R 82:2006, Gas chromatographic systems for measuring the pollution from pesticides and other toxic substances.

[15] OIML R 83:2006, Gas chromatograph/mass spectrometer systems for the analysis of organic pollutants in water.

[16] CEN/TS 17660-1:2021, Air quality - Performance evaluation of air quality sensor systems - Part 1:

Gaseous pollutants in ambient air.

[17] OIML G 1-106-en (2012), Evaluation of measurement data - The role of measurement uncertainty in conformity assessment.

[18] OIML G 1-101-en (2008), Evaluation of measurement data - Supplement 1 to the “Guide to the expression of uncertainty in measurement” - Propagation of distributions using a Monte Carlo method.

[19] OIML G 1-102-en (2011), Evaluation of measurement data - Supplement 2 to the “Guide to the expression of uncertainty in measurement” - Extension to any number of output quantities.

[20] OIML G 1-GUM 6-en (2020), Guide to the expression of uncertainty in measurement — Part 6:

Developing and using measurement models.

[21] Van der Veen A.M.H., Cox M.G. and Possolo A.

(submitted), GUM guidance on developing and using measurement models, Accreditation and Quality Assurance.

[22] Possolo A. (2014), Statistical models and computation to evaluate measurement uncertainty, Metrologia 51, pp. S228–S236.

[23] Possolo A. and Elster C. (2014), Evaluating the uncertainty of input quantities in measurement models, Metrologia 51, pp. 339–353.

[24] Klauenberg K., Wübbeler G., Mickan B., Harris P. and Elster C. (2015), A tutorial on Bayesian normal linear regression, Metrologia 52, pp. 878–892.

[25] Van der Veen A.M.H. (2018), Bayesian methods for type A evaluation of standard uncertainty, Metrologia 55, pp. 670-684.

[26] Klauenberg K., Martens S., Bosnjakovic A., Cox M.G., van der Veen A.M.H. and Elster C. (2022), The GUM perspective on straight-line errors-invariables regression, Measurement 187, pp. 110340.

[27] EMPIR 17IN12 Met4FOF (2018 – 2021), Metrology for the Factory of the Future.

proved to become more and more pronounced.

Consequently, VSL established a new group dedicated to the research, development and application of data science techniques, as well as to creating best practices for the processing and dissemination of measurement data. Considering the legal and societal consequences that measurement data have in areas such as electricity grids, supply chains and air pollution monitoring, improved or supplementary regulations profiting from the application of these more advanced techniques are needed.

## Acknowledgements

The authors acknowledge the support of the project 21GRD05 Met4H2, which has been selected for funding under the European Partnership on Metrology program co-financed by the Participating States and from the European Union’s Horizon Europe research and innovation programme.

## References

[1] OIML G 1-100-en (2008), Evaluation of measurement data - Guide to the expression of uncertainty in measurement.

[2] OIML R 46:2012 Active electrical energy meters.

[3] EMPIR 17NRM02 MeterEMI (2018 - 2021) Electromagnetic Interference on Static Electricity Meters.

[4] Helko E. van den Brom, Ronald van Leeuwen, Zander Marais, Bas ten Have, Tom Hartman, Marco A. Azpúrua, Marc Pous, Gertjan J.P. Kok, Marijn G.A. van Veghel, Ilia Kolevatov, Helge Malmbekk, Ferran Silva and Frank Leferink (2021), EMC Testing of Electricity Meters Using Real World and Artificial Current Waveforms, IEEE Transactions on Electromagnetic Compatibility, vol. 63, no. 6, pp. 1865-1874.

[5] EMRP ENG63 GridSens (2014 - 2017), Sensor network metrology for the determination of electrical grid characteristics.

[6] F. Ni, P. H. Nguyen, J. F. G. Cobben, H. E. Van den Brom and D. Zhao (2018), Three-Phase State Estimation in the Medium-Voltage Network with Aggregated Smart Meter Data, Int. J. Electr. Power Energy Syst. 98, pp. 463-473.

[7] BIML Report on the inaugural meeting of the OIML Digitalisation Task Group (OIML DTG),

[8] ISO 6976:2016, Natural gas — Calculation of calorific values, density, relative density and Wobbe indices from composition.
