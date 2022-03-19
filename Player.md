# Overview
In this section, we will go over the player's input. And its implementation of dynamic collision. And lastly, the Finite State Machine.
# Input
The [Phaser] framework provides an easy and simple object to handle user's input: 
```JavaScript
/** In Player class */

this.cursor = scene.input.keyboard.createCursorKeys()
```
The `createCursorKeys()` returns an object that handle simple controls. And these are up, down, left, right, space and shift. In our game, the directional input will control the movement of the player. And pausing/unpausing the game will be done with the space bar. 

![Inputs](https://res.cloudinary.com/domq50ciy/image/upload/v1647702888/Dino%20Chrome%20Project/Inputs_un1kkx.gif)

Currently, the shift key has no functionality assigned to it.
# Dynamic Collision

# Finite State Machine
```mermaid
stateDiagram-v2
  [*] --> Run
  
  Run --> Crouch:w
  Run --> Jump
  Run --> Death
  
  Crouch --> Run
  Crouch --> Death
  
  Jump --> Run
  Jump --> Death
```

[Phaser]: <https://phaser.io/>
