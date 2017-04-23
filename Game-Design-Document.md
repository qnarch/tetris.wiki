## Overview

### Theme, Genre

Puzzle

Competitve

### Target demography

### Technical specifications

Target platform: PC (Windows)

Engine: Löve2D 0.10

## Gameplay Description

### In Short

{INSERT NAME HERE} is a competitive puzzle game where players control falling blocks and try to form horizontal lines, which are then cleared. Each player has their own play area which only they control directly. A player loses if the fallen stack of blocks reaches the upper border of the play area, and the last player standing wins. Players may utilize various special abilities for beneficial effects that either affect themselves or the other players.

### Core gameplay mechanics

### Definitions

**Field of play** - The screen space where a single player's game instance is presented. Consists of a 10x20 grid where each grid unit may or may not be occupied by a block.

**Block** - A single square unit in the play field. Each block has a coordinate and a color assigned to it.

**Shape** - The de-facto configurations which the blocks appear in. The active block is controlled by the player, and may be moved horisontally and rotated. The following configurations will appear:

### Presentation

### Rules

#### Core gameplay loop

The player assumes control of a play field where a random sequence of shapes fall down the play field, one at a time. The shape that is currently falling will be refered to as the "active" shape, and the player may control the active shape by moving it sideways and rotating it by 90 degree units. When the active shape touches the bottom border of the play field, or any other shapes, the shapes is fixed and a new random active shape spawns at the top center of the play field. The aim is to create a horizontal line that spans the entire play field and goes not contain gaps. When such a line is formed, it disappears, and any block above the deleted line will move down by 1 unit. The game ends when the stack of fixed shapes reaches the top of the playing field.

Shapes are capable of single, double and quadruple clears, where one shape will contribute to more than one line when it enters the fixed state. This will remove all the lines, and cause the remaining blocks above to move down by the corresponding amount of units.

#### Multiplayer

Up to 5 players may compete at once, each with their own field of play. All players may observe the fields of play of the other players on their own screen, as well as monitor the score of each player.

* The main **goal** of competitive play is to outlast all other players. In this sense, all players are focusing on their own field of play, and may influence the other players' games via the use of special abilities.

* When only one player remains (the 4 other players have all lost their own game instances, or are not present), this player is declared the winner and their game is aborted. Any player who have lost their own game may spectate the other players until the match is aborted.

### Special abilities

Special abilities are effects that are occasionally awarded to a player. These abilities are queued upon being obtained, and may be used by the player when and on whichever player they desire. All the special abilities have effects that may be beneficial to the user, and will either change the state of the user's play field or the opponents'.

To obtain a special ability, a player must clear a special block. When this happens, a random special ability will be added to the player's special queue, and may be used at any time by pressing the keys 1 through 5 on the keyboard. A player may only use the first special ability that is in the special queue, and the queue is only visible to the player him-/herself.

Special blocks appear randomly on the player's play field, as the game progresses. Special blocks always replace regular blocks as they appear.

The following special abilities are available:
* **Add row** - Add a row of blocks to the bottom of the play area.
* **Remove row** - Remove the bottom row of blocks if the play area.
* **Remove specials** - Remove all special blocks, including mines.
* **Shotgun** - Remove a set of blocks, which is selected randomly from the player's grid.
* **Gravity** - Move any suspended blocks down, thus clearing all gaps. If a player obtains a filled horizontal line using Gravity, the line will be cleared.
* **Mines** - Turn all special blocks into mines. If a mine is cleared, the player loses the game.
* **Earthquake** - Selects a number of stationary blocks at random, which are then swapped with other blocks by a horizontal offset.
* **Milkshake** - Selects a number of stationary blocks at random, which are then swapped with other blocks by a vertical offset.
* **Board swap** - Switches the play field of the user with the one of a selected opponent. The user may use this to gain control of a less cluttered field of play and thus stay alive longer.
* **Board clear** - Removes all stationary blocks on the player's field of play.
* **Monster** - Removes all stationary blocks on the player's field of play, and adds new blocks according to some preset pattern.

## Network

### Matchmaking

## Graphical art style

### Sound, Music

### In-game gfx

### UI gfx

## List of needed assets

### GFX

#### In-game sprites
* Background UI
* Play field (background image without grid)
* Tile/Block (multicolored) or ready shapes

#### Menu sprites

* Menu border
* Button
* Slider
* Dropdown menu

Menu sprites should preferably be in vector format.

#### Fonts

* One font for in-game text

### SFX

#### Music tracks

* 1 In-game music track

#### Sound clips

* Land block
* Row clear
* Button press (UI)
* Victory
* Defeat

## Graphical mockup

### UI flow diagram

## Prototype

### MVP Feature list