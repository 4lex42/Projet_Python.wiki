# Wiki de Tests Unitaires - Projet Jeu Loufoque

## Étudiant : Alex Laroy

### 1. Classe Implémentée : ChessGame

Vous pouvez trouver le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/chess_game.py).

### 2. Tableau des Tests

| Nom du Test                     | Statut | Résultat / Exception                              |
|---------------------------------|--------|---------------------------------------------------|
| test_game_initialization        | Pass   |                                                   |
| test_draw_game                  | Pass   |                                                   |
| test_switch_player_turn         | Pass   |                                                   |
| test_draw_game                  | Pass   |                                                   |
| test_run_with_mouse_input       | Pass   |                                                   |


### 3. Classes de Tests Unitaires

Les classes de tests unitaires sont implémentées pour chaque méthode. Consultez le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/test_chess_game.py).

### 4. Bilan des Tests

- Les tests ont-ils réussi du premier coup? Non
- Ont-ils aidé à identifier des failles dans le code? Oui
- Code coverage des tests sur les méthodes testées : 100%


## Étudiant : Pierre-Louis Lefevre

### 1. Classe Implémentée : ChessPiece

Vous pouvez trouver le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/chess_pieces.py).

### 2. Tableau des Tests

| Nom du Test                                | Statut | Résultat / Exception                              |
|--------------------------------------------|--------|---------------------------------------------------|
| test_init_valid                            | Pass   |                                                   |
| test_init_invalid_image                    | Pass   |                                                   |
| test_init_invalid_position                 | Pass   |                                                   |
| test_init_invalid_color                    | Pass   |                                                   |
| test_click_inside_piece_valid              | Fail   | AssertionError: False is not true                 |
| test_click_inside_piece_invalid_coordinates | Pass   |                                                   |
| test_move_valid                             | Pass   |                                                   |
| test_move_invalid_position                  | Fail   | AssertionError: False is not true                 |
| test_move_invalid_position_same_color       | Pass   |                                                   |
| test_move_invalid_position_opponent_piece   | Pass   |                                                   |


### 3. Classes de Tests Unitaires

Les classes de tests unitaires sont implémentées pour chaque méthode. Consultez le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/test_chess_pieces.py).

### 4. Bilan des Tests

- Les tests ont-ils réussi du premier coup? Non
- Ont-ils aidé à identifier des failles dans le code? Oui
- Code coverage des tests sur les méthodes testées : 98%


## Étudiant : Yassa Wasiq

### 1. Classe Implémentée : ChessBoard

Vous pouvez trouver le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/chess_board.py).

### 2. Tableau des Tests
| Nom du Test                          | Statut | Résultat / Exception                                           |
|--------------------------------------|--------|----------------------------------------------------------------|
| test_add_piece                       | Pass   |                                                                |
| test_remove_piece                    | Pass   |                                                                |
| test_shuffle_pieces                  | Pass   | Shuffled positions are different from initial positions        |
| test_transform_random_piece_in_queen | Pass   | Number of pieces remains the same; Transformed piece is a Queen |


### 3. Classes de Tests Unitaires

Les classes de tests unitaires sont implémentées pour chaque méthode. Consultez le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/test_chess_board.py).

### 4. Bilan des Tests

- Les tests ont-ils réussi du premier coup? Non
- Ont-ils aidé à identifier des failles dans le code? Oui
- Code coverage des tests sur les méthodes testées : 97%