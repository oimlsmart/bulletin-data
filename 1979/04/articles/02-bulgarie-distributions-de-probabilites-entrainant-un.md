---
pubid: OIML Bulletin 1979-04-02
issue: 1979/04
seq: 2
title: BULGARIE — « Distributions de probabilités entraînant un extrêmum de l'erreur
  de premier ordre lors de la vérification des moyens de mesurage »
authors:
- B.L. Mitrakov
lang: fr
section: null
kind: article
era: image
pages:
  from: 15
  to: 22
figures:
- file: figures/fig-p017-01.png
  page: 17
  bbox:
  - 331.0
  - 540.0
  - 1703.0
  - 1192.0
  width_px: 2361
  height_px: 1122
- file: figures/fig-p017-02.png
  page: 17
  bbox:
  - 332.0
  - 1408.0
  - 1691.0
  - 2088.0
  width_px: 2339
  height_px: 1170
- file: figures/fig-p018-01.png
  page: 18
  bbox:
  - 393.0
  - 444.0
  - 1450.0
  - 1510.0
  width_px: 1708
  height_px: 1723
- file: figures/fig-p018-02.png
  page: 18
  bbox:
  - 224.0
  - 1578.0
  - 1623.0
  - 2234.0
  width_px: 2260
  height_px: 1059
source_pdf: 1979-bulletin-77.pdf
series_continuation: false
---

Comité d'Etat de Normalisation auprès du Conseil des Ministres

de la République Populaire de Bulgarie

La vérification des moyens de mesurage est l'une des activités principales des organes de métrologie.

D'après [1] c'est un ensemble d'activités exécutées par les organes du Service National de Métrologie Légale (ou par un autre organe légalement autorisé) dans le but de constater et de confirmer que le moyen de mesurage correspond complètement aux exigences des documents normatifs de vérification. Pour réaliser cette vérification, il faut choisir des moyens de mesurage dont l'exactitude soit suffisamment élevée par rapport à l'exactitude donnée du moyen de mesurage soumis à la vérification.

Le choix d'un moyen de mesurage d'une exactitude insuffisante peut entraîner la mise au rebut de moyens de mesurage corrects (erreur de premier ordre) alors que ceux qui sont incorrects peuvent être acceptés comme bons (erreur de deuxième ordre). Dans le sens propre du terme, l'erreur de premier ordre concerne le producteur alors que l'erreur du deuxième ordre concerne le consommateur. Par ailleurs l'utilisation de moyens de mesurage d'une très grande exactitude entraînerait une augmentation des frais de vérification.

De ce qui précède on peut conclure que le choix de l'exactitude du moyen choisi pour exécuter la vérification a une importance économique considérable. Il existe plusieurs ouvrages traitant de cette question, comme par exemple les ouvrages numérotés [2] à [10] mais ceux-ci ne contiennent pas d'analyses concernant les valeurs extrêmales des erreurs de premier ordre et de deuxième ordre qui peuvent être atteintes en fonction des caractéristiques métrologiques du moyen choisi pour exécuter la vérification.

![](../figures/fig-p017-01.png)

Fig. I

![](../figures/fig-p017-02.png)

Fig. II

![](../figures/fig-p018-01.png)

Fig. III

![](../figures/fig-p018-02.png)

Fig. IV

Une telle analyse présente un intérêt incontestable puisqu'elle donne la possibilité de trouver les valeurs minimale et maximale du rapport entre l'erreur du moyen de mesurage de vérification et l'erreur du moyen de mesurage à vérifier, dans le but d'assurer une valeur déterminée de la probabilité de l'erreur de premier ordre et de deuxième ordre.

Dans le présent article on essaie de résoudre un problème d'extrêmum de la théorie de la vérification dans les conditions suivantes : on suppose que les moyens de mesurage soumis à la vérification n'ont qu'une erreur systématique, qui est distribuée aléatoirement pour l'ensemble des moyens d'un même type ; le moyen modèle, utilisé pour la vérification, possède une erreur fortuite dont la distribution est connue. On recherche une distribution de l'erreur des moyens de mesurage soumis à la vérification telle que la probabilité de l'erreur de premier ordre atteigne un extrêmum.

Le problème posé est intéressant aussi bien d'un point de vue théorique que d'un point de vue pratique puisqu'il donne la possibilité d'obtenir des dependances de travail pour les rapports limites entre les erreurs du moyen modèle et du moyen à vérifier [11]. La solution de ce problème nécessite l'utilisation des méthodes de variation.

Si l'on désigne par :

$ \Delta $ — l'erreur du moyen à vérifier,

$ \Delta_{\mathrm{o}} $ — l'erreur du moyen modele,

$ \delta $ — la limite admissible pour l'erreur du moyen à vérifier, pour une probabilité de l'erreur de premier ordre $ \mathrm{P}_{1} $ (probabilité conditionnelle)

on obtient :

$$
\mathrm {P} _ {\mathrm {I}} = \mathrm {P} \left(\left| \Delta - \Delta_ {\circ} \right| &gt; \delta / \Delta \leqslant \delta\right)
$$

ou bien encore d'après [12] :

$$
\mathrm {P} _ {\mathrm {I}} = \int_ {- \delta} ^ {\delta} \left[ \int_ {- \infty} ^ {- \delta + \Delta} \mathrm {W} _ {\mathrm {o}} \left(\Delta_ {\mathrm {o}}\right) \mathrm {d} \Delta_ {\mathrm {o}} + \int_ {\delta + \Delta} ^ {\infty} \mathrm {W} _ {\mathrm {o}} \left(\Delta_ {\mathrm {o}}\right) \mathrm {d} \Delta_ {\mathrm {o}} \right] \mathrm {W}
$$

dans laquelle $ \mathrm{W_{o}} $ $ (\Delta_{o}) $ et W $ (\Delta) $ représent les distributions de probabilité des indications du moyen modèle et du moyen à vérifier (fig. I).

Si l'on désigne

$$
\int_ {- \infty} ^ {- \delta + \Delta} W _ {0} \left(\Delta_ {0}\right) d \Delta_ {0} + \int_ {\delta + \Delta} ^ {\infty} W _ {0} \left(\Delta_ {0}\right) d \Delta_ {0} = f (\Delta); W (\Delta) = y
$$

on obtient alors pour $ \mathrm{P}_{I} $ :

$$
\mathrm {P} _ {\mathrm {I}} = \int_ {- \delta} ^ {\delta} \mathrm {f} (\Delta) \mathrm {y d} \Delta
$$

Le problème se réduit donc à trouver une fonction y avec f ( $ \Delta $ ) donnée qui entraîne un extrêmum du fonctionnel (2) en tenant compte de la condition normative supplémentaire :

$$
\int_ {- \infty} ^ {+ \infty} y d \Delta = 1
$$

Les relations données ci-dessus sont valables pour des distributions de probabilité d'une largeur infinie, comme on le voit sur la figure I. En réalité les distributions de probabilité sont toujours finies et ainsi la largeur de $ \mathrm{W_{o}} $ $ (\Delta_{o}) $ est plus petite que celle de W $ (\Delta) $ , de même que $ \Delta_{o l} &lt; \delta $ (fig. II). Dans ce cas particulier mais très important, la probabilité $ \mathrm{P_{I}} $ change et l'équation permettant sa détermination peut être établie en partant de la relation (3). En examinant la figure III on constate que l'erreur de premier ordre ne peut se produire que si l'erreur du moyen de mesurage à vérifier se trouve dans les limites $ \delta &lt; \Delta &lt; - \delta + \Delta_{o l} $ (erreur dite inférieure) et $ \delta - \Delta_{o l} &lt; \Delta &lt; \delta $ (erreur dite supérieure).

En même temps, pour se trouver dans le cas d'une erreur inférieure, il faut non seulement que $ \Delta $ se trouve dans l'intervalle $ \delta \div \delta +\Delta_{ol} $ (c'est-à-dire la partie inférieure hachurée de la figure III) mais également, pour une certaine valeur de $ \Delta, \Delta_{o} $ doit se trouver dans l'intervalle $ \Delta_{ol} \div \delta +\Delta $ (c'est-à-dire la partie supérieure hachurée de la figure III). Par conséquent, pour la probabilité $ \mathrm{P_{Ib}} $ on peut écrire :

$$
\mathrm {P} _ {\mathrm {I b}} = \int_ {- \delta} ^ {- \delta + \Delta_ {\mathrm {o i}}} \left[ \int_ {\delta + \Delta} ^ {\Delta_ {\mathrm {o l}}} \mathrm {W} _ {\mathrm {o}} \left(\Delta_ {\mathrm {o}}\right) \mathrm {d} \Delta_ {\mathrm {c}} \right] \mathrm {W} (\Delta) \mathrm {d} \Delta
$$

Par analogie, pour la probabilité $ \mathrm{P_{Ia}} $ , on obtient :

$$
\mathrm {P} _ {\mathrm {I a}} = \int_ {\delta - \Delta_ {\mathrm {o l}}} ^ {\delta} \left[ \int_ {- \Delta_ {\mathrm {o l}}} ^ {- \delta + \Delta} \mathrm {W} _ {\mathrm {o}} \left(\Delta_ {\mathrm {o}}\right) \mathrm {d} \Delta_ {\mathrm {o}} \right] \mathrm {W} (\Delta) \mathrm {d} \Delta
$$

L'usage est d'utiliser le plus souvent des distributions de probabilité $ \mathrm{W_{o}} \left( \Delta_{o} \right) $ et W $ \left( \Delta \right) $ disposées symétriquement par rapport à l'axe des ordonnées (ou par rapport à un axe parallèle à l'axe des ordonnées et qui passe par la valeur de la composante systématique de l'erreur, s'il y en a une). Il n'est pas difficile de constater alors que les probabilités $ \mathrm{P_{Ib}} $ et $ \mathrm{P_{Ia}} $ sont égales et que, pour la probabilité commune $ \mathrm{P_{I}} $ d'admission de l'erreur de premier ordre, on obtient

$$
\mathrm {P} _ {\mathrm {I}} = 2 \int_ {\delta - \Delta_ {\mathrm {o l}}} ^ {\delta} \left[ \int_ {- \Delta_ {\mathrm {o l}}} ^ {- \delta + \Delta} \mathrm {W} _ {\mathrm {o}} \left(\Delta_ {\mathrm {o}}\right) \mathrm {d} \Delta_ {\mathrm {o}} \right] \mathrm {W} (\Delta) \mathrm {d} \Delta
$$

Si dans l'équation (4) on introduit, comme on le voit ci-dessus, les désignations

$$
2 \int_ {- \Delta_ {\mathrm {o} l}} ^ {- \delta + \Delta} \mathrm {W} _ {\circ} \left(\Delta_ {\circ}\right) \mathrm {d} \Delta_ {\circ} = \mathrm {f} (\Delta); \mathrm {W} (\Delta) = \mathrm {y}
$$

on obtient pour $ \mathrm{P_{I}} $

$$
\mathrm {P} _ {\mathrm {I}} = \int_ {\delta - \Delta_ {\mathrm {o l}}} ^ {\delta} \mathrm {f} (\Delta) \mathrm {y d} \Delta
$$

Il est évident que pour trouver l'extrêmum de $ \mathrm{P_{I}} $ il faut trouver l'extrêmum du fonctionnel (5), avec la condition supplémentaire (3). L'analyse préalablement faite montre que lors de cette formulation les fonctionnels (2) et (5) n'ont pas de solution. Cela a une explication physique naturelle.

Il est évident que l'on obtiendra des valeurs extrêmales pour $ \mathbb{P}_{I} $ lors de distributions bimodales dont les modes sont $ \pm \delta $ (voir figure IV) parce que dans ce cas les erreurs du moyen de mesurage à vérifier seront toujours de l'ordre de $ \delta $ et que, pour les valeurs moyennes de $ \Delta_{o} $ , l'erreur résultante pourrait dépasser l'erreur admissible. Il est de même évident que $ \mathbb{P}_{I} $ croîtra lors de la réduction de la base de ces distributions, parce que dans ces conditions une partie toujours plus grande des erreurs $ \Delta_{o} $ va déterminer les erreurs de premier ordre. Ainsi par exemple $ \mathrm{P}^{\prime \prime}_{I} &gt; \mathrm{P}^{\prime}_{I} $ où $ \mathrm{P}^{\prime}_{I} $ et $ \mathrm{P}^{\prime \prime}_{I} $ représentent les probabilités des erreurs de premier ordre pour les distributions respectives $ \mathrm{W}_{1} (\Delta) $ et $ \mathrm{W}_{2} (\Delta) $ (fig. IV). La figure montre également que, lors de la réduction des distributions $ \mathrm{W} (\Delta) $ , la probabilité $ \mathbb{P}_{I} $ continuera à croître et tendra vers $ \mathbb{P}_{I \max} = 0, 5 $ (lorsque $ \mathrm{W} (\Delta) $ tend vers $ \delta $ — fonction). $ \mathbb{P}_{I \max} = 0, 5 $ est un maximum absolu qui ne peut être trouvé par une méthode de variation. On peut faire des raisonnements analogues sur la valeur minimum de $ \mathbb{P}_{I} $ . Elle ne peut être obtenue que pour une distribution monomodale ayant pour mode l'axe des ordonnées.

De tout ce qui précède on conclut que les distributions qui assurent une valeur maximale ou minimale de $ \mathrm{P}_{1} $ n'ont pas de sens réel parce que de telles distributions n'existent pas en réalité. Il est évident de même que pour obtenir des solutions ayant une valeur pratique, il faut imposer aux fonctionnels (2) et (5) d'autres conditions, en plus de la condition supplémentaire (3). Une telle condition pourrait être par exemple la détermination de la longueur de la courbe de la distribution. Mais l'analyse montre que dans ce cas, on arrive à des difficultés mathématiques considérables. II est donc naturel de chercher une condition qui conduise d'une part à une solution relativement simple, d'autre part à des distributions d'un type couramment rencontré dans la pratique métrologique. Une telle condition supplémentaire est la suivante :

$$
\mathrm {D} = \int_ {- \delta} ^ {\delta} \mathrm {y} ^ {\prime 2} \mathrm {d} \Delta = \mathrm {c o n s t}.
$$

ou D représente l'intégrale du carré de la pente de l'extrêmale recherchée.

D'un point de vue d'exactitude lors de la solution du problème de variation, les domaines d'intégration de (3) et (6) doivent coïncider avec celui de (5). Il faut avoir en vue que la recherche de distributions de probabilité dont la partie positive est concentrée dans l'intervalle $ \delta - \Delta_{ol} $ ; $ \delta $ est également imposée par d'autres raisons. Ce sont des distributions dans lesquelles la probabilité de l'erreur de premier ordre est la plus grande. Du point de vue mathématique, le problème consiste à trouver l'extrêmum des fonctionnels (2) et (5) avec les conditions supplémentaires (3) et (6).

Dans le cas de la fonction LAGRANGE on écrit :

$$
\mathrm {F} = \mathrm {f} (\Delta) \mathrm {y} + \lambda^ {\prime} \mathrm {y} ^ {\prime 2} + \lambda^ {\prime \prime} \mathrm {y}
$$

d'ou, en remplaçant dans l'équation d'EULER [13]

$$
\frac {\partial \mathrm {F}}{\partial \mathrm {y}} - \frac {\mathrm {d}}{\mathrm {d} \Delta} \left(\frac {\partial \mathrm {F}}{\partial \mathrm {y} ^ {\prime}}\right) = 0
$$

on obtient l'équation différentielle

$$
y ^ {\prime \prime} = \lambda_ {1} f (\Delta) + \lambda_ {2}
$$

ou $ \lambda_{1}=\frac{1}{2\lambda^{\prime}} $ et $ \lambda_{2}=\frac{\lambda^{\prime\prime}}{2\lambda^{\prime}} $ sont des constantes plus commodes pour le travail.

La solution de cette équation mène à

$$
y = \lambda_ {1} \int \left[ \int f (\Delta) d \Delta \right] d \Delta + \frac {1}{2} \lambda_ {2} \Delta^ {2} + C _ {1} \Delta + C _ {2}
$$

Dans (10) il faut déterminer les constantes $ \lambda_{1},\lambda_{2}, $ $ C_{1} $ et $ C_{2} $ . Pour cela on a besoin de quatre conditions. Deux d'entre elles nous sont données par (3) et (6) ; les deux autres sont les conditions initiales de la courbe recherchée.

La condition suffisante pour trouver l'extrêmum est liée au signe de la dérivée partielle Fy'y' [13]. Dans ce cas

$$
\mathrm {F y} ^ {\prime} \mathrm {y} ^ {\prime} = 2 \lambda^ {\prime} = \frac {1}{\lambda_ {1}}
$$

ce qui montre que si $ \lambda_{1}&gt;0 $ (Fy'y' &gt; 0), les extrêmaux (8) procurent un minimum un maximum si $ \lambda&lt;0 $ (Fy'y' &lt; 0) des fonctionnels (2) et (5).

La grandeur de ces extrêmums dépend de la valeur de D. Si D est plus grand, on obtient des courbes de distribution de pentes plus raides. Il en découle que les valeurs extrêmales du rapport entre les erreurs du moyen de mesurage modèle et du moyen de mesurage à vérifier dépendent de la valeur de D. Pour donner des indications sur le choix de D, il faut procéder à des recherches complémentaires, qui ne seront pas examinées ici et pourraient faire l'objet d'un autre article.

Pour chaque type correct de distribution de l'erreur du moyen de mesurage modele $ \mathrm{W}_{o} \left( \Delta_{o} \right) $ , on peut écrire des relations

$$
\begin{array}{l} \mathrm {P} _ {\mathrm {I} \max } = \mathrm {f} (\mathrm {D}) \quad \left(\frac {\sigma_ {\mathrm {o}}}{\sigma}\right) _ {\min } = \mathrm {f} (\mathrm {D}) \\ \mathrm {P} _ {\mathrm {I} \min } = \mathrm {f} (\mathrm {D}) \quad \left(\frac {\sigma_ {\mathrm {o}}}{\sigma}\right) _ {\max } = \mathrm {f} (\mathrm {D}) \\ \end{array}
$$

où par $ \sigma_{\mathrm{o}} $ on désigne l'erreur quadratique moyenne du moyen modèle, et par $ \sigma $ l'écart quadratique de la distribution extrêmale W ( $ \Delta $ ) obtenue. Par $ \left( \frac{\sigma_{\mathrm{o}}}{\sigma} \right)_{\mathrm{min}} $ et $ \left( \frac{\sigma_{\mathrm{o}}}{\sigma} \right)_{\mathrm{max}} $ on désigne les valeurs du rapport $ \left( \frac{\sigma_{\mathrm{o}}}{\sigma} \right) $ pour $ P_{I\min} $ et $ P_{I\max} $ respectivement.

La connaissance des rapports indiqués ci-dessus donne la possibilité de tirer des conclusions et d'estimer la possibilité de prendre des décisions erronées lors de la vérification d'un moyen de mesurage, pour chaque type concret de l'erreur du moyen de mesurage modèle.

## Bibliographie

[1] Organisation Internationale de Métrologie Légale. « Vocabulaire de Métrologie Légale. Termes fondamentaux » - Paris, 1968.

[2] E.F. DOLINSKII « Analyse des résultats de l'examen des mesures et des dispositifs  ». Technique de mesurage, 3, 22-28, 1958.

[3] Edwin L. CROW « An analysis of the Accumulated Error in a Hierarchy of Calibration ]. Ire Transactions on Instrumentation, 105-114, September, 1960.

[4] W. Max. WOODS, Peter W. ZEHNA « Commutative Effect of Calibration Errors ]. Industrial Quality Control, 411-412, February, 1966.

[5] V.D. FROUNKIN, A.B. KOTLIAR « Rapport des erreurs des dispositifs de travail et des dispositifs modèles lors de l'examen ».

Métrologie, 3, 3-11, 1973.

[6] Edwin L. CROW《 Optimum Allocation of Calibration Errors ]. Industrial Quality Control, 215-219, November, 1966.

[7] K.A. REZNIK « Optimisation des rapports d'exactitude lors de l'examen des moyens de mesurage ]. Technique de mesurage, 6, 12-14, 1975.

[8] Ulrich E. WIENER, Florin M. CRETU « Projectierung der makrosysteme für metrologische Versicherung », vol. 1, 141-156, Acta IMECO 1973.

[9] N.P. KOLEV, I.M. TZENEV, « Compte rendu sur l'erreur des moyens de mesurage modèles lors de leur utilisation en vérification ».

Informations de l'Institut Supérieur de Machines et d'Electrotechnique « Lénine » édition spéciale (technique de mesurage électrique), 227-284, 1976.

[10] P.M. BEZKOROVAINII, B.K. IANOVITCH « Estimation des influences des erreurs lors de la vérification sur les résultats véritables de l'examen des appareils de mesurage électrique ».

Technique de mesurage, 12, 52-54, 1976.

[11] « Méthodologie de détermination des paramètres des schémas de vérification MI 83-76 ]. Edition des Mesures, Moscow, 1976.

[12] M.P. TZAPENKO « Systèmes d'information de mesurage ]. Energie, M., 1974.

[13] U.P. PETROV « Méthodes de variation de la théorie de la direction optimale ». Energie, M.L., 1965.
