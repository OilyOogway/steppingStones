# MangoTangoBoardGame

## About the Game
MangoTangoBoardGame is a digital implementation of "Stepping Stones", a strategic board game built using the Godot Engine and C#. Players take turns placing and moving pieces on a grid-based board, using scouts and tiles to outmaneuver their opponents.

## Game Mechanics
The game consists of two main phases:
- **PLACE**: Players place their pieces on the board
- **MOVE**: Players strategically move their pieces to achieve victory

### Pieces
- **Tiles**: Core game pieces that can be moved across the board
- **Scouts**: Special pieces with unique movement capabilities

### Game Modes
- Local multiplayer
- Online multiplayer
- AI opponent

## Getting Started

### Prerequisites
- [Godot Engine](https://godotengine.org/) with .NET/C# support
- .NET SDK
- Git (for version control)

### Installation
1. Clone the repository:
```bash
git clone https://github.com/JamesEye/MangoTangoBoardGame.git
```

2. Open Godot Engine
3. Click "Import"
4. Navigate to the `stepping-stones` folder
5. Select the `project.godot` file

### Project Structure
```
stepping-stones/
├── Scripts/           # Core game logic
│   ├── Board/        # Board implementation and management
│   ├── GameRules/    # Game rules and victory conditions
│   ├── Players/      # Player management
│   └── Online/       # Multiplayer functionality
├── Scenes/           # Godot scene files
├── Templates/        # Reusable scene templates
├── Sprites/          # Game artwork
└── Sounds/           # Audio assets
```

## Development

### Key Components

1. **Board System**
   - `Board.cs`: Core interface for board operations
   - `GridSteppingStonesBoard.cs`: Main board implementation
   - `BoardManager.cs`: Manages game state and board operations

2. **Game Rules**
   - `BasicRules.cs`: Standard game rules
   - `WeightedScoutRules.cs`: Advanced scout movement rules
   - `ComposableRules.cs`: Customizable rule sets

3. **Player System**
   - Supports local, online, and AI players
   - Customizable player settings

### Running Tests
The project uses GDUnit4 for testing. Tests can be found in the `Scripts/Tests` directory.

## Contributing
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

## License
[Add your license information here]

## Acknowledgments
- Thanks to all contributors
- Godot Engine community
- [Add any other acknowledgments]