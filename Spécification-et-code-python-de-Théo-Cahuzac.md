### Méthode : "add_to_inventory"
### Signatures associés : "def add_to_inventory(self, item):"
### Spécifications : 
        """
        
        PRE : item est une string représentant un objet physique.
        Post : l'item est dans l'inventaire après l'ajout.

        """
### Méthode : "remove_from_inventory"
### Signatures associés : "def remove_from_inventory(self, item):"
### Spécifications :
        """
        
        PRE : L'item que le joueur veut retirer.
        POST: Renvoie que l'item n'est plus dans l'inventaire.
        RAISE : renvoie une erreur si item n'est pas dans l'inventaire 
        """


### Méthode : "def get_inventory(self):"
### Signatures associés :"get_inventory"
### Spécifications :
        """
        Montre l'inventaire à l'écran sous forme de liste avec puce.

        PRE : l'inventaire initialisé.
        POST: retourne l'inventaire sous forme de liste avec puce.
        RAISE : renvoie "inventaire vide" si l'inventaire est vide
        """


### Méthode : "def equip(self):"
### Signatures associés : "equip"
### Spécifications :
        """
        PRE: L'objet que le joueur veux équiper.
        POST: L'objet est marqué comme équipé.
        Raise: renvoie une erreur si l'objet est déjà équipé ou si il n'y a aucun objet dans l'inventaire.

        """


### Méthode : "def unequip(self):"
### Signatures associés : "unequip"
### Spécifications : 
        """
        PRE: L'objet équipé.
        POST:L'objet n'est plus marqué comme équipé.
        RAISE: RunTimeError si l'objet n'est pas équipé.

        """


###Fichier de code : 

Pour les 3 premiers : https://github.com/TheReturnedABought/ProjetDev2_Maxime_Ludo/blob/main/classes/Player.py
Pour les 2 derniers : https://github.com/TheReturnedABought/ProjetDev2_Maxime_Ludo/blob/main/classes/Item.py