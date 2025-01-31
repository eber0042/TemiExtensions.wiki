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

---

## Function Details
### speak
**Description:** Makes the robot speak a given text.

**Input:**
- `speech: String` - The text to be spoken.
- `buffer: Long` - Delay before speaking.
- `haveFace: Boolean` (default `true`) - Whether to show an animation.

**Output:** None

### turnBy
**Description:** Rotates the robot by a specified angle.

**Input:**
- `degree: Int` - Rotation angle.
- `speed: Float` (default `1f`) - Rotation speed.
- `buffer: Long` - Delay before executing.

**Output:** None

### tiltAngle
**Description:** Adjusts the robot's tilt angle.

**Input:**
- `degree: Int` - Tilt angle.
- `speed: Float` (default `1f`) - Speed of tilt.
- `buffer: Long` - Delay before executing.

**Output:** None

### listOfLocations
**Description:** Logs stored locations.

**Input:** None

**Output:** Logs the list of locations.

### goTo
**Description:** Moves the robot to a predefined location.

**Input:**
- `location: String` - Name of the location.
- `backwards: Boolean` (default `false`) - Whether to move backward.

**Output:** None

### setGoToSpeed
**Description:** Sets the robot's movement speed.

**Input:**
- `speedLevel: SpeedLevel` - Speed setting.

**Output:** None

### goToPosition
**Description:** Moves the robot to a specific position.

**Input:**
- `position: Position` - Target position.

**Output:** None

### skidJoy
**Description:** Moves the robot with joystick-style controls.

**Input:**
- `x: Float` - X-axis speed.
- `y: Float` - Y-axis speed.

**Output:** None

### askQuestion
**Description:** Makes the robot ask a question.

**Input:**
- `question: String` - Question to ask.

**Output:** None

### wakeUp
**Description:** Wakes up the robot.

**Input:** None

**Output:** None

### finishConversation
**Description:** Ends the current conversation.

**Input:** None

**Output:** None

### getPosition
**Description:** Retrieves the robot's position.

**Input:** None

**Output:** `Position`

### getMapData
**Description:** Retrieves the map data.

**Input:** None

**Output:** `MapDataModel?`

### detectionMode
**Description:** Toggles object detection mode.

**Input:**
- `detectionOn: Boolean` - Whether detection is enabled.

**Output:** None

### togglePowerButton
**Description:** Enables or disables the power button.

**Input:**
- `toggleOn: Boolean` - Whether to enable or disable.

**Output:** None

### getPositionYaw
**Description:** Retrieves the yaw value of the robot.

**Input:** None

**Output:** `Float`

### volumeControl
**Description:** Adjusts the robot's volume.

**Input:**
- `volume: Int` - Volume level.

**Output:** None

### setMainButtonMode
**Description:** Enables or disables the main button.

**Input:**
- `isEnabled: Boolean` - Whether the button is enabled.

**Output:** None

### setCliffSensorOn
**Description:** Toggles cliff sensors.

**Input:**
- `sensorOn: Boolean` - Whether sensors are active.

**Output:** None

### stopMovement
**Description:** Stops all robot movement.

**Input:** None

**Output:** None

### constrainBeWith
**Description:** Constrains the "Be With Me" behavior.

**Input:** None

**Output:** None

### getBatteryLevel
**Description:** Retrieves the battery level.

**Input:** None

**Output:** `Int` - Battery percentage (-1 if unavailable).

---
