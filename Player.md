# Overview
In this section, we will go over the character creation and player's input. Then, its implementation of dynamic collision. And lastly, the Finite State Machine.
# Character Creation
Creating an entity in [Phaser] can be done by using the Phaser's GameObjectFactory to create a character sprite. And it must be called in the `create(data)` function. 
```JavaScript
/** In Player class */

create (scene) {
  this.object = scene.physics.add.sprite(52, 58, 'player')
  this.object.setScale(2)  
  this.object.setCollideWorldBounds(true) 
  this.object.setGravityY(850)
  this.object.x = 50
  this.object.y = 450
}
```
The `physics` creates a physics object that abstracts all physics mechanics like gravity and velocity with a call of a function. And most importantly, the collision hitbox. `setScale(2)` changes the player's sprite to twice its size. And `setCollideWorldBounds(true)` prevents the player from moving out of the screen. As for `setGravityY(850)`, sets the gravity value of the y coordinate which will add to the player's y value to simulate falling until the player either collide with other entities or hits the world bounds. Lastly, `this.object.x = 50` and `this.object.y = 450` is the initial position of the player's coordinate.
# Input
The [Phaser] framework provides an easy and simple object to handle user's input: 
```JavaScript
/** In Player class */

create (scene) {
  /** Other code */
  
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
  
  player.setVelocityX(0) 
  
  if (this.cursor.right.isDown) { 
    player.setVelocityX(200) 
  }

  if (this.cursor.left.isDown) { 
    player.setVelocityX(-200) 
  }
}
```
The `setVelocityX(200)` and `setVelocityX(-200)` moves the player right and left respectively. And `setVelocity(0)` so the player stops when there are no inputs.

![] <<<<< Insert gifs of player movement. <<<<<

To explain how it works, first let us see the game coordinate:

![Game Coordinate](https://res.cloudinary.com/domq50ciy/image/upload/v1647754081/Dino%20Chrome%20Project/Game_coordinate_uqtcya.png)

Most 2D game's coordinate starts at (0, 0) at the upper left corner of the screen. Therefore, we add to move to the right and subtract to move to the left. Since `update ()` gets called at every game step. We add or subtract at every step of the game to simulate movement. And similarly, to jump we subtract the y coordinate.
```JavaScript
/** In player class */

update () {
/** Other code */
  
  if (this.cursor.up.isDown && player.isFloor()) { 
    player.setVelocity(-550) 
  }
}
```

The `isFloor()` returns true if the player is touching the ground. We need this functionality to prevent the player's y coordinate from infinitely subtracting and to only allow jumping if and only if the player in on the ground. 
# Dynamic Collision
A balanced hitbox is extremely important. Because, if a hitbox is too precise, it could frustrate the user. And if its too forgiven, then it will bore the user. Therefore, to balance the hitbox. We will implement a dynamic hitbox, where the collision box changes depending on the player's state. The default state of the player is run state. When the player crouches it enters the crouch state lowering the vertical hitbox. And the jump decreases the collision box from all faces of the rectangle.

![Run hitbox](https://res.cloudinary.com/domq50ciy/image/upload/c_scale,w_176/v1648209812/Dino%20Chrome%20Project/dino_hitbox_run_gowmok.gif)
![Crouch hitbox](https://res.cloudinary.com/domq50ciy/image/upload/c_scale,w_176/v1648209811/Dino%20Chrome%20Project/dino_hitbox_crouch_i6owpj.gif)
![Jump hitbox](https://res.cloudinary.com/domq50ciy/image/upload/c_scale,w_176/v1648209811/Dino%20Chrome%20Project/dino_hitbox_jump_rvc2wv.gif)
# Finite State Machine
The finite state machine or finite automaton. It is an abstract machine that contains a number of states and can only be at exactly one state at any given time. And the user's input dictates the transition between states. In our project, the player has exactly 4 number of states. And these are run, crouch, jump and death.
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
