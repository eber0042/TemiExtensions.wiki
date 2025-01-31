## Enums Definitions

### Brief Explanation
This section contains enumerations (`enum class`) used to define various states and actions within the application, such as screen views, action states, distances, and movement types.

### Enums Table

| Enum Name       | Description                                          |
|-----------------|------------------------------------------------------|
| `Screen`        | Records all screens currently present in the app.    |
| `State`         | Tracks other action states.                          |
| `YDirection`    | Tracks Y-axis distance.                              |
| `XDirection`    | Tracks X-axis distance.                              |
| `YMovement`     | Tracks Y-axis based movement.                        |
| `XMovement`     | Tracks X-axis based movement.                        |
| `TourState`     | Creates tour states.                                 |

## Detailed Enum Descriptions

### Screen
This enum is used to record all screens currently present in the app.

#### Values:
- `Home` - Represents the home screen.
- `Play_music` - Represents the music play screen.

---

### State
This enum tracks other action states.

#### Values:
- `CONSTRAINT_FOLLOW` - Represents the state of following constraints.
- `NULL` - Represents a null state.

---

### YDirection
This enum tracks the Y-axis distance.

#### Values:
- `FAR` - Represents a far distance.
- `MIDRANGE` - Represents a midrange distance.
- `CLOSE` - Represents a close distance.
- `MISSING` - Represents a missing state.

---

### XDirection
This enum tracks the X-axis distance.

#### Values:
- `LEFT` - Represents a left position.
- `RIGHT` - Represents a right position.
- `MIDDLE` - Represents a middle position.
- `GONE` - Represents a gone state.

---

### YMovement
This enum tracks Y-axis based movement.

#### Values:
- `CLOSER` - Represents movement closer.
- `FURTHER` - Represents movement further away.
- `NOWHERE` - Represents no movement.

---

### XMovement
This enum tracks X-axis based movement.

#### Values:
- `LEFTER` - Represents movement to the left.
- `RIGHTER` - Represents movement to the right.
- `NOWHERE` - Represents no movement.

---

### TourState
This enum is used to create tour states.

#### Values:
- `START_LOCATION` - Represents the start location state.
- `IDLE` - Represents the idle state.
- `NULL` - Represents a null state.
- `TESTING` - Represents the testing state.

---

## View

### Brief Explanation
This section contains functions and variables related to the view and user interface, such as managing the current screen, handling image resources, and toggling GIF states.

### Functions Table

| Function Name          | Description                                             |
|------------------------|---------------------------------------------------------|
| `setCurrentScreen`     | Sets the current screen view.                           |
| `toggleGif`            | Toggles the GIF play state.                             |

## Detailed Function Descriptions

### setCurrentScreen()
The `setCurrentScreen()` function sets the current screen view.

#### Inputs:
- `currentScreen: Screen` - The screen to set as the current view.

#### Outputs:
- None

---

### toggleGif()
The `toggleGif()` function toggles the GIF play state.

#### Inputs:
- None

#### Outputs:
- None

---

### Theme Music Variable
The `themeMusic` variable is an instance of `AudioPlayer` for playing theme music.

#### Inputs:
- `context: Context` - The application context.
- `SoundManager.THEME_MUSIC.mediaResId: Int` - The resource ID for the theme music.

#### Outputs:
- None

---

### Current Screen StateFlow
The `_currentScreen` and `currentScreen` variables are `MutableStateFlow` and `StateFlow` respectively, for holding the current screen view.

#### Inputs:
- None

#### Outputs:
- `StateFlow<Screen>` - The current screen view.

---

### Should Play GIF StateFlow
The `_shouldPlayGif` and `shouldPlayGif` variables are `MutableStateFlow` and `StateFlow` respectively, for holding the current image resource and GIF play state.

#### Inputs:
- None

#### Outputs:
- `StateFlow<Boolean>` - The current GIF play state.

---

## State Machine

### Brief Explanation
This section contains functions related to the state machine of the Temi robot, including managing the tour state, handling interrupts, and controlling the overall tour flow.

### Functions Table

| Function Name              | Description                                                         |
|----------------------------|---------------------------------------------------------------------|
| `stateFinished`            | Sets the tour state as finished.                                    |
| `stateMode`                | Sets the current state mode.                                        |
| `idleSystem`               | Idles the system for a specified duration.                          |
| `initiateTour`             | Initializes the tour setup.                                         |
| `tourState`                | Sets the tour state and waits for its completion.                   |
| `runTour`                  | Starts or stops the main tour.                                      |
| `updateInterruptFlag`      | Updates the value of an interrupt flag.                             |

## Detailed Function Descriptions

### stateFinished()
The `stateFinished()` function sets the tour state as finished.

#### Inputs:
- None

#### Outputs:
- None

---

### stateMode()
The `stateMode()` function sets the current state mode.

#### Inputs:
- `state: State` - The state to set as the current mode.

#### Outputs:
- None

---

### idleSystem()
The `idleSystem()` function idles the system for a specified duration.

#### Inputs:
- `idle: Boolean` - Whether to idle the system.

#### Outputs:
- None

---

### initiateTour()
The `initiateTour()` function initializes the tour setup.

#### Inputs:
- None

#### Outputs:
- None

---

### tourState()
The `tourState()` function sets the tour state and waits for its completion.

#### Inputs:
- `newTourState: TourState` - The new tour state to set.

#### Outputs:
- None

---

### runTour()
The `runTour()` function starts or stops the main tour.

#### Inputs:
- `start: Boolean` - Whether to start or stop the tour.

#### Outputs:
- None

---

### updateInterruptFlag()
The `updateInterruptFlag()` function updates the value of an interrupt flag.

#### Inputs:
- `flag: String` - The name of the interrupt flag.
- `value: Boolean` - The value to set for the interrupt flag.

#### Outputs:
- None

---

## Text Processing

### Brief Explanation
This section contains functions that handle text processing, including confirming user actions, checking proximity, extracting names, and checking for keyword phrases.

### Functions Table

| Function Name              | Description                                                                 |
|----------------------------|-----------------------------------------------------------------------------|
| `getUseConfirmation`       | Confirms user actions with speech interaction and conditional logic.         |
| `exitCaseCheckIfUserClose` | Checks if the user is close and speaks accordingly.                         |
| `extractName`              | Extracts a name from the user's response based on common patterns.           |
| `containsPhraseInOrder`    | Checks for the presence of keyword phrases in the user's response.           |

## Detailed Function Descriptions

### getUseConfirmation()
The `getUseConfirmation()` function confirms user actions with speech interaction and conditional logic.

#### Inputs:
- `initialQuestion: String?` (default `null`) - The initial question to ask.
- `rejected: String?` (default `null`) - The response if the user rejects the action.
- `afterRejectedDelay: Long` (default `0L`) - The delay after the user rejects the action.
- `confirmed: String?` (default `null`) - The response if the user confirms the action.
- `notUnderstood: String?` (default `null`) - The response if the user's input is not understood.
- `ignored: String?` (default `null`) - The response if the user's input is ignored.
- `exitCase: (suspend () -> Unit)?` (default `null`) - The exit case function to call if the action is confirmed.

#### Outputs:
- None

---

### exitCaseCheckIfUserClose()
The `exitCaseCheckIfUserClose()` function checks if the user is close and speaks accordingly.

#### Inputs:
- `notClose: String?` (default `null`) - The response if the user is not close.
- `close: String?` (default `null`) - The response if the user is close.

#### Outputs:
- None

---

### extractName()
The `extractName()` function extracts a name from the user's response based on common patterns.

#### Inputs:
- `userResponse: String` - The user's response containing the name.

#### Outputs:
- `String?` - The extracted name or `null` if no name is found.

---

### containsPhraseInOrder()
The `containsPhraseInOrder()` function checks for the presence of keyword phrases in the user's response.

#### Inputs:
- `userResponse: String?` - The user's response to check.
- `phrases: List<String>` - The list of keyword phrases to check for.
- `ignoreCase: Boolean` (default `true`) - Whether to ignore case when checking for phrases.

#### Outputs:
- `Boolean` - Returns `true` if any of the phrases are found in the user's response in order; otherwise, `false`.

---

## Actions

### Brief Explanation
This section contains functions that perform various actions with the Temi robot, such as navigating to a location, controlling movement, and updating interrupt flags.

### Functions Table

| Function Name        | Description                                                         |
|----------------------|---------------------------------------------------------------------|
| `goTo`               | Navigates to a specified location with optional conditions and interrupts.|
| `stopMovement`       | Stops the current movement of the robot.                            |
| `tiltAngle`          | Tilts the robot's angle to a specified degree.                      |
| `goToSpeed`          | Sets the speed level for navigating to a location.                  |
| `skidJoy`            | Performs a skid joy movement based on given parameters.             |
| `updateInterruptFlag`| Updates the value of an interrupt flag.                             |
| `turnBy`             | Turns the robot by a specified degree.                              |
| `setMainButtonMode`  | Enables or disables the main button mode.                           |
| `setCliffSensorOn`   | Enables or disables the cliff sensor.                               |

## Detailed Function Descriptions

### goTo()
The `goTo()` function navigates to a specified location with optional conditions and interrupts.

#### Inputs:
- `location: String` - The location to navigate to.
- `speak: String?` - The text to speak while navigating (default: `null`).
- `haveFace: Boolean` (default `true`) - Whether to show an animation while speaking.
- `backwards: Boolean` (default `false`) - Whether to navigate backwards.
- `setInterruptSystem: Boolean` (default `false`) - Whether to set the interrupt system.
- `setInterruptConditionUserMissing: Boolean` (default `false`) - Whether to set the interrupt condition for user missing.
- `setInterruptConditionUserToClose: Boolean` (default `false`) - Whether to set the interrupt condition for user too close.
- `setInterruptConditionDeviceMoved: Boolean` (default `false`) - Whether to set the interrupt condition for device moved.

#### Outputs:
- None

---

### stopMovement()
The `stopMovement()` function stops the current movement of the robot.

#### Inputs:
- None

#### Outputs:
- None

---

### tiltAngle()
The `tiltAngle()` function tilts the robot's angle to a specified degree.

#### Inputs:
- `degree: Int` - The degree to tilt the robot.

#### Outputs:
- None

---

### goToSpeed()
The `goToSpeed()` function sets the speed level for navigating to a location.

#### Inputs:
- `speedLevel: SpeedLevel` - The desired speed level.

#### Outputs:
- None

---

### skidJoy()
The `skidJoy()` function performs a skid joy movement based on given parameters.

#### Inputs:
- `x: Float` - The x-axis value for the skid joy movement.
- `y: Float` - The y-axis value for the skid joy movement.
- `repeat: Int` - The number of times to repeat the movement.

#### Outputs:
- None

---

### updateInterruptFlag()
The `updateInterruptFlag()` function updates the value of an interrupt flag.

#### Inputs:
- `flag: String` - The name of the interrupt flag.
- `value: Boolean` - The value to set for the interrupt flag.

#### Outputs:
- None

---

### turnBy()
The `turnBy()` function turns the robot by a specified degree.

#### Inputs:
- `degree: Int` - The degree to turn the robot.

#### Outputs:
- None

---

### setMainButtonMode()
The `setMainButtonMode()` function enables or disables the main button mode.

#### Inputs:
- `isEnabled: Boolean` - Whether to enable or disable the main button mode.

#### Outputs:
- None

---

### setCliffSensorOn()
The `setCliffSensorOn()` function enables or disables the cliff sensor.

#### Inputs:
- `sensorOn: Boolean` - Whether to enable or disable the cliff sensor.

#### Outputs:
- None




# CHATGPT & Speech V1

### Brief Explanation
This section contains functions that handle listening to user input, sending messages to ChatGPT, and asking questions with speech interaction.

### Functions Table

| Function Name      | Description                                                         |
|--------------------|---------------------------------------------------------------------|
| [`listen()`](#listen)           | Listens for user input and updates the speech value.                |
| [`sendMessage()`](#sendMessage)      | Sends a message to ChatGPT and logs the response.                   |
| [`askQuestion()`](#askQuestion)      | Asks a question using speech interaction and processes the response.|

## Detailed Function Descriptions

### [listen()](#listen)
The `listen()` function listens for user input and updates the speech value.

#### Inputs:
- None

#### Outputs:
- None

---

### [sendMessage()](#sendMessage)
The `sendMessage()` function sends a message to ChatGPT and logs the response.

#### Inputs:
- `openAI: OpenAI` - The OpenAI instance.
- `userResponse: String` - The user's response to be sent.
- `info: String` - Information explaining how ChatGPT should act to prompts (default: "Replace with information explaining how ChatGPT should act to prompts").

#### Outputs:
- None

---

### [askQuestion()](#askQuestion)
The `askQuestion()` function asks a question using speech interaction and processes the response.

#### Inputs:
- `askGPT: Boolean` (default `true`) - Whether to ask ChatGPT.
- `info: String` - Information explaining how ChatGPT should act to prompts.
- `script: String` (default "none") - Additional script information.

#### Outputs:
- None



# CHATGPT & Speech V2

### Brief Explanation
This section contains functions that handle creating speaking threads, speaking with various conditions, and forcing speech in the Temi robot.

### Functions Table

| Function Name        | Description                                                         |
|----------------------|---------------------------------------------------------------------|
| [`createSpeakThread()`](#createSpeakThread)  | Creates and starts a thread for speaking sentences.                 |
| [`speak()`](#speak)              | Speaks the given text with optional conditions and interrupts.      |
| [`basicSpeak()`](#basicSpeak)         | Speaks the given text without any interrupt conditions.             |
| [`forcedSpeak()`](#forcedSpeak)        | Forces the robot to speak the given text until it starts.           |

## Detailed Function Descriptions

### [createSpeakThread()](#createSpeakThread)
The `createSpeakThread()` function creates and starts a thread for speaking sentences.

#### Inputs:
- `start: Boolean` - Whether to start the speak thread.
- `sentences: List<String>` - List of sentences to be spoken (default: `listOf("Apple", "Banana", "Cherry")`).
- `haveFace: Boolean` (default `true`) - Whether to show an animation while speaking.
- `setInterruptSystem: Boolean` (default `false`) - Whether to set the interrupt system.
- `setInterruptConditionUserMissing: Boolean` (default `false`) - Whether to set the interrupt condition for user missing.
- `setInterruptConditionUserToClose: Boolean` (default `false`) - Whether to set the interrupt condition for user too close.
- `setInterruptConditionDeviceMoved: Boolean` (default `false`) - Whether to set the interrupt condition for device moved.

#### Outputs:
- None

---

### [speak()](#speak)
The `speak()` function speaks the given text with optional conditions and interrupts.

#### Inputs:
- `speak: String?` - The text to be spoken.
- `setConditionGate: Boolean` (default `true`) - Whether to set the condition gate.
- `haveFace: Boolean` (default `true`) - Whether to show an animation while speaking.
- `setInterruptSystem: Boolean` (default `false`) - Whether to set the interrupt system.
- `setInterruptConditionUserMissing: Boolean` (default `false`) - Whether to set the interrupt condition for user missing.
- `setInterruptConditionUserToClose: Boolean` (default `false`) - Whether to set the interrupt condition for user too close.
- `setInterruptConditionDeviceMoved: Boolean` (default `false`) - Whether to set the interrupt condition for device moved.

#### Outputs:
- None

---

### [basicSpeak()](#basicSpeak)
The `basicSpeak()` function speaks the given text without any interrupt conditions.

#### Inputs:
- `speak: String?` - The text to be spoken.
- `setConditionGate: Boolean` (default `true`) - Whether to set the condition gate.
- `haveFace: Boolean` (default `true`) - Whether to show an animation while speaking.

#### Outputs:
- None

---

### [forcedSpeak()](#forcedSpeak)
The `forcedSpeak()` function forces the robot to speak the given text until it starts.

#### Inputs:
- `speak: String?` - The text to be spoken.

#### Outputs:
- None



# RobotController Variables

### Brief Explanation
This section contains variables that collect data from various services within the `RobotController`, such as speech state, detection state, movement status, and user interactions.

### Functions Table

| Variable Name             | Description                                                          |
|---------------------------|----------------------------------------------------------------------|
| [`ttsStatus`](#ttsStatus)               | Current speech state.                                                |
| [`detectionStatus`](#detectionStatus)         | Status change of the detection state.                                |
| [`detectionData`](#detectionData)           | Data change of the detection state.                                  |
| [`movementStatus`](#movementStatus)          | Status change of the movement state.                                 |
| [`lifted`](#lifted)                  | Indicates if the robot is lifted.                                    |
| [`dragged`](#dragged)                 | Indicates if the robot is dragged.                                   |
| [`askResult`](#askResult)               | Result of a user query or command.                                   |
| [`language`](#language)                | Current language setting.                                            |
| [`wakeUp`](#wakeUp)                  | Wake-up status of the robot.                                         |
| [`waveForm`](#waveForm)                | Waveform data for visual representation.                             |
| [`conversationStatus`](#conversationStatus)      | Current status of an ongoing conversation.                           |
| [`conversationAttached`](#conversationAttached)    | Indicates if a conversation is attached.                             |
| [`locationState`](#locationState)           | Current state of the robot's location.                               |
| [`beWithMeStatus`](#beWithMeStatus)          | Status of the "be with me" feature.                                  |

## Detailed Function Descriptions

### [ttsStatus()](#ttsStatus)
This variable indicates the current speech state.

#### Inputs:
- None

#### Outputs:
- `State` - The current speech state.

---

### [detectionStatus()](#detectionStatus)
This variable indicates the status change of the detection state.

#### Inputs:
- None

#### Outputs:
- `State` - The status change of the detection state.

---

### [detectionData()](#detectionData)
This variable indicates the data change of the detection state.

#### Inputs:
- None

#### Outputs:
- `State` - The data change of the detection state.

---

### [movementStatus()](#movementStatus)
This variable indicates the status change of the movement state.

#### Inputs:
- None

#### Outputs:
- `State` - The status change of the movement state.

---

### [lifted()](#lifted)
This variable indicates if the robot is lifted.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if the robot is lifted; otherwise, `false`.

---

### [dragged()](#dragged)
This variable indicates if the robot is dragged.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if the robot is dragged; otherwise, `false`.

---

### [askResult()](#askResult)
This variable stores the result of a user query or command.

#### Inputs:
- None

#### Outputs:
- `Result` - The result of the user query or command.

---

### [language()](#language)
This variable indicates the current language setting.

#### Inputs:
- None

#### Outputs:
- `String` - The current language setting.

---

### [wakeUp()](#wakeUp)
This variable indicates the wake-up status of the robot.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if the robot is awake; otherwise, `false`.

---

### [waveForm()](#waveForm)
This variable stores waveform data for visual representation.

#### Inputs:
- None

#### Outputs:
- `Waveform` - The waveform data.

---

### [conversationStatus()](#conversationStatus)
This variable indicates the current status of an ongoing conversation.

#### Inputs:
- None

#### Outputs:
- `State` - The current conversation status.

---

### [conversationAttached()](#conversationAttached)
This variable indicates if a conversation is attached.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if a conversation is attached; otherwise, `false`.

---

### [locationState()](#locationState)
This variable indicates the current state of the robot's location.

#### Inputs:
- None

#### Outputs:
- `LocationState` - The current location state.

---

### [beWithMeStatus()](#beWithMeStatus)
This variable indicates the status of the "be with me" feature.

#### Inputs:
- None

#### Outputs:
- `State` - The status of the "be with me" feature




## Data Collection Variables ViewModel

### Brief Explanation
This section contains variables that track the system's current state and user interactions, such as system states, user positions, and interaction flags.

### Functions Table

| Variable Name                 | Description                                                          |
|-------------------------------|----------------------------------------------------------------------|
| `isAttached`                  | Keeps track of whether the system is attached.                       |
| `goToLocationState`           | Stores the current state of location navigation.                     |
| `movementState`               | Stores the current state of movement.                                |
| `shouldExit`                  | Flag to determine if loops should exit.                              |
| `speechUpdatedValue`          | Stores the latest speech value.                                      |
| `userResponse`                | Stores the user's response.                                          |
| `buffer`                      | Delay in functions inside `RobotController`.                         |
| `stateMode`                   | Stores the current system state.                                     |
| `defaultAngle`                | The default angle Temi will go to.                                    |
| `boundary`                    | Distance Temi can turn +/- the default angle.                        |
| `userRelativeDirection`       | Direction the user was lost in.                                       |
| `previousUserAngle`           | Previous angle of the user.                                           |
| `currentUserAngle`            | Current angle of the user.                                            |
| `xPosition`                   | X direction position of the user.                                     |
| `xMotion`                     | X direction motion of the user.                                       |
| `previousUserDistance`        | Previous distance of the user.                                        |
| `currentUserDistance`         | Current distance of the user.                                         |
| `yPosition`                   | Y direction position of the user.                                     |
| `yMotion`                     | Y direction motion of the user.                                       |
| `_detectionState`             | Mutable state flow for detection state.                              |
| `detectionState`              | State flow for detection state.                                       |
| `interruptFlags`              | Mutable map to hold interrupt flags.                                  |
| `repeatSpeechFlag`            | Flag to determine if speech should be repeated.                      |
| `talkingInThreadFlag`         | Flag to determine if talking in a thread.                            |
| `repeatGoToFlag`              | Flag to determine if 'go to' action should be repeated.              |
| `interruptTriggerDelay`       | Delay before triggering an interrupt.                                 |
| `resetTourEarly`              | Flag to reset the tour early.                                         |
| `preventResetFromIdle`        | Flag to prevent reset from idle state.                                |
| `triggeredInterrupt`          | Flag to indicate if an interrupt was triggered.                      |
| `_isListening`                | Mutable state flow to check if Temi is listening.                    |
| `isListening`                 | State flow to check if Temi is listening.                            |
| `_isGoing`                    | Mutable state flow to check if Temi is going.                        |
| `isGoing`                     | State flow to check if Temi is going.                                 |
| `_isSpeaking`                 | Mutable state flow to check if Temi is speaking.                     |
| `isSpeaking`                  | State flow to check if Temi is speaking.                              |
| `responseGPT`                 | Stores the response from GPT.                                         |
| `errorFlagGPT`                | Flag to indicate if there was an error with GPT.                     |
| `apiKey`                      | API key for using ChatGPT.                                            |
| `openAI`                      | Instance of OpenAI with the provided API key.                         |

## Detailed Function Descriptions

### isAttached
This variable keeps track of whether the system is attached.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns the attachment status.

---

### goToLocationState
This variable stores the current state of location navigation.

#### Inputs:
- None

#### Outputs:
- `LocationState` - The current location state.

---

### movementState
This variable stores the current state of movement.

#### Inputs:
- None

#### Outputs:
- `MovementStatus` - The current movement status.

---

### shouldExit
This flag determines if loops should exit.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if loops should exit; otherwise, `false`.

---

### speechUpdatedValue
This variable stores the latest speech value.

#### Inputs:
- None

#### Outputs:
- `String?` - The latest speech value or `null`.

---

### userResponse
This variable stores the user's response.

#### Inputs:
- None

#### Outputs:
- `String?` - The user's response or `null`.

---

### buffer
This variable adds a delay in functions inside `RobotController`.

#### Inputs:
- None

#### Outputs:
- `Long` - The delay value.

---

### stateMode
This variable stores the current system state.

#### Inputs:
- None

#### Outputs:
- `State` - The current system state.

---

### defaultAngle
This variable defines the default angle Temi will go to.

#### Inputs:
- None

#### Outputs:
- `Double` - The default angle in degrees.

---

### boundary
This variable defines the distance Temi can turn +/- the default angle.

#### Inputs:
- None

#### Outputs:
- `Double` - The boundary value in degrees.

---

### userRelativeDirection
This variable is used for checking the direction the user was lost in.

#### Inputs:
- None

#### Outputs:
- `XDirection` - The user's relative direction.

---

### previousUserAngle
This variable stores the previous angle of the user.

#### Inputs:
- None

#### Outputs:
- `Double` - The previous user angle.

---

### currentUserAngle
This variable stores the current angle of the user.

#### Inputs:
- None

#### Outputs:
- `Double` - The current user angle.

---

### xPosition
This variable stores the X direction position of the user.

#### Inputs:
- None

#### Outputs:
- `XDirection` - The X position of the user.

---

### xMotion
This variable stores the X direction motion of the user.

#### Inputs:
- None

#### Outputs:
- `XMovement` - The X motion of the user.

---

### previousUserDistance
This variable stores the previous distance of the user.

#### Inputs:
- None

#### Outputs:
- `Double` - The previous user distance.

---

### currentUserDistance
This variable stores the current distance of the user.

#### Inputs:
- None

#### Outputs:
- `Double` - The current user distance.

---

### yPosition
This variable stores the Y direction position of the user.

#### Inputs:
- None

#### Outputs:
- `YDirection` - The Y position of the user.

---

### yMotion
This variable stores the Y direction motion of the user.

#### Inputs:
- None

#### Outputs:
- `YMovement` - The Y motion of the user.

---

### detectionState
This state flow determines the detection state using Y-position data.

#### Inputs:
- None

#### Outputs:
- `StateFlow<YDirection>` - The detection state.

---

### interruptFlags
This mutable map holds interrupt flags.

#### Inputs:
- None

#### Outputs:
- `Map<String, Boolean>` - The interrupt flags.

---

### repeatSpeechFlag
This flag determines if speech should be repeated.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if speech should be repeated; otherwise, `false`.

---

### talkingInThreadFlag
This flag determines if talking in a thread is ongoing.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if talking in a thread is ongoing; otherwise, `false`.

---

### repeatGoToFlag
This flag determines if 'go to' action should be repeated.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if 'go to' action should be repeated; otherwise, `false`.

---

### interruptTriggerDelay
This variable defines the delay before triggering an interrupt.

#### Inputs:
- None

#### Outputs:
- `Int` - The delay value in seconds.

---

### resetTourEarly
This flag resets the tour early.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if the tour should be reset early; otherwise, `false`.

---

### preventResetFromIdle
This flag prevents reset from idle state.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if reset from idle should be prevented; otherwise, `false`.

---

### triggeredInterrupt
This flag indicates if an interrupt was triggered.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if an interrupt was triggered; otherwise, `false`.

---

### isListening
This state flow checks if Temi is listening to the user.

#### Inputs:
- None

#### Outputs:
- `StateFlow<Boolean>` - Returns `true` if Temi is listening; otherwise, `false`.

---

### isGoing
This state flow checks if Temi is going.

#### Inputs:
- None

#### Outputs:
- `StateFlow<Boolean>` - Returns `true` if Temi is going; otherwise, `false`.

---

### isSpeaking
This state flow checks if Temi is speaking.

#### Inputs:
- None

#### Outputs:
- `StateFlow<Boolean>` - Returns `true` if Temi is speaking; otherwise, `false`.

---

### responseGPT
This variable stores the response from GPT.

#### Inputs:
- None

#### Outputs:
- `String?` - The response from GPT or `null`.

---

### errorFlagGPT
This flag indicates if there was an error with GPT.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if there was an





# Functions for View

### Brief Explanation
This section contains functions related to the view and user interactions, such as detecting misuse states and controlling the volume of the Temi robot.

### Functions Table

| Function Name       | Description                                            |
|---------------------|--------------------------------------------------------|
| [`isMisuseState`](#isMisuseState)     | Checks if the current state is one of misuse, such as being dragged or lifted. |
| [`volumeControl`](#volumeControl)     | Controls the volume of the Temi robot.                 |

## Detailed Function Descriptions

### [isMisuseState()](#isMisuseState)
The `isMisuseState()` function checks if the current state is one of misuse, such as being dragged or lifted.

#### Inputs:
- None

#### Outputs:
- `Boolean` - Returns `true` if the current state is a misuse state; otherwise, returns `false`.

---

### [volumeControl()](#volumeControl)
The `volumeControl()` function controls the volume of the Temi robot.

#### Inputs:
- `volume: Int` - The desired volume level.

#### Outputs:
- None


# System Functions 

### Brief Explanation
This section contains utility functions used to perform various system-level operations, such as delays, condition checks, and angle calculations.

### Functions Table

| Function Name       | Description                                            |
|---------------------|--------------------------------------------------------|
| [`buffer`](#buffer)            | Suspends the coroutine for 100 milliseconds.           |
| [`conditionTimer`](#conditionTimer)    | Waits for a condition to be met within a specified time.|
| [`conditionGate`](#conditionGate)     | Continuously checks a condition with pauses to avoid busy-waiting.|
| [`getDirectedAngle`](#getDirectedAngle)  | Computes the directed angle difference between two angles.|

## Detailed Function Descriptions

### [buffer()](#buffer)
The `buffer()` function suspends the coroutine for 100 milliseconds.

#### Inputs:
- None

#### Outputs:
- None

---

### [conditionTimer()](#conditionTimer)
The `conditionTimer()` function waits for a condition to be met within a specified time.

#### Inputs:
- `trigger: () -> Boolean` - A lambda expression that returns `true` when the condition is met.
- `time: Int` - The maximum time in seconds to wait for the condition.

#### Outputs:
- None

---

### [conditionGate()](#conditionGate)
The `conditionGate()` function continuously checks a condition and pauses between checks to prevent busy-waiting.

#### Inputs:
- `trigger: () -> Boolean` - A lambda expression that returns `true` while the condition is met.

#### Outputs:
- None

---

### [getDirectedAngle()](#getDirectedAngle)
The `getDirectedAngle()` function computes the directed angle difference between two angles.

#### Inputs:
- `a1: Double` - The first angle in degrees.
- `a2: Double` - The second angle in degrees.

#### Outputs:
- `difference: Double` - The directed angle difference, normalized to the range -180 to 180 degrees.


