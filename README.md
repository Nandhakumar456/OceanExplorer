# Ocean Explorer Probe Simulation

## Overview
This project is a Java-based simulation of an autonomous ocean probe navigating a grid representing the ocean floor. It processes directional commands while avoiding predefined obstacles and staying within grid boundaries.

## Design Decisions & Architecture
The application was designed using Object-Oriented Programming (OOP) principles to ensure the code is modular, readable, and highly maintainable:

* **Grid Class:** Manages the boundaries and obstacles. I chose to store the obstacles in a `HashSet<String>` because it provides $O(1)$ constant time complexity for checking if a coordinate contains an obstacle, making the probe's movement highly efficient.
* **Position Class:** A simple data structure to encapsulate the X and Y coordinates.
* **Direction Enum:** Used to strictly define the four cardinal directions (NORTH, SOUTH, EAST, WEST) and handle the logic for turning left or right. This prevents invalid direction inputs.
* **Probe Class:** Manages the state of the probe (current position, facing direction) and executes the sequence of movement commands.

## Test-Driven Evidence & Edge Cases
To ensure reliability, the core logic was validated using **JUnit 5**. The testing suite specifically targets critical edge cases:
1.  **Standard Movement (`testForwardMovement`):** Verifies that the probe accurately updates its coordinates and direction after a sequence of commands.
2.  **Obstacle Avoidance (`testObstacleAvoidance`):** Verifies that the probe halts movement and logs a warning when it encounters an obstacle, rather than crashing or continuing through it.

## Use of AI Assistive Tools
During the development of this project, I utilized AI (Google Gemini) as an interactive pair-programming assistant. Specifically, AI was used to:
* Troubleshoot and resolve environment configuration issues within IntelliJ IDEA (specifically resolving Maven JVM target mismatch errors).
* Help structure the boilerplate setup for the JUnit 5 testing framework.
* Act as a sounding board to verify the time complexity of using a HashSet versus a standard List for obstacle detection.
  The core architectural decisions, OOP design, and logical flow were driven by the project requirements.