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
| test_init_invalid_image                    | Fail   | TypeError: expected Surface, got str - invalid_image |
| test_init_invalid_position                 | Fail   | TypeError: int() argument must be a string, a bytes-like object or a number, not 'tuple' - (1, 'invalid') |
| test_init_invalid_color                    | Fail   | TypeError: expected str, bytes or os.PathLike object, not int - 123 |
| test_click_inside_piece_valid              | Pass   |                                                   |
| test_click_inside_piece_invalid_coordinates | Fail   | TypeError: unsupported operand type(s) for -: 'str' and 'int' - 'invalid' |
| test_move_valid                             | Pass   |                                                   |
| test_move_invalid_position                  | Fail   | AssertionError: False is not true                 |
| test_move_invalid_position_same_color       | Fail   | AssertionError: False is not true                 |
| test_move_invalid_position_opponent_piece   | Pass   |                                                   |


### 3. Classes de Tests Unitaires

Les classes de tests unitaires sont implémentées pour chaque méthode. Consultez le code source [ici](https://github.com/4lex42/Projet_Python/blob/master/test_chess_pieces.py).

### 4. Bilan des Tests

- Les tests ont-ils réussi du premier coup? Non
- Ont-ils aidé à identifier des failles dans le code? Oui
- Code coverage des tests sur les méthodes testées : 87%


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