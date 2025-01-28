# AudioPlayer Class Documentation

## Introduction

The `AudioPlayer` class is designed to manage and control audio playback in an Android application. It utilizes the `MediaPlayer` class to play audio files, manage volume levels, and handle audio playback in a loop or once. The `SoundManager` enum is used to define the audio resources for the application.

### Key Features:
- Plays audio in a loop or just once.
- Controls volume for left and right audio channels.
- Resets and stops audio when needed.
- Releases resources when finished.

This class can be used in an Android application to handle background music or sound effects.

## Function Table

| Function            | Description                                                                                          |
|---------------------|------------------------------------------------------------------------------------------------------|
| [`play()`](#play)          | Starts playing the audio if it's not already playing.                                                |
| [`stop()`](#stop)          | Stops the audio playback and resets to the beginning.                                                |
| [`release()`](#release)    | Releases the resources used by the `MediaPlayer`.                                                   |
| [`setVolume()`](#setVolume) | Sets the volume for both the left and right audio channels.                                          |
| [`setVolumeLevel()`](#setVolumeLevel) | Sets the volume to a specific level for both channels.                                               |
| [`playOnce()`](#playOnce)   | Plays the audio only once, stopping automatically when finished.                                      |

## Detailed Function Descriptions

### [`play()`](#play)

The `play()` function starts the audio playback. If the audio is already playing, it will not do anything. This ensures that the audio is only started once.

#### Inputs:
- None

#### Outputs:
- Starts audio playback if the audio is not currently playing.

---

### [`stop()`](#stop)

The `stop()` function stops the audio playback and resets it to the beginning. It pauses the audio and seeks to the start position.

#### Inputs:
- None

#### Outputs:
- Stops the audio playback and resets the position to the start.

---

### [`release()`](#release)

The `release()` function releases the resources used by the `MediaPlayer`. This is important for freeing up memory once the media player is no longer needed.

#### Inputs:
- None

#### Outputs:
- Releases the `MediaPlayer` resources, freeing up memory.

---

### [`setVolume()`](#setVolume)

The `setVolume()` function adjusts the volume for both the left and right audio channels. The values for volume should be between `0.0f` (mute) and `1.0f` (full volume).

#### Inputs:
- `leftVolume` (Float): Volume level for the left audio channel.
- `rightVolume` (Float): Volume level for the right audio channel.

#### Outputs:
- Sets the volume for both channels.

---

### [`setVolumeLevel()`](#setVolumeLevel)

The `setVolumeLevel()` function sets a specific volume level for both audio channels, ensuring the value is between `0.0f` and `1.0f`. This allows you to set a single volume level instead of adjusting left and right separately.

#### Inputs:
- `volumeLevel` (Float): A value between `0.0f` and `1.0f` that sets the volume for both channels.

#### Outputs:
- Sets the same volume for both left and right audio channels.

---

### [`playOnce()`](#playOnce)

The `playOnce()` function plays the audio once and stops when finished. It resets the `MediaPlayer` to the beginning and removes the listener to prevent memory leaks.

#### Inputs:
- None

#### Outputs:
- Plays the audio once, stops it when finished, and releases the resources.

---
