---
pubid: OIML Bulletin 1985-03-06
issue: 1985/03
seq: 6
title: SUEDE — Mobile mass comparator for heavy weights, par H. KALLGREN
authors: []
lang: fr
section: null
kind: article
era: image
pages: null
figures:
- file: figures/fig-p004-01.png
  page: 4
  bbox:
  - 338.0
  - 340.0
  - 1550.0
  - 1175.0
  width_px: 2140
  height_px: 1475
- file: figures/fig-p005-01.png
  page: 5
  bbox:
  - 663.0
  - 503.0
  - 1402.0
  - 1251.0
  width_px: 1305
  height_px: 1321
- file: figures/fig-p005-02.png
  page: 5
  bbox:
  - 661.0
  - 1489.0
  - 1394.0
  - 2244.0
  width_px: 1295
  height_px: 1333
source_pdf: 1985-bulletin-100.pdf
series_continuation: false
---

by H. KALLGREN

Weights and Measures Department

Statens provningsanstalt, Boras

SUMMARY For the calibration and adjustment of heavy test weights on their site of use the Swedish metrology service uses since 5 years a transportable comparator comprising a suspended strain-gauge load cell. The influence of creep is reduced by taking the measurements at a given lapse of time after the lifting of the load. The uncertainty reached by this device is lower than 10 g when making substitution weighing of 500 kg weights.

RESUME — Pour l'étalonnage de fortes masses de vérification sur leur lieu d'utilisation, le service de métrologie suédois utilise depuis 5 ans un comparateur transportable utilisant un capteur de force à jauges de contrainte. L'influence de l'effet de fluage du capteur est réduite en effectuant toujours la mesure à un intervalle de temps donné après le soulèvement de la charge. L'incertitude obtenue à l'aide de ce dispositif est inférieure à 10 g lors des comparaisons par substitution des masses de 500 kg.

## Background

In the verification and calibration of weighbridges in Sweden we usually use standard weights to full capacity. As Sweden is a long country (about 1650 km) and we have many truck scales with a capacity of 60-80 tonnes, there is a need for a large number of test weights. We thus have 1200 tonnes of 500 kg weights and 200 tonnes of 1000 kg weights stored in 40 different places. These are regularly calibrated every two years. Transport of the weights over long distances is expensive. Earlier, several equal-armed balances were used but they needed much maintenance and took a long time to use. Over the last 5 years we have used a recently developed portable weight calibrator and this year we have started to use a second generation version.

## Requirements

The requirements we had on the weight calibrator was that it should be able to be towed by a personal car and have the resolution and uncertainty indicated below.

<table><tr><td>Nominal loadkg</td><td>Resolutiong</td><td>Uncertaintyg</td></tr><tr><td>50</td><td>0.1</td><td>±2</td></tr><tr><td>100</td><td>0.2</td><td>3</td></tr><tr><td>500</td><td>1</td><td>10</td></tr><tr><td>1000</td><td>2</td><td>20</td></tr></table>

In this case we defined the uncertainty as the difference between measurements on the standard weight before and after measurement on 10 unknown weights.

![](../figures/fig-p004-01.png)

Fig. 1 — Weight calibrator using a suspended load cell and the hydraulic lifting device mounted on the trailer to the right. The test weights are moved using the fork lift to the left.

## Realization

The weight calibrator, built on a car trailer, was developed by the Swedish Testing Institute in cooperation with a firm specialized in electronic instrumentation (Erde Elektronik).

It consists of an hydraulic lifting device (Fig. 1), a standard load cell made by Bofors Elektronik (Fig. 2), a microprocessor controlled indicator (Fig. 3) and the standard test weights.

Three different load cells are used with the following capacities 1000, 500 and 100 kg. It was in practice found that a very high resolution [1 part in $ 1 0^{6} $] could be attained especially for the 100 kg load cell which is used for calibrating both 100 and 50 kg weights. Such resolutions can usually only be reached by special laboratory balances.

However, by using a special measuring method it is possible to obtain this resolution also in an industrial mobile weight calibrator. To reach these results we identified the following factors that affect the accuracy.

1. Temperature effect on zero

2. Temperature effect on sensitivity

3. Non-repeatibility

4. Non-linearity

5. Creep

6. Noise

![](../figures/fig-p005-01.png)

Fig. 2 The load cell and its equilibrated suspension devices.

![](../figures/fig-p005-02.png)

Fig. 3 The new version of the micro-processor controlled indicator.

The factors are dealt with in following ways :

## 1. Temperature effect on zero

Since the loadcell will be affected the whole time by either the load or by the lifting equipment, it is not possible measure the zero output from the load-cell between the measuring moments. Therefore the loadcell must have a very low thermal zero drift. The loadcells used are however, standard industrial loadcells, but have been carefully selected from the manufacturers production.

The temperature effect on the offset of the input amplifier can be compensated and eliminated since the amplifier is not used between the measuring moments, and therefore can be used during this time to measure its offset value. This value is used both to compensate the thermal zero drift and to calculate the maximum interval between the calibration moments.

To minimize all temperature effects the temperature in the room should be stable, with no direct sunshine on the loadcell and both the loadcell and the instrument should have been stored at room temperature for a sufficient time so that all components have reached the same temperature. The loadcell is very massive and therefore temperature equilibration could take a considerably long time if the loadcell has been stored at a very different temperature before. Power should also have been applied to the instrument and loadcell for at least 15 min to allow for warm up.

## 2. Temperature effect on sensitivity

As in the case of the temperature effect on zero, there is no way to measure and compensate for the thermal drift in sensitivity of the loadcell. A loadcell with a sensitivity which has a very low thermal dependence must thus be used.

The sensitivity will also be affected by changes in the loadcell excitation, amplifier gain and the gain of the A/D-converter. These factors are almost eliminated by an analog compensation using high accuracy resistors at the output from the loadcell. With load applied, the output from the loadcell will in this way be almost zero. The measured difference from zero is amplified and used as the measuring value. The total span of this "WINDOW" is about 4 % of the total span. Therefore the temperature effect will be minimized 25 times by this measuring method.

Each time a new calibration with a known weight is made, the difference between the two calibration values is calculated. From this value the longest permitted interval between calibrations is calculated and displayed. The interval employed is also displayed to help the operator.

## 3. Repeatability

The loadcell (Fig. 3) must have an extremely good repeatability and the lifting equipment must apply the load in exactly the same way each time, without dangerous overloading. This is one of the most important factors.

The electronic circuits have extremely good repeatability and will not effect the measurements.

## 4. Non-linearity

The measuring method using substitution with known weights, analog output compensation and the 4% window, will eliminate all major errors from non-linearity.

## 5. Creep

This is a very difficult factor to take into consideration. When the load has been applied and the output has reached its correct value corresponding to the load, the output value will still increase during a very long period of time due to creep,

first very rapidly but then more slowly. To wait until the creep is so low that one could say that the output is stable, would take much too long time. Since a very high resolution is needed and the whole loadcell range is used, practical tests have shown that this could take more than 15 minutes.

The effect of creep is minimized to an acceptable level by sampling the output value after a fixed time for every measurement. Practical tests have shown that the optimum time is about 30-40 seconds.

It is also very important that the loadcell is unloaded for at least the same period of time as the load has been applied. To help the operator, the time before loading is displayed and should reach zero before the load is applied again.

## 6. Noise

The noise in the output of the loadcell comes for example from vibrations of the hydraulic pump, electrical noise and other similar effects. These have a rather high frequency, at least more than 1 Hz, and will have no effect on the measuring value, since the instrument calculates the mean value over a period of 20 seconds.

Low frequency noise is more difficult to eliminate. The worst error comes from an oscillatory motion of the load and loadcell. This must not occur and the operator must be very careful when he lifts the load since there is no other way to detect and compensate for this low frequency and non-reproducable noise.

## Practical use

It is of course very important that the operator of this mobile unit is very careful when he handles the weights and when he lifts the weights with the hydraulic lifting equipment. A careless handling with the weights will create measuring errors which make the equipment useless.

The first generation of the weight calibrator instrument has been in operation together with a 500 kg loacell for about 5 years with very good results. This prototype has shown that it is possible to use such a high resolution mobile equipment in practical calibration work.

Typical results of the new weight calibrator are given below

<table><tr><td>Loadkg</td><td>Standardin g</td><td>in relativevalue</td></tr><tr><td>50</td><td>0.4</td><td>$8\cdot10^{-6}$</td></tr><tr><td>100</td><td>0.7</td><td>7</td></tr><tr><td>500</td><td>3</td><td>6</td></tr><tr><td>1000</td><td>16</td><td>16</td></tr></table>

Though the relative standard deviation is noticeably higher for the 1000 kg load it is still sufficient for current work even at this high load.

## Conclusion

The practical use of the weight calibrator showed that we have achieved our aim in developing a fast and easy method of calibrating heavy test weights. It is thus now possible to calibrate in two days a weight set of 60 tonnes consisting of 120 weights of 500 kg.

# LITTERATURE

## Vocabulaires et dictionnaires

Chinois — Le Vocabulaire de Métrologie Légale (VML) a été traduit en chinois et existe en deux éditions, l'édition complète comprend également le texte original en français et en anglais.

Le Vocabulaire International des termes fondamentaux et généraux de métrologie (VIM) a aussi été traduit en chinois.

Japonais — Le BIML a reçu dernièrement un dictionnaire d'instrumentation japonais anglais qui a l'avantage de reproduire aussi les termes japonais en caractère romains : Japanese Scientific Terms Instrumentation Technology, published by the Society of Instrument and Control Engineers, 1973.

Croate — Le Vocabulaire International de Métrologie (VIM) avec équivalences en français et en anglais a été publié en langue croate par l'Association de Métrologie Croate : Mjeriteljsko drustvo Hvratske, Berislaviceva 6, 41000 ZAGREB, Yougoslavie.

La troisième édition du Répertoire International des Organisations d'Essais et de Systèmes d'Agrément de Laboratoires d'Essais vient d'être publiée par l'ISO et peut être obtenue auprès des organismes nationaux de normalisation.

## Répertoire ILAC

Ce répertoire donne pays par pays le type d'activité, la structure administrative et l'adresse de 176 organisations nationales et associations privées engagées dans des opérations d'essais de matériaux, de la métrologie, de la santé, etc. ainsi que des indications sur les accords régionaux ou bilatéraux existants dans le cadre de ces organisations.

## Publications USA

La brochure sur la vérification du contenu net des produits préemballés, intitulée, « Checking the net content of packaged goods », NBS Handbook 133, vient d'être entièrement révisée et publiée en tant que « Second edition, October 1984 ».

Un index de tous les rapports présentés aux conférences nationales de poids et mesures de 1905 à 1984 a été publié en tant que NBS Special Publication 691 « Index to the Reports of the National Conference on Weights and Measures ».

Dans la brochure « A Primer for Mass Metrology » par K.B. Jaeger et R.S. Davis, NBS Special Publication 700-1, les auteurs traitent avec beaucoup de détails l'etalonnage de séries de poids et, en particulier, les corrections de la poussée de l'air.

Le BIML a reçu copie du premier module de formation produit par le National Conference on Weights and Measures, USA, qui a pour titre : Module N° 27 — Introduction to Electronic Weighing and Measuring Systems. Ce module contient des explications de base pour des inspecteurs de poids et mesures, sur le fonctionnement des machines de pesage électroniques et sur la terminologie couramment utilisée. Le module est en deux parties : un manuel illustré pour l'inspecteur et un manuel comportant 33 dispositives pour l'instructeur. Les deux parties peuvent être achetées auprès de NCWM, P.O. Box 3137, Gaithersburg, Maryland 20878, USA.

## Pesage

Le « Lexique du pesage — un guide pratique des termes relatifs au pesage » par L. Bietry et M. Kochsiek, édité par la maison Mettler, Greifensee, Suisse, existe maintenant dans les versions suivantes : allemande, anglaise, française et bientôt chinoise.

Nous sommes heureux également d'annoncer la parution d'un ouvrage sur le pesage, édité sous la direction de M. Kochsiek et intitulé

Handbuch des Wagens

publié par Fr. Vieweg & Sohn, Braunschweig, 1985

L'ouvrage comporte 661 pages, 492 figures et 21 tableaux. Les auteurs des différents chapitres sont pour la plupart des collaborateurs bien connus des cercles de l'OIML. Ainsi W. Trapp donne un aperçu historique de l'évolution des instruments de pesage, K.H. Ach, R. Balhorn et M. Kochsiek décrivent les bases des mesures de masse et K. Horn les principes des différents capteurs. La classification et la construction des instruments font l'objet d'un chapitre par K. Weinberg. L'exécution technique des différents types de balances est traitée en détail par un grand nombre de spécialistes. Le livre comporte également des chapitres sur la réglementation et l'approbation de modèle par M. Kochsiek, sur les dispositifs d'enregistrement des données par F. Sandhack et H.J. Sacht sur les facteurs d'influence par K. Wiedemann et sur la fiabilité par Ch. U. Volkmann. Une annexe comporte des articles sur l'évolution historique de la balance de précision par H.R. Jeneman, sur les services de métrologie en R.F.A. par E. Seiler, sur les associations de constructeurs par H. Kraushaar. L'ouvrage est complété par des tableaux (correction de g et densité de l'air) ainsi que par des adresses utiles.

M. Kochsiek nous a informé qu'il envisage la possibilité d'une édition anglaise comportant une sélection des chapitres de cet excellent livre complétée par des chapitres relatifs aux dispositifs électroniques.

Nous signalons également que la PTB organise souvent des séminaires de métrologie en langue allemande. Les exposés du 54ème et du 57ème séminaires tenus au début 1984 concernant la détermination de masse avec grande exactitude ont été réunis dans un rapport intitulé

Massebestimmung hoher Genauigkeit

édité sous la direction de M. Kochsiek

PTB-Bericht PTB-Me 60, Juni 1984

## Manuel roumain d'instrumentation

Un grand nombre de livres de métrologie et instrumentation s'adressant en particulier aux techniciens de l'industrie sont publiés en Roumanie.

Le BIML a reçu de M. George Slapciu un exemplaire d'un ouvrage collectif « Cartea operatorului si lucratorului de intretinere de la panourile si tablourile de comanda echipate cu mijloace de masurare si automatizare, Editura Technica, Bucarest, 1984 », ce qui en abrégeant, veut dire « manuel de l'opérateur et du technicien de maintenance des tableaux de contrôle et d'automation ».

Le livre comprend des chapitres, par Serban Buruda, sur la métrologie légale, les mesures de pression, débit, niveau et vitesse de rotation ; par Gabriel lordachescu sur la métrologie générale et les mesures de température ; par Florica Oprea sur les mesures physico-chimiques ; par Doina Boboc sur les mesures électriques et par George Slapciu sur l'automation et la régulation.

Compte tenu de la rareté des livres de métrologie qui sont encore disponibles dans le commerce, on peut encore une fois regretter que le Roumain ne soit pas une langue facilement compréhensible dans les autres pays.

## Bibliographie, Pologne
