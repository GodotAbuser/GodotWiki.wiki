# Guide to Creating Subclasses in Godot

## Overview

Subclassing allows you to create a new class based on an existing one, inheriting its properties and methods while also adding or overriding functionality. This is useful for creating variations of a base class, such as different types of enemies or power-ups in a game.

## Step 1: Create a Base Class

1. Create a new script (e.g., `Enemy.gd`) for your base class.
2. Define your base class with common properties and methods.

```gdscript
extends Node2D  # or another base class

class_name Enemy  # Make it globally accessible

var health: int = 100

func take_damage(amount: int) -> void:
    health -= amount
    print("Enemy took damage. Health now: ", health)
