# Overview
This section focuses on other entities. And an entity is an object which specializes in being an obstacle or help for the player. And there are four entities in our game. And those are birds, meteors, spikes and power up.
# Entities Manager
The entity manager hold entities and iterate through all entity object and call their update function.
```mermaid
classDiagram
  EntitiesManager *-- Birds
  EntitiesManager *-- Meteors
  EntitiesManager *-- Explosion  
  EntitiesManager *-- PowerUpManager
  PowerUpManager *-- Health
  
  class Birds {
    +create(scene)
    +addBird(scene)
    +update(scene)
  }
  
  class Meteors {
    +create(scene)
    +explode(meteor)
    +addMeteor(scene)
    +update(scene)
  }
  
  class Explosion {
    +create(scene)
    +addExplosion(x, y, scale)
    +update(scene)
  }
  
  class PowerUpManager {
    +create(scene)
    +update(scene)
  }
  
  class Health {
    +create(scene, x, y)
  }
  
  class EntitiesManager {
    +create(scene)
    +update(scene)
  }
```
# Collision With Player
```javascript
this.entitiesManager.entityNames.forEach((key) => { // Looping through other entities
  const group = this.entitiesManager.entities[key].group
  this.physics.add.overlap(this.player.object, group, (player, other) => { // Check for collision fot player and other entities
    switch (other.tag) {
      case tags.enemy: 
        if (!player.invisibility) {
          player.hit()
          eventsCenter.emit('update-health', player.health)
        }
        break
      case tags.power:
        other.action(player)
        eventsCenter.emit('update-health', player.health)
        break
      default:
        break
    }
  })
})
```
