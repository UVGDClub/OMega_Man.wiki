# Godot Development Style Guide

This style guide represents a set of community-driven best practices for developing with Godot. It draws from established conventions within the Godot ecosystem and helps developers build clean, consistent, and maintainable projects. The guide serves as a "Golden Path" to follow, encouraging standardization while maintaining flexibility and readability in your codebase.

# Justification

Godot and GDScript are really awesome game development tools that lack some of the niceties of typical programming environments. There is no built-in linter, prettier, or editor warnings when you stray outside the recommended style of the language. For example, Go provides a [fantastic style guide](https://google.github.io/styleguide/go/) as well as an editor-compatible [LSP](https://en.wikipedia.org/wiki/Language_Server_Protocol) called [gopls](https://pkg.go.dev/golang.org/x/tools/gopls) that not only catches common problems, but styles your code as you save the files. 

The benefit of this approach is that when we provide feedback, we can focus on the quality and behavior of the design, and focus less on the shape and overall readability. Since we want those higher value conversations, we will have to force ourselves to follow the standard as best we can. Finally, when the shape and style of the design is for the most part (80%, let's say) following the style guide and [golden path](https://www.vmware.com/topics/golden-paths) set out by the community, the readability and maintainability will be so much better, I promise you! - Colton

## Boy Scout Rule

In scenarios such as this, where we must rely on our own habits to follow the rules, so we should follow the boy scout principle: Leave the campsite as clean or cleaner than when you found it. Functionally this implies we should:
- **Solve all warning and errors in Debugging log before merging Pull Requests.** 
- **Scan all changed files (in pull requests, and better yet, before every commit) for any obviously incorrect styling choices**
- **Try to use the tools and design patterns as intended, in that golden path way, that makes development smoother and better**

# Godot Style Guide & PEP 8 Style Guide

Godot Foundation publishes a [gdscript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) which is relatively comprehensive. When in doubt, study the [PEP8 style guide](https://peps.python.org/pep-0008/) as gdscript is hugely inspired by Python.

**"Know when to be inconsistent – sometimes style guide recommendations just aren’t applicable. When in doubt, use your best judgment."**

Below are some handy recommendations to start off with.

## 1. Naming Conventions

### 1.1 File and Folder Naming

- **Use snake_case for file and folder names**: This is the most widely accepted convention in the Godot community. It promotes clarity and consistency across projects.
  - Example: `main_menu.tscn`, `player_controller.gd`, `enemy_ai.gd`

### 1.2 Class Naming

- **Use PascalCase for class names**: This applies to any class, whether it's a GDScript class or a scene class.
  - Example: `PlayerController`, `EnemyAI`, `MainMenu`

### 1.3 Variable Naming

- **Use snake_case for variables**: Variables and function names should be in snake_case, which is readable and easily distinguishable from classes.
  - Example: `player_speed`, `update_position()`, `health_bar`

### 1.4 Signal Naming

- **Use snake_case for signals**: Variables and function names should be in snake_case, which is readable and easily distinguishable from classes.
  - Example: `signal door_opened`, `signal on_player_death`

### 1.5 Constants and Enums

- **Use UPPER_CASE for constants**: Constants should be in uppercase with underscores between words.
  - Example: `MAX_SPEED`, `LOW_GRAVITY`, `DEFAULT_SPEED`

- **Use PascalCase for Enum names, and UPPER_CASE for Enum members**
  - Example: `enum Element` and `{EARTH, WATER, AIR, FIRE}`

## 2. Common Rules for Coding Practices

### 2.1 Avoid Hardcoding Values

- **Avoid hardcoding values directly in your scripts**. Use constants, variables, or exported variables to make your code more flexible and easier to maintain.
  - Example: 
    ```gdscript
    const MAX_HEALTH = 100
    var currentHealth = MAX_HEALTH
    ```

### 2.2 Use Signals for Communication

- **Leverage signals for communication between nodes**. Signals help decouple game logic and allow for more modular and testable code.
  - Example:
    ```gdscript
    signal health_changed(new_health)

    func take_damage(amount):
        current_health -= amount
        emit_signal("health_changed", current_health)
    ```

### 2.3 Organize Logic into Small, Reusable Components

- **Keep your logic modular and reusable**. Split large scenes into smaller, focused scenes or scripts to promote code reuse and ease of maintenance.
  - Example: A `Player` scene might contain smaller child nodes like `PlayerSprite`, `PlayerHealth`, etc.

### 2.4 Explicit Typing

- **Be explicit with variable types** where possible. This improves readability and catches potential type-related issues early.
  - Example:
    ```gdscript
    var player_speed: float = 200.0
    var health: int = 100
    ```

### 2.5 Avoid Complex Inheritance Hierarchies

- **Favor composition over inheritance**. Godot's node-based structure allows for flexible composition. Overusing inheritance can lead to tightly coupled code that's harder to maintain.
  - Example: Instead of creating a deep class hierarchy for different types of enemies, use a common `Enemy` base scene with interchangeable components (like `EnemyAI`, `EnemySprite`).

## 3. Specific Examples

Here are some concrete examples that showcase the application of the principles mentioned in this guide.

### 3.1 Example: Player Controller

**File**: `player_controller.gd`

```gdscript
extends KinematicBody2D

const MAX_SPEED = 200.0
var current_speed: float = 0.0

signal on_player_death

func _ready():
    # Initialization logic here
    pass

func _process(delta):
    handle_input(delta)

func handle_input(delta):
    var direction = Vector2.ZERO
    if Input.is_action_pressed("ui_right"):
        direction.x += 1
    if Input.is_action_pressed("ui_left"):
        direction.x -= 1
    if Input.is_action_pressed("ui_down"):
        direction.y += 1
    if Input.is_action_pressed("ui_up"):
        direction.y -= 1

    direction = direction.normalized()
    current_speed = MAX_SPEED * direction.length()
    move_and_slide(direction * current_speed)

func die():
    emit_signal("o_player_death")
```

### 3.2 Example: Enemy AI

File: `enemy_ai.gd`
```gdscript
extends Node

const ALERT_DISTANCE = 300
var player: Node

signal on_enemy_spotted

func _ready():
    player = get_node("/root/Player")
    
func _process(delta):
    var distance = global_position.distance_to(player.global_position)
    if distance < ALERT_DISTANCE:
        emit_signal("on_enemy_spotted", player)
```

# Conclusion

By following this the recommendations of this style guide, as well as the GDSCript and PEP8 style guides, you align with the best practices shared by the Godot community. This ensures that your code remains clean, readable, and consistent across different projects, enhancing collaboration and maintainability. For further details, always refer to the official Godot documentation style guide and community-driven resources.

# Notice 

This wiki page was created with the help of a LLM. The code and content may be subject to hallucinations. The code may not run error free on current versions of Godot and is just used to serve as example.