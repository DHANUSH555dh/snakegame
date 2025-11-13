# 🐍 Snake Game

A classic Snake game implemented in Java using Swing for graphics and GUI.

## 📖 Description

This is a simple yet fun implementation of the classic Snake game. Control the snake to eat apples, grow longer, and try to achieve the highest score without hitting the walls or your own tail!

## ✨ Features

- **Classic Gameplay**: Navigate the snake using arrow keys
- **Score Tracking**: Keep track of how many apples you've eaten
- **Collision Detection**: Game ends when hitting walls or the snake's own body
- **Dynamic Growth**: Snake grows longer with each apple eaten
- **Visual Grid**: Easy-to-see grid for better navigation
- **Game Over Screen**: Displays your final score

## 🎮 How to Play

1. Use the **arrow keys** to control the snake's direction:
   - ⬆️ Up Arrow: Move up
   - ⬇️ Down Arrow: Move down
   - ⬅️ Left Arrow: Move left
   - ➡️ Right Arrow: Move right

2. Eat the red apples to grow longer and increase your score

3. Avoid hitting:
   - The walls (edges of the game area)
   - Your own body

## 🚀 How to Run

### Prerequisites
- Java Development Kit (JDK) 8 or higher

### Compilation and Execution

1. Clone this repository:
```bash
git clone https://github.com/yourusername/snakegame.git
cd snakegame
```

2. Compile the Java files:
```bash
javac SnakeGame.java GamePanel.java
```

3. Run the game:
```bash
java SnakeGame
```

## 📁 Project Structure

```
snakegame/
├── SnakeGame.java    # Main class that creates the game window
├── GamePanel.java    # Game panel with all game logic and rendering
├── .gitignore        # Git ignore file
└── README.md         # This file
```

## 🎯 Game Configuration

You can modify these constants in `GamePanel.java` to customize the game:

- `SCREEN_WIDTH` / `SCREEN_HEIGHT`: Game window dimensions (default: 600x600)
- `UNIT_SIZE`: Size of each grid unit (default: 25)
- `DELAY`: Game speed in milliseconds (default: 100 - lower is faster)

## 🛠️ Technologies Used

- **Java SE**: Core programming language
- **Swing**: GUI framework for graphics and user interface
- **AWT**: Abstract Window Toolkit for event handling

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this project and submit pull requests with improvements!

## 👨‍💻 Author

Created as a fun Java project to demonstrate:
- Object-oriented programming
- GUI development with Swing
- Game loop implementation
- Event handling in Java

---

Enjoy playing! 🎮🐍
