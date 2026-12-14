# Dungeons & Dragons: A Turn-Based Dungeon Crawler in Java

A single-player, multi-level dungeon crawler that runs in the terminal. You pick a hero, fight your way through every enemy on the level, level up along the way and move on to the next dungeon. Clear all levels to win; die and the game is over.

Built by a team of two for the Principles of Object-Oriented Programming course at Ben-Gurion University (Spring 2026).

```
#################################################
#....s...###..........................#.........#
#........#B#....##..........##........#.........#
#........#......##..........##........#.........#
#........#............................#.........#
#........#......##s........k##........#.........#
#........#s.................##.......k#.........#
#@...........................Q.................q#
#........#s.................##.......k#.........#
#........#......##s........k##........#.........#
#################################################

Arya Stark    Health: 150/150    Attack: 40    Defence: 2    Level: 1    Experience: 0/50    Energy: 100/100
Enter your move (w, a, s, d, e, q):
```

## Features

- **7 heroes in 4 classes**, each with its own special ability and resource:

  | Class   | Special ability                                          | Resource |
  | ------- | -------------------------------------------------------- | -------- |
  | Warrior | Avenger's Shield: hits a nearby enemy and heals the warrior | Cooldown |
  | Mage    | Blizzard: hits random enemies in range, several times    | Mana     |
  | Rogue   | Fan of Knives: hits every enemy next to the rogue        | Energy   |
  | Hunter  | Shoot: hits the closest enemy in range                   | Arrows   |

- **13 enemy types** in three kinds: monsters that chase you once you enter their vision range, traps that keep appearing and disappearing, and bosses that also shoot at you.
- **Combat and progression:** every fight is an attack roll against a defense roll. Kills give experience, and each new level raises your health, attack, defense and class stats.
- **Levels from text files:** maps are read from `level1.txt`, `level2.txt` and so on, so adding a new level needs no code changes.

## Controls

| Key | Action               |
| --- | -------------------- |
| `w` | Move up              |
| `s` | Move down            |
| `a` | Move left            |
| `d` | Move right           |
| `e` | Cast special ability |
| `q` | Wait a turn          |

## Running the game

Requires a Java JDK. From the project root:

```bash
javac -d out $(find src -name "*.java" -not -path "*/tests/*")
java -cp out main.Main src/levels_dir
```

The argument is the folder that holds the level files. The unit tests use JUnit 5 and live under `src/tests`; the easiest way to run them is from IntelliJ IDEA.

## Design

- **Two-level Visitor pattern for movement.** When a unit tries to step somewhere, the target cell decides first (a wall blocks it, a floor passes the decision on), then whatever stands on that floor decides (empty means move, a player and an enemy meeting means combat). No `instanceof` checks or casts are needed.
- **Game logic never touches the console.** It talks to the UI only through the `MessageCallback` and `InputCallback` interfaces, so the CLI could be replaced without changing the game.
- **One job per class.** `GameController` runs the turn loop, `Level` loads and holds the board, and `DefaultCombat` resolves every combat roll.
- **171 JUnit 5 tests** cover the units, combat, the board and level loading.

## Project structure

```
src/
├── main/            Entry point and level loading
├── Game/            Board, cells, positions, levels and the game loop
├── Units/           Player classes and enemies
├── combat/          Combat system
├── businessLayer/   CLI and the callback interfaces
├── levels_dir/      Level files
└── tests/           JUnit 5 tests
```

## Authors

Developed as a pair, with feature branches and pull requests.

- **Itay Aharony**: the game loop and turn order, loading and parsing levels, the combat system, the Warrior, Mage and Rogue classes with their abilities, and the CLI.
- **Ilan Hacohen**: the enemies (monsters, traps and bosses), the Hunter class, the board model and most of the unit tests.
