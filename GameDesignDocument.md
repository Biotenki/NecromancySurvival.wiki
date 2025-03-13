# **Quick Summary:**

*Game* is a top down wave survival game, the player is a necromancer and spawns in a battlefield. Enemies will come attack the player and the player will be able to revive the enemies that they defeat. The enemies will increase in strength and number allowing the player to expand and maintain their army. The game will have a sci-fi aesthetic with a lot of ranged units to encourage the player to move their horde around to cover their losses. 

[Inspirations/Similar Games](https://github.com/Biotenki/2DNecromancySurvivalGame/wiki/Inspirations-Similar-Games)

# Game Design:
 ## **Game Mechanics:**

_The player will be able to perform a weak ranged attack._
_The player will gain a small amount of mana whenever they directly damage an enemy and will gain a moderate amount of mana whenever an enemy is killed nearby._
_The player will have access to three resurrection spells. A very cheap single target resurrect, a more expensive resurrect which effects a small area and a much more expensive resurrect that effects a large area.  _
_As the player continues to survive, the amount and strength of the enemies will increase, forcing the player to remain active and continually expand their horde._

Non-player controlled units will have a sight range and a leash range. If there is an opposing unit within sight range, the seeing unit will begin moving towards the opposition until they get within attack range or they exceed their leash range. If a unit has an enemy within attack range, they will begin to attack that enemy. If a unit exceeds their leash range, they will disregard their current target and move back towards their leash point until getting within a certain distance of their leash. When not owned by the player, the enemy groups will have their leash point move with the center of the group. When owned by the player, the units will have their leash point set to the player's position. When a unit attacks it must wait for its attack delay to pass before it can attack again.

When owned by the player, units will have a lower leash range than sight range so that they will attack in the direction the player is moving but will retreat if the player moves away.

### **Units:**

A basic melee unit that will take the role of starting fodder, giving the player a weak enemy to fight and claim in the early stages of the game. They will deal 8 damage, have an attack range of 1, an attack delay of 1 second and have 40 hit points. When owned by the player, they will have a sight range of 9 and a leash range of 7.

A basic ranged unit that will fill the role of an early game damage dealer, allowing the player to start building their offensive army. They will deal 9 damage, have an attack range of 6, an attack delay of 0.8 and have 30 hit points. When owned by the player, they will have a sight range of 11 and a leash range of 6. 

A ranged unit with a small area attack - man with grenade
A higher tier ranged unit with a small area attack meant to spread damage onto the player's units and allow the player to take on larger groups. They will deal X damage, have an attack range of X, an attack delay of X and have X hit points. When owned by the player, they will have a sight range of X and a leash range of X. 

A durable melee unit - man with shield
   They will deal X damage, have an attack range of X, an attack delay of X and have X hit points. When owned by the player, they will have a sight range of X and a leash range of X. 

A long ranged unit with a moderate area attack - mobile mortar team
   They will deal X damage, have an attack range of X, an attack delay of X and have X hit points. When owned by the player, they will have a sight range of X and a leash range of X. 

Large mini-boss?
    They will deal X damage, have an attack range of X, an attack delay of X and have X hit points. When owned by the player, they will have a sight range of X and a leash range of X. 

## **Flowcharting:** 



### **Pseudocode:** 



## **Asset Lists:**

(art, sound, code)

## **Target Audience:**



## **Timeline:** 



## **Overall Design:**

