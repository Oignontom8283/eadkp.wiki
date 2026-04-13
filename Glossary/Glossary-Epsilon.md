# Epsilon

Epsilon est le système d’exploitation des calculatrices NumWorks.

Par « système d’exploitation », on entend ici le firmware de la calculatrice, et non un OS au sens de Windows ou Linux.
Il s’agit d’un programme embarqué reposant sur une architecture ARM Cortex-M7.

Epsilon est un système semi-fermé, une partie de son code est accessible, notamment le userland ([disponible ici](https://github.com/numworks/epsilon)),
mais le kernel ainsi que le bootloader restent fermés (ce dernier étant verrouillé).

Cela n’a pas toujours été le cas. Avant la version 16 d’Epsilon, l’intégralité du code était réellement open source.
Cependant, à la suite de problèmes liés à la certification du mode examen, NumWorks a décidé de fermer une partie du code.

Epsilon n’est pas le seul système disponible pour les calculatrices NumWorks. Il existe d’autres alternatives,
comme [Omega](https://getomega.dev/) ou [Upsilon](https://getupsilon.web.app/) (des forks du projet). Toutefois, si votre calculatrice possède une version d’Epsilon
supérieure ou égale à 16 (ce qui est le cas de tous les modèles N0115 et N0120) alors le bootloader est verrouillé,
et il n’est pas possible d’installer un autre système que la version officielle d’Epsilon.