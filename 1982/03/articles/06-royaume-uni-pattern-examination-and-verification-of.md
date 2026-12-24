---
pubid: OIML Bulletin 1982-03-06
issue: 1982/03
seq: 6
title: ROYAUME-UNI — Pattern examination and verification of electronic petrol dispensing
  equipment
authors:
- F. A. Rasey
lang: en
section: null
kind: article
era: image
pages:
  from: 14
  to: 25
figures:
- file: figures/fig-p016-01.png
  page: 16
  bbox:
  - 160.0
  - 392.0
  - 925.0
  - 567.0
  width_px: 1351
  height_px: 309
- file: figures/fig-p016-02.png
  page: 16
  bbox:
  - 159.0
  - 595.0
  - 930.0
  - 1058.0
  width_px: 1361
  height_px: 818
- file: figures/fig-p016-03.png
  page: 16
  bbox:
  - 163.0
  - 1092.0
  - 932.0
  - 1426.0
  width_px: 1358
  height_px: 589
- file: figures/fig-p016-04.png
  page: 16
  bbox:
  - 158.0
  - 1462.0
  - 927.0
  - 1887.0
  width_px: 1358
  height_px: 751
- file: figures/fig-p016-05.png
  page: 16
  bbox:
  - 161.0
  - 1898.0
  - 935.0
  - 2274.0
  width_px: 1367
  height_px: 664
- file: figures/fig-p016-06.png
  page: 16
  bbox:
  - 959.0
  - 394.0
  - 1743.0
  - 948.0
  width_px: 1384
  height_px: 978
- file: figures/fig-p016-07.png
  page: 16
  bbox:
  - 966.0
  - 988.0
  - 1740.0
  - 1629.0
  width_px: 1367
  height_px: 1132
- file: figures/fig-p016-08.png
  page: 16
  bbox:
  - 964.0
  - 1642.0
  - 1739.0
  - 2274.0
  width_px: 1368
  height_px: 1116
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 259.0
  - 337.0
  - 1643.0
  - 1333.0
  width_px: 2445
  height_px: 1759
- file: figures/fig-p027-01.png
  page: 27
  bbox:
  - 330.0
  - 354.0
  - 570.0
  - 592.0
  width_px: 424
  height_px: 421
source_pdf: 1982-bulletin-88.pdf
series_continuation: false
---

Chief Examiner, National Weights and Measures Laboratory

RESUME — L'exposé suivant a été présenté lors du séminaire OIML sur l'électronique, en septembre 1981, et décrit essentiellement les prescriptions et méthodes d'approbation de modèle de postes de distribution d'hydrocarbures équipés de dispositifs électroniques, telles qu'elles sont actuellement appliquées par le National Weights and Measures Laboratory.

SUMMARY This paper was presented at the OIML seminar on electronic devices in Boras in September 1981 and is published with Crown copyright. The author describes in particular the pattern approval methods and requirements as applied by the National Weights and Measures Laboratory.

## Introduction

This paper examines the facilities and features made possible by current electronic technology, the new problems introduced by such facilities and features, and the criteria considered appropriate for such equipment to meet in order to gain approval for use for trade purposes in the UK. Problems and criteria common to mechanical petrol pumps are not discussed unless they produce different effects or are solved in novel ways by the use of electronics.

A modern electronic petrol dispensing system may vary from a simple single grade price-computing pump for use only by an attendant, to a complex system of 8 or even 16 dispensers installed on the forecourt for self-service use and controlled by one set of kiosk equipment. In addition to the control equipment the kiosk may also have a customer display unit, a memory of transaction facility enabling data relating to up to 32 transactions to be retained at any one time a ticket printer, a point-of-sale terminal enabling purchases other than petrol to be printed, a credit card reader, a modem for electronic fund transfer (EFT), and also the ability to change over to attendant operation on any or all pumps or to pre-payment self-service use on one pump only. This latter facility is usually for night-time use when the site is not attended. (Fig. 1 and 2).

Let us consider in detail the individual units that make up a complete system and let us also consider them in the same order as data flows to them i.e. hydraulics, transducer, electronic headwork and indicators, and kiosk equipment.

Where particular criteria are quoted they relate to the requirements of the National Weights and Measures Laboratory, UK.

## Hydraulic Components

The hydraulic components comprise a pump and a motor to drive it, a meter, an air separator, various control valves and possibly a fuel blend mecanism. All these components are essentially the same as are used in a mechanical pump and therefore will not be discussed here.

![](../figures/fig-p016-01.png)

![](../figures/fig-p016-02.png)

![](../figures/fig-p016-03.png)

![](../figures/fig-p016-04.png)

![](../figures/fig-p016-05.png)

![](../figures/fig-p016-06.png)

![](../figures/fig-p016-07.png)

![](../figures/fig-p016-08.png)

Figure 1

Examples of petrol dispensing systems (from a manufacturer's catalogue)

## Transducer

The purpose of the transducer is to convert a mechanical rotation of analogue form into an electrical digital signal. Early designs of transducers were used simply to drive a slave indicator in the kiosk in order to convert an attendant operated pump to self-service use, and for this purpose a rotating permanent magnet operating a reed switch was adequate. The advent of the electronic computer placed a more onerous task on the transducer as its output was now used to generate the primary display of volume and price-to-pay on the forecourt. One problem occurred whenever the rotor came to rest exactly at the switch operating point and mechanical vibration was also present, resulting in the switch chattering and extra pulses being generated; the introduction of a second switch set 90 electrical degrees out-of-phase with the first and a combination of the two signals proved an effective solution. Further development to reduce the size and improve the performance has produced transducers operating on transistor Hall-effect, optical and inductive principles.

## Volume Computer

The output pulses from the transducer are integrated electronically and displayed to the customer on, normally, digital indicators. If we consider the limits of error permitted on the volume measurement then we can determine the maximum digital increment that can be tolerated for the volume indicator and also the minimum pulse rate necessary to make that indication significant.

The limits of error permitted in the UK are $ \pm 0. 5 \% $ of the volume measured but not less than 1.0 % of the minimum delivery of 2 litres, i.e. the volume tolerance is never less than 0.02 litre. In order to measure such quantities the volume indicator must increment in much smaller units and hence 0.005 l is considered a reasonable value to adopt as a maximum increment. The imperial values are roughly equivalent, being: - minimum delivery = 0.5 gallon, error tolerance never less than 0.005 gallon, maximum increment = 0.001 gallon. To achieve a maximum increment of 0.005 l (0.001 gallon) the volume pulse rate must be at least 200 pulses per litre (1000 pulses per gallon); in practice 400, 500 and 1000 pulses per litre are common.

Having determined that the maximum increment on the volume indicator must be 0.005 litre (0.001 gallon) in order to test the instrument satisfactorily we must consider the effect of this increment upon the self-service customer. Should a whole number of litres or gallons be required it is not easy for the average motorist to stop the delivery within such a small increment, and hence the UK requires that for trade use - as opposed to when under test - the third decimal place digit shall not be indicated. It should be noted that the price-to-pay indication is computed taking into account this third decimal place of the volume measurement and is therefore more discriminating than the volume indicated to the customer. Should the customer dispute the price-to-pay computation it is desirable that means are provided to indicate that he has received up to 0.005 litre or 0.009 gallon more than initially indicated.

It may appear at first glance that the volume measurement is rounded down to 0.01 unit (litre or gallon) but this is not so because the maximum volume increment is 0.005 I (or 0.001 gallon) and because the transducer is not reset to zero before each delivery there may be a rounding up or down to a maximum of one pulse. The higher the pulse rate the smaller this error will be.

## Unit Price Store and Setting

The UK permits the unit price to be adjusted in increments not less than 0.1 penny (p) which is smaller than the smallest coin of the realm (1/2 p) in circulation. This means that an exact whole number of litres or gallons may result

![](../figures/fig-p018-01.png)

Figure 2

The office of a modern computerized petrol dispensing station.

in an exact price-to-pay that cannot be tendered and has to be rounded to the nearest 1/2 p. The UK regulatory body - The National Weights and Measures Laboratory (NWML) - has been criticised for permitting this but on the other hand it has also been subjected to pressure from some manufacturers to permit a 0.01 p increment. On balance the current limit seems fair and if any rounding of the price-to-pay is objected to then very slightly less, or more, than one litre or one gallon may be delivered.

The mechanical incremental blender type of pump offering up to 9 grades of fuel was in common use when the 0.1 p increment was introduced and at that time a spread of $ 8 \times1 / 2 $ p in the unit price was considered far too great.

## Price-to-Pay Computer

The price-to-pay computation is the product of the measured volume and the unit price and the fractional part of this price will often contain 4 figures $ (.005\times.1=.0005) $ and therefore will need to be rounded before being indicated. The rounding tolerance need be only one half the lowest value currency unit in circulation but as this would represent 0.25 p in the UK the NWML has increased the tolerance to 0.3 p to simplify the circuitry.

This tolerance causes no problems for the price-to-pay computer but it may cause serious problems for the hydraulic control devices of a money pre-set or pre-payment facility, dependent on the unit price of the fuel. As the unit price increases then the quantity of fuel represented by 0.3 p decreases and control of

the stop point for a given delivery of fuel becomes more critical. It should be noted that no difference is permitted between the price-to-pay indicator and the value pre-set or pre-paid.

The third decimal place of the volume measurement is always used in any price-to-pay computation, and the scale interval of the price-to-pay indication must equal the value of the lowest currency unit in circulation. Means must be provided to automatically terminate the delivery at or before the maximum capacity of the price-to-pay indicator.

## Indicators

The primary requirement of an indicator is that it should be readable under the appropriate conditions and the measurement to which it relates should be clearly and unambiguously identified.

In order to achieve this it is essential that the dial face is kept clear of all distracting information, and the indicators and their associated legends are conspicuous and of a colour that contrasts well with the background; this usually results in a black-on-white or white-on-black arrangement.

The eyesight test that a motorist is required to pass before obtaining a licence to drive has been taken as the standard in determining the minimum size of an indicator and its associated legend. The volume and price-to-pay indicators may be read at a maximum distance equal to the length of the delivery hose; with the hose limited to 4 meters in length then the minimum height of these indicators may be derived as 15 mm. The unit price indicator is always read adjacent to the pump and may therefore be smaller (10 mm).

The indication of volume, price-to-pay and unit price must be maintained and updated continuously during a delivery; this implies separate and dedicated indicators for each function. The updating of the volume and price-to-pay indicators should be directly proportional to the rate of flow of fuel up to the point at which the human eye can no longer decipher the changes; above this rate the updating may continue asynchronously. The NWML permits asynchronous updating at rates in excess of 12 characters per second.

Segmental indicators may present false information due to segment failure and hence a test facility should be provided. It is preferable that this should be a manual on-demand test rather than an automatic one, but when automatic it should precede each delivery and be of not less than 2 seconds duration. Monostable indicators require only an all 8's test but bistable indicators require all the blanks to be tested in addition to the 8's.

## Control circuits

Electronic technology has introduced a degree of flexibility in the usage of a petrol pump and its ancillary equipment not known before, but inherent with greater flexibility is a greater risk of mis-use. Let us consider the facilities available and the safeguards considered necessary in more detail.

## Fuel Grade Selection

Fuel grade selection is normally made by pressing a switch button and, compared with turning a lever, it is not obvious which button was last pressed and hence an indicator must be provided. The indicator, normally in the form of a lamp, must not operate if a grade change is inhibited for any reason even though its respective

button has been pressed. The fuel grade may not be changed during a delivery but to permit its selection either before or after the nozzle is removed, which implies before or after the hose has been dilated, some fuel may be measured before reselection of the grade is prevented. The NWML limits this quantity to 0.05 litre (0.01 gallon). The unit price indicator must also be linked to the grade selector.

## Hose Dilation

Hose dilation becomes much more obvious with digital indicators than with an analogue indicator, and any warning notice to the customer to ensure that the indicators are at zero before delivery commences takes on a new meaning. Because the problem is no worse compared with mechanical pumps but merely more obvious the NWML permits the indication of volume and price-to-pay to be suppressed for quantities less than 0.05 litre (0.01 gallon) when in use for trade. The suppression must be removed for the purposes of testing by an inspector of weights and measures. An alternative solution is to inhibit the measurement while the hose is being dilated; the unmetered quantity is again limited to less than 0.05 litre to prevent excessive unmetered fuel being delivered should the nozzle be opened before the pump motor is started.

## Money Pre-set

A money pre-set facility is inherent with most pre-payment systems and may be found useful with post-payment equipment. The almost universal use of digital indicators with an electronic petrol pump makes much more obvious to the customer any error (and there has to be some) present in the delivery; a similar problem to that of hose dilation. It does not appear unreasonable from a customer's point of view that the price-to-pay indicator should show, at the end of the delivery, exactly the price he pre-set into the equipment beforehand; control of the cut-off point for the delivery becomes more critical as the scale interval of the price-to-pay indicator becomes less significant compared to the unit price. A UK scale interval of 1/2 p coupled to a unit price approaching 40 p per litre has necessitated the development of entirely new methods of control.

## Volume Pre-set

The present trend on the part of the motorist to buy petrol by moneys worth rather than by volume has reduced the demand for a volume pre-set facility. The problems occurring with money pre-set as described above are not present with a volume pre-set for imperial measurements as the scale interval of 0.01 gallon is comparatively large. For metric deliveries, though, the scale interval reduces to 0.01 litre and the problems re-appear.

## Volume Indicator Scale Interval

The previous discussion has shown the necessity to indicate the volume in 0.005 litre or 0.001 gallon increments for test purposes, but as this digit is not normally seen by the customer it may be of a different form to the other digits. For metric use a single light emitting diode (LED) is sufficient to indicate the presence or otherwise of the 0.005 increment; for imperial measurement the LED's may be decimal or binary coded.

Due to the fact that the third decimal digit of the volume measurement is not indicated to the customer there may be a difference between the price he is asked to pay and the product of the unit price and the indicated volume; it is therefore desirable to be able to show the third decimal digit on occasion to assure the customer that he is not being overcharged.

## Nozzle Contact Bounce

A switch in the nozzle holster is used to detect the presence of the nozzle, and stowage of the nozzle after a delivery normally indicates completion of that delivery, while removal of the nozzle of an attendant operated pump initiates a sequence of events including the resetting of the indicators to zero. If the nozzle is returned to the holster in a clumsy manner the switch contact may open and close a second time and there is then a danger of the indicators being reset to zero. To avoid this possibility a time delay may be imposed to prevent any second operation of the switch being effective, but this delay must not be long enough for a second attendant, e.g. at a busy service station, to remove the nozzle without resetting the indicators to zero and being a second delivery. The minimum and maximum delays required by the NWML are 0.3 and 0.7 seconds respectively. The maximum time limit is only applicable to attendant operated pumps.

## Electronic Totalisers

Both a cost and space saving may be made by using the primary indicators to display totals as well. It is considered that two conditions must be complied with before such an arrangement might be approved, namely: (1) it must not be possible to display any totals while the pump is in use for trade nor to use the pump to deliver fuel while any totals are displayed, and (2) any display on the indicators immediately prior to the display of the totals must be stored and re-displayed after reading the totals. The legends adjacent to the indicators may not be appropriate to the display of totals but that is not considered objectionable as the pump cannot be used for trade at that particular time.

## Mains Power Supply Failure

In the case of a failure in the mains power supply it is essential that sufficient data is retained to permit the customer to pay the correct amount for the fuel received; ideally it should include volume, unit price and price-to-pay. The indications may be retained on either one or both displays on the pump, or in a store from which it can be retrieved and displayed on demand.

To determine the capacity of the back-up supply, usually a battery, two worst-cases are considered: (1) a site having 16 pumps and only one attendant and (2) a more common site having 6 pumps but being subjected to three power failures per day (due perhaps to industrial action). It is considered that one minute is sufficient time to record the data on each pump and hence a back-up capacity of 15 minutes over a period of 24 hours should suffice. It will be noted that in the event of more than one failure per 24 hours there will be a charging period for the batteries between failures. If the pumps are of the stand-alone type then a battery of this capacity must be provided for each pump.

A manual means may be provided to switch off the battery supply immediately the data are recorded, but if this is done automatically then the full 15 minutes back-up period must be provided.

## Immunity to Electrical Disturbances

Susceptibility to electrical disturbances is arguably the greatest disadvantage of an electronic petrol pump when compared to a traditional mechanical pump. Precautions can be, and are, taken in the design of the electronic circuits to reduce this susceptibility but the level of immunity required will long be a subject for further discussion. The levels of immunity quoted below are those required to be met in order to gain national approval by the NWML; they are not set so high as to ensure that equipment will never be disturbed by electromagnetic interference (EMI), yet some six years experience now gained with several manufacturers products has shown very good immunity to disturbances occurring in use.

One source of EMI has recently appeared in the UK and of a level sufficient to disturb some measuring instruments. Only a few isolated instances have been reported to date and though a survey is being carried out to gather more information this is proving rather difficult to obtain as the source of this interference is the illegal use of high powered Citizens Band radio transmitters. Output amplifiers rated at a few hundred watts are readily available for use with CB radios and there is evidence to show that this level of interference will disturb some installations.

It may be interesting to note that equipment submitted to the NWML for examination varies from being very susceptible to interference to being completely immune to levels higher than those required.

No malfunction of an electronic petrol pump shall be caused by:—

(a) Variation of the power supply voltage from-15% to+10% of the nominal.

(b) Variation of the power supply frequency by $ \pm 2 \% $ from the nominal.

(c) Power supply interruptions to any level down to :

(i) zero voltage for 10 ms or less

(ii) 50 % nominal voltage for 20 ms or less

(iii) 80 % nominal voltage for 50 ms or less

(d) Common mode randomly-phased transient overvoltages of positive or negative polarity to the following specification :

<table><tr><td>Amplitude not more than</td><td>Rise time not less than</td><td>Half-amplitude duration not more than</td><td>Repetition rate not more than</td></tr><tr><td>500V</td><td>5ns</td><td>100ns</td><td>12Hz</td></tr><tr><td>1000V</td><td>25ns</td><td>1μs</td><td>single shots</td></tr><tr><td>1500V</td><td>35ns</td><td>3μs</td><td>single shots</td></tr></table>

(e) Electrostatic discharges of up to 2 mJ at up to 6 kV at a repetition rate not more than 0.1 Hz:

(i) on the equipment

(ii) in the vicinity of the equipment

(f) Induced electromagnetic fields produced by :

(i) a cable at a distance of 25 mm carrying an alternating current of 10 amperes r.m.s. at 50 Hz, randomly keyed on and off.

(ii) a radiation of 10 V/m field strength at frequencies of 100 KHz to 500 MHz, randomly keyed on and off.

(iii) radiation from automotive electrical systems.

## Sealing

The general question of whether electronic computer circuit boards and control boards should be sealed or not has given rise to much discussion in the past and will no doubt give rise to much more discussion in the future. The NWML has decided, on balance, not to require such circuits to be sealed for the reasons given below, but it does foresee future developments incorporating more sophisticated microprocessors, simplified programming, and the appearance of a general public much more skilled in computer techniques, when it may become necessary to seal certain circuits.

The primary reasons for not requiring the electronic circuit boards in general to be sealed may be listed as follows:—

(a) the circuits are all digital and therefore it is not easy to alter the accuracy by a small amount - a fraudulent practice with a lower risk of detection.

(b) the computer circuits are highly complicated and until recently not re-programmable.

(c) when the functions are re-programmable it is a quite sophisticated operation and not one that could be carried out by other than an expert in the art.

(d) most attempts to interfere with a circuit board would result in the equipment failing to function.

(e) when a component on a board fails it usually results in a catastrophic failure of the equipment and becomes obvious immediately.

(f) if the individual boards are not sealed there is little reason to seal the computer housing to the pump frame.

Notwithstanding the above it is considered necessary to seal the imperial/ metric converter if this takes the form of a switch or other pre-set control; it is preferable that this conversion is achieved by soldered links in which case sealing is not required.

## Self-Service Kiosk Equipment

Early kiosk equipment was simple and merely provided a central point from which one operator could manage a number of pumps while the customer served himself with the fuel. The kiosk control equipment was such that the customer could not deliver any fuel until approved by the operator, and the delivery could also be terminated if necessary at any time by the operator. The indicators in the kiosk, which may be limited to those of price-to-pay and pump identification, are considered to have secondary status and any dispute with a customer must be resolved by reference to the indicators on the pump itself, which are considered to have primary status. The kiosk indicators, being of secondary status, need be examined only for accuracy and correctness of the associated legends.

There is no metrological requirement to issue a ticket receipt upon completion of a transaction but where one is issued and the printer is connected to the pump kiosk equipment then the printer is considered to be part of the pattern and subject to examination and approval.

The overall requirement of any ticket is that all the printed data shall be unambiguous and shall be easily readable. To meet this criterion it is essential that each quantity printed is marked with its unit of measurement, any abreviations used must not be confusing and the height of the printing will not be less than a given minimum (NWML minimum height = 2.5 mm). The ticket is considered to be of secondary status and should not be printed until the customer has agreed that the transaction data is correct.

A demand for greater utilization of the pumps on the forecourt gave rise to a demand for a 'memory of transaction' facility. This involves the storing of all the relevant transaction data, the release of the pump for use by a second self-service customer, and the re-display in the kiosk of this data at some later time. The second display, in the kiosk, must be visible to the customer and will have the status of a primary indication; it must therefore indicate volume, unit price, price-to-pay and pump identification number. It is normally possible to display non-stored (secondary status) data on this display unit as well and in such cases it is necessary to identify the status of display. Having primary status implies that a battery back-up supply must be provided to cope with any mains power supply failure. The minimum size of the kiosk primary display indicators and legends is reduced from 15 mm to 10 mm as they will always be viewed from only 1 or 2 metres distance. The pump must be interlocked such that it cannot be released for a second customer's use for a minimum period of 5 seconds after stowage of the nozzle in order to permit the first customer to re-check the indication of volume and price-to-pay if he so wishes. Storage of more than one level is considered to lead to probable confusion and not to be necessary.

If the unit price setting device is located in the kiosk then all the pumps on the forecourt may have their unit prices changed with only one operation being carried out; with such an arrangement an interlock must be provided to prevent any change taking place to an individual pump while it is in use.

The kiosk equipment may also offer the facility of imposing a common limitation, by volume or money, on the quantity of fuel that may be delivered from any pump at any one time. This limit device, which is useful for rationing purposes, must not override any pre-set control on the pump available to a self-service customer and set by that customer to a lower value.

The advent of the use of the kiosk for the sale of products other than petrol e.g. sweets, books, maps, hardware etc, has seen the introduction of a sophisticated ticket printer having many management functions as well and commonly known as a point-of-sale (POS) terminal. The information printed on a ticket issued by a POS terminal may be very detailed and the majority of it not related to the petrol transaction. It is very desirable to separate the petrol data from the remaining information, perhaps merely by incorporating extra line-feed, and the ticket printer criteria applied only to the relevant printing. The complete terminal will be tested to prove its immunity to electrical disturbances.

The POS terminal may also be coupled to a credit card reader and a modem for connection to a remote computer either for direct electronic fund transfer or for billing the customer at some time in the future. The NWML requires that any statement produced by a remote computer relating to petrol transaction data shall carry a meaningful reference to the data printed on the ticket issued at the time of the transaction; it is also a requirement that a ticket must be issued at the time of the transaction and the details of which be retained by the seller either on a tally roll or on magnetic tape for a period not less than three months.

## Pre-Payment Systems

There should be no difference between the indication of computed price when a pre-payment delivery is terminated and the actual payment pre-paid. This may require careful control of the final delivery rate if the price indicator increment is small compared to the unit price as discussed earlier under 'money pre-set'. In addition to the normal price indicator it is desirable to indicate the quantity of money inserted into the equipment to establish confidence in the customer that the equipment is working correctly; to reduce the possibility of confusion this indicator must remain constant at the pre-paid amount and not decrease as the delivery proceeds. Future

approvals granted by the NWML will require that a ticket be issued on completion of the delivery stating the money pre-paid, the price of the fuel delivered, the date and the identification of the pump; other information such as volume and unit price may also be printed on the ticket.

## Training Programme

The versatile microprocessor has not only enabled a modern electronic petrol dispensing system to perform many functions but also permits the incorporation of a training mode in order to educate the operator in its use. When such a training mode is programmed into a system interlocks must be provided to prevent any pump from being used for trade purposes whilst training is in progress.

## Verification

Statutory regulations and the necessary metrological tests apply equally to electronic pumps as they do to mechanical ones, but ensuring that a given production item is made in accordance with an approved design is considerably more difficult with electronic instruments.

It would be quite impractical to specify all the electronic components in the approval document, and it would be almost impossible for the verifying officer to check those components; furthermore, many interloks are now programmed into the software and as such are rather invisible. It would appear, therefore, that the bulk of the verification work will be carried out as a performance test.

Only the verification work peculiar to electronic systems will be considered here.

The indicators will usually be digital and therefore the significance of the minimum increment must be appreciated. If an extra digit is provided for test purposes then it must be utilized as not only will it give extra sensitivity but the price-to-pay computation will be based on that volume. No difference is permitted between digital indications of the same measurement whether they are both on the pump dial faces or one is in the kiosk. If a digital indicator is compared to an analogue indicator then a difference of one digital scale interval is permitted. Pre-set devices should be verified to terminate the delivery at exactly the pre-set quantity.

Segmental indicators should be tested, not forgetting the all-blanks test for bi-stable types; if the test is automatic then the minimum duration should be verified.

The customer's display unit in the kiosk has a primary indicator status if there is a memory of transaction data facility. This unit must therefore be checked as such; its location must be so arranged that all the indications can be viewed clearly and easily.

The capacity of the battery back-up power supply and its automatic charging arrangement must be checked.

The following interlocks must be verified as functioning correctly: —

(a) it must not be possible to alter the unit price for a given grade of fuel while the pump is in use for trade.

(b) it must not be possible to select a different grade after a given quantity, to allow for hose dilation, has been measured.

(c) when a grade selection is acted upon then the selection and the respective unit price must be indicated.

(d) the primary indicators cannot be used as totalisers while in use for trade. After use as a totaliser the earlier trade indications must be restored.

(e) a self-service pump must not operate until released for use by the kiosk operator.

(f) a self-service memory of transaction system must not release a pump to a second customer until the minimum time delay has elapsed.

(g) there is only one level of memory in such a system.

[h] the pump is shut down when the kiosk emergency switches are operated; there may be individual switches for each pump and/or one switch to shut down the complete site.

(i) any training mode available cannot be used while a pump is in use for trade.

The necessity for pattern examination and verification and the underlying principles involved in such work may remain unchanged with time, but the detail involved in its implementation will change as new technologies evolve; the foregoing reflects the state as at present with some anticipation of the future.

![](../figures/fig-p027-01.png)
