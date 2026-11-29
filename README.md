# The Last Train - Programming Fundamentals Project (Procedural / No Structs)

CS-1002: Programming Fundamentals (AI & DS)

## Architecture Overview
This project strictly follows primitive procedural programming concepts:
- **No Structs / No OOP**: All variables, game statuses, inventory, and building rooms are stored in primitive types (`int`, `char`, `bool`) and multi-dimensional parallel arrays.
- `include/`: Modular C++ header definitions (`config.h`, `state.h`, `level.h`, `simulator.h`, `physics.h`, `switches.h`, `logger.h`, `util.h`, `viewer_iface.h`).
- `src/core/`: Modular implementation files.
- `data/`: Building map (`building.txt`) and configuration (`initial-state.txt`).
- `out/`: Runtime save states (`savegame.txt`) and session summary reports (`game_summary.txt`).
- `docs/`: Blueprint diagrams (`Project_Diagram.jpg`) and documentation.

## Build Instructions (g++ C++17)
```bash
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
./last_train
```

Project Partners
Muhammad Muaz 26I-0041
Abdullah Faisal 26I-0045

A text-based procedural simulation where the player navigates a hazardous 5-floor railway facility, solves puzzles, collects essential keys, rescues passengers, and starts the locomotive before time or energy runs out.

Write HELP in commands to get a list of commands to easily play

##Determinism verification
# Run 1
./last_train < data/test-run.txt > /tmp/run1.txt
cp out/game_summary.txt /tmp/summary1.txt

# Run 2
./last_train < data/test-run.txt > /tmp/run2.txt

# Verify identical output
diff /tmp/run1.txt /tmp/run2.txt && echo "Console output: Identical"
diff /tmp/summary1.txt out/game_summary.txt && echo "Summary report: Identical"

