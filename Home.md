
![nyp_logo](https://github.com/user-attachments/assets/d9a2b017-0e98-4f9a-b097-9cbccb02a844)


# Introduction

Welcome to the comprehensive handbook for setting up your development station to program and develop applications for the Temi robot. This handbook aims to provide you with the essential tools and knowledge needed to successfully connect your PC to Temi. With this, we will guide you into creating your first basic application and teach you the core concepts needed for using the [Robotemi SDK](https://github.com/robotemi/sdk). 

For developing purposes, it is highly recommended to use a version 3 Temi and not version 2. The version 2 has a lot of issues which made developing applications for it very inconvenient. While there are work arounds for using the version, as of the current version of this document there is no inclusion of these work arounds. While it is still possible to work with the version 2, the focus of this documentation is for the version 3.

# Main Applications
- [Quiz with Temp](https://github.com/eber0042/Quiz-with-Temp)
- [Library](https://github.com/eber0042/Library)
- [OH2024](https://github.com/eber0042/OH2024)
- [TemiTourV2](https://github.com/eber0042/TemiTourV2)

# Sub Applications
- [Quiz with Temi](https://github.com/eber0042/Quiz-with-Temi)
- [TemiTour](https://github.com/eber0042/TemiTour)
- [greetmi](https://github.com/eber0042/greetmi)

# Test Applications
- [TemiBlueTooth](https://github.com/eber0042/TemiBlueTooth)
- [emotiondetection](https://github.com/eber0042/emotiondetection)
- [temisdkframe](https://github.com/eber0042/temisdkframe)

To effectively understand this guide, it is recommended to have some computer literacy skills as well as a basic understanding of code. While a background in coding is not necessary, the more knowledge you have, the better.

When setting up an application it is important to understand up permissions on Temi Robots works. Please go to [here](https://github.com/robotemi/sdk/wiki/permission) to find out more information on how to add permission to an application. To give permission to an application goto `Apps & Permissions -> Permissions` and grant permission for each option as needed.

You can learn how to set up OpenCV for your application [here](https://docs.opencv.org/4.x/d5/df8/tutorial_dev_with_OCV_on_Android.html).

---
## Naming Rules for Resource Names

1. **Use Lowercase Letters:**
   - Resource names must be in lowercase letters. Uppercase letters are not allowed.

2. **Use Underscores as Separators:**
   - Use underscores (`_`) to separate words in resource names. Spaces are not allowed. For example:
     - Valid: `welcome_message`
     - Invalid: `WelcomeMessage`, `welcome message`

3. **No Special Characters:**
   - Avoid using special characters (e.g., `@`, `#`, `!`, etc.) in resource names. Only letters, numbers, and underscores are permitted.

4. **Start with a Letter:**
   - Resource names should start with a letter (a-z). They cannot start with a number or an underscore.

5. **Avoid Reserved Words:**
   - Avoid using reserved words or keywords used by the Android framework or Java/Kotlin programming languages as resource names.

6. **Descriptive Names:**
   - Choose descriptive names that clearly indicate the purpose or content of the resource. This makes your code more readable and maintainable. For example:
     - Use `button_submit` instead of `btn1`.

7. **Consistency:**
   - Maintain consistency in naming conventions throughout your project. If you choose a specific style (e.g., using underscores), use it consistently across all resource names.


## Programming Languages and Prerequisites

This handbook utilizes two programming languages: **Java** and **Kotlin**. To get started, there are a few prerequisites:  
- **PC**: The required software packages can only be installed on this platform.  
- **Software**: 
  - Install **Android Studio**.
  - Install a platforming tool to set up daemons for connecting your PC to the Temi robot.

Detailed installation instructions for each software package will be provided in subsequent sections. Additionally, recommended resources and tutorials are included to reinforce your understanding.

## Key Terms and Concepts

### Composables in Android Studio  
A **composable** defines a function that generates a User Interface (UI) element, such as buttons or text displays.

### UI Orientation Terms  
- **Start**:  
  - In a left-to-right layout (e.g., English), start refers to the **left side**.  
  - In a right-to-left layout (e.g., Arabic), start refers to the **right side**.

- **End**:  
  - In a left-to-right layout, end refers to the **right side**.  
  - In a right-to-left layout, end refers to the **left side**.

This ensures UI elements respect the reading direction of the language.

### Key Definitions  

1. **Parameter**:  
   A variable passed into a function to allow the function to accept input.  
   Example: A function that displays a greeting can use a name parameter to customize the text shown.

2. **Property**:  
   Represents a characteristic or attribute of an object or class (e.g., color or size of UI elements).

3. **Parent Container**:  
   A layout element that holds other UI elements (its children).  
   Example: A `Column` can act as a parent container for multiple text and button elements.

4. **Local**:  
   A variable or value that exists within a specific scope, providing context for composables.

5. **Class**:  
   A blueprint for creating objects, defining their properties and behaviors.

6. **Object**:  
   A specific instance of a class, representing an entity with defined attributes.

---

## Recommended Learning Resources

To enhance your understanding on developing on Android Studio, visit:  
[Android Studio Training Courses](https://developer.android.com/courses/)  

### Suggested Course
- **Android Basics with Compose**:  
  Learn the fundamentals of making applications in Android Studio.

---

With this handbook in hand, you are now equipped to embark on your journey of developing applications for the Temi robot!

```kotlin
package com.temi.demotemi

import android.content.Context
import android.media.MediaPlayer

// Class responsible for managing audio playback
class AudioPlayer(context: Context, private val soundManager: Int) {
    // MediaPlayer instance initialized with the provided sound resource
    private val mediaPlayer: MediaPlayer = MediaPlayer.create(context, soundManager).apply {
        isLooping = true  // Set looping to true so the audio repeats automatically
    }

    // Function to start playing the audio
    fun play() {
        // Check if the audio is not already playing before starting playback
        if (!mediaPlayer.isPlaying) {
            mediaPlayer.start()
        }
    }

    // Function to stop the audio playback and reset it to the beginning
    fun stop() {
        if (mediaPlayer.isPlaying) {
            mediaPlayer.pause()      // Pause the playback
            mediaPlayer.seekTo(0)    // Reset the playback position to the start
        }
    }

    // Function to release resources held by the MediaPlayer when no longer needed
    fun release() {
        mediaPlayer.release()        // Free the MediaPlayer resources
    }

    // Function to set the volume for left and right channels individually
    fun setVolume(leftVolume: Float, rightVolume: Float) {
        mediaPlayer.setVolume(leftVolume, rightVolume)  // Adjust the left and right volume levels
    }

    // Function to set the volume to a specific level for both channels
    fun setVolumeLevel(volumeLevel: Float) {
        // Ensure the provided volume level is within the valid range (0.0 to 1.0)
        val volume = volumeLevel.coerceIn(0.0f, 1.0f)
        mediaPlayer.setVolume(volume, volume)  // Apply the same volume level to both channels
    }

    // Function to play the audio once (no looping)
    fun playOnce() {
        mediaPlayer.isLooping = false  // Disable looping
        mediaPlayer.seekTo(0)         // Reset the playback position to the start

        mediaPlayer.start()           // Start playback

        // Set a listener to perform actions when playback is complete
        mediaPlayer.setOnCompletionListener { mp ->
            mp.seekTo(0)              // Reset the playback position to the start
            mp.setOnCompletionListener(null)  // Remove the listener to avoid memory leaks
            mp.release()              // Release the MediaPlayer resources
        }
    }
}
```
