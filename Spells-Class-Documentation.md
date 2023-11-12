# Spells Class Documentation <br/>

This documentation outlines the **`Spells`** class found in a JavaScript application, which is designed to manage spell-related functionalities in a game. The class interacts with game characters, handles spell card mechanics, and manages the game's audio elements.<br/>

#### Overview<br/>
The Spells class is primarily focused on managing spell cards used by characters in the game. It includes methods for shuffling and picking cards, rendering them on the UI, handling spell effects during gameplay, and managing audio for spell-related actions.<br/>

#### Usage<br/>
To use the Spells class, import it along with necessary audio functions from **`audio.js`**. Then, create an instance of the Spells class by passing in character and opponent objects.<br/>

```
javascript

import Spells from './path_to_Spells.js';
// Create a new instance
let spells = new Spells(character, opponent);

```

### Class Methods
**`constructor(character, opponent)`**<br/>
Initializes a new instance of the Spells class.<br/>

* Parameters:<br/>
  * `character`: The character using the spells.<br/>
  * `opponent`: The opponent character.<br/>
<br/>

`shuffleArr(arr)`<br/>
Shuffles an array (typically of cards) and returns the shuffled array.<br/>

* Parameters:<br/>
  * `arr`: An array to be shuffled.<br/>
<br/>

`pickThreeCards(arr)` <br/>
Picks and removes the first three elements from an array.<br/>

Parameters:<br/>
 * `arr`: An array from which the first three elements are picked and removed.<br/>
<br/>

`renderCards(arr)` <br/>
Converts an array of card objects into HTML elements for rendering.<br/>

Parameters:<br/>
* `arr`: An array of card objects.<br/>
<br/>
 
`appendCards(cards)` <br/>
Appends rendered cards as HTML to a parent div in the DOM.

Parameters:<br/>
* `cards`: String of HTML representing cards.<br/>
<br/>

`removeAppendedCards()` <br/>
Removes the appended cards from the DOM.<br/>
<br/>

`handleCardChoice(hero, arr, villain, render, handleSpellDeath)` <br/>
Handles the logic when a card is chosen by the player.<br/>

Parameters:<br/>
* `hero`: The player's character.<br/>
* `arr`: The array of cards.<br/>
* `villain`: The opponent character.<br/>
* `render`: A function to render the game state.<br/>
* `handleSpellDeath`: A function to handle character death due to a spell.<br/>
<br/>

`setCardChoiceHandler(handler, callback)` <br/>
Sets up event listeners for card choices.<br/>

Parameters:<br/>
* handler: Function to handle card choice events.<br/>
* callback: Callback function to execute after a card choice.<br/>
<br/>

### Importing Audio <br/>

The class imports audio-related functions and variables:<br/>

* `spellAudio`: Audio played for spell actions.<br/>
* `backGroundAudio`: Background audio.<br/>
* `isPlaying`: Checks if an audio is playing.<br/>
* `playAudio`: Function to play audio.<br/>

<br/>

This documentation provides a general overview of the Spells class and its functionalities. For more detailed implementation, refer to the source code.<br/>