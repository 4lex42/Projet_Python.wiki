# Évaluation TLCA - Spécifications de méthodes et de classes

## Étudiants
- Alex Laroy
- Pierre-Louis Lefevre
- Yassa Wasiq

## Spécifications des méthodes

### ChessGame (Alex Laroy)
1. **Méthode : [`__init__`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_game.py#L13)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Initialise un objet ChessGame avec une fenêtre, un ChessBoard et définit le joueur actuel sur "A".
    - **RAISE :**
        - RuntimeError: Erreur lors de l'initialisation de Pygame.

2. **Méthode : [`draw_game`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_game.py#L22)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Dessine le jeu d'échecs sur la fenêtre, y compris le plateau, les pièces et la barre latérale.
    - **RAISE :**
        - RuntimeError: Erreur lors du dessin du jeu.

3. **Méthode : [`draw_sidebar`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_game.py#L42)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Dessine la barre latérale sur la fenêtre, affichant les noms des joueurs en fonction du tour actuel.
    - **RAISE :**
        - RuntimeError: Erreur lors du dessin de la barre latérale.

4. **Méthode : [`run`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_game.py#L66)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Exécute la boucle du jeu d'échecs, permettant aux joueurs de faire des mouvements soit avec la souris, soit avec l'interface CLI.
    - **RAISE :**
        - RuntimeError: Erreur lors de l'exécution de la boucle du jeu d'échecs.

### ChessPiece, Pawn, Rook, Knight, Bishop, King, Queen (Pierre-Louis Lefevre)
1. **Méthode : [`__init__`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_pieces.py#L6)**
    - **PRE :**
        - image est une pygame.Surface, position est un tuple de deux entiers, color est une chaîne de caractères.
    - **POST :**
        - Initialise un objet ChessPiece avec l'image, la position et la couleur fournies.
    - **RAISES :**
        - TypeError: Si l'image n'est pas une instance de pygame.Surface.
        - TypeError: Si la position n'est pas un tuple de deux entiers.
        - TypeError: Si la couleur n'est pas une chaîne de caractères.

2. **Méthode : [`click_inside_piece`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_pieces.py#L15)**
    - **PRE :**
        - x et y sont des entiers représentant des coordonnées sur la fenêtre.
    - **POST :**
        - Retourne True si les coordonnées fournies sont à l'intérieur des limites de la pièce, sinon False.
    - **RAISE :**
        - TypeError: Si x ou y ne sont pas des entiers.

3. **Méthode : [`move`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_pieces.py#L24)**
    - **PRE :**
        - new_position est un tuple de deux entiers représentant la position cible sur le plateau, board est un objet ChessBoard.
    - **POST :**
        - Déplace la pièce vers la nouvelle position si le mouvement est valide, met à jour le plateau en conséquence, et retourne True.
          Si le mouvement est invalide, retourne False.
    - **RAISES :**
        - TypeError: Si new_position n'est pas un tuple de deux entiers.
        - RuntimeError: Si une erreur survient lors de la mise à jour de la position.

Voir le [code source](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_pieces.py) pour les spécifications des sous-classes de ChessPiece

### ChessBoard (Yassa Wasiq)
1. **Méthode : [`__init__`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_board.py#L11)**
    - **PRE :**
        - window est une fenêtre pygame.
    - **POST :**
        - Initialise un objet ChessBoard avec une liste vide de pièces et la fenêtre fournie.
    - **RAISES :**
        - ValueError: Erreur si la fenêtre n'est pas une instance de pygame.Surface.
        - RuntimeError: Erreur lors de l'initialisation du plateau d'échecs.

2. **Méthode : [`create_pieces`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_board.py#L20)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Crée et place les pièces d'échecs sur le plateau, y compris les pions, les tours, les cavaliers, les fous, les rois et les reines.
    - **RAISE :**
        - RuntimeError: Erreur lors de la création et du placement des pièces d'échecs.

3. **Méthode : [`draw_board`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_board.py#L87)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Dessine le plateau d'échecs sur la fenêtre avec des cases de couleurs alternées.
    - **RAISE :**
        - RuntimeError: Erreur lors du dessin du plateau d'échecs.

4. **Méthode : [`draw_pieces`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_board.py#L97)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Dessine toutes les pièces d'échecs à leurs positions respectives sur la fenêtre.
    - **RAISE :**
        - RuntimeError: Erreur lors du dessin des pièces d'échecs.

5. **Méthode : [`shuffle_pieces`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_board.py#L110)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Mélange les positions de chaque pièce sur le plateau de manière aléatoire.
    - **RAISE :**
        - RuntimeError: Erreur lors du mélange des pièces sur le plateau.

6. **Méthode : [`transform_random_piece_in_queen`](https://github.com/4lex42/Projet_Python/blob/6e16d6bd3833c87186cbbe7b4573259e0977f169/chess_board.py#L122)**
    - **PRE :**
        - Aucun
    - **POST :**
        - Transforme une pièce sélectionnée au hasard sur le plateau en une Reine.
    - **RAISE :**
        - RuntimeError: Erreur lors de la transformation d'une pièce en Reine.


## Spécification informelle :
 
Le programme doit être structuré autour de trois classes principales : ChessGame, ChessPiece (et ses sous-classes telles que Pawn, Rook, etc.) et ChessBoard. Ces classes interagissent pour représenter le jeu d'échecs et gérer son déroulement.

Une classe ChessGame encapsule la logique globale du jeu. Lors de son initialisation, elle appelle ChessBoard et définit les joueurs. Une méthode start() lance le jeu, et end() le termine, affichant le résultat. Une méthode player_move() gère les mouvements des joueurs en appelant les méthodes de la classe appropriée.

La classe ChessPiece représente les pièces d'échecs. Son constructeur (init) initialise chaque pièce avec des caractéristiques spécifiées telles que son image, sa position et sa couleur. La méthode is_valid_move() vérifie la validité d'un mouvement, et execute_move() effectue le déplacement si le mouvement est valide.

Des sous-classes de ChessPiece, comme Pawn, Rook, etc., peuvent étendre ces méthodes pour gérer les règles spécifiques à chaque type de pièce.

La classe ChessBoard représente le plateau de jeu. Son constructeur (init) initialise le plateau et appelle une méthode pour placer les pièces dans leur position de départ. Des méthodes comme move(), win_condition(), et display_board() gèrent respectivement le mouvement des pièces, vérifient les conditions de victoire et affichent le plateau.

L'interaction entre ces classes crée une structure robuste pour le jeu Loufoque. La classe ChessGame orchestre le déroulement du jeu en utilisant les fonctionnalités fournies par ChessBoard et ChessPiece pour gérer les mouvements, les règles spécifiques des pièces et l'affichage du plateau.