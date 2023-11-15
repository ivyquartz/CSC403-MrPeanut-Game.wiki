## Main Menu

<p>
The main menu is a feature that allows players to access and interact with a menu upon loading the game. It provides several options for the players to interact with.
</p>

### &nbsp;&nbsp;&nbsp; Main-Menu Options
<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The main menu window form includes four options for the players to choose from: "New", "Continue", "Exit", and "Cosmetics." </p>
<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; These options allow users to create new save files, load existing save files, exit the game, or enter the cosmetics shop to choose their character and accessories. </p>

![Screenshot (227)](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/69388380/d1eed160-6752-47d6-9024-d25e7c2cac48)

## Create New Saves

<p> Players may create new adventures for themselves with this feature. This feature is accessed from the main menu's "New" option. When the player selects the "New" option, the game prompts them to enter a name for the new save file. Once the name is entered, the game creates a new save file and saves the current state of the game.</p>

![Screenshot (228)](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/69388380/b30e984a-af1a-42f6-813d-8480d59c0d3e)

## Load Existing Saves

<p> Players may continue their adventures with this feature. When the player selects the "Continue" option from the main menu, the game presents them with a list of available save files. The player can then select a save file to load, and the game loads the saved data and restores the game state. </p>

![Screenshot (229)](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/69388380/11f882bf-b2ae-4bf5-a5b9-0fe1c3de2a5e)

## Cosmetics Shop
Selecting "Cosmetics" from the main menu allows the user to choose a hat (or lack there of) for their character! On this screen you'll also find the Character Selection.
### Logical Flow
- The hats and their data are both stored in the CosmeticsResources.resx file. 
    - The images are stored with the naming scheme: "hat_{hatName}_image"
    - Their default data is stored as JSON serialized Hat.cs objects with the naming scheme: "hat_{hatName}"
- When the cosmetics shop is left, a playerImage.png is saved into the Saves folder which is used to render the player in the game with their customized cosmetics

### Screenshot
![image](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/26045099/0d1d429e-d9f7-48ac-8767-7b3551f3cabf)


## Character Selection

<p> When in the cosmetics shop, if the user selects "Choose Character", they will be put into the character customize menu and will be able to select which character they would like to play. Their options include Grimace, Mr. Peanut, Dr. Phil, and Pepsi Man. </p>

![image](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/80427077/e2e51f6f-1aac-4c90-a586-16f757fc4cff)

## Boss Progression

<p> Boss progression has been added to create a sense of accomplishment and challenge to the game. It allows players to progress through the game by defeating bosses. Each boss represents a milestone in the game's progression. </p>

## Quick-Start Menu

<p>
A quick-start menu may be accessed in the overworld by pressing the ENTER key. This will provide the player with a save option to update his or her progress.
</p>

## Improved Movement

<p> Players now have more control over their character, with the addition of diagonal movement. This makes the movement feel more fluid and natural, providing a better overall gameplay experience.</p>

## Dynamic Generation of Dungeons

<p> Every adventure will offer its own unique experience now, with dungeons generated at start-up with a random number of rooms, enemies, and coins.
</p>

## Coin Collectibles 

<p> Players are able to collect coins while progressing through the game. This will be shown as a small counter in the upper left-hand corner. </p> 

## Game Music

<p> Players can listen to an epic soundtrack while exploring the dungeon. There are different themes for battles, the overworld, and boss battles. </p>

## Conversational Enemies
### Usage
The player can have natural language conversations with enemies! Your chat history will be tracked as the dialogue goes on. When you exit a battle, the conversation will end.

### Logical Flow
- This is done using the OpenAI chat completions API the request and response structures/format are [detailed here in the OpenAI API Reference](https://platform.openai.com/docs/api-reference/chat/create)
- To interact with the API, a library called Refit by ReactiveUI was used. The structure for creating an API is [detailed here in the first section of the ReadMe](https://github.com/reactiveui/refit#refit-the-automatic-type-safe-rest-library-for-net-core-xamarin-and-net)
    - The method used for using automatic serialization and deserialization to query with a custom class and translate responses to a custom class is [detailed here](https://github.com/reactiveui/refit#dynamic-querystring-parameters)

![OpenAI_Integration_Chat_Diagram](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/26045099/dc7d55e2-7345-4e01-8a22-d69b408717af)

## Making Peace With Enemies
### Usage
The player can utilize the OpenAI chat completions to naturally talk to an enemy and convince them not to fight! This effectively "defeats" the enemy and offers a fun and interesting way to end battles other than mindlessly clicking attack.

### Logic
The peace-making feature utilizes OpenAI "tools" for chat completions. These tools basically allow the AI to execute a function when it determines that certain conditions provided by the developer have been met. The tools are nested in the chat completion query for every chat sent. These tools contain function names, parameters, and descriptions. The function I created is called makePeace and one of the parameters contains the AI's final response when it determines that peace conditions have been agreed on by both parties. As the AI is not perfect, strange occurrences can happen where it believes the conditions have been met before peace has properly been established. But most of the time the negotiations for peace are hilarious and entertaining!

![image](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/80854811/6a82c24b-5386-434f-ba39-20b0b253d377)


## Fleeing During Battles
<p> When the player is engaged in battle. They are presented with an additional action called "Flee" that, when clicked, allows players to leave during a battle if they are low on health or change their mind about fighting.

## Player Death
<p> If the player falls below 0 hp and tries to attack again, they will be killed and met with a "Game Over" screen. This will force the player to stop progression and exit the game. </p>
<img width="968" alt="death" src="https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/80427077/c46acf70-583b-4939-9621-000fe4e8d3b9">

## Enemy Death
### Usage
When the player defeats an enemy in battle, the enemy's image and label disappear from the battle form. The battle cannot be entered anymore and this is progress is kept through saves.

### Logic
A new function was created in the Level Form that hides the enemy image and label when the enemy's hp hits 0 or the AI calls the makePeace function.

## Battle Form Cosmetic Overhaul
<p> When the player engages in a battle, the pop-up battle form now clips the white background behind the player and enemy characters. The battle form background also features a new brick battleground area. In addition, the chat history window has been made transparent in order to show off the new battle background.

![image](https://github.com/ChrispyPeaches/Fall2020_CSC403_Project/assets/80854811/e05c84d6-f8f7-425a-9351-86581990d0cc)
