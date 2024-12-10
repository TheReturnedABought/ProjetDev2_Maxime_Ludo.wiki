
![IMG_0045](https://github.com/user-attachments/assets/051beb1f-5895-4200-a34f-0ff2ef752693)
## Texte Explicatif:
Héritage :

Player et NPC héritent de la classe Character, ce qui signifie qu'ils partagent ses propriétés et méthodes tout en ajoutant leurs propres spécificités.
Association :

Player est associé à la classe Item via les méthodes add_to_inventory() et remove_from_inventory(), indiquant que le joueur peut manipuler des objets dans son inventaire.
Quest est liée à la classe Player, suggérant que le joueur peut accomplir des quêtes ou en recevoir.
Location est associée à Quest, indiquant que certaines quêtes peuvent être déclenchées ou complétées dans un lieu spécifique.
Composition :

Location contient une collection de sub_locations et peut inclure des ennemis, des objets et une description. Cela suggère que les sous-lieux sont des composants essentiels d'un lieu.
TextLibrary contient un dictionnaire de textes, ce qui implique qu'elle gère des textes essentiels pour l'interface utilisateur ou les descriptions.
Dépendance :

La classe Interface est utilisée par plusieurs classes pour interagir avec les entrées/sorties utilisateur. Par exemple, le joueur peut utiliser des commandes via l'interface.
Les objets Item dépendent de leur utilisation ou de leur équipement dans le contexte des joueurs ou des lieux.
Cardinalité :

La relation entre Location et sub_locations est une relation 1...n, ce qui signifie qu'un lieu peut avoir plusieurs sous-lieux.
Player peut posséder plusieurs objets dans son inventaire (relation 1...n entre Player et Item).
Un NPC est lié à un seul dialogue et à une alliance spécifique.