# Overview
This page will discuss the game logic of the project.
# The game framework
The game framework used for this project is [Phaser].

![Phaser logo](https://img.itch.zone/aW1nLzEzMzQ2NjQucG5n/original/ex7sJs.png)

[Phaser] is a fast, free and open source framework for Canvas and WebGL. We chose this framework for its simplicity and abstraction for most of the game logic like rendering, physics, input, etc.
# Setting up
Adding the framework to the project is done by simply embedding a script into the index's head tag:
```HTML
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="stylesheet" href="./css/style.css" />
  <!-- The framework module -->
  <script
    type="module"
    src="https://cdn.jsdelivr.net/npm/phaser@3.15.1/dist/phaser-arcade-physics.min.js">
  </script>
  <!-- The main JavaScript module -->
  <script type="module" src="./js/main.js"></script>
  <title>Chrome Dino</title>
</head>
<body>
  <header>
    <h1>Chrome Dinosaur Game</h1>
  </header>
  <!-- My own canvas -->
  <canvas id="myCanvas"></canvas>
  <section id="content"><h1>Footer</h1></section>
</body>
```
And setting up in main.js:
```JavaScript
/* This is the config for the game's scene */
let config = {
  type: Phaser.AUTO, // Tell phaser to choose either Canvas or WebGL for rendering
  width: 800, // Width of the game's screen
  height: 600, // Height of the game's screen
  canvas: document.getElementById("myCanvas"), // Let the framework to choose my own Canvas
  physics: {
    // The game's physics configuration
    default: "arcade",
    arcade: {
      gravity: { y: 200 },
      debug: true,
      height: 495,
      isPaused: false,
    },
  },
  scene: {
    preload: preload,
    create: create,
    update: update,
  },
};

let game = new Phaser.Game(config);

function preload() {}

function create() {}

function update() {}
```

![Initial page](https://res.cloudinary.com/domq50ciy/image/upload/v1647369852/Dino%20Chrome%20Project/initial_blank_page_r70ocv.jpg)

<!-- Markdown links -->
[Phaser]: <https://phaser.io/>
