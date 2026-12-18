# 🎮 Rock–Paper–Scissors Game Using Python (OOP)

## 📌 Project Information
- **Project Name:** Rock–Paper–Scissors Game
- **Programming Language:** Python
- **Difficulty Level:** Beginner
- **Project Type:** Mini Project
- **Concept:** Object-Oriented Programming (OOP)

## 🎯 1. Project Objective

The objective of this project is to develop a Rock–Paper–Scissors game using Object-Oriented Programming (OOP) in Python.

In this game, a human player competes against the computer. The human player selects Rock, Paper, or Scissors, while the computer randomly selects its choice.

This project helps students understand:
- Classes and Objects
- Methods and Constructors
- Encapsulation
- Inheritance
- Game Logic
- Code Reusability

## 🎮 2. Game Description

Rock–Paper–Scissors is a simple two-player game.

Players can choose:
- 🪨 Rock
- 📄 Paper
- ✂️ Scissors

### Game Rules

| Choice | Beats |
|---|---|
| Rock 🪨 | Scissors |
| Paper 📄 | Rock |
| Scissors ✂️ | Paper |

If both players select the same choice, the result is a Draw.

## 🧩 3. OOP Concepts Used

This project demonstrates the following concepts:

- **Classes:** Define the structure of players and the game.
- **Objects:** Create human and computer player instances.
- **Methods:** Perform player and game operations.
- **Encapsulation:** Organize data and related methods.
- **Inheritance:** Reuse the Player class in HumanPlayer and ComputerPlayer.

## 🏗️ 4. Class Structure

The project consists of four classes:

### 1. Player
- Base class.
- Stores player name and choice.
- Contains the `make_choice()` method.

### 2. HumanPlayer
- Inherits from Player.
- Takes input from the user.
- Validates the entered choice.

### 3. ComputerPlayer
- Inherits from Player.
- Generates a random choice using the `random` module.

### 4. Game
- Manages the game.
- Controls both players.
- Determines the winner.
- Manages multiple rounds.

## 📂 5. Project Structure

```text
Rock-Paper-Scissors/
│
├── main.py
├── README.md
└── requirements.txt
```

## ⚙️ 6. Features

- Human vs Computer gameplay.
- Random computer selection.
- Input validation.
- Automatic winner determination.
- Draw detection.
- Multiple rounds.
- Simple and beginner-friendly implementation.

## ▶️ 7. How to Run the Project

**Step 1:** Install Python 3.

**Step 2:** Download or clone the project.

**Step 3:** Open the project folder in VS Code or any Python IDE.

**Step 4:** Run the following command:

```bash
python main.py
```

## 💻 8. Sample Output

```text
Welcome to Rock Paper Scissors!

Enter your name: Alice

Enter your choice (Rock, Paper, Scissors): Rock

Alice chooses Rock
Computer chooses Scissors

Alice wins!

Play again? (yes/no): no

Thanks for playing!
```

## 🔄 9. Program Flow

```text
       Start Program
             |
       Create Game Object
             |
      Create Human Player
             |
     Create Computer Player
             |
         Start Round
             |
      Human Selects Choice
             |
    Computer Selects Choice
             |
       Compare Choices
             |
       Determine Winner
             |
       Display Result
             |
       Play Again?
          /     \
        Yes      No
         |        |
     New Round   Exit
```

## 🚀 10. Future Enhancements

The following features can be added in future versions:

- Score tracking system.
- Best of Three game mode.
- Multiple player support.
- Graphical User Interface (GUI).
- Player statistics.
- Game history.

## 📚 11. Learning Outcomes

After completing this project, students will understand:

- How to create classes and objects in Python.
- How inheritance works.
- How to use constructors and methods.
- How to implement encapsulation.
- How to generate random values.
- How to implement conditional game logic.
- How to organize a Python project using OOP.

## 👨‍💻 12. Conclusion

The Rock–Paper–Scissors game is a beginner-friendly Python project that demonstrates the practical implementation of Object-Oriented Programming.

It provides a simple way to understand classes, objects, inheritance, encapsulation, and methods while developing an interactive game.

---

**⭐ Developed using Python and Object-Oriented Programming (OOP).**
```

Save the file as **`README.md`** in your project folder.
