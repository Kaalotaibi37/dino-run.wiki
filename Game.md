# Overview
This section will discuss the game logic of the project.
# The game framework
The game framework used for this project is [Phaser].

![Phaser logo](https://img.itch.zone/aW1nLzEzMzQ2NjQucG5n/original/ex7sJs.png)

[Phaser] is a fast, free and open source framework for Canvas and WebGL. We chose this framework for its simplicity and abstraction for most of the game logic like rendering, physics, input, etc.

![Game Preview](https://res.cloudinary.com/domq50ciy/image/upload/v1647692883/Dino%20Chrome%20Project/chrome_lRxw27ZbQe_mln5wd.png)
# Setting up
```
Project
│
├── assets // The game assets
│   └── *
├── css // The website's stylesheet
│   └── style.css 
├── js // The project's scripts
│   ├── entities // This file contains the game's gameobject
│   │   └── *
│   ├── scenes 
│   │   └── *
│   ├── ui // 
│   │   └── *
│   └── main.js
│
├── index.html
└── README.md
```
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
# Flow Chart
The following detailed flow chart represents the flow of the game.
![flowchart](https://user-images.githubusercontent.com/47063037/168348177-620fa9dd-b3e7-4ebd-8913-fce0d31a663f.jpg)

[Phaser]: <https://phaser.io/>
