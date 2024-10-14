# Quick Guide to Subclasses and Inheritance in Godot

## Overview
Inheritance in Godot allows you to extend an existing class, reuse its code, and add new functionality. This guide will show you how to create subclasses and use inheritance to build on existing functionality.

## Step-by-Step Guide

## Step 1: Create a New Script

1. Open your Godot project.
2. In the FileSystem panel, right-click on the folder where you want to create the script.
3. Select **New Script**.
4. Name your script (e.g., `base_class.gd`) and click **Create**.

## Step 2: Define Your Base Class

Open the newly created script and create a base class that other classes will inherit from. Use the following template:

```gdscript
class_name BaseClass # This makes it globally accessible
extends Node  # or any other base class

# Member variables
var health: int
var max_health: int


# Constructor to initialize health
func _init(initial_health: int, maximum_health: int) -> void:
    health = initial_health
    max_health = maximum_health


func take_damage(damage: int) -> void:
    health -= damage
    if health <= 0:
        health = 0
        die()
    else:
        print("Entity took ", damage, " damage. Current health: ", health)
```

## Step 2: Define Your Class

Open the newly created script and create a base class that other classes will inherit from. Use the following template: