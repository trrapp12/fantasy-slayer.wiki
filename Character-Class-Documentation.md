# Character Class Documentation <br/>
<br/>

#### Overview<br/>
The Character class in this JavaScript module is designed to represent characters in a gaming context, with features for dice-based gameplay and health management. This documentation provides an overview of the class methods and their functionalities.<br/>
<br/>

---

### Class: Character<br/>

#### Constructor: Character(data, spells = null)<br/>
Initializes a new instance of the Character class.<br/>
<br/>

`data`: An object containing character properties.<br/>
`spells`: An optional array of spells.<br/>
<br/>

---

#### Methods<br/>
<br/>

`getIndexesOfDiceScoreMatches(arr)`<br/>

**Purpose:** Retrieves indices of matching dice scores for visual highlight.<br/>
**Input:** arr (Array) - Array of dice scores.<br/>
**Output:** Array of indices.<br/>
**Side Effects:** Returns a sorted array of indices.<br/>
<br/>

`setDefendDiceHTML()`<br/>

**Purpose:** Generates and displays HTML for the character's defensive dice roll.<br/>
**Input:** None.<br/>
**Output:** HTML string.<br/>
**Side Effects:** Updates defend dice visuals.<br/>
<br/>

`getDiceHTML()`<br/>

**Purpose:** Handles the process of rolling offensive dice and updating the UI.<br/>
**Input:** None.<br/>
**Output:** Logic and HTML.<br/>
**Side Effects:** Displays dice roll and relevant UI updates.<br/>
<br/>

`renderMultiplesForFlyOutMessage(obj)`<br/>

**Purpose:** Creates a string representation of dice score matches.<br/>
**Input:** obj (Object) - Object with dice score data.<br/>
**Output:** String representation of matches.<br/>
**Side Effects:** Generates a message string.<br/>
<br/>

`resetMultiplesForFlyOutMessage()`<br/>

**Purpose:** Resets the message for flyout displays.<br/>
**Input:** None.<br/>
**Output:** None.<br/>
**Side Effects:** Resets internal state.<br/>
<br/>

`takeDamage(attackScoreArray, defendDiceScore)`<br/>
<br/>
**Purpose:** Calculates and applies damage based on attack and defense.<br/>
**Input:**
* `attackScoreArray (Array)` - Dice scores for the attack.<br/>
* `defendDiceScore (Array)` - Dice scores for the defense.<br/>
**Output:** String representation of damage calculation.<br/>
**Side Effects:** Updates health, death status, and turn count.<br/>
<br/>

`renderCharacter()`<br/>

**Purpose:** Renders character-related information and stats.<br/>
**Input:** None.<br/>
**Output:** HTML content.<br/>
**Side Effects:** Displays character data and state.<br/>
<br/>

#### Example Usage

```
javascript

const heroData = {
    name: "Aragorn",
    strength: 10,
    intelligence: 8,
    // ... other properties
};

const aragorn = new Character(heroData);
aragorn.getDiceHTML();

```

---

### Import Statements<br/>
<br/>

This class relies on various utility functions and components imported from other modules:<br/>

```
javascript

import { 
    calculateEnhancedScore, 
    getDiceRollArray, 
    hasDuplicates, 
    renderDicePlaceHolderArray, 
    renderDefenseDicePlaceHolderArray,
} from "./utils.js";

import {
    renderHealthChart,
    updateHealthChart
} from "./render-health-chart.js";

```

<br/>

---

## Conclusion<br/>
<br/>

The Character class provides a comprehensive set of functionalities for representing and managing characters in dice-based games, with a focus on health and attack mechanics. This documentation aims to offer a clear understanding of its usage and capabilities.