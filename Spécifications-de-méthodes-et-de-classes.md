class GameRules:
    
    def move_validation(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode termine toujours avec succès (True) si aucune erreur ne se produit
        """
        pass

    def is_checkmate(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode renvoie toujours True ou False. Elle retourne True si l'échec et mat.
        """
        pass

    def event(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode termine toujours avec succès (True) si aucune erreur ne se produit
        """
        pass

class ChessBoard:
    
    def __init__(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: L'objet est correctement initialisé
        """
        self.grid = []

    def display_board(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode termine toujours avec succès (True) si aucune erreur ne se produit
        """
        pass

    def move_piece(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode termine toujours avec succès (True) si aucune erreur ne se produit
        """
        pass

    def is_valid_move(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode renvoie toujours True ou False. Elle retourne True si le déplacement est valide.
        """
        pass

    def is_check(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode renvoie toujours True ou False. Elle retourne True si l'échec.
        """
        pass


class ChessGame:
    
    def __init__(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: L'objet est correctement initialisé
        """
        self.board = ChessBoard()
        self.players = []

    def start(self):
        """
        PRE: self.board is not None and self.players is not None
        POST: La méthode termine toujours avec succès (True) si aucune erreur ne se produit
        """
        pass

    def game_over(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode renvoie toujours True ou False. Elle retourne True si le jeu est terminé.
        """
        pass

    def winner(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode renvoie toujours une valeur non nulle. Elle retourne le gagnant.
        """
        pass


class ChessPiece:
    
    def __init__(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: L'objet est correctement initialisé
        """
        self.color = ""
        self.type = ""

    def get_legal_moves_list(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode renvoie toujours une valeur non nulle. Elle retourne la liste des mouvements légaux.
        """
        pass


class Player:
    
    def __init__(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: L'objet est correctement initialisé
        """
        self.name = ""
        self.color = ""

    def make_move(self):
        """
        PRE: Aucune précondition spécifique pour cette méthode
        POST: La méthode termine toujours avec succès (True) si aucune erreur ne se produit
        """
        pass

![UMLCLASSDIAGRAM](https://github.com/4lex42/Projet_Python/assets/147057159/09240496-469d-4992-ab61-9e73e751fd38)
