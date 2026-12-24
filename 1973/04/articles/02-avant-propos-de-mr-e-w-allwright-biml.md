---
pubid: OIML Bulletin 1973-04-02
issue: 1973/04
seq: 2
title: Avant-propos de Mr E.W. Allwright (BIML)
authors: []
lang: fr
section: null
kind: editorial
era: image
pages: null
figures:
- file: figures/fig-p023-01.png
  page: 23
  bbox:
  - 455.0
  - 505.0
  - 1588.0
  - 1400.0
  width_px: 1949
  height_px: 1539
- file: figures/fig-p023-02.png
  page: 23
  bbox:
  - 487.0
  - 1409.0
  - 1570.0
  - 2119.0
  width_px: 1863
  height_px: 1221
- file: figures/fig-p024-01.png
  page: 24
  bbox:
  - 342.0
  - 551.0
  - 1452.0
  - 2268.0
  width_px: 1793
  height_px: 2774
source_pdf: 1973-bulletin-53.pdf
series_continuation: false
---

## 5. MÉTHODE HEURISTIQUE

Un bref résumé de la méthode utilisée pour mettre au point le test proposé figure ci-dessous. Pour plus de détails, il convient de se reporter à la référence $ \mathrm{n}^{0} $ (7). La loi désigne implicitement comme marginal un lot dont l'erreur moyenne est nulle et qui a une distribution gaussienne avec un $ \sigma $ égal à T/1,645 (5 % d'unités en-dessous de 1,645 $ \sigma $ ). Le risque du producteur d'un tel lot ne doit pas dépasser 5 %. Nous sommes partis d'un test de WALD à variables et comme le risque est la somme des différents risques partiels provenant des différents tests et que, de plus, ces risques partiels ont un certain degré de corrélation entre eux, nous avons fixé le risque $ \alpha $ du producteur pour le test de WALD à 2,5 % pour la qualité $ \mathrm{m}_{1} $ correspondant à l'erreur 0 (figure 3).

On peut fixer le point auquel les limites d'acceptation et de refus se rejoignent aux coordonnées n = 25 et somme des erreurs cumulées = 0 - 1,96 $ \sigma \sqrt{2 5} $ . Ainsi la probabilité qu'une somme de 25 erreurs provenant d'un lot marginal se trouve en-dessous de cette valeur ne devrait pas excéder 2,5 %. Comme nous avons fixé

$ \sigma= \mathrm{T} / 1, 6 4 5 $ , le point D sera situé à l'ordonnée - 5,96 T ou pratiquement - 6 T. Si l'on admet que ce point de rencontre doit être équidistant des deux limites originales de WALD, il se trouvera sur la ligne n . $ m_{0} $ , la qualité moyenne $ m_{0}=0, 5 \left( m_{1}+m_{2} \right) $ correspondant alors à - 6 T/25 ou - 0,24 T. Puisque $ m_{1} $ a été fixé égal à 0, $ m_{2} $ vaut - 0,48 T, et si pour cette qualité le risque est fixé à $ \beta=2, 5 \% $ , le paramètre de WALD h vaut alors 2,82 T et les deux limites valent $ Y=\pm h+n $ . $ m^{0}=\pm 2, 8 2 \mathrm{T}-0, 2 4 \mathrm{. n. T} $ ou à peu près,

$$
\mathrm {Y} \approx \mathrm {T} (\pm 2, 5 - 0, 2 5. \mathrm {n}), \text {e t d a n s u n e p h a s e u l t é r i e u r e}, \mathrm {T} (\pm 2, 5 - 0, 3. \mathrm {n}).
$$

Il est apparu par la suite que la forme de la courbe d'acceptation avait peu d'importance puisque les résultats tangibles d'une inspection se manifestent principalement par l'action répressive exercée en fonction de la limite de refus. C'est pourquoi, pour des raisons de simplicité et d'acceptation rapide de lots relativement bons, nous avons tiré une ligne droite de A à D, ce qui permet d'évaluer la longueur moyenne du test, pour des lots marginaux, à environ 8 à 10 unités.

Ensuite la courbe représentant la limite de refus peut être comparée à une parabole représentée par l'équation $ y=-2, 8 8 \sqrt{\mathrm{n}^{1}} $ . $ \sigma $ ou $ y=-1, 7 5 \sqrt{\mathrm{n}^{1}} $ . T, cette parabole étant la courbe en-dessous de laquelle la somme cumulative des erreurs avec une moyenne nulle a une probabilité de 0,2 % d'aboutir pour chaque n. Pour une longueur de test d'environ 10, cela pourrait correspondre à une probabilité totale de refus d'environ 2 %. La limite inférieure légèrement modifiée par rapport à celle de WALD décrite ci-dessus est presque tangente à cette parabole et c'est pourquoi il semble raisonnable de fixer le point C à n = 10 et - 5,5 . T. Différents essais de calcul selon la méthode Monte-Carlo ont confirmé ce point de vue. Puis nous avons choisi des risques partiels d'environ 2,5 % pour chacun des tests attributifs sans corrélation entre eux (pour une valeur médiane supérieure ou égale à la déclaration et pour la condition: pas plus de 5 % des unités en-dessous de la déclaration - T). Ces événements ont une probabilité respectivement de 50 et 5 % et les tables de distribution binomiale indiquent pour chaque n les valeurs $ c_{T} $ et $ \mathrm{N}_{+} $ engendrant un risque partiel de refus d'environ 0,25 %.

En fin de compte, le processus entier peut être vérifié par une simulation style MonteCarlo et les détails des paramètres ajustés de façon à obtenir pour le producteur le risque total désiré et en plus une courbe de caractéristique d'opération presque droite.

## 6. CALCULS EXACTS

La simulation de processus stochastiques au moyen de nombres aléatoires est toujours la cause de certaines fluctuations dans les résultats. De plus, elle ne donne pas une vue détaillée de ce qui se passe réellement à chaque étape du plan de contrôle. C'est pourquoi, après avoir mis le plan au point, nous avons essayé d'obtenir une meilleure compréhension du processus par une description analytique.

Partant d'une distribution arbitrairement choisie, il est possible de calculer la probabilité d'obtenir une certaine valeur pour SF (2), signifiant SF après avoir contrôlé deux unités.

Cette valeur donnée, désignée par x, peut être obtenue de plusieurs manières. Par exemple SF (1) qui est l'erreur de la première unité contrôlée pourrait être k, auquel

cas l'erreur de la seconde unité doit forcément être x - k afin de donner la somme x. Théoriquement x peut être obtenu d'une infinité de manières différentes. Pour les calculs pratiques, la variable est divisée en classes et le résultat est une somme d'un nombre fini de produits de probabilité. Cependant certains d'entre eux doivent être éliminés, soit parce que l'une des variables k ou x - k est inférieure à - 2,5 T soit parce que chacune d'elles est inférieure à - T, soit que le résultat x aboutisse en-dessous de la limite de refus pour n = 2. Il est également possible que le résultat soit en-dessus de la limite d'acceptation pour n = 2, auquel cas cette valeur particulière de x doit également être éliminée. Après avoir fait le calcul pour chaque classe existante de x, nous obtiendrons la distribution de la somme des erreurs SF (2) pour lesquelles aucune décision n'est encore prise et nous connaîtrons les nombres relatifs d'unités acceptées ou refusées.

De la même manière, il est possible de calculer la probabilité d'obtenir une valeur donnée x pour SF (3) à partir d'une valeur fixée k pour SF (2). Il faut alors éliminer de nouveau certaines contributions en tenant compte d'un certain nombre d'acceptations et de refus, après quoi il reste la distribution des unités pour lesquelles aucune décision n'a encore été prise. Le processus est répété jusqu'à la $ 2 5^{\mathrm{e}} $ unité, moment auquel toutes les contributions ont été eliminées de la même manière. Nous connaissons alors le nombre relatif exact d'acceptations et de refus à chaque pas et si nécessaire, la raison de leur elimination. La longueur moyenne du test jusqu'à prise de décision peut facilement se calculer.

Les figures 4 et 5 montrent, à titre d'exemples, l'allure de la courbe de distribution après les étapes n = 2 et n = 8. (Les valeurs des paramètres ne sont pas exactement celles qui ont été suggérées dans cette proposition).

L'évaluation de tels calculs montre que les détails des limites d'acceptation et de refus ne sont pas très critiques. Le facteur important est l'influence globale de ces limites tout au long des n valeurs. Cela confirme la validité de la décision prise de choisir pour les points B et C des positions simples à reporter sur un graphique.

## 7. QUELQUES REMARQUES COMPLÉMENTAIRES

Le plan proposé de test statistique est calculé en fonction d'un risque du producteur inférieur ou égal à 5 %. Comme nous l'avons déjà expliqué, cette sécurité est jugée suffisante pour permettre à linspecteur de bloquer le lot et d'ordonner soit un nouvel emplissage ou un triage, soit dans certains cas un marquage d'une déclaration différente liée à une vente spéciale. Une autre conséquence d'une appréciation négative d'un lot est que le même emballeur ou importateur recevra à nouveau la visite d'un inspecteur dans un délai de six mois au maximum. Il procédera alors à un second contrôle, sur le même genre d'emballages si possible. Si ces deux tests indiquent chacun un résultat défavorable, la probabilité que ceci soit dû uniquement à une malchance est tombée à moins de $(0,05)^{2}$, soit 0,25 %. Il est alors certain à 99,75 % que l'emballeur a violé la loi au moins une fois et c'est pourquoi il sera cité en justice. Dans ce cas, linspecteur doit ouvrir les 25 + 2 emballages et noter leur contenu net. Une instance séparée décide de la suite à donner.

Pour les inspections de routine, l'intervalle est fixé à une année avec la possibilité d'étendre le délai à deux ans si l'emballeur ou l'importateur procède à certains contrôles minimaux. Une question qui n'a pas encore été résolue est la suivante : le risque de subir

deux contrôles consécutifs négatifs tout en travaillant correctement, mais sans aucune marge de sécurité, est de 0,25 % ou un peu moins. Mais ce risque est calculé pour une inspection et une réinspection d'un seul genre d'emballages. Si dans chaque cas, linspecteur contrôle m différents genres de biens, le risque sera alors la somme de m . 0,25 % et pourrait même être plus grand si linspecteur réexaminait plus d'un genre d'emballages pour chaque genre qui a été trouvé défectueux la première fois. Ainsi un emballeur responsable de beaucoup de genres d'emballages différents court un risque plus grand que celui qui fabrique un seul produit vendu en une seule grandeur. La situation est quelque peu comparable à celle de deux conducteurs d'automobile dont l'un ne conduit que les dimanches et l'autre tous les jours. Il semble qu'il s'agit essentiellement ici d'un problème situé entre la jurisprudence et la philosophie. Naturellement, si l'on peut trouver une formule permettant de faire correspondre le risque au programme de production, il sera alors facile de fixer le nombre de contrôles séparés pour chaque inspection ou d'ajouter des critères additionnels réduisant le risque total.

Au contraire de beaucoup d'autres législations qui font dépendre la grandeur de l'échantillon de celle du lot, nous avons fixé une seule taille d'échantillon et un seul processus indépendant de la grandeur du lot et indépendant du fait que le contrôle ait un effet destructif ou non. Nous l'avons fait par souci de simplification et cela n'a été possible que grâce à la progression par étapes de l'inspection à la poursuite judiciaire. En outre, il serait relativement facile, si cela s'avérait nécessaire, de modifier les valeurs des niveaux de confiance et le risque total pour des lots très importants en les divisant et en spécifiant des plans spéciaux pour l'évaluation des résultats partiels. Cela fournirait une approche par modules au problème encore non résolu de la relation entre la responsabilité et le risque.

Une autre conséquence d'une taille fixe d'échantillon est la possibilité de pouvoir assembler en un même lot différents genres d'emballages puisque finalement l'évaluation n'est pas destinée à contrôler des biens, mais le travail d'une personne responsable. Un tel processus, que les prescriptions suisses n'envisagent pas encore, serait applicable à des emballages soumis à la même valeur de tolérance T, indépendamment de la quantité déclarée, puisque le test se base sur les erreurs de remplissage. Il serait même possible d'éliminer la valeur de T en divisant les erreurs individuelles par T. Ce système résoudrait peut-être le problème de contrôle d'importateurs possédant des stocks peu importants de marchandises chères et très diversifiées.

Il convient finalement de faire quelques observations sur le choix de T et sur le pourcentage correspondant d'unités qui peuvent présenter un manque supérieur à cette limite. Il y a, à l'heure actuelle, des tendances marquées à réduire ce pourcentage autant que possible et c'est la raison pour laquelle nous avons démontré dans nos calculs qu'une exigence de 2 % pourrait tout aussi bien être traitée que celle de 5 % fixée par la législation suisse. Il semble que cette tendance vers un faible pourcentage d'emballages défectueux soit liée au désir de donner une protection efficace au consommateur. Mais du point de vue statisticien pratique, nous pensons qu'une telle position n'est pas très valable. En effet, si un test a pour but de contrôler un paramètre qui a une faible probabilité de manifestation, la taille de l'échantillon doit être grande et il s'ensuit des coûts d'inspection et de marchandises détruites proportionnels ou alors la taille de l'échantillon est faible et le niveau de confiance du test diminue à tel point qu'il n'y a pratiquement plus de contrôle.

S'étant mis d'accord sur le fait que la quantité moyenne de remplissage est le critère principal, il est légitime de prescrire une dispersion aussi faible que possible en pra-

tique. Mais cette question secondaire ne doit pas faire augmenter les coûts du contrôle au-delà de ce qu'exige le problème principal. Sous cet angle, il faudrait examiner quelle valeur relative de $ \mathrm{T} / \sigma $ , et par conséquent quel pourcentage d'unités en-dessous de - T constitue le choix le meilleur pour définir $ \sigma $ aussi précisément que possible en utilisant un échantillon de taille fixée et faible. Nous pensons que l'optimum pourrait être trouvé dans les environs de $ \mathrm{T} / \sigma = 1 $ , aux probabilités comprises entre 10 et 15 %.

La limite absolue du sous-remplissage serait alors dans la région de $ - 4 \sigma = - 4 \mathrm{T} $ et elle protégerait le consommateur de la même manière qu'elle le fait à l'heure actuelle, puisque T aurait été déplacé plus près de l'erreur moyenne nulle. Il ne faudrait pas surestimer le fait d'avoir admis que la distribution était normale dans cette recherche d'un optimum. Cette supposition est de toute manière implicite dès le moment où l'on recourt à l'usage de méthodes simples de statistique pratique. Il ne faut pas oublier que le test de WALD est indépendant d'une telle hypothèse, de même que la méthode des erreurs cumulées, puisque la distribution des sommes d'erreurs tend vers une distribution normale même si la population originale a une autre distribution. La supposition d'une loi de Gauss n'intervient que pour la détermination de la proportion d'unités dont le défaut est supérieur à T.

Une des causes les plus probables de non-normalité (à la condition d'éviter de mélanger des produits remplis à deux ou trois stations différentes, créant ainsi une distribution multiple) proviendrait de l'utilisation d'un contrôleur automatique de poids. Comme cet instrument élimine les emballages fortement sous-remplis, il aura plus d'importance sur le test de tolérance si la valeur de T est déplacée loin de la moyenne, à une valeur où elle sera affectée d'une faible probabilité, que si nous la rapprochons de valeurs plus probables.

## 8. ILLUSTRATIONS ET COMMENTAIRES

## Figures 1a et 1b. Formulaires de contrôle. Les valeurs des paramètres correspondent à une tolérance de 5 % des unités présentant un défaut supérieur à T.

Les valeurs de T figurent en haut au milieu de la feuille. A côté, à droite, figure le tableau donnant les échelles en fonction des valeurs de T (en négligeant les puissances de 10). Les trois échelles possibles figurent juste en-dessus de la partie millimétrée. L'axe vertical est celui des unités déjà contrôlées, n = 0, ..., 25. A l'angle supérieur droit, une place est réservée pour inscrire les multiples de T. Le contrôle se fera sur la base des poids bruts, si la tare de la première unité n'est pas supérieure à 0,3 T ou si l'étendue de tare des 5 premières unités contrôlées n'est pas supérieure à 0,4 . T. C'est pourquoi le côté gauche compte cinq lignes destinées à noter le poids net et le poids brut ainsi que la tare des 5 premières unités. Une place est également réservée pour la valeur de tare que l'on pourra utiliser dans la suite du contrôle. C'est-à-dire, soit la première valeur mesurée, soit la moyenne de 5 tares. Vient alors une place pour inscrire l'étendue de tare et la masse volumique pour les contrôles de volumes mesurés par leur poids.

Reprenant le coin supérieur droit, nous trouvons la valeur 2,5 .T qui sera employée pour déterminer à n = 0 les points A (+ 2,5 T) et B (— 2,5 T). C sera un point aux coordonnées n = 10 et SF = — 5,5 T, finalement D sera au point n = 25 et SF = 6 T. La ligne droite AD est la limite d'acceptation du test, la ligne brisée BCD est la limite de refus.

Sur la gauche du formulaire, figurent trois colonnes de nombres, les deux premières étant intitulées $ \mathrm{c_{T}} $ et $ \mathrm{N_{+}} $ . La troisième indique l'ordre dans lequel les unités numérotées chronologiquement doivent être contrôlées. Le $ \mathrm{n^{0}} $ 9 sera le premier. A droite de ce chiffre, l'inspecteur inscrit le contenu net, puis l'erreur de remplissage (dans la colonne — si le contenu est inférieur à la déclaration, sans cela dans la colonne +) et la somme cumulative des erreurs, SF. Cette dernière valeur sera reportée sur le graphique sous forme d'un point, sur la même ligne et en utilisant l'échelle choisie au préalable. (Il va de soi que SF (1) sera simplement la première erreur). L'unité $ \mathrm{n^{0}} $ 19 est alors ouverte en second lieu si son poids ne peut pas être déterminé en soustrayant la tare du poids brut. Après report de SF (2) sur la ligne n = 2, le processus continue avec les unités $ \mathrm{n^{0s}} $ 3, 24, 15 etc.

$ \mathrm{c_{T}} $ est le nombre maximum admis d'unités présentant un manque plus grand que T et $ \mathrm{N_{+}} $ le nombre minimum d'unités dont le contenu ne doit pas être inférieur à la valeur déclarée. Si la valeur $ \mathrm{c_{T}} $ est dépassée ou la valeur $ \mathrm{N_{+}} $ n'est pas atteinte à une valeur quelconque de n ou encore si l'une des unités contrôlées présente un défaut plus grand que 2,5 T, le lot n'a pas passé le test.

## Figure 4. Résultats des calculs analytiques.

La figure représente la distribution des valeurs SF après n = 2. Les éléments du haut (+) seront éliminés car ils surpassent la limite d'acceptation. Les valeurs de SF provenant de deux remplissages insuffisants forment l'ensemble partiel indiqué par /. Une partie de cet ensemble partiel pourra conduire dans la suite à des sommes SF (n) qui ne rempliront pas la condition $ \mathrm{N}_{+} $ . Une petite partie des classes — 14 et — 15 pourrait provenir de deux erreurs plus grandes que T chacune. La limite de refus n'a encore été atteinte par aucune somme (le calcul a débuté avec 10 000 éléments ; un symbole en représente 10).

La figure 5 est la même que la figure 4, mais à l'étape n = 8. La ligne séparant les classes - 33 et - 34 représente la position de la limite de refus pour cette valeur donnée de n. Elle sera bientôt atteinte. Comme le nombre d'éléments acceptés (éléments +) a augmenté continuellement depuis n = 2, la distribution des valeurs restantes SF présente une distorsion. Un agrandissement de la figure montrerait qu'il reste des lots partiels qui finiront par violer l'une des conditions $ \mathrm{N}_{+} $ ou $ \mathrm{c}_{T} $ . Au total, cette distribution comprend environ 40 % des 10 000 éléments SF (1) de départ. Une décision a déjà été prise pour les 60 % autres éléments.

## BIBLIOGRAPHIE

1. WALD, A. (1947) Sequential Analysis. John Wiley, New York

2. BROSS, I. (1952)《 Sequential Medical Plans 》Biometrics. September 1952.

3. PAGE, E.S. (1954)《Continuous Inspection Schemes》，Biometrika, 41, 100.

4. BARNARD, G.A. (1959)《Control Charts and Stochastic Processes》，J.R. Statist. Soc., B, 21, 239-271.

5. KEMP, K.W. (1962) 《 The Use of Cumulative Sums for Sampling Inspection Schemes 》 Applied Statistics, 11, 16-31.

6. ARMITAGE, P. (1960) Sequential Medical Trials. Blackwell, Oxford.

7. LEHNER R., KOCH, P. (1973) « Ein Folgeplan zur Prüfung der Mittelwerts- und Toleranzbedingung für Fertigpackungen in der schweizerischen Gesetzgebung », Qualität und Zuverlässigkeit, 18, Nr. 4.

8. Prescriptions suisses sur les déclarations de quantité dans le commerce :

« Déclarations dans le commerce des biens en quantités mesurables

I. Ordonnance sur les déclarations du 15 juillet 1970

II. Prescriptions techniques du 25 octobre 1972 (Etat au 1er janvier 1973). "

Peut être commandé en allemand, français et italien auprès de :

Eidgenössische Drucksachen-und Materialzentrale CH-3000, Bern

<table><thead><tr><th rowspan="2">cross weight / poids brut</th><th rowspan="2">tare weight / tare</th><th rowspan="2">at least / exigé<th rowspan="2">unit Nr. / pièce No.</th><th rowspan="2">content / contenu<th rowspan="2">error / erreur<th rowspan="2">sum of errors<th colspan="10">TOLERANCE T easy / facile difficult / difficile</th><th colspan="5">tolerance tolerance échelle</th><th rowspan="2">0,3T = ___</tr><tr><th>-12</th><th>-11</th><th>-10</th><th>-9</th><th>-8</th><th>-7</th><th>-6</th><th>-5</th><th>-4</th><th>-3</th><th>-2</th><th>-1</th><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th></tr></thead><tbody><tr><td></td><td></td><td>1 0</td><td>9</td><td></td><td></td><td></td><td></td><td>8</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>A</td></tr><tr><td></td><td></td><td>1 0</td><td>19</td><td></td><td>

<table><tr><td rowspan="2">Bruttogewicht / poids brut</td><td rowspan="2">Tara / tare</td><td rowspan="2">minimal gefordert/exigé maximal zulässig/admisCT N+</td><td rowspan="2">Probe No./pièce no.</td><td rowspan="2">Füllmenge/content net</td><td rowspan="2">Fehler/erreur g ou ml</td><td rowspan="2">Summa der Fehler comme des erreurs</td><td colspan="7">TOLERANZ/TOLERANCE leicht/facile schmer/difficile</td><td rowspan="2">Toleranz Masstab tolérance échalle&gt;1...2&gt;1&gt;2...4...10&gt;5&gt;1cm=40g</td><td rowspan="2">0,3T=6g0,4T=8gA,B2,5T=50gD6,0T=120g</td></tr><tr><td>-12-11-10-9-8-7-6-5-4-3-2-1-0-1-2-4-6-8-10-15-20-25</td></tr><tr><td>2018</td><td>20</td><td>10</td><td>9</td><td>1998</td><td>2</td><td>-2</td><td rowspan="15">

![](../figures/fig-p023-01.png)

![](../figures/fig-p023-02.png)

Figure 2 Courbe d'efficacité et longueur moyenne du test

![](../figures/fig-p024-01.png)
