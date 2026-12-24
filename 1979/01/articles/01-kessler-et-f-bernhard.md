---
pubid: OIML Bulletin 1979-01-01
issue: 1979/01
seq: 1
title: KESSLER et F. BERNHARD
authors: []
lang: en
section: null
kind: article
era: image
pages: null
figures:
- file: figures/fig-p010-01.png
  page: 10
  bbox:
  - 427.0
  - 600.0
  - 1530.0
  - 1201.0
  width_px: 1947
  height_px: 1061
- file: figures/fig-p010-02.png
  page: 10
  bbox:
  - 438.0
  - 1490.0
  - 1530.0
  - 2102.0
  width_px: 1928
  height_px: 1081
- file: figures/fig-p013-01.png
  page: 13
  bbox:
  - 452.0
  - 522.0
  - 1637.0
  - 2110.0
  width_px: 2092
  height_px: 2803
- file: figures/fig-p014-01.png
  page: 14
  bbox:
  - 406.0
  - 510.0
  - 1571.0
  - 1897.0
  width_px: 2056
  height_px: 2449
- file: figures/fig-p015-01.png
  page: 15
  bbox:
  - 486.0
  - 515.0
  - 1597.0
  - 1438.0
  width_px: 1961
  height_px: 1630
- file: figures/fig-p016-01.png
  page: 16
  bbox:
  - 399.0
  - 338.0
  - 1591.0
  - 2151.0
  width_px: 2105
  height_px: 3200
- file: figures/fig-p017-01.png
  page: 17
  bbox:
  - 428.0
  - 584.0
  - 1656.0
  - 2182.0
  width_px: 2168
  height_px: 2821
source_pdf: 1979-bulletin-74.pdf
series_continuation: false
---

par G.M. KESSLER et F. BERNHARD

En introduction, l'article décrit les causes du comportement dynamique des thermomètres de contact, les facteurs essentiels influençant la dynamique du thermomètre, et la possibilité de description mathématique à l'aide de l'équation de Fourier.

Dans la partie principale, sont présentés les principes et les traits fondamentaux de quelques méthodes de détermination et de description de la dynamique du thermomètre, maintenant connues au niveau international, et dont la possibilité de les appliquer dans la pratique industrielle est discutée. En outre, on décrit une méthode de détermination et de description du comportement dynamique des thermomètres de contact prévue comme norme de la R.D.A. et apte à être appliquée dans la métrologie industrielle ; ses avantages pour le domaine d'application prévu sont mis en évidence.

Pour obtenir une meilleure comparabilité toutes les méthodes traitées sont représentées de la même façon, sous forme d'algorithme.

## 1. — FONDEMENTS

Pour mesurer des températures variables dans le temps, il est nécessaire de connaître les valeurs caractéristiques dynamiques du thermomètre. Tandis que la conversion proprement dite des valeurs mesurées (conversion de la température de l'élément sensible du thermomètre en tension thermoélectrique, variation de résistance, variation de volume, etc.) se fait pratiquement sans inertie, le comportement dynamique d'un thermomètre de contact est déterminé par le transport calorifique et les phénomènes d'accumulation thermique, respectivement dans le milieu de mesure, entre le milieu de mesure et le thermomètre, et dans le thermomètre lui-même.

La variation temporelle de la grandeur de sortie du thermomètre, en fonction de la variation temporelle de la température à mesurer, dépend de la formation du champ de température dans l'élément sensible, étendu dans l'espace, du thermomètre et (avec caractéristique statique linéaire) de la température moyenne de cet élément. Les formes mathématiques descriptives du comportement dynamique,

comme la fonction de transition, la fonction de transfert ou la réponse impulsive, ont trait à des variations choisies des grandeurs à mesurer en fonction du temps. Elles peuvent être converties entre elles et en d'autres variations temporelles de la grandeur à mesurer.

Le tableau ci-dessous représente, d'une façon simplifiée, les facteurs essentiels influencant le comportement dynamique des thermomètres de contact.

<table><tr><td rowspan="2">Milieu de mesure</td><td>Solide</td><td>Champ de température dans le corps
Coefficient de conductivité thermique du corps</td></tr><tr><td>Fluide</td><td>Champ de température dans le milieu
Etat de mouvement du milieu</td></tr><tr><td rowspan="3">Transport de chaleur entre le milieu de mesure et le thermomètre</td><td>Conduction de chaleur</td><td>Surface de contact</td></tr><tr><td>Convection</td><td>Surface du thermomètre
Coefficient de transmission de la chaleur</td></tr><tr><td>Radiation thermique</td><td>Surface du thermomètre
Pouvoir émissif
Facteur de transmission du milieu intermédiaire</td></tr><tr><td>Thermomètre</td><td></td><td>Structure géométrique et constructive
Coefficient de conductivité thermique des matières utilisées</td></tr></table>

Facteurs importants influengant le comportement dynamique

Le calcul exact du comportement dynamique d'un thermomètre n'est pas possible, même si l'on connaît toutes les données matérielles nécessaires. C'est seulement dans le cas fortement simplifié d'un cylindre homogène infiniment long avec transmission convective de chaleur, et pour une température du milieu de mesure changeant par paliers, qu'une solution mathématiquement complète de l'équation de Fourier est possible [1].

La signification pratique de cette solution provient de la possibilité de l'utiliser en tant que modèle décrivant le comportement dynamique de thermomètres réels.

Le plus souvent, on détermine les valeurs caractéristiques dynamiques des thermomètres réels à partir de réponses unitaires expérimentalement enregistrées respectivement dans des gaz et des liquides en mouvements. La littérature spécialisée traitant de la technologie expérimentale correspondante est abondante (voir [2], [3], [4]).

La figure 1 représente deux fonctions de transition de thermomètres différents dans les mêmes conditions opérationnelles (air en mouvement). Les fonctions montrent l'influence du diamètre et des structures thermiques différentes sur le comportement dynamique. Pour caractériser celui-ci on distingue, en se référant à la dependance du comportement dynamique d'un cylindre de rayon de mesure relatif $ r / R $ , entre thermomètres à effet superficiel $ (t_{90} / t_{50} &gt; 3,32 ; r / R = 1) $ et ceux à effet de milieu $ (t_{90} / t_{50} \leqslant 3,32 ; r / R = 0) $ .

![](../figures/fig-p010-01.png)

Fig. 1 — Fonction de transition d'un thermocouple enveloppé (A) ayant un diamètre de $d = 4$ mm et d'un thermomètre à tube protecteur d'acier (B) ayant un diamètre de $d = 12$ mm, à $\alpha = 200 \mathrm{W} / \mathrm{m}^2$. K

![](../figures/fig-p010-02.png)

Fig. 2 — Fonction de transition d'un thermomètre à tube protecteur ayant un diamètre de d = 19 mm à $ \alpha_{1}=1 0 0 $ W/m².K et à $ \alpha_{2}=5 0 0 0 $ W/m².K

Dans la figure 2 est mise en évidence l'influence du coefficient de transmission de la chaleur $ \alpha $ sur le comportement dynamique d'un thermomètre à tube protecteur. La fonction de transition a été enregistrée expérimentalement dans l'air et l'eau en mouvement. Pour l'utilisateur il est important de savoir que, pour la plupart des thermomètres, l'allure de la fonction de transition ne change plus au-dessus d'un coefficient de transmission de la chaleur dépendant du type du thermomètre.

## 2. — VALEURS CARACTERISTIQUES DYNAMIQUES ET METHODES DE DESCRIPTION.

Le plus souvent, les valeurs caractéristiques dynamiques sont obtenues à partir de la fonction de transition. Aujourd'hui, ce sont essentiellement les valeurs caractéristiques temporelles $ t_{90} $ et $ t_{50} $ qui se sont imposées (voir figures 1 et 2). Utilisées pour elles-mêmes, elles caractérisent, avec plus ou moins de précision, l'allure de la fonction de transition, mais elles ne sont pas susceptibles d'être employées comme modèle mathématique de description. Si de telles valeurs pour des conditions opérationnelles normalisées (coefficient de transmission de la chaleur $ \alpha $ normalisé) sont données, elles permettent à l'utilisateur de comparer différents thermomètres eu égard à leur comportement dynamique.

Dans ce qui suit, on comprendra par méthode de description un algorithme qui, à partir de données obtenues expérimentalement, comme par exemple des valcurs caractéristiques temporelles, forme un modèle mathématique (une fonction de transfert, par exemple) permettant de calculer la variation temporelle de la grandeur de sortie pour des variations quelconques de la température et de calculer l'influence exercée par la dynamique du thermomètre sur le comportement de systèmes de commande, respectivement.

Puisque les valeurs caractéristiques dynamiques dépendent du coefficient de transmission de la chaleur, les méthodes de description sont presque toujours associées aux possibilités de convertir les valeurs caractéristiques pour d'autres coefficients de transmission de la chaleur.

## 2.1. — Aperçu des méthodes de description

Dans l'aperçu qui va suivre on se limitera à des méthodes de conversion de valeurs caractéristiques dynamiques d'après Lieneweg [2], [5], [6], maintenant très connues au niveau international, à la méthode q-Bi d'après Hofmann [4], et à un projet de normalisation de la R.D.A. [7].

Les méthodes d'après Lieneweg et d'après Hofmann reposent sur la solution de l'équation de Fourier pour des cylindres circulaires homogènes. Elles approchent respectivement la fonction de transition et ses valeurs caractéristiques d'un thermomètre réel par celle d'un cylindre idéalisé. Hofmann a utilisé le modèle pour dériver respectivement une fonction de transition et une fonction de transfert. En principe, celles-ci se prêtent également à une conversion pour d'autres conditions opérationnelles. Lieneweg se limite essentiellement à la conversion de valeurs caractéristiques temporelles. La méthode qui consiste à calculer de nouvelles valeurs caractéristiques dynamiques à l'aide des données matérielles du thermomètre a, dans ce cas, une importance plutôt théorique.

Puisque les modèles utilisés par Lieneweg s'écartent considérablement des thermomètres réels, les applications de ces méthodes de conversion sont relativement limitées.

C'est pour cela que le projet de norme de la R.D.A. prévoit de déterminer expérimentalement la dépendance de la dynamique du thermomètre par rapport à $ \alpha $ et de l'indiquer graphiquement. Il part également de $ t_{90} $ et $ t_{50} $ . A ces valeurs sont assignées quatre différentes fonctions-standards de transfert simples avec une précision d'approximation suffisante. Pour obtenir une meilleure comparabilité, dans ce qui suit, toutes les méthodes ci-dessus sont représentées de la même façon, par un algorithme graphique.

2. 2. — Méthode de conversion de valeurs caractéristiques dynamiques d'après Lieneweg, [2], [5], [6].

Lieneweg donne deux méthodes de conversion de valeurs caractéristiques dynamiques dont les principes sont différents.

La méthode I (figure 3) part de ce que les valeurs caractéristiques temporelles $t_{90}$ et $t_{50}$ ainsi que le coefficient de transmission de la chaleur $\alpha_{1}$ sont connus et elle permet de déterminer grapho-analytiquement les mêmes valeurs caractéristiques temporelles pour un autre coefficient de transmission de la chaleur $\alpha_{2}$.

D'après l'auteur, cette méthode est utilisable dans le cas où

$$
0, 1 \leqslant \frac {a _ {2}}{a _ {1}} \leqslant 1 0
$$

$$
0, 2 \leqslant \frac {\frac {\left(\frac {t _ {9 0}}{t _ {5 0}}\right) _ {2}}{\left(\frac {t _ {9 0}}{t _ {5 0}}\right) _ {1}} \leqslant 5
$$

et

La méthode II (figure 4) permet de déterminer une valeur caractéristique temporelle $ t_{y} $ quelconque dans un milieu de mesure $ x $ , si la même valeur caractéristique temporelle des milieux air et cau est connue, et si on a pu déterminer les coefficients de transmission de la chaleur $ \alpha_{x}, \alpha_{L}, \alpha_{w} $ qui leur sont relatifs.

La conversion de la valeur caractéristique $ t_{y} $ peut se faire ou graphiquement, par une grandeur caractéristique du thermomètre V, ou analytiquement, par une relation linéaire d'approximation.

Cette méthode est applicable dans le cas où $ \alpha \simeq \frac{1}{t_{50}} $ , ce qui est valable approximativement si $ \lambda_{K} $ est très élevé.

2. 3. — Méthode de détermination et de conversion de fonctions caractéristiques d'après Lieneweg, [2], [5].

Cette méthode (figure 5) so base sur la conception suivante : la fonction de transition déterminée expérimentalement (et représentée par les valeurs caractéristiques $ t_{90} $ et $ t_{50} $ ) est adaptée aux fonctions de solution connues de l'équation de

![](../figures/fig-p013-01.png)

Fig. 3 — Méthode de conversion des valeurs caractéristiques dynamiques I d'après Lieneweg

$ ( t_{90} )_{1} $ und $ ( t_{50} )_{1} $ — $ ( t_{90} )_{1} $ et $ ( t_{50} )_{1} $

bei $ \alpha_{1} $ gemessen mesurés à $ \alpha_{1} $

Oberflächenwirkung effet superficiel

Mittenwirkung effet de milieu

![](../figures/fig-p014-01.png)

Fig. 4 --- Méthode de conversion de valeurs caractéristiques dynamiques II d'après Lieneweg

Verfahren --- méthode

gemessen --- mesuré

Fourier, se présentant sous forme graphique et concernant des thermomètres homogènes en forme de cylindre circulaire à effet superficiel et à effet de milieu respectivement. Si les constantes matérielles $ \lambda \kappa $ , c et $ \rho $ , le diamètre extérieur d du thermomètre ainsi que les valeurs caractéristiques $ t_{90} $ et $ t_{50} $ mesurées à $ \alpha_{1} $ sont connus, on réussit à déterminer une fonction de transition h (t) du thermomètre pour $ \alpha_{1} $ , disponible sous forme graphique.

![](../figures/fig-p015-01.png)

Fig. 5 — Méthode de détermination et de conversion de fontions caractéristiques d'après Liencweg

Oberflächenwirkung --- effet superficiel

Mittenwirkung --- effet de milieu

bekannt --- connu

vorgegeben --- donné

## 2.4. — Méthode q-Bi d'après Hofmann [4].

La méthode q-Bi (figure 6) utilise les équations de solution de l'équation de Fourier pour déterminer directement la constante temporelle du thermomètre. Cette méthode, qui, originairement, fut développée en tant que méthode de détermination de valeurs caractéristiques dynamiques, fournit, en fin de compte, des expressions analytiques représentant les fonctions de transition et de transfert du thermomètre.

Ces fonctions sont décrites au moyen des équations suivantes :

$$
\mathrm {h} (t) = 1 - \sum_ {k = 1} ^ {5} A _ {k} \mathrm {e} ^ {- t / T} \mathrm {k}
$$

$$
G (p) = 1 - p \sum_ {k = 1} ^ {5} A _ {k} T _ {k} \frac {1}{1 + p T _ {k}}
$$

On détermine les coefficients $A_{k}$ et les constantes temporelles $T_{k}$ à partir des valeurs caractéristiques temporelles $t_{90}$ et $t_{90}$ et de leur rapport $q = t_{90} / t_{90}$ via un nombre de Biot équivalent, plusieurs pas étant nécessaires.

![](../figures/fig-p016-01.png)

$$
x _ {2}
$$

2. 5. — Méthode de description selon le projet de norme de la R.D.A. L'algorithme de cette méthode est donné dans la figure 7.

![](../figures/fig-p017-01.png)

Fig. 7 — Méthode de description selon le projet de norme de la R.D.A.

$ ( t_{90} )_{1} $ und $ ( t_{50} )_{1} $

bei $ \alpha_{1} $ gemessen $ - $ $ ( t_{90} )_{1} $ et $ ( t_{50} )_{1} $

mesurés à $ \alpha_{1} $

La méthode n'est pas basée sur des rapports de similitude entre la solution de l'équation de Fourier concernant des cylindres circulaires homogènes et le comportement dynamique de thermomètres réels, mais elle part de ce que le comportement dynamique de la plupart des thermomètres industriels peut être caractérisé par deux constantes temporelles du thermomètre au maximum, la précision obtenue étant suffisante pour les besoins pratiques et les dépenses restant dans des limites raisonnables. Cette spécification se base d'une part sur l'ordre de grandeur des paramètres résultant de la solution de l'équation de Fourier, d'autre part sur des données empiriques.

Au rapport mesuré des valeurs caractéristiques temporelles $t_{90} / t_{50}$ sont assignées quatre fonctions de transfert des thermomètres, différentes par principe ;

<table><tr><td>$\frac{t_{90}}{t_{50}}&lt;2,32$</td><td>$G(p)=\frac{1}{(1+pT)^{2}}$</td></tr><tr><td>$2,32\leqslant\frac{t_{90}}{t_{50}}&lt;3,16$</td><td>$G(p)=\frac{1}{(1+pT)\cdot(1+pbT)}$ avec $0,05&lt;b&lt;1$</td></tr><tr><td>$3,16\leqslant\frac{t_{90}}{t_{50}}\leqslant3,5$</td><td>$G(p)=\frac{1}{1+pT}$ (dans ce cas $b\leqslant0,05$)</td></tr><tr><td>$3,5&lt;\frac{t_{90}}{t_{50}}\leqslant50$</td><td>$G(p)=\frac{1+pbT}{1+pT}$ avec $0,05&lt;b&lt;0,5$</td></tr></table>

La dependance de la constante temporelle du thermomètre, T et bT respectivement, avec le coefficient de transmission de la chaleur $ \alpha $ est déterminée expérimentalement (dans des canalisations d'essai, les milieux étant l'air et l'eau) et mise à la disposition de l'utilisateur sous forme graphique.

En correspondance avec la solution de l'équation de Fourier on peut souvent se limiter à la seule dependance de la constante temporelle dominante T du thermomètre avec le coefficient de transmission de la chaleur $ \alpha $ . Dans ce cas $ \mathrm{b T}=\mathrm{const.} $

L'utilisateur peut immédiatement prélever les constantes temporelles de la fonction de transfert pour la zone représentée du coefficient de transmission de la chaleur, et ceci à partir du diagramme correspondant.

## 3. CONCLUSION

La forme de description du comportement dynamique, telle qu'elle est définie dans le projet de norme de la RD.A., fournit, d'une façon explicite, des valeurs caractéristiques dynamiques suffisamment complexes et précises qui sont mises à

la disposition de l'utilisateur. D'une part, elle permet la comparaison du comportement dynamique des thermomètres entre eux, d'autre part, elle contient la dépendance des valeurs caractéristiques dynamiques du coefficient de transmission de la chaleur ; il en est de même en ce qui concerce les températures du milieu s'écartant de la valeur nominale. L'influence de la température sur le transport intérieur de la chaleur dans le thermomètre doit, en cas de besoin, être déterminée séparément.

## SYMBOLES

A — coefficient de h(t) ou de G(p)

Bi — nombre de Biot $Bi = \frac{a}{\lambda_K} \cdot d$

(coefficient de transmission de la chaleur non-dimensionnel)

G(p) — fonction de transfert

R — rayon du thermomètre

T — constante temporelle du thermomètre

V — grandeur caractéristique du thermomètre

a — coefficient de conductivité de température $a = \frac{\lambda}{c \cdot \rho}$

b — nombre réel $0 \leq b \leq 1$

c — chaleur spécifique

d — diamètre extérieur du thermomètre

f(t) — erreur relative de température

h — coefficient de transmission de la chaleur relatif $h = \frac{\alpha}{\lambda_K}$

h(t) — fonction de transition

n — nombre réel entier $n = 0, 1, 2$

p — opérateur de Laplace

q — quotient de deux grandeurs

r — rayon de l'élément sensible à la température

t — temps

$t_y$ — valeur caractéristique temporelle

$t_{50}$ — période de demi-valeur de la fonction de transition valeurs caractéristiques

$t_{90}$ — période de 9/10-valeur de la fonction de transition temporelles

$\alpha$ — coefficient de transmission de la chaleur

$\rho$ — densité

$\lambda$ — coefficient de conductibilité thermique

## INDICES

K — corps du thermomètre

k — nombre réel entier k = 1, 2, 3, 4, 5

L — air

M — effet de milieu

O — effet superficiel

W — eau

x — milieu x

y — nombre réel 0 &lt; y &lt; 100

1 — se réfère à la condition opérationnelle 1

2 — se réfère à la condition opérationnelle 2

I, II — marque l'ordre temporel (I avant II)

## REFERENCES

[1] GRIGULL : Temperaturausgleich in einfachen Körpern Springer-Verlag Berlin/Göttingen/Heidelberg 1964.

[2] LIENEWEG : Übergangsfunktion (Anzeigeverzögerung) von Thermometern. Aufnahmetechnik, Messergebnisse, Auswertungen ATM (1964), Lieferung 340, S. R 45 - R 53.

[3] HUHNKE : Über Methoden zur Messung der dynamischen Eigenschaft von elektrischen Berührungsthermometern. Dissertation TU Braunschweig, 1972.

[4] HOFMANN : Untersuchungen der dynamischen Messfehler von Industrie- thermometern für unterschiedliche Betriebsbedingungen Habilitationssschrift TU Dresden, 1970

[5] LIENEWEG : Die Übergangsfunktion beim Abkühlen und Erhitzen fester Körper in beliebigen Mitteln einschliesslich der Anzeigverzögerung von Thermometern.

Regelungstechnik 10 (1962) H. 4 S. 159 - 165, H. 6 S. 260 - 263

[6] LIENEWEG : Bestimmung der Anzeigeverzögerung von Thermometern. ATM (1938) V 21-1 und V 21-3

[7] DDR-Standard TGL 33208 Entwurf 07/77.

# INFORMATIONS

# ---
