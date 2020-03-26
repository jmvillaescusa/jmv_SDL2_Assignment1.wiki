# Overview
-	Genre: Arcade / Shoot-em-up
-	Target: Everyone
-	Platforms: Arcade Cabinets
-	Players: Single or Two-Players (taking turns)

# Porting to Mobile
-	Platform to port: Android
-	Controls: button layout
-	Engine: Unity
-	There is only one game mode

# Premise
-	Donkey Kong 3 stars Stanley, an exterminator. Donkey Kong has taken over his greenhouse and it is up to Stanley – and his trusty bug spray – to stop the ape from stirring up insects that are going to destroy his flowers.

# Gameplay
-	The objective is to score points by completing a stage and killing insects losing all 3 lives
-	There are three levels – each with a different layout of the greenhouse – which repeat in a fixed sequence
-	At the center of the screen, Donkey Kong is hanging off the vines, irritating the beehives on each side of him which caused a swarm of bees to come out and towards Stanley’s flowers
-	Stanley (who is below Donkey Kong) must spray at both Donkey Kong and the flying insects 
-	If a flower was successfully stolen, bonus points will be reduced at the end of the stage
-	Each stage is completed when Donkey Kong is pushed to the top of the screen
-	Each life is lost when Donkey Kong reaches the bottom of the vines or when all flowers are stolen

# Mechanics
## Scoring
-	The scoring system of this port is going to differ from the Arcade version
-	Killing bugs will grant points **(300)**
-	But, killing them while they're holding a flower grants more points **(500)**
-	Clearing a stage also rewards points **(1000)**
-	There are 5 flowers at the start of the game, each rewarding bonus points for clearing a stage **(50 * number of remaining flowers on screen)**
## Winning Condition
-	To clear the stage, push DK to the top of the vines he's holding
-	If he reaches this point, he'll climb to the top of the screen, thus completing the stage
-	The new stage starts with DK in the same initial position on the vines with increased climb downward speed and decreased hit stun
## Losing Condition
-	Should DK reach the bottom of the of the vines (by his hands), the player loses a life and restarts the level
-	IF the player reaches 0 lives, then it's game over
-	Finally it will go back to the title screen, allowing the player to start a new run

# Characters & Environments

## Stanley
* he is an exterminator
* wields a bug spray that pushes Donkey Kong upwards and kills off insects
* really concerned for the safety of his flowers

## Donkey Kong
* hangs off a pair of vines
* starts each stage by shaking the beehives, which causes a swarm of bees to come out
* then he starts his descent to bottom of the vines
* as the stages increases, his speed of descent increases 

## Bees
* comes out of their hives and targets the flowers (30 in first stage)
* should they reach the flowers, they lift them off and take them away to the top of the screen
* if they’re hit by the bug spray with the flower at hand, the bee dies and drops the flower
* point is gained if they die, and even more points are rewarded if killed with a flower

## Flower
* There are 5 of them sitting on the ground of the greenhouse
* If they survive by the end of the stage, bonus points are awarded per flower
* Should one be stolen, the next stages will maintain the same number
* The count will go back 5 if all remaining flowers are stolen

## Caterpillar
* They’ll appear in later stages (stage 4 and beyond)
* Starts at the sides of the screen on a tree, then climbs down a vine form the tree to the platforms 
* They slow down Stanley if they make contact
* Immune to bug spray

# Music & SFX
* Theme Music
* Shoot Spray
* Enemy Dying
* Dk Getting Hit
* Behive Shaking (when level starts)
* Clear Stage
* Player Dying

# Controls
-	A / D or Left / Right: movement of Stanley
-	W or Up: Jump
-	S or Down: Goes down through platform
-	Space: Shoot Spray

# Game Modes
-	In the Menu, there are four modes: 1 Player Game A or B, and 2 Player A or B
-	In 2 Players, each takes turn after a life lost
-	Game B is a harder version of Game A
-	** For the mobile port, there is only one game mode **