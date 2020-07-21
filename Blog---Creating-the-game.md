# Intro
This was a game I had wanted to make for a long time. It's a wait-your-turn RPG that's similar to the Mario and Luigi series rather than Final Fantasy, however I want to feature a multiplayer mode where players go based on their character's speed and turns are based on timing rather than waiting on other players. We'll see how that goes.


This is my first time really delving into Unity, though I've "tried" multiple times before. Ultimately I had gotten as far as creating a new project and repository, then stopped.


I started out with a brackeys tutorial on a pokemon-like battle then I expanded from there. I wanted to add multiple characters as I often see in RPGs, which meant keeping track of who's turn it was. So I had to create a way to show who's going in what order (or rather I wanted to) and a way to target an enemy from multiple.

[[images/building_battle_scene.png]]

I realized that the hard part about adding multiple units in battle, was that I was going to have to code almost everything at once. For example, choosing a target, updating the HUDs, where to place the units, dealing damage, etc.


I researched how to save data between scenes in Unity and there was some dispute among the community of the best way to do that. They generally decided that creating a database of the information wasn't the way to go with making a game in Unity. As a developer, I felt a database would be perfect for keeping track of items, characters, and enemies, but what did I know? I haven't developed with Unity before. So for heading into battle I created an object that would persist across scenes. It saves who is in the player's party and their position in the party (I want the player to be able to move any character to any position). I still haven't decided if I'm going to use a database for items though. In my experience a database is just a better way to go.

[[images/battle_one_enemy.png]]

## 3/6/20 
I have the game going to the battle scene from the overworld scene based on collision with an enemy, and the player and enemy show up in their respective places. A battle can be played out, where the player goes first then the enemy does. There is a win/loss functionality, but it doesn't go back to the previous scene yet. I've added a unit that can follow the player and be added to the party, but they don't appear in battle yet. I have a lot still to do. I didn't realize just how much work this was! Unity saves a lot of it, but there is still so much I have to do. Besides, I have a lot of refactoring to do too. I'm not quite sure which is the most efficient/effective way to handle transferring data, so I'll just have to keep this project Agile. It has been a lot of fun so far. 

## 3/24/20

I managed to get multiple units working in battle with turns based off of their speed. I also can choose an enemy target, attack, dodge, and heal. The HUDS update as well, though there is no enemy HUD. 

[[images/multiple_units.png]]

Then I decided I wanted to work on some art and cutscenes instead of finishing the battle system :D. 

[[images/cutscene.png]]

The cutscene text animates nicely. I have another brackeyes tutorial to thank for that. I also added in a different font and my pixel art created with piskel. 

