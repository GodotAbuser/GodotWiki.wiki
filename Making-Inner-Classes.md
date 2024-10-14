# Guide to Using Inner Classes in Godot

## Overview
Inner classes in Godot can be used to encapsulate functionality within another class. This guide will show you how to define and use inner classes to group related functionality.

## Step-by-Step Guide

## Step 1: Create a New Script

1. Open your Godot project.
2. In the FileSystem panel, right-click on the folder where you want to create the script.
3. Select **New Script**.
4. Name your script (e.g., `outer_class.gd`) and click **Create**.

## Step 2: Define Your Class

Open the newly created script and define your class. Use the following template:

```gdscript
class_name OuterClass # This makes it globally accessible if needed
extends Node  # or any other base class


class InnerClass:
    var value: int = 0

    func _init(v: int) -> void:
        value = v

    func print_value() -> void:
        print("Inner value: ", value)


# Outer class uses the inner class
var inner_instance: InnerClass


func _ready() -> void:
    inner_instance = InnerClass.new(10)
    inner_instance.print_value()