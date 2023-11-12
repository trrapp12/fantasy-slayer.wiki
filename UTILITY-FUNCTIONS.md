# UTILITY FUNCTIONS <br/>


This document provides documentation for a collection of JavaScript functions designed for dice rolling activities and score calculations.


---

## Functions <br/>

1. `getDiceRollArray(totalDiceCount, diceSides)`
Generates an array of random dice rolls.

* **Parameters:**
  * `totalDiceCount` (Number): The total number of dice to roll.
  * `diceSides` (Number): The number of sides on each die.
* **Returns:** An array (Number[]) representing the result of each die roll.
* **Example Usage:**

```
javascript

let diceRolls = getDiceRollArray(5, 6); // Rolls 5 six-sided dice

```
<br/>

2. `renderDicePlaceHolderArray(totalDiceCount)`
Creates an HTML representation of dice placeholders.

* **Parameters:**
  * `totalDiceCount` (Number): The total number of dice placeholders to create.
* **Returns:** A string (String) containing HTML elements for each dice placeholder.
* **Example Usage:**

```
javascript
let diceHTML = renderDicePlaceHolderArray(3);
document.body.innerHTML = diceHTML; // Renders 3 dice placeholders in the body of the webpage
```

<br/>

3. `renderDefenseDicePlaceHolderArray(totalDiceCount)`
Creates an HTML representation of defensive dice placeholders.

* **Parameters:**
  * `totalDiceCount` (Number): The total number of defensive dice placeholders to create.
* **Returns:** A string (String) containing HTML elements for each defensive dice placeholder.
* **Example Usage:**

```
javascript

let defenseDiceHTML = renderDefenseDicePlaceHolderArray(4);
document.body.innerHTML = defenseDiceHTML; // Renders 4 defensive dice placeholders
```

<br/>

4. `hasDuplicates(arr)`
Checks if an array contains duplicate values.

* **Parameters:**
  * `arr` (Array): The array to check for duplicates.
* **Returns:** A boolean (Boolean) indicating whether duplicates were found.
* **Example Usage:**

```
javascript

let hasDups = hasDuplicates([1, 2, 3, 2]); // Returns true

``` 
<br/>


5. `calculateEnhancedScore(obj, arr)`
Calculates an enhanced score based on given criteria.

* **Parameters:** <br/>
  * `obj` (Object): An object representing frequency of numbers.<br/>
  * `arr` (Array): An array of numbers.<br/>
* **Returns:** A number (Number) representing the calculated score.<br/>
* **Example Usage:**<br/>

```
javascript

let score = calculateEnhancedScore({2: [2, 2]}, [2, 3, 4]);
console.log(score); // Logs the calculated score

```

<br/>

---

## Exports <br/>
The functions are exported for use in other modules:<br/>

```
javascript

export { 
    calculateEnhancedScore, 
    getDiceRollArray, 
    hasDuplicates, 
    renderDicePlaceHolderArray, 
    renderDefenseDicePlaceHolderArray 
};

```