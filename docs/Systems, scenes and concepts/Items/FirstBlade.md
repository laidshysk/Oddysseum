First weapon the player recieves
Simple sword that attacks fast

Description: the sword knows when its picked, dropped, hovered over or exited over itself and can be activated throught the player body.

## Properties

Properties: damage, isPicked, attackAnimation, animationResetCooldown, IDENTIFIER
damage : damage
isPicked : bool variable to know if the item is picked
attackAnimation : the current playing/last played attack animation for memory
animationResetCooldown : cooldown flag to reset animation to iddle position
overlappingAreas : array to store the hitboxes that get in contact with the damage area of this weapon

Groups: Item, Weapon, Melee

It has animations for attacking, actual damage its through its methods

**Methods**

- activateItem() : use method for attack, returns the overlapping nodes the sword detected up until the attack
It follows the next sequence of steps:

`if not animResetCooldown - stop attackGraceTimeTimer, start attackGraceTimeTimer - play according animation`
If a click event is pressed before animation completes (timer reaches 0), activate again
If timer reaches 0, sets flag to resetCooldown true, then on timer's timeout() signal method plays animation to iddle accordingly then yields creates timer to wait the length of the idle animation, then sets flag to false again and the item can be used again.

**Signal Methods**

- mouse_entered/exited():
reciever signal methods for emitting mouse over signal throught GlobalSignalEmitter
- _on_Area2D_mouse_entered(): and _on_Area2D_mouse_exited(): signal methods for checking if the mouse is over the sword (over the worldInteractionShape) and send signal mouse over to player soul
- _on_damageArea_area_entered(area): and _on_damageArea_area_exited(area): methods for keeping track which hitbox has the sword detected to send the signal when attacking