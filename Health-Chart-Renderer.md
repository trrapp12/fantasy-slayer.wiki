# Health Chart Renderer
This documentation provides an overview of the Health Chart Renderer JavaScript code. The code is designed to create and update a circular health bar in an SVG format, primarily for use in gaming or similar applications where health or status indicators are needed.<br/>

---

## Overview <br/>
The Health Chart Renderer script dynamically generates a circular health bar based on current and total health values. It uses SVG to render the health bar and applies visual effects like color changes and a glow effect to indicate different health states.<br/>

---

## Functions
`glowEffectCodeBlock(health, originalHealth)`<br/>
* **Purpose:** Determines whether a glow effect should be applied based on the current health in comparison to the original health.
* **Parameters:**<br/>
  * `health`: Current health value.
  * `originalHealth`: The original or maximum health value.
* **Returns:** A string indicating the glow effect state (url(#glow) for on, an empty string for off).<br/>
<br/>

`setColor(health, originalHealth)`<br/>
* **Purpose:** Sets the color of the health bar based on the current health status.
* **Parameters:**<br/>
  * `health`: Current health value.
  * `originalHealth`: The original or maximum health value.
* **Returns:** A hexadecimal color code as a string.<br/>
<br/>

`findRadius(circumference)`<br/>
* **Purpose:** Calculates the radius of the circle based on its circumference.
* **Parameters:**<br/>
  * `circumference`: The circumference of the circle.
* **Returns:** The radius of the circle.<br/>
<br/>

`findCircumference(containerWidth)`<br/>
* **Purpose:** Calculates the circumference of the circle based on the container width.<br/>
* **Parameters:**<br/>
  * `containerWidth`: Width of the container holding the circle.<br/>
* **Returns:** The circumference of the circle.<br/>
<br/>

`renderHealthChart(currentHealthForBar, totalHealth)`<br/>
* **Purpose:** Renders the initial SVG health chart.<br/>
* **Parameters:**<br/>
  * `currentHealthForBar`: Current health value.<br/>
  * `totalHealth`: Total health value.<br/>
* **Returns:** SVG string representing the health bar.<br/>
<br/>

`updateHealthChart(currentHealthForBar, totalHealth)`<br/>
* **Purpose:** Updates the SVG health chart based on new health values.<br/>
* **Parameters:**<br/>
  * `currentHealthForBar` : Current health value.<br/>
  * `totalHealth` : Total health value.<br/>
* **Behavior:** Updates the SVG element's attributes to reflect the new health values.<br/>

---

## Usage<br/>
1. Rendering the Chart: Call renderHealthChart with the current and total health values to generate the SVG health bar.<br/>
2. Updating the Chart: Use updateHealthChart to modify the health bar based on changes in health values.<br/>
<br/>

---

## Notes

* The script includes commented-out code for future enhancements, such as dynamic sizing and aspect ratio calculations, which may be useful for mobile responsive design.<br/>
* Circumference calculation is critical for ensuring the health bar forms a complete circle.<br/>
* The script uses SVG's path element to draw the health bar and applies transitions for smooth visual updates.<br/>
<br/>
This documentation provides a basic guide to using and understanding the Health Chart Renderer script. For more specific use cases or modifications, refer to the code comments and SVG documentation.