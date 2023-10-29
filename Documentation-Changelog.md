# Version 1.5.0 Changelog
=======================

## New Features
-------------

### Dynamic Generation of Players/Enemies
<p> The game now dynamically generates players and enemies based on game-save properties. This means that the game adapts and creates characters based on the player's progress or specific conditions stored in the game-save data. This enhances gameplay by providing a more personalized and dynamic experience for players.
</p>

### Start Menu and Save/Load Features
<p> Players will now be greeted with a start menu upon entering the game. New characters can be made, and existing ones can be chosen. Data is updated and stored accordingly.
</p>

## Updates
--------

### Added Controller
<p> On the developer's side, a controller was added to handle and maintain various function calls as services. </p>

### Instances
<p> All references to players and enemies are now handled through instances of Player and Enemy, both of which are contained in the Game instance. This allows for better management and interaction between players, enemies, and the game world. </p>

Bug Fixes
----------

### Kool-Aid man doesn't show up, but there is still a Collider there
### Main menu stays open while playing the game
### Chat window is covering up the Boss Battle splash screen
### Boss battle splash screen doesn't disappear
### Movement doesn't work correctly after exiting a battle
### Movement only allows for up, down, left, and right inputs