### Méthode : "add_to_inventory"
### Signatures associés : "def add_to_inventory(self, item):"
### Spécifications : 
        """
        Ajoute un objet désigné à l'inventaire du personnage.
        
        PRE : item est une string représentant un objet physique.
        Post : l'item doit être dans l'inventaire après l'ajout.

        """
### Méthode : "remove_from_inventory"
### Signatures associés : "def remove_from_inventory(self, item):"
### Spécifications :
        """
        Enlève un item désigné à l'inventaire du personnage.
        
        PRE : item doit être dans l'inventaire, inventaire.
        POST: item doit avoir disparu de l'inventaire.
        """


### Méthode : "def get_inventory(self):"
### Signatures associés :"get_inventory"
### Spécifications :
        """
        Montre l'inventaire à l'écran.
        
        PRE : l'inventaire doit être initialiser et capable de recevoir des items.
        POST: retourne l'inventaire sous forme de liste avec puce.
        """


### Méthode : "def deal_attack(self, target):"
### Signatures associés : "deal_attack"
### Spécifications :
        """
        PRE : target est une instance de Character et est en "vie" 
        POST : la santé de la cible est diminuée du montant de damage 
        """


### Méthode : "def is_alive(self):"
### Signatures associés : "is_alive"
### Spécifications : 
        """
        PRE : doit avoir des point de vie assigné dans __init__
        POST : renvoie true si personnage "mort", sinon false
        """


###Fichier de code : 
