# NWA

Le format de package NWA, pour **N**um**W**orks **A**pplication, est le format d’application utilisé par les calculatrices NumWorks.

Il s’agit d’un format de fichier binaire contenant l’ensemble des ressources liées (*linkées*) et compilées d’une application,
prêt à être installé sur une calculatrice NumWorks.

Il est obtenu à partir du build de l’application (cible matérielle), qu’il faut fournir à [nwlink](https://www.npmjs.com/package/nwlink?activeTab=readme),
l’outil de linkage officiel fourni par NumWorks.
Bien qu’il ne s’agisse pas d’un outil open source, il reste indispensable pour distribuer une application.

Pour installer une application sur votre calculatrice, il vous faudra donc disposer du fichier au format NWA (ex. : `my_cool_game.nwa`),
puis suivre ce guide communautaire : [How to install](https://yaya-cout.github.io/Nwagyu/guide/help/how-to-install.html).

> [!NOTE]
> Pour le simulateur, il faut utiliser le build brut (`.so`, `.dll`, `.dylib`, etc.) et non le fichier NWA,
> car le NWA est compilé pour l’architecture de la calculatrice et non pour celle de votre ordinateur.