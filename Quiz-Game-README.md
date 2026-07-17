# 🎮 Quiz Game with Levels

A console-based multiple-choice quiz game built in **C++**, featuring 5 difficulty levels with a timer and score tracking.

## 📖 About

This project simulates an interactive quiz where players answer multiple-choice questions across increasing difficulty levels. It was built to apply core C++ concepts — functions, loops, arrays, and conditional logic — in a real, playable application.

## ✨ Features

- 5 levels, 7 questions per level (35 total questions)
- 20-second timer per question
- Must score 5/7 to advance to the next level
- Live score display after every question
- Final result summary based on levels cleared

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | C++ |
| Compiler | Dev C++ / any C++ compiler |
| Concepts Used | Functions, Loops, Arrays, Structs, Conditional & Switch Statements |

## 🚀 How to Run

```bash
g++ quiz_game.cpp -o quiz_game
./quiz_game
```

(On Windows: `g++ quiz_game.cpp -o quiz_game.exe && quiz_game.exe`)

## 🎯 How It Works

1. Player starts at Level 1 and is shown 7 questions with 4 options each.
2. Each question has a 20-second time limit — no answer within that window counts as 0 marks.
3. Scoring 5 or more out of 7 passes the level and unlocks the next one.
4. The game ends early if it becomes mathematically impossible to pass the current level.
5. After finishing (or failing), the game shows how many of the 5 levels were cleared.

## 🖥️ Sample Output

```
====================================
    WELCOME TO THE QUIZ GAME
====================================
5 levels | 7 questions each
Pass 5/7 to advance
20 second limit per question
Press ENTER to start...

============================
        LEVEL 1
============================
Q1: Capital of France?
   a) Berlin
   b) Madrid
   c) Paris
   d) Rome
Your answer: c
   CORRECT!
   Score: 1/1
```

## ⚠️ Limitations

- Fixed question set (doesn't change between playthroughs)
- Console-only interface, no GUI
- Scores/progress aren't saved between sessions
- Single-player only

## 🔮 Future Improvements

- Save high scores using file handling
- Randomize question order each run
- Add more question categories (Math, Science, GK)
- Build a GUI version
- Add a multiplayer mode
- Add sound effects for correct/wrong answers

## 👥 Contributors

- Fakhir Ahmed (ldr)
- Ahmed Muhammad Khan
- Maham Naseer

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
