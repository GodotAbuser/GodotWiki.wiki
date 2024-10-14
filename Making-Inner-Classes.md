# Guide to Using Inner Classes in Godot

## Overview
Inner classes in Godot can be used to encapsulate functionality within another class. This guide will show you how to define and use inner classes to group related functionality.

## Step-by-Step Guide

### Step 1: Define an Inner Class
In Godot, inner classes can be defined inside a parent class. Here's an example:

```gdscript
extends Node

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