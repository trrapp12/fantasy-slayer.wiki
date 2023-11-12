# Audio.js

This documentation provides an overview and usage guide for a JavaScript module designed for audio management in web applications. The module includes functions for playing, pausing, checking, and adjusting the volume of audio clips.

--- 

## Module Exports

The module exports the following audio clips and functions:

`spellAudio`: An audio clip for spell effects.<br/>
`backGroundAudio`: An audio clip for background music.<br/>
`outTroAudio`: An audio clip for outro or end sequences.<br/>

---

## Functions 

1. `isPlaying(audio)`
Checks if the specified audio node is currently playing.

* **Input:** The audio node to check.
* **Output:** Boolean (true if playing, false otherwise).
* **Side Effects:** None. Used for logic checks only.

2. `playAudio(audioNodeToPlay, currentAudioNode)`
Plays a specified audio node and manages the switching off of another audio node if it's currently playing.

* **Input:**
  * `audioNodeToPlay`: The audio node you want to play.
  * `currentAudioNode`: The current audio node that might need to be switched off.
* **Output:** None.
* **Side Effects:** Manages the playing states of two audio nodes.

3. `playGameMusic()`
Sets up background music to play at specified intervals, toggling between backGroundAudio and spellAudio.

* **Input:** None. Uses playAudio as a callback.
* **Output:** None.
* **Side Effects:** Toggles music on and off at intervals.

4. `stopAllAudio()`
Pauses and resets all audio nodes found in the document.

* **Input:** None.
* **Output:** None.
* **Side Effects:** Silences all audio events. <br/>

5. `setAudioVolume(audio, volume)`
Dynamically adjusts the volume of the specified audio node.

* **Input:**
  * `audio`: The audio node to adjust.
  * `volume`: A numeric value between 0 and 1 representing the desired volume level.
* **Output:** None.
* **Side Effects:** Adjusts the volume of the specified audio node.
Usage Example

```
javascript

import { spellAudio, playAudio, setAudioVolume } from './audioModule';

// Play spell audio
playAudio(spellAudio);

// Adjust volume of spell audio
setAudioVolume(spellAudio, 0.5);

```

---

## Notes <br/>

* This module assumes the presence of audio files in the specified paths.
* The `playGameMusic` function is designed specifically for a gaming context where background music and spell effects alternate.
* The volume for audio nodes can range from 0 (muted) to 1 (maximum volume).