# Formatting an Application for use of the Temi SDK

From the last section, a new application was made and if successful, your application should have run on the Temi. However, the use of this is far from what is needed, and there is a lot more that can be done. Before we start working on the features, we must ensure that the application is formatted correctly. Android Studio uses a view-viewmodel-model format for organizing code. If possible, it is highly recommended to research more into this format, but it's not absolutely necessary.

At this point, your application contains the view but lacks the viewmodel and model containing the Temi SDK. This is what we will start with.

## Step 1: Update `build.gradle.kts (Module: app)`

Open up the `build.gradle.kts (Module :app)`, and within the plugins section and dependencies, add the following. This will allow a method for transferring data between the model and the viewmodel as well as implement the Temi SDK. At this point, the Gradle sync will not work — we need to add more dependencies within the application before this.

```gradle
// For plugins
// KSP Gradle Plugin
id("com.google.devtools.ksp")

// Hilt Gradle Plugin
id("kotlin-kapt")
id("com.google.dagger.hilt.android")

// Kotlinx Serialization Plugin
kotlin("plugin.serialization") version "2.0.0"
```

```gradle
// For dependencies
// Temi SDK
implementation("com.robotemi:sdk:1.133.0")

// GIF
implementation("io.coil-kt:coil:2.7.0")
implementation("io.coil-kt:coil-compose:2.7.0")
implementation("io.coil-kt:coil-gif:2.6.0")

// Dependencies for Hilt
implementation("com.google.dagger:hilt-android:2.51.1")
implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
kapt("com.google.dagger:hilt-android-compiler:2.51.1")
```

## Step 2: Update `build.gradle.kts (Project: Demo_Temi)`

Next, open up the `build.gradle.kts (Project: Demo_Temi)`, located above the module build.gradle. Replace all the code in it with the following. It will now be possible to sync the Gradle.

```gradle
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false

    // Hilt Android Gradle Plugin
    id("com.google.dagger.hilt.android") version "2.51.1" apply false

    id("com.google.devtools.ksp") version "1.9.0-1.0.11" apply false
}

buildscript {
    dependencies {
        classpath("com.google.dagger:hilt-android-gradle-plugin:2.51.1")
    }
}
```

## Step 3: Add New Files

Three new files need to be added: `MainApplication`, `MainViewModel.kt`, and `RobotController.kt`.

Go to the project icon on the top left corner (should look like a file) and select it. Expand `app -> kotlin+java -> com.temi.demotemi`. This is where the new application will be added.

![format](https://github.com/user-attachments/assets/8dd76485-0760-45f6-a562-597525390627)

In the directory with `MainActivity`, right-click and select "New" at the top of the context menu, then select "Kotlin Class/File" in the new context window.

![format1](https://github.com/user-attachments/assets/23b044ad-4896-4c68-8db6-67848481a3c6)

A new window will pop up. Select the second option, "File", and name the application `MainViewModel`. Press enter to confirm.

![format2](https://github.com/user-attachments/assets/4ea363ea-b24d-4b23-9f91-23efe3c59d9d)

Repeat the last two steps, but name the file `RobotController`.

![format3](https://github.com/user-attachments/assets/b6d05e2d-ae2c-4cb4-99fc-608a7898e3c6)

For the last application, repeat the same steps, but select "Class" and name the application `MainApplication`.

![format4](https://github.com/user-attachments/assets/308d16fe-1037-4568-adb2-8388a94ca353)


## Step 4: `Edit AndroidManifest.xml`
Go to the project icon and follow this path: `app -> manifests -> AndroidManifest.xml`. 
![format5](https://github.com/user-attachments/assets/8b03b63c-8c3e-4789-88f8-995c1de08fb9)

The manifest is important to your application and is where you will add permissions. However, for now, we will focus on the required sections of code.

Replace the code in the manifest with the following:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:name=".MainApplication" 
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.DemoTemi"
        tools:targetApi="31">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@style/Theme.DemoTemi">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <meta-data
            android:name="com.robotemi.sdk.metadata.SKILL"
            android:value="@string/app_name" />
    </application>
</manifest>
```

## Step 5: Add Code to `RobotController.kt`

Replace the code in `RobotController.kt` with the following:
```kotlin
package com.temi.demotemi

import com.robotemi.sdk.listeners.OnRobotReadyListener
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
object RobotModule {
    @Provides
    @Singleton
    fun provideRobotController() = RobotController()
}

class RobotController : OnRobotReadyListener {
private val robot = Robot.getInstance() // This is needed to reference the data coming from Temi

    private val _isReady = MutableStateFlow( false )
    val isReady = _isReady.asStateFlow()

    init {
        robot.addOnRobotReadyListener(this)
    }

    override fun onRobotReady(isReady: Boolean) {
        if (!isReady) return

        _isReady.value = true
    }
}
```

## Step 6: Add Code to `MainViewModel.kt`

Replace the code in `MainViewModel.kt` with the following:
```kotlin
package com.temi.demotemi

import android.content.Context
import androidx.lifecycle.ViewModel
import com.temi.demotemi.RobotController
import dagger.hilt.android.lifecycle.HiltViewModel
import javax.inject.Inject
import kotlin.math.*
import dagger.hilt.android.qualifiers.ApplicationContext

@HiltViewModel
class MainViewModel @Inject constructor(
    private val robotController: RobotController,
    @ApplicationContext private val context: Context,
) : ViewModel() {
    // ViewModel logic goes here
}
```

## Step 7: Add Code to `MainApplication.java`

Replace the code in `MainApplication.java` with the following:
```kotlin
package com.temi.demotemi

import android.app.Application
import dagger.hilt.android.HiltAndroidApp

@HiltAndroidApp
class MainApplication : Application()
```

## Step 8: Add Code to MainActivity.kt

Finally, replace the code in MainActivity.kt with the following:
```kotlin
package com.temi.demotemi

import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.annotation.RequiresApi
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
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

enum class Screen {
    Home
}

@Composable
fun Gif(imageId: Int) {
    val gifEnabledLoader = ImageLoader.Builder(LocalContext.current)
        .components {
            if (Build.VERSION.SDK_INT >= 28) {
                add(ImageDecoderDecoder.Factory())
            } else {
                add(GifDecoder.Factory())
            }
        }
        .build()

    AsyncImage(
        model = imageId,
        contentDescription = "Animated GIF",
        imageLoader = gifEnabledLoader,
        modifier = Modifier
            .fillMaxSize()
            .pointerInput(Unit) {},
        contentScale = ContentScale.Crop
    )
}

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
     override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            DemoTemiTheme {
                val navController = rememberNavController()
                val viewModel: MainViewModel = hiltViewModel()

           
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    NavHost(navController = navController, startDestination = Screen.Home.name, modifier = Modifier.padding(innerPadding)) {
                        composable(route = Screen.Home.name) {
                            HomeScreen(navController, viewModel)
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun HomeScreen(navController: NavController, viewModel: MainViewModel) {
    Text("Hello Android")
}
```

With these changes, you should now have a properly structured Temi SDK application. To test the application, run it and if everything is set up correctly you should see a white screen with "Hello Android" at the top left corner.

