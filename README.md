# Chinese Blackjack (Banluck) Game ♠️

## Description
This is a console implementation of Chinese Blackjack, also known as Banluck. One human player competes against bot players and a dealer in a text-based card game focused on getting as close to 21 as possible without busting.

The player can choose to play as the dealer or as a normal player, place bets, and progress through rounds entirely in a Windows terminal.

## Features
- Start menu with options to begin a game, read the rules, or exit.
- Betting and cash tracking across multiple rounds.
- Lucky hand detection for Blackjack, double Ace, Dragon, and Triple 7.
- Hit, stand, and dealer challenge flow for each round.
- Console card rendering and colorized terminal output.
- Game-end handling for quitting, bankruptcy, or a bankrupt dealer.

## Tech Stack
- Java
- Console / terminal application
- Windows batch scripts (`compile.bat`, `run.bat`)
- Standard Java collections and I/O

## UML - Class diagram
https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&page-id=JNRQ3Mruw2Z1RfvKf6q3#G1z208zJpMzq8ww5uSWisVAwfuPigA1K7M

## Rules and Game Flow
Rules:

The goal is to get as close to 21 as possible without going over. Players can also win with lucky hands: Blackjack (Ace plus a King, Queen, or Jack), double Ace, Dragon (5 cards with a total below 21), or Triple 7 (three 7s).

Game Flow:
1. Start menu: (a) start game, (b) read rules, or (c) exit.
2. Enter a player name and choose a role.
3. Set an initial cash amount and place a bet each round.
4. Receive 2 cards, then hit or stand when prompted.
5. Dealer resolves the round by challenging players after all turns finish.
6. The game ends when the player quits, the player goes bankrupt, or the dealer goes bankrupt.

## How to run
1. Open a terminal in the `cs102_project` folder.
2. Run `compile.bat` to compile the Java sources into the `classes` folder.
3. Run `run.bat` to launch the game.
4. Follow the on-screen menu prompts to start playing.

## Project Structure
- `src/blackjack/Blackjack.java` is the entry point.
- `src/blackjack/items` contains cards, decks, and hand logic.
- `src/blackjack/menus` contains the main menu and round display helpers.
- `src/blackjack/players` contains player, dealer, and bot behavior.
- `src/blackjack/processes` contains the game and round flow.

## Notes
- This project is designed for Windows because the included build scripts are batch files.
- The game is text-based, so all interaction happens in the console.

---

## Screenshots

![Start Game](ui-ss/start-game.png)

![Human Turn](ui-ss/human-turn.png)

![Bots Thoughts](ui-ss/bots-thots.png)

![Round End](ui-ss/round-end.png)

![Game Result](ui-ss/game-result.png)

