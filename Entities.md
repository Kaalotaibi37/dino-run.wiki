# Overview
This section focuses on other entities. An entity is an object which specializes in being an obstacle or help for the player. There are four entities in our game, which are birds, meteors, spikes and power up.
# Entities Manager
The entity manager holds entities and iterate through all entity object and call their update function.
![UMD](https://res.cloudinary.com/domq50ciy/image/upload/v1652303327/Dino%20Chrome%20Project/Inkdrop_tuRUBUU61y_psnjtd.png)
## Entities
There are currently 4 entities aside from the player in the game. Each of these entities functions differently from one the other.
### Meteor
![Meteor](https://res.cloudinary.com/domq50ciy/image/upload/c_scale,w_64/v1652302437/Dino%20Chrome%20Project/Meteor_yk8zbq.gif)

There are two sizes for the meteor, which are normal and large. The normal size meteors are the most frequent with small radius explosions that can hurt the player. On the other hand, the large meteors have a much larger explosions radius and have the least spawn rate.
### Bird
![Bird](https://res.cloudinary.com/domq50ciy/image/upload/c_scale,w_64/v1652302431/Dino%20Chrome%20Project/Bird_o6zzam.gif)

The bird's behavior is quite simple. They fly in a horizontal line from right to left and act as an obstacle for the player when jumping.
### Spikes
![Spikes](https://res.cloudinary.com/domq50ciy/image/upload/v1652302443/Dino%20Chrome%20Project/spikes_mdqluy.png)

Spikes are inanimate objects peaking out of the ground and serve as a ground hazard to encourage the player to jump.
### Health Pickup
![Health pickup](https://res.cloudinary.com/domq50ciy/image/upload/c_scale,w_64/v1652302447/Dino%20Chrome%20Project/heart_fozkfv.png)

Health pickups randomly spawns from right to left and when touched by the player, it increases the player health.
# Collision With The Player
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