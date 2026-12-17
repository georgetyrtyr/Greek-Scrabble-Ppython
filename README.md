
Greek Scrabble Game

This module implements a terminal-based Scrabble game in Greek using Python and 
object-oriented programming. Each class and method handles a different part of the game,
including drawing tiles, playing words, calculating scores, and managing the overall game state.

Classes

• SakClass: Manages the bag of letter tiles.

• Player: Base class representing a player.

• Human: Inherits from Player and represents a human player.

• Computer: Inherits from Player and represents a computer opponent.

• Game: Manages the overall flow and interactions of the game.

Features

• Tile drawing, letter swapping, and score tracking

• Word validation against a UTF-8 Greek dictionary (greek7.txt) loaded into a set

• Computer opponent that evaluates letter permutations with itertools.permutations 
  to play the highest-scoring valid word
