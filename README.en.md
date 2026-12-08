# Hangman in Python

[Czech version](README.md)

I built a terminal-based version of the classic word-guessing game as part of the [Konečně Python course](https://dokazesprogramovat.cz). I mapped the game logic in a flowchart before writing the program. I then split the implementation into smaller functions for loading words, validating input, processing guesses, and displaying the game state.

## How to play

The program picks a random word from [`words.txt`](words.txt) and shows an underscore for each letter. Enter one letter at a time. A correct guess reveals the letter wherever it appears. An incorrect guess adds the letter to the missed guesses and advances the hangman drawing. Invalid input and repeated guesses do not count against you.

You win by revealing the whole word before you run out of guesses. If you lose, the game reveals the word and shows the number of correct and incorrect guesses. After either outcome, you can choose to play again.

## Running the game

1. Download or clone this repository.
2. Open a terminal in the folder containing [`main.py`](main.py), [`hangman_pictures.py`](hangman_pictures.py), and [`words.txt`](words.txt).
3. Run the game with Python 3.

   ```bash
   python main.py
   ```

The game uses the Python standard library. If the word list is missing or empty, it displays a message and exits.

## Inspiration

I used [Chapter 7 of *Invent Your Own Computer Games with Python*](https://inventwithpython.com/invent4thed/chapter7.html) as a reference for the game mechanics.
