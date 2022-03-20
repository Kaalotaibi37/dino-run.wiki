# Overview
In this section, we will go over the character creation and player's input. Then, its implementation of dynamic collision. And lastly, the Finite State Machine.
# Character Creation
Creating an entity in [Phaser] can be done by using the Phaser's GameObjectFactory to create a character sprite. And it must be called in the `create(data)` function. 

```JavaScript
/** In Player class */

create (scene) {
  this.object = scene.physics.add.sprite(52, 58, 'player')
}
```
The `physics` creates a physics object that abstracts all physics mechanics like gravity and velocity with a call of a function. And most importantly, the collision hitbox.
# Input
The [Phaser] framework provides an easy and simple object to handle user's input: 
```JavaScript
/** In Player class */

create (scene) {
  this.object = scene.physics.add.sprite(52, 58, 'player')
  this.cursor = scene.input.keyboard.createCursorKeys()
}
```
The `createCursorKeys()` returns an object that handle simple controls. And these are up, down, left, right, space and shift. In our game, the directional input will control the movement of the player. And pausing/unpausing the game will be done with the space bar. 

![Inputs](https://res.cloudinary.com/domq50ciy/image/upload/v1647702888/Dino%20Chrome%20Project/Inputs_un1kkx.gif)

Currently, the shift key has no functionality assigned to it.
## Movement
Every scene class has an `update (time, delta)` method. Which it is called once per game step as long as the scene is running. To check for the user's input, we call `this.cursor.[key].isDown`. The `[key]` is the key the user clicked and `isDown` returns a boolean value where `true` if the user holds down the button, otherwise, `false`.
```JavaScript
/** In player class */

update () {
  const player = this.object
  
  if (this.cursor.right.isDown) { 
    player.setVelocityX(200) 
  }

  if (this.cursor.left.isDown) { 
    player.setVelocityX(-200) 
  }
}
```
The `setVelocityX(200)` and `setVelocityX(-200)` moves the player right and left respectively.

![] <<<<< Insert gifs of player movement. <<<<<

To explain how it works, first let us see the game coordinate:

![Game Coordinate](https://res.cloudinary.com/domq50ciy/image/upload/v1647754081/Dino%20Chrome%20Project/Game_coordinate_uqtcya.png)

Most 2D game's coordinate starts at (0, 0) at the upper left corner of the screen. Therefore, we add to move to the right and subtract to move to the left. Since `update ()` gets called at every game step. We add or subtract at every step of the game to simulate movement. 

# Dynamic Collision
WIP

# Finite State Machine
```mermaid
stateDiagram-v2
  [*] --> Run
  
  Run --> Crouch : down key
  Run --> Jump : up key
  Run --> Death : health = 0
  
  Crouch --> Run : let go of down key
  Crouch --> Death : health = 0
  
  Jump --> Run : touch ground
  Jump --> Death : health = 0
```

[Phaser]: <https://phaser.io/>
