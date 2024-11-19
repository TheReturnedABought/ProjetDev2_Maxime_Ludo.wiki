### Méthode : "add_to_inventory"
### Signatures associés : "def add_to_inventory(self, item):"
### Spécifications : 
        """
        
        PRE : item est une string représentant un objet physique.
        Post : l'item doit être dans l'inventaire après l'ajout.

        """
### Méthode : "remove_from_inventory"
### Signatures associés : "def remove_from_inventory(self, item):"
### Spécifications :
        """
        
        PRE : item doit être dans l'inventaire, inventaire.
        POST: item doit avoir disparu de l'inventaire.
        RAISE : renvoie une erreur si item n'est pas dans l'inventaire 
        """


### Méthode : "def get_inventory(self):"
### Signatures associés :"get_inventory"
### Spécifications :
        """
        Montre l'inventaire à l'écran sous forme de liste avec puce.

        PRE : l'inventaire doit être initialiser et capable de recevoir des items.
        POST: retourne l'inventaire sous forme de liste avec puce.
        """


### Méthode : "def equip(self):"
### Signatures associés : "equip"
### Spécifications :
        """
        PRE: L'objet doit être dans l'inventaire.
        POST: L'objet est marqué comme équipé.
        Raise: renvoie une erreur si l'objet est déjà équipé.

        """


### Méthode : "def unequip(self):"
### Signatures associés : "unequip"
### Spécifications : 
        """
        PRE: L'objet doit être équipé.
        POST:L'objet n'est plus marqué comme équipé.
        RAISE: RunTimeError si l'objet n'est pas équipé.

        """


###Fichier de code : 

Pour les 3 premiers : https://github.com/TheReturnedABought/ProjetDev2_Maxime_Ludo/blob/main/classes/Player.py
Pour les 2 derniers : https://github.com/TheReturnedABought/ProjetDev2_Maxime_Ludo/blob/main/classes/Item.py