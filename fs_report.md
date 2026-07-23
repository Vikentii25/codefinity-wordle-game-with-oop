-e This file is a merged representation of the entire codebase, combined into a single document

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block or partial content for large files

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

# Directory Structure
````
./
main.py
````
-e 
# Files
-e 
## File: main.py
````
import random

GREEN = "\033[92m"
GRAY = "\033[90m"
YELLOW = "\033[93m"
RESET = "\033[0m"


class WordProvider:
    def __init__(self):
        self.words = [
            "apple", "grape", "mango", "peach", "berry",
            "lemon", "melon", "chili", "olive", "cocoa"
        ]

    def get_word(self):
        return random.choice(self.words).lower()


class GuessValidator:
    def is_valid(self, guess, secret):
        guess = guess.strip()

        if len(guess) != len(secret):
            print(f"Invalid guess length, expected {len(secret)} letters.")
            return False

        if not guess.isalpha():
            print("Guess must contain only letters.")
            return False

        return True

    def validate(self, guess, secret):
        guess = guess.lower()
        secret = secret.lower()

        feedback = [f"{GRAY}{letter}{RESET}" for letter in guess]
        remaining_letters = list(secret)

        self._check_correct_positions(guess, remaining_letters, feedback)
        self._check_wrong_positions(guess, remaining_letters, feedback)

        return feedback

    def _check_correct_positions(self, guess, remaining_letters, feedback):
        for i in range(len(guess)):
            if guess[i] == remaining_letters[i]:
                feedback[i] = f"{GREEN}{guess[i]}{RESET}"
                remaining_letters[i] = None

    def _check_wrong_positions(self, guess, remaining_letters, feedback):
        for i in range(len(guess)):
            if feedback[i].startswith(GREEN):
                continue

            if guess[i] in remaining_letters:
                feedback[i] = f"{YELLOW}{guess[i]}{RESET}"
                remaining_letters[remaining_letters.index(guess[i])] = None


class WordleGame:
    MAX_ATTEMPTS = 6

    def __init__(self):
        self.provider = WordProvider()
        self.validator = GuessValidator()
        self.secret = None

    def play_round(self):
        self.secret = self.provider.get_word()
        attempts = 0

        while attempts < self.MAX_ATTEMPTS:
            guess = input("Enter your guess: ").lower()

            if not self.validator.is_valid(guess, self.secret):
                continue

            attempts += 1

            feedback = self.validator.validate(guess, self.secret)
            print("".join(feedback))

            if guess.strip().lower() == self.secret:
                print("You guessed the word!")
                return

            print("Attempts remaining:", self.MAX_ATTEMPTS - attempts)

        print("Out of attempts.")
        print("The word was:", self.secret)


if __name__ == "__main__":
    game = WordleGame()
    game.play_round()````
