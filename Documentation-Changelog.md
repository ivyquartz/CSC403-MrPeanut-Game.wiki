# Version 2.0.0 Changelog

## New Features

### New Dungeons for Every Adventure
<p> A dungeon class was added to create unique dungeons for every adventure. In this way, no two playthroughs will have the same rooms, enemies, or coins! The player will have to strategize the conquer his or her enemies and achieve victory.
</p>

### Cosmetics Shop
<p> 
It'd be really cool if you could put a hat on your character, right? Now you can! We have many options to select from, but don't worry if you don't want to wear a hat, you can also be bald!
</p>

### Character Selection
<p> In the cosmetics shop, click choose character to choose what character you would want to be! We have many options including Grimace, Pepsi Man, Dr Phil, and the classic Mr Peanut, (but now he's bald)!
</p>

## Updates

### Controller Updated to Support Dungeon Saving
<p> Previously, saves did not account for the new dungeon structure, so an overhaul to the code was done to ensure that user progress would be conserved regardless of his or her progress or position in the dungeon.
</p>

### Chat History
<p> Chats will now be saved between the player and enemies. If the player decides to leave and come back, if they chat again, the previous dialogue will show.
</p>

### Enemies
<p> There are now more enemies that the player will encounter to fight. Fret not, though -- the battle logic hasn't changed! Their stats differ from previous enemies' stats, adding variety to the player's adventure </p>.

### Make Peace with Adversaries
<p> Leverage the previously integrated chat feature with ChatGPT to negotiate peace with your adversaries! Engage in diplomatic conversations to persuade them to abandon hostilities and triumph over the dungeon through diplomacy instead of brute force. </p>.

## Bug Fixes

<p> - Performance was drastically overhauled in this update, with added functions designed specifically to dispose unused assets, etc, allowing for a cleaner experience for the player.
</p>

# Version 1.5.0 Changelog

## New Features

### Dynamic Generation of Players/Enemies
<p> The game now dynamically generates players and enemies based on game-save properties. This means that the game adapts and creates characters based on the player's progress or specific conditions stored in the game-save data. This enhances gameplay by providing a more personalized and dynamic experience for players.
</p>

### Start Menu and Save/Load Features
<p> Players will now be greeted with a start menu upon entering the game. New characters can be made, and existing ones can be chosen. Data is updated and stored accordingly.
</p>

### In-Game Music
<p> Implemented the default sound player (that was used for final battle sound effect) and added in game music for the over world, battles, boss, and if the player dies. </p>

### Coin Collectables
<p> Added coins and a coin counter for players to collect. Coins are regenerated on save reloads for extra points for returning players. </p>

### Player Death Screen
<p> If the player reaches 0hp and tries to attack again, the game will end and they will be forced to quit. Previously, they could walk around the level and would be stuck. </p>

### Conversational Enemies
The player can have a conversation with any enemy using the GPT-3.5 model. An API interface was added for the OpenAI API to accomplish this.

## Updates

### Added Controller
<p> On the developer's side, a controller was added to handle and maintain various function calls as services. </p>

### Instances
<p> All references to players and enemies are now handled through instances of Player and Enemy, both of which are contained in the Game instance. This allows for better management and interaction between players, enemies, and the game world. </p>

## Bug Fixes

<p>- Kool-Aid man doesn't show up, but there is still a Collider there</p> <p>- Main menu stays open while playing the game</p> <p>- Chat window is covering up the Boss Battle splash screen</p> <p>- Boss battle splash screen doesn't disappear</p> <p>- Movement doesn't work correctly after exiting a battle</p>