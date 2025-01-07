# Design Patterns

## Console-Based Number Guessing Game

### Creational Patterns

- **Factory Method** (Implemented by Polly Vladimirova)  
  - **Purpose**: Create game instances with different difficulty levels (**Easy**, **Medium**, **Hard**).  
  - **Responsibility**: Define and instantiate game logic based on difficulty level.

- **Singleton** (Implemented by Alexandra Smirnova)  
  - **Purpose**: Ensure a single instance of the random number generator.  
  - **Responsibility**: Maintain a unique random number generator across the application.

### Structural Patterns

- **Adapter** (Implemented by Polly Vladimirova)  
  - **Purpose**: Switch between hint strategies dynamically.  
  - **Responsibility**: Allow flexibility in adapting various hint strategies (e.g., **Higher/Lower**, **Hot/Cold**).

- **Decorator** (Implemented by Alexandra Smirnova)  
  - **Purpose**: Add new functionality to the game, such as bonus hints.  
  - **Responsibility**: Enable dynamic behavior extension without modifying existing code.

### Behavioral Patterns

- **Strategy** (Implemented by Polly Vladimirova)  
  - **Purpose**: Define various hint strategies.  
  - **Responsibility**: Implement concrete classes for specific strategies (e.g., **Higher/Lower**, **Hot/Cold**).

- **Observer** (Implemented by Alexandra Smirnova)  
  - **Purpose**: Dynamically update the console based on player actions.  
  - **Responsibility**: Notify observers of changes during gameplay.
