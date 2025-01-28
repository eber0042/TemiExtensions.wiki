# Setting up the RobotController

In the last section, we set up a method for transferring data between the view and the viewmodel. Now, we need to establish communication between the model and the viewmodel. The model we are referring to is the **RobotController**, which allows us to access all features related to Temi, such as making it talk and moving it.

## 1. Accessing Temi's Speech Capabilities

First, navigate to the `RobotController.kt` file in your application. Above the `init{}` block inside the `RobotController` class, add the following code to enable Temi to talk. 

**Note:** For more information on what can be added to the RobotController, check out the [Temi SDK](https://github.com/robotemi/sdk).

```kotlin
//-------------------ACTIONS
public fun speak(speech: String, haveFace: Boolean = true) {
    val request = TtsRequest.create(
        speech = speech,
        isShowOnConversationLayer = false,
        showAnimationOnly = haveFace,
        language = TtsRequest.Language.EN_US
    )

    // Need to create TtsRequest
    robot.speak(request)
}
//-------------------
```

Inside the `init{}` block, add the following code. When Temi is ready, it will say "Hello". This will allow you to control Temi with basic actions. However, to enable more dynamic interactions, you need to utilize listeners.

```kotlin
init{
    viewModelScope.launch {
        robot.isReady.collect() { ready ->
            if (ready) {
                robot.speak("Hello")
            }
        }
    }
}
```

## 2. Adding a Listener

Currently, the `RobotController` has one listener in place, the `OnRobotReadyListener`, which allows it to gather data. To make the system more responsive, we need to add a listener.

For this demonstration, we will add a `TtsListener`, which will track the current state of Temi's speech. This is crucial because the code doesn't know when Temi finishes talking. Without this, if `talk` is called again, it would overwrite what Temi was supposed to say.

To add this listener:

1. In the `viewmodel`, add a new line to make Temi speak after the "Hello".
2. You will notice that Temi will no longer say "Hello" and will immediately proceed to the next line of dialogue.

```kotlin
init{
    viewModelScope.launch {
        robot.isReady.collect() { ready ->
            if (ready) {
                robot.speak("Hello")
robot.speak("Bye")
            }
        }
    }
}
```

## 3. Implementing the Listener Interface

To begin adding a listener, you must include an interface for it in the `RobotController` class. Once you've done this, the `RobotController` class will be underlined in red. Hover over the red underlined text and select "Implement member". In the menu that appears, click "OK". 

This process connects Temi's data output to the class. The override function provided will allow you to handle how data is used when the value changes:

```kotlin
class RobotController():
    OnRobotReadyListener,
        Robot.TtsListener // Add interface
{
// Other code is here
override fun onTtsStatusChanged(ttsRequest: TtsRequest) {
    TODO("Not yet implemented")
}
}
```

## 4. Setting Up Variables for Communication

Next, set up the necessary variables to enable communication between the model and the viewmodel. This process is similar to what was done between the view and the viewmodel.

Above the `RobotController` class, add the following enum. This will help distinguish Temi's current state when it is talking:

```kotlin
data class TtsStatus(val status: TtsRequest.Status)
```

Next, add the following variables inside the `RobotController` class:

```kotlin
private val _ttsStatus = MutableStateFlow( TtsStatus(status = TtsRequest.Status.PENDING) )
val ttsStatus = _ttsStatus.asStateFlow()
```

## 5. Adding the Listener to the Robot Instance

In the `init{}` block of the `RobotController`, you will need to add the listener to the robot instance within the application.

```kotlin
init {
robot.addOnRobotReadyListener(this)
robot.addTtsListener(this)
        }
```

## 6. Handling Data Changes in the Override Function

Once you've implemented the listener, the override function will appear. Change the code to match the following. This will ensure that whenever the status of Temi changes, it updates the variable that stores the current state:

```kotlin
    override fun onTtsStatusChanged(ttsRequest: TtsRequest) {
//        Log.i("onTtsStatusChanged", "status: ${ttsRequest.status}")
        _ttsStatus.update {
            TtsStatus(status = ttsRequest.status)
        }
    }
```

## 7. Modify the Speak Function to Wait for Completion

Now, let's modify the `speak` function in the `RobotController`. The function should only exit once the `TtsListener` we set up has finished processing. **Note:** You will need to add an import for the `delay` function.

```kotlin
public suspend fun speak(speech: String, haveFace: Boolean = true) {
    val request = TtsRequest.create(
        speech = speech,
        isShowOnConversationLayer = false,
        showAnimationOnly = haveFace,
        language = TtsRequest.Language.EN_US
    )

    // Need to create TtsRequest
    robot.speak(request)

    while(ttsStatus.value.status != TtsRequest.Status.COMPLETED) {
        delay(100L)
    }
}
```

## 8. Running the Application

When you run the application, Temi will first say "Hello" and then "Bye". Keep in mind that while the steps for adding listeners are generally the same, there are slight differences in their implementation due to the type of data each listener returns.

In the final version of the `RobotController`, most listeners have already been implemented. While there are still a few that could be added, the existing ones are more than sufficient for building nearly any application you need for Temi.

## Final Code

### Final ViewModel Code

```kotlin
package com.temi.demotemi

import android.content.Context
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import dagger.hilt.android.lifecycle.HiltViewModel
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.launch
import javax.inject.Inject

// This is used to record all screens that are currently present in the app
enum class Screen() {
    Home,
    Play_music
}

@HiltViewModel
class MainViewModel @Inject constructor(
    private val robot: RobotController,
    @ApplicationContext private val context: Context,
) : ViewModel() {

    private val themeMusic = AudioPlayer(context, SoundManager.THEME_MUSIC.mediaResId)

    //-----------------------------------VIEW
    private val _currentScreen = MutableStateFlow(Screen.Home)
    val currentScreen: StateFlow<Screen> = _currentScreen

    public fun setCurrentScreen(currentScreen: Screen){
        _currentScreen.value = currentScreen
    }
    //-----------------------------------

    public fun playThemeMusic(){
        themeMusic.play()
    }

    init{
        viewModelScope.launch {
            robot.isReady.collect() { ready ->
                if (ready) {
                    robot.speak("Hello")
                    robot.speak("Bye")
                }
            }
        }
    }
}
```

### Final Model Code

```kotlin
package com.temi.demotemi

import com.robotemi.sdk.Robot
import com.robotemi.sdk.TtsRequest
import com.robotemi.sdk.listeners.OnRobotReadyListener
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import javax.inject.Singleton

data class TtsStatus(val status: TtsRequest.Status)

@Module
@InstallIn(SingletonComponent::class)
object RobotModule {
    @Provides
    @Singleton
    fun provideRobotController() = RobotController()
}

class RobotController():
    OnRobotReadyListener,
        Robot.TtsListener
{
    private val robot = Robot.getInstance() // This is needed to reference the data coming from Temi

    private val _ttsStatus = MutableStateFlow( TtsStatus(status = TtsRequest.Status.PENDING) )
    val ttsStatus = _ttsStatus.asStateFlow()

    private val _isReady = MutableStateFlow( false )
    val isReady = _isReady.asStateFlow()

    //-------------------ACTIONS
     public suspend fun speak(speech: String, haveFace: Boolean = true) {
        val request = TtsRequest.create(
            speech = speech,
            isShowOnConversationLayer = false,
            showAnimationOnly = haveFace,
            language = TtsRequest.Language.EN_US
        )

        // Need to create TtsRequest
        robot.speak(request)

        while(ttsStatus.value.status != TtsRequest.Status.COMPLETED) {
            delay(100L)
        }
    }
    //-------------------
        init {
        robot.addOnRobotReadyListener(this)
        robot.addTtsListener(this)
                }

    override fun onRobotReady(isReady: Boolean) {
        if (!isReady) return
        _isReady.value = true
    }

    override fun onTtsStatusChanged(ttsRequest: TtsRequest) {
//        Log.i("onTtsStatusChanged", "status: ${ttsRequest.status}")
        _ttsStatus.update {
            TtsStatus(status = ttsRequest.status)
        }
    }
}

```