# DESIGN DOCUMENT — “Catch or Dodge”

## Concept
----------------

Catch or Dodge is a 2D arcade-style game where objects fall from the top of the screen. The player controls a box that moves horizontally to catch beneficial items while avoiding harmful ones.

## Core Mechanics
----------------

Objects fall from above:
- Balls → +4 points
- Bombs → -1 point

The player moves a box left and right to interact with them.
A trigger detects collisions with the box.


## Game Loop
----------------

The game lasts 60 seconds
Objects continuously spawn from above
Player tries to maximize score before time runs out


## Scoring System
----------------

Ball collected → +4 points
Bomb collected → -1 point


## User Interface
----------------

Score display ->  Score: X

Timer display ->  Time: 60

Tittle -> Catch or Dodge

Botton -> 'Start' or 'Restart'

Text end game -> Game Over


## Goal
----------------

Get the highest possible score before time runs out.
