![diagramme_uml1](https://github.com/4lex42/Projet_Python/assets/147057159/8e3792bb-e68a-406c-bf3f-58c5df6c4068)

Ce diagramme de classe UML représente les classes ChessPiece, ChessBoard et ChessGame. Ces trois classes sont modélisés en des blocs distincts qui sont reliés par des flèches qui montrent leur relations et leur cardinalités.
Cette représentation permet de montrer le rôle de chaque classe dans le jeu de plateau.

Un bloc affiche le nom de la classe, ses attributs et ses méthodes.
Les symboles '+' et '-' devant les éléments représentent leur visibilité. Si il y a un '+', l'élément est public et qu'il est accessible depuis n'importe où.
Si il y a un '-' devant l'élément, c'est qu'il est privé et qu'il n'est accessible que depuis l'intérieur de la classe.

La classe ChessPiece contient les attributs qui sont communs à toutes les pièces du jeu, ce qui permet de réutiliser le code afin de créer des pièces pour plusieurs joueurs sur le plateau.
La relation entre ChessGame et ChessBoard est représentée avec une cardinalité de '1..*' du coté de ChessGame et '0..1' du coté de ChessBoard. Cela permet au jeu d'avoir plusieurs plateau et permet d'avoir des variantes de jeu.
La relation entre ChessPiece et ChessBoard est représentée avec une cardinalité de '0..1' du coté de ChessPiece et '1..*' du coté de ChessBoard. Cela signifie que ChessBoard peut contenir plusieurs ChessPiece mais que ChessPiece peut être sur aucun ou un seul ChessBoard.

La relation entre ChessBoard et ChessPiece est nommée 'possède' car la classe ChessBoard possède des instances de la classe ChessPiece, car les pièces d'échecs sont placées et déplacées sur le plateau.
La relation entre ChessBoard et ChessGame est nommée 'contient' car la classe ChessGame contient la classe ChessBoard pour représenter le plateau de jeu.