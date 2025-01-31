# RobotController Documentation

## Overview
The `RobotController` module provides an interface for controlling and interacting with a Temi robot. It includes functions for speech, movement, sensor control, and system settings. The module listens to various robot events and maintains stateful information about the robot's status.

---

## Function Summary
| Function | Description |
|----------|-------------|
| [speak](#speak) | Makes the robot speak a given text. |
| [turnBy](#turnby) | Rotates the robot by a specified angle. |
| [tiltAngle](#tiltangle) | Adjusts the robot's tilt angle. |
| [listOfLocations](#listoflocations) | Logs stored locations. |
| [goTo](#goto) | Moves the robot to a predefined location. |
| [setGoToSpeed](#setgotospeed) | Sets the robot's movement speed. |
| [goToPosition](#gotoposition) | Moves the robot to a specific position. |
| [skidJoy](#skidjoy) | Moves the robot with joystick-style controls. |
| [askQuestion](#askquestion) | Makes the robot ask a question. |
| [wakeUp](#wakeup) | Wakes up the robot. |
| [finishConversation](#finishconversation) | Ends the current conversation. |
| [getPosition](#getposition) | Retrieves the robot's position. |
| [getMapData](#getmapdata) | Retrieves the map data. |
| [detectionMode](#detectionmode) | Toggles object detection mode. |
| [togglePowerButton](#togglepowerbutton) | Enables or disables the power button. |
| [getPositionYaw](#getpositionyaw) | Retrieves the yaw value of the robot. |
| [volumeControl](#volumecontrol) | Adjusts the robot's volume. |
| [setMainButtonMode](#setmainbuttonmode) | Enables or disables the main button. |
| [setCliffSensorOn](#setcliffsensoron) | Toggles cliff sensors. |
| [stopMovement](#stopmovement) | Stops all robot movement. |
| [tileAngle](#tileangle) | Adjusts tilt angle (duplicate of `tiltAngle`). |
| [constrainBeWith](#constrainbewith) | Constrains the "Be With Me" behavior. |
| [getBatteryLevel](#getbatterylevel) | Retrieves the battery level. |

---

## Variable & Enum Summary
| Name | Type | Description |
|------|------|-------------|
| `_isReady` | `MutableStateFlow<Boolean>` | Tracks robot readiness. |
| `_ttsStatus` | `MutableStateFlow<TtsStatus>` | Monitors TTS status. |
| `_detectionStateChangedStatus` | `MutableStateFlow<DetectionStateChangedStatus>` | Stores detection state changes. |
| `_movementStatusChangedStatus` | `MutableStateFlow<MovementStatusChangedStatus>` | Stores movement status updates. |
| `_dragged` | `MutableStateFlow<Dragged>` | Tracks drag state. |
| `_lifted` | `MutableStateFlow<Lifted>` | Tracks lift state. |
| `_wakeUp` | `MutableStateFlow<WakeUp>` | Tracks wake-up state. |
| `_conversationStatus` | `MutableStateFlow<ConversationStatus>` | Stores conversation status. |
| `_locationState` | `MutableStateFlow<LocationState>` | Stores location state updates. |
| `_beWithMeStatus` | `MutableStateFlow<BeWithMeState>` | Tracks "Be With Me" mode state. |

## Enum & Data Class Overview

| Name                           | Type        | Description |
|--------------------------------|------------|-------------|
| `TtsStatus`                    | Data Class | Represents the status of a text-to-speech request. |
| `DetectionStateChangedStatus`   | Enum       | Represents object detection states (e.g., detected, lost, idle). |
| `DetectionDataChangedStatus`    | Data Class | Stores detection-related data such as angle and distance. |
| `MovementType`                  | Enum       | Defines movement modes (e.g., joystick control, turning). |
| `MovementStatus`                | Enum       | Represents different movement states (e.g., start, going, obstacle detected). |
| `MovementStatusChangedStatus`   | Data Class | Stores the movement type and status. |
| `Dragged`                       | Data Class | Indicates whether an object has been dragged. |
| `Lifted`                        | Data Class | Indicates whether an object has been lifted. |
| `AskResult`                     | Data Class | Stores the result of an inquiry, including an ID based on timestamp. |
| `Language`                      | Enum       | Lists supported languages with corresponding integer values. |
| `WakeUp`                        | Data Class | Stores the result of a wake-up event. |
| `WaveForm`                      | Data Class | Represents waveform data as a byte array. Overrides `equals` and `hashCode`. |
| `ConversationStatus`            | Data Class | Stores conversation status with a status code and text. |
| `ConversationAttached`          | Data Class | Indicates whether a conversation module is attached. |
| `LocationState`                 | Enum       | Represents navigation states (e.g., start, calculating, going, complete). |
| `BeWithMeState`                 | Enum       | Represents the "Be With Me" behavior states (e.g., tracking, obstacle detected). |

---

## Detailed Function Descriptions

### [speak()](#speak)

The `speak()` function makes the robot speak a given text.

#### Inputs:
- `speech: String` - The text to be spoken.
- `buffer: Long` - Delay before speaking.
- `haveFace: Boolean` (default `true`) - Whether to show an animation.

#### Outputs:
- None

---

### [turnBy()](#turnBy)

The `turnBy()` function rotates the robot by a specified angle.

#### Inputs:
- `degree: Int` - Rotation angle.
- `speed: Float` (default `1f`) - Rotation speed.
- `buffer: Long` - Delay before executing.

#### Outputs:
- None

---

### [tiltAngle()](#tiltAngle)

The `tiltAngle()` function adjusts the robot's tilt angle.

#### Inputs:
- `degree: Int` - Tilt angle.
- `speed: Float` (default `1f`) - Speed of tilt.
- `buffer: Long` - Delay before executing.

#### Outputs:
- None

---

### [listOfLocations()](#listOfLocations)

The `listOfLocations()` function logs stored locations.

#### Inputs:
- None

#### Outputs:
- Logs the list of locations.

---

### [goTo()](#goTo)

The `goTo()` function moves the robot to a predefined location.

#### Inputs:
- `location: String` - Name of the location.
- `backwards: Boolean` (default `false`) - Whether to move backward.

#### Outputs:
- None

---

### [setGoToSpeed()](#setGoToSpeed)

The `setGoToSpeed()` function sets the robot's movement speed.

#### Inputs:
- `speedLevel: SpeedLevel` - Speed setting.

#### Outputs:
- None

---

### [goToPosition()](#goToPosition)

The `goToPosition()` function moves the robot to a specific position.

#### Inputs:
- `position: Position` - Target position.

#### Outputs:
- None

---

### [skidJoy()](#skidJoy)

The `skidJoy()` function moves the robot with joystick-style controls.

#### Inputs:
- `x: Float` - X-axis speed.
- `y: Float` - Y-axis speed.

#### Outputs:
- None

---

### [askQuestion()](#askQuestion)

The `askQuestion()` function makes the robot ask a question.

#### Inputs:
- `question: String` - Question to ask.

#### Outputs:
- None

---

### [wakeUp()](#wakeUp)

The `wakeUp()` function wakes up the robot.

#### Inputs:
- None

#### Outputs:
- None

---

### [finishConversation()](#finishConversation)

The `finishConversation()` function ends the current conversation.

#### Inputs:
- None

#### Outputs:
- None

---

### [getPosition()](#getPosition)

The `getPosition()` function retrieves the robot's position.

#### Inputs:
- None

#### Outputs:
- `Position`

---

### [getMapData()](#getMapData)

The `getMapData()` function retrieves the map data.

#### Inputs:
- None

#### Outputs:
- `MapDataModel?`

---

### [detectionMode()](#detectionMode)

The `detectionMode()` function toggles object detection mode.

#### Inputs:
- `detectionOn: Boolean` - Whether detection is enabled.

#### Outputs:
- None

---

### [togglePowerButton()](#togglePowerButton)

The `togglePowerButton()` function enables or disables the power button.

#### Inputs:
- `toggleOn: Boolean` - Whether to enable or disable.

#### Outputs:
- None

---

### [getPositionYaw()](#getPositionYaw)

The `getPositionYaw()` function retrieves the yaw value of the robot.

#### Inputs:
- None

#### Outputs:
- `Float`

---

### [volumeControl()](#volumeControl)

The `volumeControl()` function adjusts the robot's volume.

#### Inputs:
- `volume: Int` - Volume level.

#### Outputs:
- None

---

### [setMainButtonMode()](#setMainButtonMode)

The `setMainButtonMode()` function enables or disables the main button.

#### Inputs:
- `isEnabled: Boolean` - Whether the button is enabled.

#### Outputs:
- None

---

### [setCliffSensorOn()](#setCliffSensorOn)

The `setCliffSensorOn()` function toggles cliff sensors.

#### Inputs:
- `sensorOn: Boolean` - Whether sensors are active.

#### Outputs:
- None

---

### [stopMovement()](#stopMovement)

The `stopMovement()` function stops all robot movement.

#### Inputs:
- None

#### Outputs:
- None

---

### [constrainBeWith()](#constrainBeWith)

The `constrainBeWith()` function constrains the "Be With Me" behavior.

#### Inputs:
- None

#### Outputs:
- None

---

### [getBatteryLevel()](#getBatteryLevel)

The `getBatteryLevel()` function retrieves the battery level.

#### Inputs:
- None

#### Outputs:
- `Int` - Battery percentage (-1 if unavailable).
