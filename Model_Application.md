# Adding a Model to an Application

As was talked about in the previous section, Android Studio uses a **View**, **ViewModel**, **Model** method for organizing code. For the majority of applications, there will be no need to add new views and viewmodels. However, there may be a need to add new models. 

For context, models are added into a program when there is a need for a distinct class to be used. In the previous code, we added the `RobotController`, which is considered a model. This model is used to handle everything needed for the Temi. The **ViewModel** then functions, such as speaking or moving, to get the Temi to do something. 

By separating the model from the ViewModel, it helps manage and improve the readability of the code. Hence, for this section, we will be adding a new model into the application.

The model that we will be adding is called the **AudioPlayer**. As per the name, the audio player is used to play and manage audio within the application that is outside of the Temi talking. If you want to play music, sound effects, and so on, this model will handle it.

## Step 1: Create the Model

The first step is to create a model in the project file, repeating the same process as was done in [Formatting an Application](Format_Application). Ensure you use a `class` and name the file `AudioPlayer`. If you are not sure how this is done, please review **Step 3** from [Formatting an Application](Format_Application).

## Step 2: Add the AudioPlayer Code

Within the new `AudioPlayer` model, add the following code. For more information on what it can do, go to [AudioPlayer](AudioPlayer):

```kotlin
package com.temi.demotemi

import android.content.Context
import android.media.MediaPlayer

class AudioPlayer(context: Context, private val soundManager: Int) {
    private val mediaPlayer: MediaPlayer = MediaPlayer.create(context, soundManager).apply {
        isLooping = true  // Set looping to true so it repeats automatically
    }

    // Function to play the audio
    fun play() {
        if (!mediaPlayer.isPlaying) {
            mediaPlayer.start()
        }
    }

    // Function to stop the audio and reset to the beginning
    fun stop() {
        if (mediaPlayer.isPlaying) {
            mediaPlayer.pause()
            mediaPlayer.seekTo(0)
        }
    }

    // Function to release the media player resources
    fun release() {
        mediaPlayer.release()
    }

    // Function to set the volume (value between 0.0f and 1.0f for both left and right channels)
    fun setVolume(leftVolume: Float, rightVolume: Float) {
        mediaPlayer.setVolume(leftVolume, rightVolume)
    }

    // Function to set the volume to a specific level (for example, 0.5 for 50% volume)
    fun setVolumeLevel(volumeLevel: Float) {
        val volume = volumeLevel.coerceIn(0.0f, 1.0f)  // Ensure the value is between 0.0 and 1.0
        mediaPlayer.setVolume(
            volume,
            volume
        )  // Set the same volume for both left and right channels
    }

    // Function to play the audio only once
    fun playOnce() {
        // Reset looping and seek to the beginning
        mediaPlayer.isLooping = false
        mediaPlayer.seekTo(0)

        // Start the audio
        mediaPlayer.start()

        // Stop the media player when playback is complete
        mediaPlayer.setOnCompletionListener { mp ->
            mp.seekTo(0) // Reset to the beginning
            mp.setOnCompletionListener(null) // Remove listener to avoid memory leaks
            mp.release() // Release the media player to free resources
        }
    }
}

```

## Step 3: Add a Sound File

The next step is to add a sound file into the application and create a system within the `AudioPlayer` to access that audio file. The audio file used in this demonstration can be found [here](https://github.com/eber0042/TemiExtensions/tree/main/resources/audio/doc_audio). This file was created using [JummBox](https://jummb.us/#j6N07Unnamedn310s0k0l00e03t2ma7g0fj07r1O_U00000000i0o321T1v0pub2f163q050Oa1d230A0F1B8Q0000Pe600R0000E1c079T5v0pud1f0000q0B1820Oa1d230HXzzrrrqiii9998h0E1c0baT1v0pub2f163q050Oa1d230A0F1B8Q0000Pe600R0000E1c079T4v0puf0f1a0q050Oa1z6666ji8k8k3jSBKSJJAArriiiiii07JCABrzrrrrrrr00YrkqHrsrrrrjr005zrAqzrjzrrqr1jRjrqGGrrzsrsA099ijrABJJJIAzrrtirqrqjqixzsrAjrqjiqaqqysttAJqjikikrizrHtBJJAzArzrIsRCITKSS099ijrAJS____Qg99habbCAYrDzh00E0c0b4h400000000h4g000000014h000000004h400000000p1QFAul4sChM97i8W178As0hQOc1jefOqgds00iZcz21BQ3bE6ng8M0). Note that you do not have to use this MP3 file; any MP3 file will do for this demonstration.

### Navigating the Project

1. Go to the project icon and navigate through **app -> res**.

![model](https://github.com/user-attachments/assets/c20a7455-3497-4845-90f4-a3c2b16048a7)

2. Right-click on the **res** folder to open a context window.
3. In the context window, select **New** and then **Android Resource Directory**.

![model1](https://github.com/user-attachments/assets/a5400b02-d804-4bbe-a463-e140ae3fda5d)

4. In the section that says **Resource Type** (second input box from the top), click on it and in the expanded menu, select **raw**. Then, click **OK**.

This will create a **raw** file in the directory which will be used to store MP3 and MP4 files the project may have.

![model2](https://github.com/user-attachments/assets/e128a896-f33b-4278-8058-373b9919f6ee)

5. In your file explorer, find the audio file mentioned earlier (or any audio file of your choice). Use **CTRL+C** to copy the file from the directory into the **raw** folder in Android Studio. Please make sure to use all lowercase letters and no spaces when naming the file. If you do not, the file name will not be valid and will need to be changed.

6. To change the name, right-click on the resource in question to expand the context menu. In the context menu, select **Refactor**, then **Rename**. This will allow renaming.

For organization, the recommended naming convention is to use the category of the resource followed by its name. For example, the audio file we are adding could be called `background_music_cool_music`.

![model3](https://github.com/user-attachments/assets/b4d8bed6-770c-48d8-83d0-7ca0d121e366)

This same process can be used for images and GIFs, but instead of needing to create a new file, you can add them to the **drawable** folder found under **res**.

## Step 4: Implement the Audio Management System

With an audio file ready for use, we need to go back to the **AudioPlayer Model** previously created and add the system for managing music. The method used will involve utilizing an enum to attach the audio files needed. This system can be expanded as necessary. 

Add the following code above the `AudioPlayer` class in the `AudioPlayer` Model:

```kotlin
enum class soundManager(val mediaResId: Int) {
    themeMusic(R.raw.background_music_cool_music)
}
```

## Step 5: Create a Media Player in `MainViewModel`

Next, navigate to the `MainViewModel` and add the code below. This will allow the creation of a media player that handles one audio type. If you need more audio types, create additional variables and store the media players. You can then use the function inside the `AudioPlayer` Model to control the sound.

```kotlin
private val themeMusic = AudioPlayer(context, SoundManager.THEME_MUSIC.mediaResId)

init{
    themeMusic.play()
}
```

The **init** block is used to run code when the application is first started.

## Congratulations!

You have successfully added your first model into the application. If you run the application and everything was done correctly, you should now hear audio playing in the background.

