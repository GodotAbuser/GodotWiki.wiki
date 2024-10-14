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


func print_base_variable() -> void:
    print("This is a message from the base class")

```

## Step 3: Define Your Subclass

Now, we'll create a subclass that inherits from the base class, add new functionality, and call a function from the base class.

```gdscript
class_name SubClass # This makes it globally accessible if needed
extends BaseClass # inherits from the base class


func _ready():
    print_base_variable()
    print_subclass_message()


# Adding new functionality
func print_subclass_message() -> void:
    print("This is a message from the subclass")