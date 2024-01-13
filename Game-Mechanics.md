Player/Enemy Combat:

Interaction Mechanics
Standard Interaction

When the enemy is not attacking, the player should not be able to walk through it, nor push it around.
The enemy should never be able to push the player.
Both entities should have solid colliders that prevent passing through each other during non-combat movement.
Enemy Attack Phase (Lunge)

During an enemy's attack phase, specifically a lunge attack, the enemy's collider is temporarily disabled. This allows the enemy to pass through the player.
If the player is within the area where the enemy's collider normally exists, the player takes damage every 2 seconds.
Once the player exits the area where the collider would normally be, the collider is re-enabled.
Player Attacking Enemy

When the player attacks and hits the enemy, the enemy receives a knockback effect.
The knockback is a quick, forceful push away from the player, emphasizing the impact of the attack.