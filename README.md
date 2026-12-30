# 🧭 Life Manager System

A console-based **Java** application that organizes your goals, utility bills and daily activities in one place, then analyzes them together to give **smart suggestions**.

## ✨ Features
- **Goals**: add goals by category (Financial / Health) and track whether they're achieved
- **Utility bills**: record usage against a limit (e.g. Electricity, Water)
- **Activities**: log Habits and Community Events
- **Dashboard**: view everything you've added in one organized report
- **Smart suggestions**:
  - Warns when an unachieved *Financial* goal is hurt by a bill over its limit
  - Suggests combining an unachieved *Health* goal with an *Environment* community event
- **Input validation** with custom exceptions and a clean menu loop

## 🧱 OOP Concepts Demonstrated
| Concept | Where |
|---|---|
| Abstraction | `Activity` abstract class |
| Interface | `IDisplayable` implemented by `Goal`, `UtilityBill`, `Activity` |
| Inheritance | `Habit` and `CommunityEvent` extend `Activity` |
| Polymorphism | `Activity[]` holds both types; `getDisplayDetails()` is overridden |
| Encapsulation | Private fields with accessors/mutators |
| Custom exceptions | `InvalidAmountException`, `MenuOptionException`, `EmptyListException` |

## 🗂️ Project Structure
```
Life-Manager-System/
├── Main.java                    # Menu and user input handling
├── LifeManagerSystem.java       # Core logic and suggestion engine
├── IDisplayable.java
├── Activity.java
├── Habit.java
├── CommunityEvent.java
├── Goal.java
├── UtilityBill.java
├── InvalidAmountException.java
├── MenuOptionException.java
└── EmptyListException.java
```

## ▶️ How to Run
Requires JDK 8 or later.
```bash
git clone https://github.com/SSSamin537/Life-Manager-System.git
cd Life-Manager-System
javac *.java
java Main
```

## 📸 Sample Menu
```
==== MAIN MENU ====
1. Add a Goal
2. Add a Utility Bill
3. Add an Activity (Habit/Event)
4. View My Life Dashboard
5. Get AI Smart Suggestions
0. Exit
```

## 🚀 Future Improvements
- Save and load data from files
- Mark goals/habits as completed from the menu
- Dynamic lists instead of fixed-size arrays (currently 20 items per type)

## 👤 Author
**Samin**: [GitHub](https://github.com/SSSamin537) · [Email](mailto:samin.sarker@gmail.com)
