# Quick Guide to Creating Classes in Godot

## Overview

In Godot, classes are typically created using GDScript, which allows you to define reusable scripts. This guide will walk you through creating a simple class in Godot.

## Step-by-Step Guide

## Step 1: Create a New Script

1. Open your Godot project.
2. In the FileSystem panel, right-click on the folder where you want to create the script.
3. Select **New Script**.
4. Name your script (e.g., `my_class.gd`) and click **Create**.

## Step 2: Define Your Class

Open the newly created script and define your class. Use the following template:

```gdscript
class_name MyClass  # This makes it globally accessible
extends Node  # or any other base class

# Member variables
var my_variable: int = 0


# Constructor
func _init(value: int) -> void:
    my_variable = value


# Method
func my_method() -> void:
    print("My variable value is: ", my_variable)