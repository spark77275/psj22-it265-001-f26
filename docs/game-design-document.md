# Game Design Document

## Overview
>- Card Combat Champions is a strategy "turn based" game that combines TCG elements with TTRPG mechanics to create a dynamic PvP experience where you try to knock your opponents health down to 0 while preserving your own health and stamina.
### Game Concept
>- Tabletop RPG but with dynamic turns and actions (not real time)
### Genre
>- Strategy, Cards, PvP, Deckbuilding, Fantasy
### Target Audience
>- People who are fans of games like D&D, Yu-Gi-Oh, Hearthstone, and a little bit of Fire Emblem.
### Game Flow Summary

How does the player move through the game. Both through framing interface and the game itself.
>- The game is sort of like a mixture of Yu-Gi-Oh and D&D, where you can move around on the board (a grid) and do various actions like attack and cast spells, while also being able to interrupt your opponents actions with reaction cards. Reaction cards are akin to Yu-Gi-Oh's trap cards where you have to set them on the field face down a turn in advance.
>- The idea is you build your character through the various Action, Reaction, Hex, Style, and Equipments cards you fill your deck with.
### Look and Feel

What is the basic look and feel of the game?  What is the visual style?
>- For the moment it's a very simple visual style, being all placeholder low quality assets. However the intention is fighting in a gladitorial arena.

## Gameplay and Mechanics

### Gameplay
- Build your deck within a minimum and maximum number of cards, with the deck also having to not exceed a certain maximum price
- Spend stamina to make basic actions like moving and attacking
- Use action cards to pressure on your turn and reaction cards to sabotage on your opponents turn
#### Game progression
>- N/A: It's meant to be a sort of sandbox where you make your own deck with every option there is already available to you.
#### Mission/challenge Structure
>- N/A: The game has no missions, only PvP
#### Puzzle Structure
>- N/A: The game has no puzzles to solver
#### Objectives

What are the objectives of the game?
>- Knock your opponent's health down to 0 before they take out yours
>- Manage your stamina/mana pool to protect yourself.
#### Play Flow

How does the game flow for the game player?
>- The core game loop is as following: 
>- The turn player draws their cards and regains stamina
>- Player can freely spend stamina to attack, move around, or play action cards
>- The opposing player (who’s turn it isn’t) can spend stamina to play set reaction cards to sabotage your opponents actions
>- The main objective of the game is knock your opponent down to 0 while protecting your hp.


### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.
>- Before the battle starts, player's decks have to be legal
- The decks have to fall within a certain size range, and the total stamina price of the cards within a deck cannot exceed a certain amount
>- Players have individual stats
- Combat: All purpose attacking stat, damage calculation and how likely attacks are to hit
- Defense: Minor damage reduction, and how likely attacks are to hit you
- Mobility: Affects certain action and reaction card, it's also your maximum stamina capacity
- Endurance: It determines your health and how likely you are to resist the effects of certain hexes and actions
- Magic: The power of your spells, you maximum mana capacity, and how much mana regenerates each round.
- Weapon Range: How much range your character has
- Weapon Damage: The damage range for your weapon (this gets added onto your combat modifier)
- Weapon properties: The damage type of your weapon and if it has any extra special passives
>- Weapon Rules: Once per turn, at the cost of 3 stamina, you can make one basic attack without any additional properties. If the weapon is light or heavy, the attack costs 2 and 4 stamina respectively.
- When an attack is made, pick a random number from 1-10 adding your combat modifier pitting it against your opponents base defense stat. If the attack roll is higher,  damage is dealt. If the defense is higher
>- Stamina Rules: Stamina (& Mana by extension) are the resources you have to manage in order to take any action. At the start of a round, stamina regains by a flat 3 stamina while mana regenerates depending on how high your magic stat is. (REGEN = (MAG/4) + 1)
>- There are 3 main types of cards and they all cost stamina and/or mana to play. Every card type can also be set on your turn instead of played, and set cards can be activated during your opponents turn. Every card has their cost/price written on the top[
- Action Cards: The basic cards that you play during your turn. They tend to have one more effects that can hurt your opponent, buff yourself, reposition yourself, debuff your opponent, or some combination of the listed possibilities. If you set an action card to use on your opponents turn, activating it costs 1 extra stamina. These cards cannot be used as reactions unless they have been set facedown on the field a turn in advance.
- Reaction Cards: Your main way of protecting yourself on your opponents turn. They have virtually no use on your turn except if you need to counter your opponents reaction, in which case you can play reaction cards from your hand. Otherwise, they are meant to sabotage your opponent on their turn by setting them facedown a turn in advance. Reaction cards cannot be activated unless the condition written on the card is met and reaction cards do not suffer a stamina penalty from being used in your opponents turn.
- Hex Cards: They can work like either actions or reactions depending on the card, but they have an additional mana cost. Hex cards tend to be more powerful than the former 2 cards.
<- Once the battle starts both players roll initiative taking into account the mobility modifier. The winner gets to go first (and draw a card first) but the loser gets a chance to set up any facedown cards they want. Once the player who lost initiative is done setting up their field for turn 1, the player who won gets to take their turn like any other.
<- The battle is over once one player runs out of health.

#### Physics

How does the physical universe work?
>- The game operates on a grid system with rigid body colliders and

#### Movement
>- Players spend 1 stamina to move space any number of times 

#### Objects

How to pick them up and move them?
>- N/A: There are no interactable objects for the prototype, other than the player object that can be moved by selecting a space adjacent (not diagonally) to the player character

including whatever switches and buttons, are used, interacting with objects, and what means of communication are used.

#### Combat

>- See game flow

#### Economy

What is the economy of the game? How does it work?

#### Screen Flow

A graphical description of how each screen is related to every other and a description of the purpose of each screen.
>- There are only a few main screens, one is for building the deck, the other is making/joining a lobby, and third is the battle screen.

### Game Options

What are the options and how do they affect gameplay and mechanics?
>- Within a turn, you have the freedom to make actions in any order and any amount as long as you have the proper resources. Outside of a battle, you can build your deck and character and completely affect your playstyle.

Replaying and Saving.

### Replay and Savings
>- You can save decks you make (or decks others make) with the auto generated deck code.

### Cheats and Easter Eggs
>- N/A: It's PvP

## The Story, Setting, and Character

### Story and Narrative

Includes back story, plot elements, game progression, and cut scenes.  Cut scenes descriptions include the actors, the setting, and the storyboard or script.

>- N/A: Any backstory only exists to explain the context of a match, that being the two Champions are fighting for sport

### Game World
>- N/A: Any backstory only exists to explain the context of a match, that being the two Champions are fighting for sport

#### General look and feel of the World
>- N/A: Fantasy

#### Areas

including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).
>- Either a colosseum or a forest clearing, as this game "simulates" fantasy gladiator battles.

### Characters

Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.
>- N/A: Every "character" is meant to be a sort of canvas for the player to build who they are, how they fight, what they do
>- A hypothetical idea for a full physical release is everyone who purchases the game set gets to order 2 free 3d printed figurines (that they design) to use for the game or just to have

## Levels

### Playing Levels

Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level.  Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.
>- N/A: The game doesn't work by levels, it's a fight against another player
### Training level
>- An optional tutorial where the player is walked through the mechanics by a simulated preconstructed round where the player is told what cards to play.

## Interface

### Visual System

If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?
>- The HUD displays the cards you have in your hand, your health, stamina, and magic, currently active passive cards. You can also see how many hows cards are in your opponent's hand and field, their stamina, mana, and health.
>- The characters are placed an a 10 by 10 grid from which they can move around on.
### Control System

How does the game player control the game?   What are the specific commands?
>- Player's can click on an adjacent space to their character to move them to that spot after a confirmation any number of times as long as they have the stamina
>- If you click on an enemy player while their in attacking range, you have to option to attack them after brief confirmation once per turn.
>- You can play action cards from your hand on your turn, or set action and reaction cards for your oppponents turn by clicking on the card in your hand and selecting activate or set.

### Audio, Music, Sound Effects
N/A: No sound design is present in the prototype

### Help System
- By selecting a card in your hand or field, the text gets expanded so it's not too hard to read

## Artificial IntelligDence

>- N/A: There are no NPCs, it is strictly PVP
>- N/A: No artificial intelligence was used

### Opponent and Enemy AI

>- N/A: There are no NPCs, it is strictly PVP

### Non-combat and Friendly Characters

>- N/A: There are no NPCs, it is strictly PVP

### Support AI

>- N/A: There are no NPCs, it is strictly PVP

## Technical

### Target Hardware
>- Any hardware can run it, it is not a very heavy game

### Development Hardware and Software (including game engine)
>- Unity

### Network requirements
>- The game can be played offline on one computer but is meant to be played online. 
## Game Art

Key assets, how they are being developed.  Intended style.
>- Every asset is either a stock asset or drawn by me very poorly

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
