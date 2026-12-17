---
pubid: OIML Bulletin 2023-03-07
issue: 2023/03
seq: 7
title: Construction and application of a power metrology intelligent laboratory Jing
  Meng, Xiaomeng Duan, Jingfen Bai, Yubo Yang, Bo Gao, Hao Chen
authors: []
lang: en
section: technique
kind: article
era: digital-pdf
pages:
  from: 42
  to: 47
pdf_pages:
  from: 45
  to: 50
figures: []
source_pdf: 2023-03_oiml_bulletin_july_2023_part1.pdf
series_continuation: false
---

# Construction and application of a power metrology intelligent laboratory Jing Meng, Xiaomeng Duan, Jingfen Bai, Yubo Yang, Bo Gao, Hao Chen

## 1 Abstract

A power metrology laboratory is an important part of the basic guarantee and supporting role of measurement. But it has a low degree of detection automation, insufficient measurement data sharing and other problems, resulting in hidden laboratory management dangers and integrity risks. The advent of the digital age and the development of information technology, together with the digital transformation of power metrology laboratory has become an inevitable trend. In order to improve the efficiency of the inspection process and improve the quality of laboratory management, the construction framework of a power metrology intelligent laboratory is proposed, the control and data sharing methods of power metering equipment are studied, the application mode of digital calibration certificates in the power industry is explored, the value of measurement data to support measurement supervision is explored, and the construction of power metrology intelligent laboratories and other industries in various countries provides theoretical and technical references.

Keywords: power metrology intelligent laboratory;

digital transformation; informatization; construction framework

## 2 Introduction

The International Bureau of Metrology (BIPM) and the International Organization of Legal Metrology (OIML) declared the theme of World Metrology Day 2022 as ‘Metrology in the Digital Era’ [1].

It is proposed to establish an international unit system digital framework, promote the digital transformation of measurement, and support the healthy development of the digital economy. It is foreseeable that the digital transformation of measurements will be a major and far-reaching change, which will play a greater role in the healthy development of the global digital economy[2].

The power metrology laboratory conducts operations such as verification, calibration, and testing of power measurement equipment to ensure the accuracy and reliability of electrical quantities, which is the technical support for scientific research innovation and industrial development in the power industry. Effective management and resource utilization of power metrology laboratories not only reflect the strength of a laboratory’s software and hardware, but also serve as an important means for the laboratory to practice legal metrology. With the increase in laboratory tasks, power metrology laboratories in various countries have encountered problems such as a low degree of detection automation, insufficient equipment and data sharing, and a low level of management informatization; the data is time-consuming and is prone to error, and also there are management risks and reputation risks.

In view of the above problems, it is proposed to use the Internet of Things (IoT) and other technologies to build an intelligent platform for power metrology laboratories. The platform includes a three-tier architecture consisting of a perception layer, a network layer, and an application layer, which together promote the coordination of laboratory personnel, equipment and other elements. Relying on the intelligent platform, the visualization, automation and paperless laboratory detect business are realized, and the informatization and intelligence of laboratory management are realized.

## 3 Construction content of a power metrology

intelligent laboratory The main workflow of the traditional power metrology laboratory can be defined as follows: for the measured equipment, personnel operate the equipment to carry out detection work, and issue a certificate according to the test results. The above workflow involves the fiveelement theory of “human, machine, material, method and environment” in the field of laboratory management, and produces corresponding personnel management, equipment management, material management, sample and system management, and environmental control requirements.

The standard ISO/IEC 17025 “General requirements for the competence of testing and calibration POWER METROLOGY Construction and application of a power metrology intelligent laboratory JING MENG, XIAOMENG DUAN, JINGFEN BAI, YUBO YANG, BO GAO, HAO CHEN China Electric Power Research Institute, P.R. China 42

43

### 3.1 Power metrology intelligent laboratory

architecture The above standards and guidelines have improved the informatization level of the laboratory, but there are still some problems in the operation and management of the power metrology laboratory.

The number and variety of power metering equipment, the interface and communication mode of the equipment are diverse, the operation of the equipment and the issuance of the report need to be manually input, and the degree of automation of the laboratory to carry out the detection activities is low. The application mechanism of laboratory resources and data sharing is vague, and data sharing lacks real-time performance. Laboratory quality supervision and control and other quality system management mainly rely on manual experience, and so there are security risks.

In response to the above issues, this article proposes to use technologies such as the Internet of Things [7-8], digital twins [9], and digital calibration certificates to an intelligent platform for power metrology laboratories. The platform includes a three-layer architecture of perception layer, network layer, and application layer, as shown in Figure 1:

The role of the perception layer is to collect information on laboratory equipment, personnel, and laboratories” stipulates the general requirements for laboratory capability, fairness and consistent operation[3]. This standard is also applicable to the management of power metrology laboratories. For the representation of measured values, a data model based on the SI units was designed in the European research project known as SmartCom 17IND02 [4-6] and a prototypical XML data exchange format was developed that ensures machine readability. This machine readable certificate is called a digital calibration certificate (DCC).

The development and application of DCCs promote the transformation of traditional paper calibration certificates to machine-readable documents. The standard IEEE 1876 “IEEE standard for networked smart learning objects for online laboratories”defines the method of intelligent interactive learning objects for storing, retrieving and accessing online laboratories and related data. IEEE 1876 defines the online laboratory (Lab) as ‘a laboratory as a service’(LaaS), and also defines a standard interface to integrate the online laboratory as an intelligent learning object into the learning environment and learning object library. The guideline ASTM E1578-2018 describes the laboratory information processing, which is suitable for the development and application of laboratory information management systems (LIMS), laboratory execution systems(LES), laboratory information systems (LIS), and other information systems.

Figure 1: Intelligent laboratory platform

44 perception of the laboratory is realized. Through the control of the equipment and the electronic design of the laboratory testing business process, digital calibration certificate and mobile terminal application, the automation of laboratory testing is achieved.

### 3.2.1 Access and control methods for the

equipment To build a laboratory perception layer, the first step is to solve the connection problem of the different measurement equipment in the laboratory. The mainstream multimeter and oscilloscope meters in the power metrology laboratory use the GPIB interface and Standard Commands for Programmable Instruments (SCPI) instruction, such as Fluke, Keysight, and Tektronix’s multimeter using SCPI instruction.

Commonly used standard energy meters, transformers, and other equipment often use RS-232 interfaces, and Modbus protocols; some new intelligent equipment also uses Ethernet interfaces. Based on the current situation of different interfaces and communication protocols for power metering equipment, in order to achieve automatic control and testing process management of the equipment, it is necessary to modify and optimize the existing equipment. The implementation methods include protocol conversion, WebService, database connection, and reading or image data recognition, as shown in Figure 2. For newly added equipment, digital access and data exchange of power laboratory measurement equipment can be achieved through unified software development and unified protocols.

the environment, and to collect and package data such as laboratory environmental variables and equipment status to the network layer.

The network layer solves the problem of heterogeneous fusion of equipment and data, and standardizes the data collected by the perception layer and then transmits it to the application layer.

The application layer integrates the management of various business tasks such as the receiving and sending equipment, detection tasks, digital certificates, measurement technology institutions, equipment management, personnel team building and management, quality planning, measurement data analysis and management. The application layer also has functions such as intelligent warning, automatic reporting, detection process monitoring, and equipment status monitoring.

The control and supervision of the detection business process of the power metrology laboratory are realized, which solves the problem of the low degree of detection automation and can significantly improve the laboratory management efficiency.

### 3.2 Comprehensive perception and detection

automation The multi-dimensional perception based on the IoT is the sense of the intelligent laboratory. By collecting the data information of laboratory equipment, the environment, personnel and other elements, a comprehensive Figure 2: Three ways of laboratory equipment interconnection

45

### 3.3 Data sharing and intelligent applications

The power metrology intelligent laboratory applies big data technology, connecting all elements of the laboratory, and providing data support for intelligent applications. For example, for paper or electronic reports retained in history, text image information recognition technology and natural language processing technology are applied to realize digital storage and structured storage of multi-type report information such as paper and image. Laboratory personnel can quickly track the whole life cycle data of the equipment, retrieve the verification certificate and other data of the laboratory equipment in recent years, and provide the basis for querying the verification quality and the running state of the measuring equipment.

The intelligent laboratory is oriented to heterogeneous systems and various API interfaces, and regularly collects discrete data generated by various terminals and sensors. The basic data is processed and converted into a unified standard format. After the data is structured, the models of personnel dynamics, equipment use dynamics, environmental real-time status, and equipment quality evaluation are formed through data analysis, rational allocation of personnel and equipment, accurate evaluation of its benefits, and evidencebased personnel assessment. By optimizing the allocation of funds, it provides data support for the expenditure of purchase and maintenance funds, making the allocation of funds more fair and scientific. Inappropriate arrangements are corrected to form a more reasonable medium-and long-term planning through in-depth analysis of the data.

## 4 Application and effectiveness

Based on the three-tier architecture of the perception layer, network layer and application layer, an intelligence laboratory platform is built in the State Grid Corporation of China, forming a digital business chain of collecting data, collecting information and forming decision-making. Its application has achieved good results.

### 4.1 Laboratory visualization

The protocols of electrical energy standard equipment such as ZERA-MTS320, Radian-RS913, and GeningYC1893D in the laboratory were analyzed and converted based on digital twin technology and IoT; modeling and

### 3.2.2 Environment control

A good laboratory environment is of great significance to the laboratory [10]. Intelligent devices such as sensors and data collectors are used to monitor the laboratory environmental parameters. Equipment such as temperature and humidity sensors, intelligent sockets, infrared remote control equipment, humidifiers, and exhaust fans are connected through edge networks. According to the data obtained by the sensor, it is judged whether the current environment meets the detection conditions, and the equipment control or early warning message is pushed to the laboratory personnel in time. If necessary, safe operations such as automatic power cut off can be adopted to realize the monitoring and control of environmental parameters such as temperature, humidity, light and air pressure in the laboratory.

### 3.2.3 Application of DCC

Based on the design specification of DCC, the elements and structure of its measurement results part are extended, and the electromagnetic measurement metadata model is designed to meet the digital needs of the calibration and detection business of all values of the electromagnetic field detection carried out by the power metrology laboratory. At the same time, the data obtained by the perception layer is used to establish the digital calibration certificate generation, analysis, verification and reading related components in the application layer, so as to realize the computer readability and verifiability of the digital calibration certificate.

### 3.2.4 Application of a mobile terminal

The mobile application is not only the window of the content and value of the intelligent laboratory, but also the forefront of the communication between users, experimental personnel and the power metrology laboratory. Mobile applications can be implemented by using web pages, mini programs, or specialized APP.

Mobile applications have changed the customer service mode, providing online appointments, progress tracking, report queries and other services to gain customer trust. The intelligent laboratory develops special APP to meet the needs of internal information query and equipment management control, reads and calls data services through API interfaces, and control various equipment based on preset interfaces remotely.

46

### 4.3 Establish a quantity traceability information

network The intelligent laboratory platform connects the measurement standard and working measurement equipment. Based on the data of the overall scale, geographical distribution, measurement ability, daily maintenance, repeatability stability assessment and measurement comparison of measurement equipment at all levels, the traceability relationship topology and traceability chain network of measurement equipment are established. Finally, a traceability information network with multiple path information branches, traceability information of measurement equipment at all levels and information linkage is formed.

Based on the information network of quantity transmission and traceability, the platform can dynamically monitor the quantity traceability of measuring equipment in real-time, achieving full lifecycle supervision of the production, verification, and scrapping of measuring equipment. The platform collects the traceability of all the equipment in the laboratory, and fully supports the metrological supervision department to grasp the operation of the national value transfer traceability system.

### 4.4 Data-enabled risk early warning and control

In addition to generating certificates, the platform aggregates and utilizes multi-source metrology data resources such as verification, calibration, and process control of laboratory power metering equipment, and the metrology data is structured to form a clear and comprehensive risk frequency and hazard level model for various risk factors, which can provide accurate data support for risk assessment. Combined with the historical traceability, test comparison and stability data of standard instruments, the platform dynamically monitors the deviation trend of equipment measurement performance, intelligently warns the equipment if there is a serious deviation in the trend, and carries out adjustment in a timely manner, so as to realize real-time monitoring of equipment operation status, advanced operation and maintenance. Through multi-dimensional collection, analysis and evaluation, the visual management and control of power metrology data can be realized, and the coverage, accuracy and effectiveness of metrology supervision are also improved.

## 5 Summary

The construction architecture, equipment access mode, data sharing and application of power metrology simulation were conducted on the platform. On this basis, the platform can summarize, analyze and predict the laboratory operation status such as active personnel, online equipment, environmental status, samples under test, business analysis and prediction through the collation, statistics and in-depth mining of various types of data which is displayed through mobile terminals, computers and smart screens as shown in Figure 3.

### 4.2 Automation and paperless detection

The electronic process is designed to realize the online operation of personnel file management, equipment file management and system activities, and the paperless laboratory is achieved. The original information and the record of the detection that the engineer originally needs to fill in manually can be completed online, and the test parameters and results can be recorded automatically. The detection automation is achieved based on the unified access and control of the equipment.

On the basis of the digital calibration certificate designed by the PTB, key elements such as standard equipment and traceability information, laboratory accreditation information, and their associated relationships have been expanded, and the SGCC-DCC model with the characteristics of the State Grid Corporation of China was formed. In addition, the application of digital calibration certificate generation and verification is carried out in the State Grid Corporation of China to realize the paperless digital calibration certificate. The automation and paperless detection improves the efficiency of the metrology laboratory, saves operating expenses, facilitates data statistics and analysis, and also reduces the use of paper, thereby saving natural resources, reducing environmental pollution and carbon emissions. This is in line with the sustainable development goals (SDG) and has outstanding demonstration effects and social significance.

Figure 3: Laboratory visualization

47

[3] ISO/IEC 17025:2017 - General requirements for the competence of testing and calibration laboratories[S]. International Organization for Standardization, 2017

[4] Acˇko B, Weber H, Hutzschenreuter D, et al.

Communication and validation of metrological smart data in IoT-networks[J]. Advances in Production Engineering & Management, 2020, 15(1).

[5] Heeren W, Müller B, Miele G, et al. SmartCom— Key Findings for digitalisation in Metrology[C]//2021 IEEE International Workshop on Metrology for Industry 4.0 & IoT (MetroInd4.

0&IoT). IEEE, 2021: 364-369.

[6] Mustapää T, Nikander P, Hutzschenreuter D, et al. Metrological challenges in collaborative sensing:

Applicability of digital calibration certificates[J]. Sensors, 2020, 20(17): 4730.

[7] Perkel J M. The Internet of Things comes to the lab[J]. Nature, 2017, 542(7639): 125-126.

[8] Giles J. The digital lab: lab-management software and electronic notebooks are here—and this time, it’s more than just talk[J]. Nature, 2012, 481(7382): 430-432.

[9] Guc F, Viola J, Chen Y Q. Digital twins enabled remote laboratory learning experience for mechatronics education[C]//2021 IEEE 1st International Conference on Digital Twins and Parallel Intelligence (DTPI). IEEE, 2021: 242-245.

[10]Wilson S, Frey J . The smart Lab: Experimental and environmental control and monitoring of the chemistry laboratory[C]// International Symposium on Collaborative Technologies & Systems. IEEE, 2009.

intelligent laboratory still lack guiding documents, and this paper has proposed the construction architecture of a power metrology intelligent laboratory, which realizes the collaboration of all elements in a power metrology laboratory, and improves the automation level and the quality and efficiency of laboratory management.

The State Grid Corporation of China will propose the Standardization for Laboratory Electromagnetic Equipment Data Exchange Interface in IEC TC85 to further standardize the data interface of power metrology laboratory equipment. It will also propose an in-depth study of digital calibration certificates application for OIML R 46 test items and data, and provide technical references for the digital transformation of technical specifications such as OIML R 46. It will explore the metrology data management model, improve the technical specification system of metrology data, give play to the supporting role of metrology data in enterprise production, research and development, government supervision and management, and provide construction experience for the construction and digital transformation of metrology laboratories in power and other industries in various countries. -

## 6 References

[1] Lazzari A, Pou J M, Dubois C, et al. Smart metrology: the importance of metrology of decisions in the big data era[J]. IEEE Instrumentation & Measurement Magazine, 2017, 20(6):22-29.

[2] Kontic´ L, Vidicki D. Strategy for digital organization: Testing a measurement tool for digital transformation[J]. Strategic Management, 2018, 23(1): 29-35.

Jing Meng Xiaomeng Duan Jingfen Bai Yubo Yang Bo Gao Hao Chen The Authors
