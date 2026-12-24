---
pubid: OIML Bulletin 1982-01-02
issue: 1982/01
seq: 2
title: SUISSE — L’électronique dans les instruments de mesurage
authors: []
lang: fr
section: null
kind: article
era: image
pages:
  from: 17
  to: 20
figures: []
source_pdf: 1982-bulletin-86.pdf
series_continuation: false
---

par P. KOCH

Sous-directeur de l'Office Féderal de Métrologie

SUMMARY The impact of electronics and the subsequent automation of instruments subject to preventive legal action is discussed. Elimination of the influence of possible malfunctions may be reached in two ways : by incorporated self-checking devices or by maintaining a very high quality of the components.

The two ways and their incidence on official approval of instruments are compared in this paper.

RESUME — Le problème posé par l'électronique et l'automation des instruments est discuté dans le cas d'un système juridique préventif. En particulier, quelles sont les possibilités de maintenir la garantie d'eliminer les mesurages erronés ?

La recherche dont l'objectif est l'elimination des erreurs de fonctionnement débouche sur deux options principales. On peut ou bien incorporer aux instruments des circuits supplémentaires exerçant une surveillance logique interne ou bien utiliser des composants de qualité très élevée. On compare les deux termes de cette alternative et on étudie son incidence sur l'approbation officielle des instruments.

## La législation préventive

Un système juridique préventif est caractérisé par le fait que le législateur ne se contente pas de régler ce qui doit être prescrit et de décider ce qui peut être laissé au libre choix des intéressés. Il prend en plus des mesures appropriées visant à faciliter autant que possible l'exécution des prescriptions. Dans le domaine du pesage, il ne fixera pas seulement des normes de précision sur les résultats, il fera en plus en sorte que des balances de la qualité requise, approuvées officiellement, soient disponibles pour des opérations critiques auxquelles elles sont nécessaires.

Tant qu'il s'est agi de balances mécaniques simples, il n'a pas été difficile de surveiller leur bon fonctionnement et de s'assurer qu'elles convenaient bien pour l'emploi prévu. La géométrie de la construction déterminait la linéarité de l'indication et la corrélation entre le poids et le résultat.

La sensibilité, l'amortissement et la détérioration de l'instrument en service dépendaient en bonne partie de la qualité et de la fixation des couteaux et des coussinets. Après avoir vu et apprécié ces détails, l'agent responsable de l'approbation de modèle pouvait être raisonnablement sûr que tout défaut de fonctionnement serait irréversible et se manifesterait par un déréglage permanent et facile à découvrir.

Ces caractéristiques transféraient à la balance la qualité d'un « juge impartial » auquel chacun pouvait se fier même si l'instrument n'avait pas été contrôlé depuis un certain temps.

L'avènement de l'électronique a apporté bien des changements à cette situation. Alors que les balances devenaient plus sensibles, parfois plus précises, plus rapides et plus complexes dans leurs fonctions, leur construction et leur principe de fonctionnement devenaient simultanément plus complexes. Il est devenu difficile de faire des prédictions sur le maintien de leur qualité d' « impartialité » dans l'avenir, plus particulièrement dans le laps de temps séparant une inspection de la suivante.

Comme les pannes en électronique sont souvent de nature intermittente, il est aussi devenu très difficile de s'assurer qu'elles seront décelées lors de l'inspection suivante.

Pour remédier à cela, on a développé deux « philosophies » bien connues : la première préconise une qualité telle de construction qu'une panne puisse être considérée comme « très improbable ». La seconde se base sur l'emploi de fonctions ou de données redondantes de manière à pouvoir déceler les erreurs de premier ordre par corrélation des fonctions identiques ou parallèles.

Il faut faire remarquer ici déjà qu'aucune de ces deux idées ne peut être entièrement réalisée dans le sens strict du raisonnement théorique. Voyons les différents aspects de ces deux systèmes.

## Système redondant

L'objection la plus souvent formulée à l'encontre de cette méthode n'est pas fondée. Il n'est pas nécessaire en effet de doubler toute la chaîne de mesurage. Si cette solution est néanmoins très souvent retenue, c'est qu'elle permet de construire des systèmes ayant une réserve de fonctionnement en cas de panne d'un élément (pensons au co-pilote dans un avion). Mais si nous nous contentons de déceler un défaut sans vouloir le corriger des moyens bien moins coûteux peuvent suffir, comme par exemple des canaux de rétroaction ou des transmissions numériques à contrôle de parité. Si nous voulions corriger ou éliminer un défaut, il faudrait dépasser le dédoublement car on devrait prévoir un système à décision par majorité pour éliminer le canal en panne.

En revanche, il est beaucoup plus malaisé de trouver une réponse à une autre objection qui, heureusement, n'est pas souvent présentée. En langage intuitif, on pourrait la formuler à peu près comme ceci : « il y a forcément un élément de décision qui donne le signal d'acceptation du résultat de mesurage. Mais alors quel est l'élément qui le surveille ? » Cette réflexion nous fait entrer dans un cercle vicieux logique. Je pense, sans pouvoir en donner une preuve irréfutable, que cette objection là est de nature fondamentale. Dans cet ordre d'idées, les mathématiciens connaissent dans les systèmes axiomatiques finis des théorèmes qui semblent conduire dans la même direction. La solution de ce dilemme est d'admettre un élément non surveillé. Cela signifie que sa nature et sa construction doivent nous permettre d'ad mettre de ne pas prendre en considération une défaillance possible. On pourrait par exemple décider que tout élément mécanique à mouvement guidé et contraint atteint la sécurité requise : il ne peut en effet que se casser et cela, c'est définitif.

En généralisant cette idée, on peut aboutir à la notion d'accepter tout élément de surveillance qui ne peut émettre le signal d'acceptation que s'il est en parfait état.

Une troisième objection concerne les transmissions de signaux analogiques, émis dans la plupart des cas par des transducteurs ou des capteurs de forces. Les sorties ne peuvent alors pas être surveillées par les moyens bien connus utilisés pour les informations numériques. Mais cela n'implique heureusement pas qu'il n'y a pas d'autre solution. Pour la trouver, il faut prendre deux faits en considération. D'abord,

nous ne voulons éliminer que les suites des défaillances de premier ordre qui peuvent avoir plusieurs effets mais qui n'ont qu'une cause. Ensuite les éléments qui nous intéressent, transducteurs ou capteurs, sont généralement linéaires.

Si l'on contrôle que le signal émis est correct pour trois valeurs fixes de la grandeur, valeur zéro, maximale et médiane par exemple, il est pratiquement presque impossible que cette condition soit réalisée sans que l'élément en question fonctionne correctement sur toute l'étendue de mesurage.

## Système assurance de qualité

Comme je ne suis pas convaincu par cette méthode, il faut considérer mon argumentation d'un œil critique. Une décision a priori sur le comportement d'un instrument « d'arbitrage » pourrait s'appuyer sur des données statistiques concernant la distribution de fréquence de ses défaillances. Si l'on veut suivre cette voie, il faut alors considérer au moins deux groupes de défaillances : celles qui peuvent être décelées directement et qui sont de ce fait sans importance et celles qui pourraient induire en erreur l'utilisateur de l'instrument.

La distribution des défaillances peut être déterminée à partir d'essais effectués sur les systèmes complets en question. Dans ce cas, il faut mettre à l'épreuve plusieurs systèmes car nous chercherons un temps moyen avant défaillance et, en plus, certaines informations sur ses variations (sur la dispersion de cette valeur).

Si nous voulons nous faire une idée sur une durée en service de 4 ans à 2.000 heures par an, nous devrons probablement mettre chaque instrument à l'essai jour et nuit pendant une année. Il va de soi que nous pourrions chercher à accélérer le vieillissement en créant des conditions d'environnement spéciales; mais là, nous entrons dans le domaine des hypothèses. Nous en créons d'ailleurs aussi en définissant un « usage normal ». Et nous nous fions encore à des hypothèses quand nous admettons que les instruments mis à l'épreuve sont représentatifs de la totalité de la production future.

Mais on peut aussi estimer le temps moyen avant défaillance sur la base de la fiabilité de chacun des composants utilisés. Ces composants doivent avoir chacun une très longue durée de vie moyenne, il est ainsi rarement possible au fabricant de l'instrument de l'apprécier lui-même. Il se servira des informations de son fournisseur. Puisque probablement il ne voudra considérer que les défaillances « graves », il devra faire une analyse des effets possibles pour chacune. Le fonctionnaire qui devra donner l'approbation officielle devra apprécier la documentation relative à toute cette analyse. Ce travail risque d'être d'une importance égale à l'évaluation théorique d'un système redondant. Il n'y a pas de profit du point de vue effort.

La détermination de la fiabilité est une discipline reconnue particulièrement dans les domaines de la fabrication en grandes séries (par exemple les voitures automobiles) et de la construction d'éléments de grande importance (comme par exemple les avions). Mais même dans le domaine de l'aviation on la met en œuvre surtout pour l'évaluation de pièces qui ne peuvent pas être protégées par redondance, comme par exemple un fuselage. Pour la transmission de commandes, le mouvement des gouvernails, pour l'élaboration des éléments nautiques, pour la navigation, pour le pilotage automatique et même pour le pilote humain, on préfère la redondance dès qu'on est utilisateur ou responsable de l'engin.

Il me semble significatif qu'à une discussion d'un groupe de travail OIML sur ce sujet, des partisans « de la qualité » aient refusé d'employer des termes bien définis comme par exemple fiabilité ou « mean time before failure » pour ce qu'ils entendaient réglementer. Mais que fera un métrologiste au service d'une législation préventive face à des termes mal définis ? Il est responsable de la décision d'accepter ou de rejeter un instrument et il doit baser cette décision sur un jugement de valeur du genre : l'instrument conviendra-t-il pour l'usage prévu et fonctionnera-t-il correctement pendant le laps de temps prescrit ?

Pour le fabricant, la situation est différente. Son intention est de fabriquer un nombre considérable d'instruments pendant un laps de temps assez long. Pour sa propre information, il devrait et très probablement il devra faire des essais de fiabilité qu'il est d'ailleurs parfaitement à même de faire. Disposant ensuite de toutes ces informations, il sera pour le moins étonné de constater que des services officiels ne sont pas prêts à lui faire confiance sans autre procédure. Mais moi, fonctionnaire, comment ferais-je la distinction entre des fabricants dignes de confiance et les autres ? Tout au plus, pourrais-je faire confiance à la garantie qu'un fabricant a l'intention de donner pour son produit. L'acheteur d'une balance demandera certainement de pouvoir s'en servir pendant 5 ou même 10 ans (certains vont même plus loin). Où est le fabricant qui serait assez sûr de la qualité de son produit pour le garantir pendant tout ce laps de temps ?

## Conclusions

Voyons de plus près les différences entre un système répressif et un système préventif : Dans un système répressif, le gouvernement ne prend pas la responsabilité des instruments vendus. Il peut donner des directives au sujet de la qualité, et probablement le fera-t-il dans une certaine mesure. Mais normalement, il n'ira pas plus loin. Pour sa part, l'utilisateur est responsable de l'exactitude des mesurages et il lui est souvent possible de demander des dommages au fabricant de l'instrument qui serait à l'origine d'erreurs.

Dans cette situation, le fabricant aura grand intérêt à garder sa bonne renommée. Mais ce sera lui qui décidera de quelle façon faire et il choisira certainement des moyens qui lui sont familiers et qui se trouvent déjà à sa disposition dans son travail. Ainsi, il n'est pas étonnant qu'il pense au contrôle et à l'amélioration de la qualité ; son objectif est de fournir un bon produit. Les difficultés qui surgissent en suivant ce chemin ne se rencontrent qu'au fur et à mesure. On peut essayer d'imaginer les questions auxquelles un fabricant aurait à répondre s'il devait témoigner devant un tribunal sur l'exactitude d'un de ses produits en usage depuis un certain temps et peut-être détruit et qu'il ne lui a pas été possible d'examiner.

La question-clé qui se pose lors de l'approbation d'un instrument dans un système juridique préventif est précisément celle de décider si l'instrument fonctionnera correctement dans un certain avenir sans surveillance.

Si cette décision doit se baser sur des probabilités, celles-ci devront être bien près de 100 %, car elles devront remplir la condition mal définie de « au-delà d'un doute raisonnable ». Une telle façon de faire n'est certes pas exclue, on lui trouve des parallèles par exemple dans les certificats de sécurité des avions, mais la procédure est difficile et chère. Pour cette raison, il semble plus judicieux d'utiliser le concept de la redondance et de la certitude logique. Ce sont des concepts dont la réalisation est plus aisée à démontrer et qui permettent mieux d'apporter la preuve formelle de la sécurité métrologique.
