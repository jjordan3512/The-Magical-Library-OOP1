# The-Magical-Library-OOP1
A Python Object-Oriented Programming and GUI Application
The Magical Library is a beginner-friendly Python application designed to demonstrate fundamental programming concepts through an interactive library simulation.

The application uses Python classes, objects, methods, inheritance, random number generation, and Tkinter to create a graphical user interface (GUI).

Users can interact with the library, add books, monitor book scores and health, and simulate the passing of time through a simple graphical interface.

This project is part of my journey toward developing practical Python programming and software development skills.
 Project Objectives

The main objectives of this project are to:

Develop practical Python programming skills.

Understand object-oriented programming (OOP).

Create and organize classes and objects.

Apply inheritance to create specialized book types.

Use methods to manage application behavior.

Implement random number generation.

Develop a graphical user interface using Tkinter.

Understand how different application components work together.
Technologies and Tools

Technology

Purpose

Python 3

Main programming language

Tkinter

Graphical user interface

Random

Generates random book scores and health values

Visual Studio Code

Code development and debugging

Git

Version control

GitHub

Project hosting and collaboration
Application Features

1. Book Management

Create book objects.

Store book titles, authors, and genres.

Add new books to the library.

2. Book Scoring System

Assign random scores between 1 and 100.

Increase book scores when a new day passes.

Prevent scores from exceeding 100.

3. Book Health System

Assign health values to books.

Monitor book health.

Apply score reductions when book health falls below 50.

Prevent health values from falling below zero.

4. Daily Simulation

The New Day feature simulates the passing of time.

When the user selects the New Day button:

The book score increases by 15 points.

If book health is below 50, the score decreases by 10 points.

Book health also decreases by 10 points when health is below 50.

The application displays the updated book status.

5. Graphical User Interface

The application uses Tkinter to create a desktop interface with:

A main application window.

A book status display.

A New Day button.

An Add Book button.
Python Programming Concepts Demonstrated

This project demonstrates the following programming concepts:

Concept

Application

Variables

Store book information

Data types

Strings and integers

Classes

Book, Library, MagicalBook

Objects

Individual book instances

Constructors

Initialize book attributes

Methods

Add books and update scores

Inheritance

MagicalBook inherits from Book

Lists

Organize book collections

Conditional statements

Evaluate book health

Functions

Execute application operations

Random module

Generate random values

Tkinter

Create the graphical interface
