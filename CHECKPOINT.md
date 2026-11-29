# Robot Duel – Checkpoint

## 1. Class diagram

Paste the block below into https://mermaid.live (or draw.io → Arrange → Insert → Mermaid) and export as PNG.

```mermaid
classDiagram
    class GameConstants {
        <<final>>
        +int MAX_HEALTH = 30$
        +int START_ENERGY = 5$
        +int MAX_ENERGY = 10$
        +int ATTACK_COST = 3$
        +int ATTACK_DAMAGE = 6$
        +int SHIELDED_DAMAGE = 2$
        +int SHIELD_COST = 2$
        +int REPAIR_COST = 3$
        +int REPAIR_AMOUNT = 5$
        +int RECHARGE_COST = 0$
        +int RECHARGE_AMOUNT = 3$
        +int MAX_ROUNDS = 20$
        +int MAX_TURNS = 40$
        +int LOW_HEALTH = 10$
        +int LOW_ENERGY = 3$
    }
    class Robot {
        -int health
        -int energy
        -boolean shieldActive
        +getHealth() int
        +getEnergy() int
        +isShieldActive() boolean
        +reset()
        +takeDamage(int)
        +repair(int)
        +spendEnergy(int)
        +recharge(int)
        +activateShield()
        +expireShield()
        +attackDamageTaken() int
        +isDefeated() boolean
    }
    class Move {
        <<abstract>>
        -String name
        -int energyCost
        +getName() String
        +getEnergyCost() int
        +isAvailable(Robot) boolean
        +applyEffect(Robot self, Robot opponent)*
    }
    class AttackMove {
        +applyEffect(Robot self, Robot opponent)
    }
    class ShieldMove {
        +applyEffect(Robot self, Robot opponent)
    }
    class RepairMove {
        +isAvailable(Robot) boolean
        +applyEffect(Robot self, Robot opponent)
    }
    class RechargeMove {
        +isAvailable(Robot) boolean
        +applyEffect(Robot self, Robot opponent)
    }
    class Player {
        -String name
        -Robot robot
        -Move lastMove
        +getName() String
        +getRobot() Robot
        +getLastMove() Move
        +setLastMove(Move)
        +reset()
    }
    class ComputerPlayer {
        +chooseMove(Robot opponent, List~Move~ available) Move
    }
    class RandomPicker {
        <<final>>
        +pick(List~T~) T$
    }
    class Game {
        +Move ATTACK$
        +Move SHIELD$
        +Move REPAIR$
        +Move RECHARGE$
        +List~Move~ MOVES$
        -Player human
        -ComputerPlayer computer
        -Player current
        -int turnsPlayed
        -boolean started
        -boolean over
        -String result
        -List~String~ history
        +newGame(String name)
        +playMove(Player, Move)
        +playComputerTurn()
        +getAvailableMoves(Player) List~Move~
        +getRound() int
        +isComputerTurn() boolean
        +isOver() boolean
        +getResult() String
    }
    class GameException
    class GameWindow {
        <<GUI - final submission>>
    }

    Move <|-- AttackMove
    Move <|-- ShieldMove
    Move <|-- RepairMove
    Move <|-- RechargeMove
    Player <|-- ComputerPlayer
    Exception <|-- GameException
    Player *-- "1" Robot
    Player --> "0..1" Move : lastMove
    Game *-- "2" Player
    Game o-- "4" Move
    Move ..> Robot
    Game ..> RandomPicker
    ComputerPlayer ..> RandomPicker
    ComputerPlayer ..> Game : uses move constants
    Game ..> GameException : throws
    GameWindow --> "1" Game
    GameWindow ..> GameException : catches
```

## 2. How the application is divided (one page)

The program is split into **rules** (model) and **window** (view). The window never changes values itself — it only calls `Game` methods and reads the robots' real values to display them.

| Part | Classes | Responsibility |
|---|---|---|
| Constants | `GameConstants` | Every fixed number (30 health, costs, 20 rounds…) is defined once. |
| Robot | `Robot` | Owns health, energy and shield. Every change goes through its methods, which clamp values to their limits (health 0–30, energy 0–10). |
| Moves | `Move` (abstract) + `AttackMove`, `ShieldMove`, `RepairMove`, `RechargeMove` | `Move` holds the shared name, energy cost and default availability check. Each subclass overrides `applyEffect` (polymorphism) and, where needed, `isAvailable`. A new move is just a new subclass added to `Game.MOVES`. |
| Players | `Player`, `ComputerPlayer` | A player has a name, a robot and its latest move. `ComputerPlayer` inherits from `Player` and adds the four decision rules. |
| Randomness | `RandomPicker` | One generic `pick(List<T>)` method used both for the starting player and the computer's random move. |
| Game rules | `Game`, `GameException` | Starts/resets a game, validates every move, applies cost → effect → expire opponent's shield, records history, switches turns, and decides win/draw. Any invalid move throws `GameException` *before* anything changes. |
| Window | `GameWindow` (final submission) | Name field, buttons, labels and message area. Catches `GameException` and shows its message. |

Both the human and the computer go through the same `Game.playMove(player, move)`, so the rules are written once.

## 3. Work split (5 people)

| Person | Checkpoint (core code) | Final submission (13 Dec) |
|---|---|---|
| 1 | `GameConstants`, `Robot`, `GameException` | `GameWindow` event handling: New Game, Exit, move-button listeners, catching `GameException` and showing its message |
| 2 | `Move`, `AttackMove`, `ShieldMove`, `RepairMove`, `RechargeMove` | Class diagram export (PNG) + this one-page explanation, kept up to date |
| 3 | `Player`, `ComputerPlayer`, `RandomPicker` | Making the computer play automatically after the human's move and when it starts first |
| 4 | `Game` (turns, rounds, shield expiry, winner) + `CoreTest` | Final testing of all rules against the brief + team contribution record |
| 5 | — (starts GUI early) | `GameWindow` layout and display: name field, labels for both robots, round/turn/result, move buttons with costs, latest moves, message area, enabling/disabling buttons |

Reviewing: each person reviews the next person's code (1→2, 2→3, 3→4, 4→5, 5→1) and fills "Reviewed by" in the contribution record.

**Deadlines:** Checkpoint in the lab sessions the week after the autumn break (diagram + this page + core classes). Final: source code + Contribution and Originality Forms before 11:59 pm on 13 Dec.
