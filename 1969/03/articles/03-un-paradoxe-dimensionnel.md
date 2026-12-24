---
pubid: OIML Bulletin 1969-03-03
issue: 1969/03
seq: 3
title: Un paradoxe dimensionnel
authors:
- M. Jacob
lang: en
section: null
kind: article
era: image
pages: null
figures: []
source_pdf: 1969-bulletin-37.pdf
series_continuation: false
---

par M. JACOB, ancien Président du Comité International de Métrologie Légale Membre d'Honneur du Comité

On pourrait même parler d'un « paradoxe de dimension »... car il n'est certainement pas banal de pouvoir faire à première vue des confusions telles que par exemple des mètres cubes soit avec des mètres carrés, soit avec des mètres à la quatrième puissance !

La somme $ S_{p} $ des puissances de même degré $ p $ , entier non négatif, de tous les nombres entiers positifs de 1 à $ n $ , est donnée par les formules suivantes :

$$
S _ {0} = n
$$

$$
S _ {1} = \frac {n (n + 1)}{2} = S _ {0} \frac {n + 1}{2}
$$

$$
S _ {2} = \frac {n (n + 1)}{2} \cdot \frac {2 n + 1}{3} = S _ {1} \cdot \frac {2 n + 1}{3} = S _ {0} \cdot \frac {2 n ^ {2} + 3 n + 1}{6}
$$

$$
S _ {3} = \left[ \frac {n (n + 1)}{2} \right] ^ {2} = S _ {1} ^ {2} = S _ {1} \cdot \frac {n ^ {2} + n}{2}
$$

$$
S _ {4} = \frac {n (n + 1)}{2} \cdot \frac {2 n + 1}{3} \cdot \frac {3 n ^ {2} + 3 n - 1}{5} = S _ {2} \cdot \frac {3 n ^ {2} + 3 n - 1}{5}
$$

$$
S _ {5} = \left[ \frac {n (n + 1)}{2} \right] ^ {2} \cdot \frac {2 n ^ {2} + 2 n - 1}{3} = S _ {3} \cdot \frac {2 n ^ {2} + 2 n - 1}{3}
$$

etc.

(Remarquons en passant que pour les quatre valeurs successives de $ p $ variant de 2 à 5, le quotient $ S_{p} : S_{p-2} $ est un polynôme du second degré en $ n $ à coefficients rationnels mais, contrairement à ce que l'on pourrait croire, cette propriété n'est pas générale).

## Examples :

<table><tr><td>n</td><td>S0</td><td>S1</td><td>S2</td><td>S3</td><td>S4</td><td>S5</td></tr><tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr><tr><td>2</td><td>2</td><td>3</td><td>5</td><td>9</td><td>17</td><td>33</td></tr><tr><td>3</td><td>3</td><td>6</td><td>14</td><td>36</td><td>98</td><td>276</td></tr><tr><td>4</td><td>4</td><td>10</td><td>30</td><td>100</td><td>354</td><td>1300</td></tr><tr><td>5</td><td>5</td><td>15</td><td>55</td><td>225</td><td>979</td><td>4425</td></tr><tr><td>6</td><td>6</td><td>21</td><td>91</td><td>441</td><td>2275</td><td>12201</td></tr><tr><td>7</td><td>7</td><td>28</td><td>140</td><td>784</td><td>4676</td><td>29008</td></tr></table>

Les formules ci-dessus peuvent être établies notamment par le calcul inverse des différences. Les calculs sont facilités si l'on remarque que, quel que soit $ p $ , $ S_{p}=0 $ pour $ S_{p}=1 $ pour $ n=1 $ et que, par voie d'interprétation, $ S_{\mathrm{p}}=0 $ pour $ n=0 $

Il est curieux de constater que $ S_{p} $ , somme de puissances d'exposant $ p $ , est nécessairement un polynôme de degré $ p+1 $ en $ n $ , à coefficients rationnels, sans terme indépendant.

A première vue, il y a là une anomalie d'homogénéité, puisque les nombres 1, 2... $ n $ pourraient être les mesures d'une série de grandeurs physiques de même espèce, variant en progression arithmétique, par exemple les espaces parcourus dans un mouvement uniforme dont la vitesse serait le quotient de l'unité de longueur par l'unité de temps.

En particulier, la somme des premières puissances des nombres est donnée par une expression du second degré en n, tandis que la somme des cubes est égale au carré de la somme des nombres et est donnée par une expression du $ 4^{\mathrm{e}} $ degré en n.

Cela veut-il dire qu'en additionnant des mètres on pourrait arriver à des mètres carrés ou qu'en additionnant des mètres cubes, on pourrait arriver aussi à des mètres carrés, voire même à des mètres à la quatrième puissance ?

La réponse est évidemment négative, mais comment expliquer ces anomalies apparentes ?

Remarquons d'abord que toutes les expressions de $ S_{p} $ sont divisibles par $ n $ , de sorte que le quotient de $ S_{p} $ par $ n $ est une expression de degré $ p $ en $ n $ . Or, ce quotient n'est autre que la moyenne arithmétique de $ n $ puissances positives de degré $ p $ . Pour des grandeurs physiques de même espèce, élevées au même degré, la moyenne arithmétique est évidement une grandeur physique de même espèce, élevée au même degré.

L'anomalie disparaît donc si l'on tient compte du fait que $n$ joue un double rôle : un nombre de nombres, d'une part, et, d'autre part, une quantité pouvant être liée à une grandeur physique.

$$
\mathrm {^ {*}} \mathrm {^ {*}}
$$

On peut éviter ce raisonnement un peu subtil en appliquant la méthode suivante, que, pour notre part, nous utilisons à chaque occasion.

Puisque l'abstrait dérive du concret, raisonnons non pas sur les nombres abstraits 1, 2,..., n mais directement sur les quantités 1r, 2r, ..., n r, r représentant une quantité réelle quelconque non négative et ses coefficients, des nombres abstraits. Nous entendons par quantité réelle quelconque soit une grandeur physique et en particulier une unité de mesure, soit un nombre concret et en particulier une unité de compte ou une unité mixte, soit un nombre relatif (quotient de deux quantités de même espèce), soit encore un nombre abstrait (1).

Les formules du début correspondent au cas particulier où $ r = 1 $ nombre abstrait. Nous supposons que l'on considère les opérations effectuées sur les grandeurs elles-mêmes et non séparément sur des nombres et des unités de mesure, à l'image de la géométrie euclidienne, qui est indépendante de tout système d'unités de mesure et de tout système de numération. Ainsi par exemple, la somme (physique) de deux longueurs rectilignes $ a $ et $ b $ s'obtient en portant ces deux longueurs bout à bout sur une même ligne droite, même si l'on ne connaît pas l'expression numérique de ces longueurs (de même qu'on effectue une addition physique de masses quand on verse une pincée de sel dans une marmite de soupe). C'est ainsi que $ r $ n'est pas nécessairement connu.

Les formules prennent alors la forme suivante :

$$
\frac {S _ {0}}{n} = 1. r ^ {0}
$$

$$
\frac {S _ {1}}{n} = \frac {n + 1}{2}. r ^ {1}
$$

$$
\frac {S _ {2}}{n} = \frac {2 n ^ {2} + 3 n + 1}{6}. r ^ {2}
$$

$$
\frac {S _ {3}}{n} = \frac {n (n + 1) ^ {2}}{4} \cdot r ^ {3}
$$

etc.

Ces formules sont parfaitement homogènes. Ainsi par exemple $ S_{1}/n $ est la demisomme des grandeurs de même espèce r et nr.

Rappelons que nous avons consacré toute une série d'articles à ce que nous appelons « moyenne d'indice m » de $ n $ quantités positives (2), c'est-à-dire à la racine arithmétique d'indice $ m $ de la moyenne arithmétique des $ m^{\mathrm{es}} $ puissances de ces quantités. L'expression $ S_{p}/n $ est ainsi la $ p^{\mathrm{e}} $ puissance de la moyenne d'indice $ p $ des quantités positives ici considérées. Toute moyenne de grandeurs est nécessairement une grandeur de même espèce que les grandeurs données.

Les grandeurs $ S $ et les grandeurs dont elles constituent la somme sont rigoureusement de la même espèce que leur équivalent dans le second membre, pour la valeur correspondante de $ p $ .

Quant aux coefficients facteurs de $ r^{p} $ dans le second membre, ils résultent de l'addition des puissances de degré $ p $ des n nombres n, n-1, ..., 2, 1 et leur quotient par n est nécessairement un polynôme de degré $ p $ en n.

$$
\mathrm {^ {*}} \mathrm {^ {*}}
$$

On peut notamment déduire de l'expression ci-dessus de $ S_{1}/n $ appliquée au cas particulier $ r=2 $ nombre abstrait, le fait, d'ailleurs bien connu, que la somme des $ n $ premiers nombres positifs pairs est égale au produit des deux nombres consécutifs $ n $ et $ n+1 $ , tandis que la somme des $ n $ premiers nombres impairs lui est inférieure de $ n $ fois un et vaut donc le carré de $ n $ . Il n'y a ainsi, par exemple, aucune difficulté à trouver que la somme des mille premiers nombres impairs vaut un million.

Les considérations qui précèdent confirment une fois de plus le principe sur lequel nous insistons depuis longtemps, à savoir que toute formule de la physique ou des mathématiques qui n'est pas strictement et totalement homogène est fausse ou incomplète, à l'exception, bien entendu, des formules empiriques et de celles où des grandeurs physiques sont prises égales à l'unité arithmétique et en particulier celles où les angles sont remplacés par leur mesure en radians ou en stéradians.

Cette dernière substitution est conventionnelle et présente donc un certain caractère arbitraire, d'autant plus qu'en géométrie les angles plans jouent un rôle correspondant à celui des segments de droite et qu'en mécanique analytique les mouvements de rotation sont au moins aussi importants que les mouvements de translation (tandis que les rotations dominent très nettement en importance dans les applications et en mécanique céleste).

Dans l'espace, seule la dimension sui generis de l'angle solide permet de distinguer l'intensité du flux, pour les rayonnements lumineux ou non.

La seule justification de cette substitution est la simplification qu'elle apporte dans le calcul et l'expression de la dérivée de sin x et dans les nombreuses formules qui en découlent. L'erreur de beaucoup de personnes, y compris d'éminentes personnalités, est d'ignorer ou de perdre de vue que la simplification a été obtenue au prix de la rupture de l'homogénéité, comme cela se produit quand on prend une des grandeurs physiques comme unité et qu'on la remplace par un nombre abstrait.

A part les susdites exceptions, créées artificiellement, nous ne saurions trop engager le lecteur à vérifier systématiquement l'homogénéité des formules qu'il emploie. Ainsi par exemple toute formule non empirique donnant une section plane ne doit comporter finalement que des unités d'aire, qu'il s'agisse d'un problème de géométrie, de pression, de résistance électrique, de flux magnétique, etc.

Le cas de la somme des puissances de même degré des termes successifs d'une progression arithmétique, qui a été élucidé plus haut, est un des cas très rares où il y a une certaine difficulté d'interprétation.

Maurice JACOB.

# DEUXIÈME AVANT-PROJET

de

RECOMMANDATION INTERNATIONALE

relative aux

COMPTEURS de VOLUME de GAZ

à PAROIS DÉFORMABLES

Secrétariat-rapporteur OIML-Fg.1

« COMPTEURS de VOLUME de GAZ à PAROIS DÉFORMABLES »

Pays-Secrétariat : PAYS-BAS

Pays-Collaborateurs : Rép. Féd. d'Allemagne, Autriche, Belgique, Espagne, France, Hongrie, Inde, Indonésie, Italie, Japon, Grande-Bretagne, Suisse, Tchécoslovaquie.

Une réunion du Groupe de travail Fg.1, « Compteurs de gaz à parois déformables », dont le Secrétariat est assumé par le Service de Métrologie des Pays-Bas, s'est tenue à La Haye, les 21 et 22 avril 1969, dans le but d'examiner un premier Avant-projet de la Recommandation OIML relative à ces instruments.

Les États-Collaborateurs suivants étaient présents à la réunion : Rép. Féd. d'Allemagne, Autriche, Belgique, France, Grande-Bretagne, Hongrie, Italie, Pologne, Suisse, Tchécoslovaquie.

Le Secrétariat-rapporteur, Pays-Bas, avait également invité le Bureau International de Métrologie Légale qui était représenté par MM. Costamagna et Allwright.
