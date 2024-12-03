### Méthode : "add_to_inventory"
### Signatures associés : "def add_to_inventory(self, item):"
### Spécifications : 
        """
        
        Ajoute dans l'inventaire (liste) "item" qui est une string
        
        PRE : item est une string représentant un objet physique.
        POST: l'item est dans l'inventaire après l'ajout.

        """
### Méthode : "remove_from_inventory"
### Signatures associés : "def remove_from_inventory(self, item):"
### Spécifications :
        """
        
        Enlève de l'inventaire (liste) "item" qui est un string
        
        PRE : L'item que le joueur veut retirer.
        POST: Renvoie que l'item n'est plus dans l'inventaire.
        RAISE : renvoie une erreur si item n'est pas dans l'inventaire
        """


### Méthode : "def get_inventory(self):"
### Signatures associés :"get_inventory"
### Spécifications :
        """
        prend la liste "inventory" et la transmet à une fonction "show_inventory"

        PRE : l'inventaire initialisé.
        POST: retourne l'appel à la fonction show_inventory(self.inventory).
        """


### Méthode : "def equip(self):"
### Signatures associés : "equip"
### Spécifications :
        """
        "équipe" l'item, le marque comme "dans la main" du joueur.

        PRE:
        POST:Si "equiped = False" on le change en vrai. 
            Si il a un slot (le paramètre slot a une valeur tel que main, tête) : L'objet est marqué comme équipé.
        Raise: renvoie une erreur si l'objet est déjà équipé ou si il n'y a aucun objet dans l'inventaire.

        """


### Méthode : "def unequip(self):"
### Signatures associés : "unequip"
### Spécifications : 
        """
        "Déséquipe" l'item de la main du joueur.
        
        PRE: 
        POST:L'objet n'est plus marqué comme équipé et le paramètre slot prend la valeur None.
        RAISE: RunTimeError si l'objet n'est pas équipé.

        """


###Fichier de code : 

Pour les 3 premiers : https://github.com/TheReturnedABought/ProjetDev2_Maxime_Ludo/blob/main/classes/Player.py
Pour les 2 derniers : https://github.com/TheReturnedABought/ProjetDev2_Maxime_Ludo/blob/main/classes/Item.py