# Guide to Nested Classes in Godot

## Overview

Nested classes (or inner classes) are classes defined within other classes. This practice helps organize related functionality and provides encapsulation. In Godot, you can use nested classes to keep your code structured and clear.

## Key Points About Nested Classes

1. **Scope**: Nested classes can access the properties and methods of the outer class.
2. **Usage**: They are useful for grouping functionality that is only relevant to the enclosing class.
3. **Syntax in GDScript**: You define a nested class like a regular class within a script.

## Example in GDScript

Here’s a simple example demonstrating nested classes:

---
title: Numbered Code Blocks
---

<style>
    pre {
        counter-reset: line;
    }
    pre code {
        display: block;
    }
    pre code:before {
        counter-increment: line;
        content: counter(line) ". ";
        color: grey; /* You can change the color */
    }
</style>

# Example of a Numbered Code Block

<pre><code>
def hello_world():
    print("Hello, world!")
</code></pre>


```gdscript
extends Node

class MyOuterClass:
    var outer_property: int = 42

    class MyInnerClass:
        var inner_property: String = "Hello"

        func print_message() -> void:
            print(inner_property)

    func create_inner() -> MyInnerClass:
        return MyInnerClass.new()

func _ready() -> void:
    var outer = MyOuterClass.new()  # Create an instance of the outer class
    var inner = outer.create_inner()  # Create an instance of the inner class
    inner.print_message()  # Outputs: Hello
