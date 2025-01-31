# Communication Between View and ViewModel

## Setting Up Navigation

For this section, we will be learning how to communicate between the view and the viewmodel. For context, the view in your application is what is used to handle all the UI of your application. If possible, the amount of logic done here should be kept as minimal as possible. The viewmodel is where all the logic should be occurring. At this point, we will not worry about using the RobotController Model.

### Adding Buttons and Screens

The first thing that we are going to do is edit the UI to add some buttons and different screens. At the moment, the application we have only has the home screen. But the formatting that is designed in the view provides the flexibility to add new screens.

#### Steps to Add a New Screen:
1. Navigate to the view (`MainActivity.kt`) and locate the enum class `Screen`. Add a new entry for a new screen. For example, call the screen `Play_music` to add a button that will play the song added in the later in this section.

```kotlin
enum class Screen() {
    Home,
    Play_music
}
```

2. In the `MainActivity` class within `MainActivity.kt`, search for `NavHost`. Use `CTRL+F` if needed to locate it. Create a new composable inside it.
```Kotlin
NavHost(
    navController = navController,
    startDestination = Screen.Home.name,
    modifier = Modifier.padding(innerPadding)
) {
    // Define the screens (composable destinations)
    composable(route = Screen.Home.name) {
        HomeScreen(
            navController,
            viewModel
        )  // Passing viewModel here
    }
    composable(route = Screen.Play_music.name) {
        PlayMusicScreen(
            navController,
            viewModel
        )  // Passing viewModel here
    }
}
```

**Note:** At this stage, `PlayMusicScreen()` will be underlined in red because the function has not been created yet. This will be addressed in the following steps.

3. Below the `HomeScreen` function, add the new `PlayMusicScreen` function. This will be the new screen that was added.

```kotlin
@Composable
fun PlayMusicScreen(navController: NavController, viewModel: MainViewModel) {
    TODO("Add code here")
}
```

### Navigating Between Screens

At this point, both screens are in the application, but navigation between them is not yet set up. By default, the screen set is `Home`, so the application will show the home screen when run.

#### Updating the HomeScreen Function:
1. Remove all the code inside the `HomeScreen` function (there should only be a `Text()` function).
2. Add the updated code, which uses three different composable elements: a `Column`, a `Button`, and `Text`. 

- The `Text` element creates the text within the UI. 
- The `Text` is nested inside the `Button`, making the text appear on the button. 
- The `Column` is used for formatting, centering the button on the screen. 

The `onClick` input of the button is set to change the `navController` to the `Play_music` screen.

**Important:** To switch screens, replace `Play_music` with another enum from the `Screen` class.

```kotlin
@Composable
fun HomeScreen(navController: NavController, viewModel: MainViewModel) {
    Column(
        modifier = Modifier
            .fillMaxSize() // Fill the whole screen
            .wrapContentSize(Alignment.Center) // Center the content
    ) {
        Button(onClick = { navController.navigate(Screen.Play_music.name) }) {
            Text(text = "Click Me")
        }
    }
}
```

#### Fixing Missing Imports:
- Words like `Column` and `Button` may be underlined in red due to missing imports. Hover over the underlined word, and a context window will appear. At the bottom left, click the option to import the function.
- If multiple options appear (e.g., for `Button` and `Alignment`), choose the first and second options, respectively. Use `CTRL+Z` to undo if an incorrect import is selected.

![view](https://github.com/user-attachments/assets/02476bdd-c141-4050-b4f1-e7377f932f87)

#### Updating the PlayMusicScreen:
Use the same code as in the `HomeScreen`, but remove the `onClick` effect of the button. Ensure that the `TODO()` is removed.

```kotlin
@Composable
fun PlayMusicScreen(navController: NavController, viewModel: MainViewModel) {
    Column(
        modifier = Modifier
            .fillMaxSize() // Fill the whole screen
            .wrapContentSize(Alignment.Center) // Center the content
    ) {
        Button(onClick = {  }) {
            Text(text = "Click Me!")
        }
    }
}
```

### Challenge
As an extra challenge, try modifying the `PlayMusicScreen` code so that pressing the button navigates back to the home screen. If successful, pressing the button should toggle the exclamation mark appearing and disappearing.

---

## Setting Up Data Transfer

With navigation set up, the next step is to establish communication between the view and the viewmodel.

### Migrating the `Screen` Enum to the ViewModel

Currently, the `Screen` enum class is in the view, but it should be moved to the viewmodel for better separation of concerns.

#### Steps to Migrate the Enum:
1. Remove the `enum class Screen` from the view.
2. Add it to the viewmodel, placing it above the `MainViewModel` class.

#### Adding StateFlow for Screen Data:
In the `MainViewModel`, add code to manage the current screen using a `StateFlow`. This approach ensures that changes to the variable trigger a recompose in the UI, avoiding issues with Android's UI mechanics.

**Note:** Public variables and functions can be accessed outside their class, while private ones can only be accessed inside their class.

```kotlin
//-----------------------------------VIEW
private val _currentScreen = MutableStateFlow(Screen.Home)
val currentScreen: StateFlow<Screen> = _currentScreen

public fun setCurrentScreen(currentScreen: Screen){
    _currentScreen.value = currentScreen
}
//-----------------------------------
```

### Updating the View

1. Update the `NavController` in the view to use the `StateFlow` variable for the start destination. This determines which screen the app starts on. The default value of `currentScreen` in the viewmodel can be used to set the start screen.
```kotlin
val currentScreen by viewModel.currentScreen.collectAsState()
                    
                    // Navigation Host
                    NavHost(
                        navController = navController,
                        startDestination = currentScreen.name,
                        modifier = Modifier.padding(innerPadding)
                    ) {
                        // Define the screens (composable destinations)
                        composable(route = Screen.Home.name) {
                            HomeScreen(
                                navController,
                                viewModel
                            )  // Passing viewModel here
                        }
                        composable(route = Screen.Play_music.name) {
                            PlayMusicScreen(
                                navController,
                                viewModel
                            )  // Passing viewModel here
                        }
                    }
```

2. In the `HomeScreen` function, update the `onClick` effect to use the function created in the viewmodel to change the `currentScreen` to `Play_music`.

```kotlin
        Button(onClick = { viewModel.setCurrentScreen(Screen.Play_music) }) {
            Text(text = "Click Me")
        }
```

### Final Steps
Run the code. The result should be the same as before, with successful navigation between screens.

---

## Playing Theme Music

To complete the setup:
1. In the viewmodel, remove all the code nested in the `init` block.
2. Create a new function called `playThemeMusic`.
```kotlin
public fun playThemeMusic(){
    themeMusic.play()
}

```

### Connecting the Function
Call this function in the `onClick` effect of the button in the `Play_music` screen. Now the music will only play when this button is pressed.

**Note**: We have attached the variable themeMusic to an AudioPlayer. Instead of using a function to call play, this can be done directly within the view. This change has been done in the final code and is more preferable to do.

```kotlin
@Composable
fun PlayMusicScreen(navController: NavController, viewModel: MainViewModel) {
    Column(
        modifier = Modifier
            .fillMaxSize() // Fill the whole screen
            .wrapContentSize(Alignment.Center) // Center the content
    ) {
        Button(onClick = { viewModel.playThemeMusic()  }) {
            Text(text = "Click Me!")
        }
    }
}
```

**Congratulations!** You’ve successfully learned how to navigate between screens and transfer data between the view and viewmodel. This setup allows for greater flexibility in altering screens and logic as needed.

## Final Code

### Final View Code

```kotlin
package com.temi.demotemi

import android.os.Build.VERSION.SDK_INT
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.wrapContentSize
import androidx.compose.material3.Button
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.hilt.navigation.compose.hiltViewModel
import androidx.navigation.NavController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import coil.ImageLoader
import coil.compose.AsyncImage
import coil.decode.GifDecoder
import coil.decode.ImageDecoderDecoder
import com.temi.demotemi.ui.theme.DemoTemiTheme
import dagger.hilt.android.AndroidEntryPoint

@Composable
fun Gif(imageId: Int) {
    // Determine the image resource based on shouldPlayGif
    val gifEnabledLoader = ImageLoader.Builder(LocalContext.current)
        .components {
            if (SDK_INT >= 28) {
                add(ImageDecoderDecoder.Factory())
            } else {
                add(GifDecoder.Factory())
            }
        }
        .build()

    AsyncImage(
        model = imageId, // Resource or URL of the image/GIF
        contentDescription = "Animated GIF",
        imageLoader = gifEnabledLoader,
        modifier = Modifier
            .fillMaxSize() // Fill the whole screen
            .pointerInput(Unit) {
            },
        contentScale = ContentScale.Crop // Crop to fit the entire screen
    )
}

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
           override fun onCreate(savedInstanceState: Bundle?) {
       super.onCreate(savedInstanceState)

        setContent {
            DemoTemiTheme {
                // Initialize the navigation controller
                val navController = rememberNavController()
                val viewModel: MainViewModel = hiltViewModel()



                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->

                    val currentScreen by viewModel.currentScreen.collectAsState()

                    // Navigation Host
                    NavHost(
                        navController = navController,
                        startDestination = currentScreen.name,
                        modifier = Modifier.padding(innerPadding)
                    ) {
                        // Define the screens (composable destinations)
                        composable(route = Screen.Home.name) {
                            HomeScreen(
                                navController,
                                viewModel
                            )  // Passing viewModel here
                        }
                        composable(route = Screen.Play_music.name) {
                            PlayMusicScreen(
                                navController,
                                viewModel
                            )  // Passing viewModel here
                        }
                    }
                }
            }
        }
    }
 }

@Composable
fun HomeScreen(navController: NavController, viewModel: MainViewModel) {

    Column(
        modifier = Modifier
            .fillMaxSize() // Fill the whole screen
            .wrapContentSize(Alignment.Center) // Center the content
    ) {
        Button(onClick = { viewModel.setCurrentScreen(Screen.Play_music) }) {
            Text(text = "Click Me")
        }
    }
}

@Composable
fun PlayMusicScreen(navController: NavController, viewModel: MainViewModel) {
    Column(
        modifier = Modifier
            .fillMaxSize() // Fill the whole screen
            .wrapContentSize(Alignment.Center) // Center the content
    ) {
        Button(onClick = { viewModel.themeMusic.play()  }) {
            Text(text = "Click Me!")
        }
    }
}
```

### Final ViewModel Code

```kotlin
package com.temi.demotemi

import android.content.Context
import androidx.lifecycle.ViewModel
import dagger.hilt.android.lifecycle.HiltViewModel
import dagger.hilt.android.qualifiers.ApplicationContext
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import javax.inject.Inject

// This is used to record all screens that are currently present in the app
enum class Screen() {
    Home,
    Play_music
}

@HiltViewModel
class MainViewModel @Inject constructor(
    private val robotController: RobotController,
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

    init{

    }
}
```
