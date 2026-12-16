🎮 TicTacToe – Java Mini Project

📌 Project Overview

TicTacToe is a console-based, two-player game developed using Java. It recreates the traditional Tic-Tac-Toe game, where two players compete by placing X and O alternately on a 3×3 game board.

The application follows a simple game flow, allowing players to select positions, validate their moves, and compete to achieve three consecutive marks horizontally, vertically, or diagonally.

The game automatically identifies winning combinations, prevents invalid or repeated moves, and declares the final result as either a Winner or a Draw.

🎯 Game Board

The game uses a 3×3 grid to represent the playing area.

       TIC-TAC-TOE

        |     |
     1  |  2  |  3
   -----+-----+-----
     4  |  5  |  6
   -----+-----+-----
     7  |  8  |  9
        |     |

   Player 1 : X
   Player 2 : O

Players select a position from 1 to 9 to place their respective symbols.

🏆 Winning Conditions

A player wins when they successfully place three identical symbols in any of these combinations:

- Horizontal – Three consecutive marks in a row.
- Vertical – Three consecutive marks in a column.
- Diagonal – Three consecutive marks diagonally.

If all nine positions are occupied without a winning combination, the game declares a draw.

✨ Key Features

1. Two-Player Gameplay: Supports two players taking alternate turns.
2. Interactive Game Board: Displays a 3×3 grid in the console.
3. Move Validation: Prevents players from selecting already occupied positions.
4. Winning Detection: Checks all possible horizontal, vertical, and diagonal combinations.
5. Draw Detection: Identifies when the board is completely filled without a winner.
6. Turn Management: Automatically switches between Player X and Player O.
7. Result Display: Announces the winner or declares a draw.

🛠️ Technologies Used

- Programming Language: Java
- Development Environment: Eclipse IDE
- Application Type: Console-Based Application
- Data Structure: Two-Dimensional Array

💻 Java Concepts Implemented

Concept| Application in Project
2D Arrays| Stores the 3×3 game board
Loops| Displays the board and controls game execution
Conditional Statements| Checks moves and winning conditions
Methods| Separates game operations into reusable functions
User Input| Accepts player positions
Boolean Logic| Determines whether a player has won
Switch/Turn Logic| Alternates between X and O

⚙️ Working Process

       START
         |
         ▼
   Initialize Board
         |
         ▼
   Display Game Board
         |
         ▼
   Player Selects Position
         |
         ▼
    Validate the Move
         |
    ┌────┴─────┐
    |          |
  Invalid    Valid
    |          |
    ▼          ▼
 Re-enter   Update Board
               |
               ▼
        Check Winning Condition
               |
          ┌────┴─────┐
          |          |
         Yes         No
          |          |
          ▼          ▼
      Declare     Check Draw
       Winner         |
                  ┌───┴────┐
                  |        |
                 Yes       No
                  |        |
                  ▼        ▼
                Draw   Switch Player
                           |
                           ▼
                      Next Turn

🚀 How to Run the Project

1. Install Java JDK on your computer.
2. Clone or download this repository.
3. Open the project in Eclipse IDE or another Java-supported IDE.
4. Locate the main Java file.
5. Compile and run the program.
6. Enter the board position whenever prompted.
7. Continue playing until a player wins or the game ends in a draw.

📚 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Java programming fundamentals.
- Implementing two-dimensional arrays.
- Developing game logic using conditional statements and loops.
- Creating reusable methods for different operations.
- Handling user input and validating moves.
- Applying logical thinking and problem-solving skills.

🔮 Future Enhancements

- Graphical User Interface (GUI).
- Single-player mode with computer opponent.
- Scoreboard to track multiple rounds.
- Option to restart the game.
- Improved game interface and user experience.

👩‍💻 Project Information

Project Name: TicTacToe – Mini Project
Category: Java Console-Based Game
Project Type: Mini Project
Developed Using: Java
Players: Two