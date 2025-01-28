# Adding a Model to an Application

As was talked about in the previous section, Android Studio uses a **View**, **ViewModel**, **Model** method for organizing code. For the majority of applications, there will be no need to add new views and viewmodels. However, there may be a need to add new models. 

For context, models are added into a program when there is a need for a distinct class to be used. In the previous code, we added the `RoboController`, which is considered a model. This model is used to handle everything needed for the Temi. The **ViewModel** then functions, such as speaking or moving, to get the Temi to do something. 

By separating the model from the ViewModel, it helps manage and improve the readability of the code. Hence, for this section, we will be adding a new model into the application.

The model that we will be adding is called the **AudioPlayer**. As per the name, the audio player is used to play and manage audio within the application that is outside of the Temi talking. If you want to play music, sound effects, and so on, this model will handle it.

## Step 1: Create the Model

The first step is to create a model in the project file, repeating the same process as was done in [Formatting an Application](Format_Application). Ensure you use a `class` and name the file `AudioPlayer`. If you are not sure how this is done, please review **Step 3** from [Formatting an Application](Format_Application).

## Step 2: Add the AudioPlayer Code

Within the new `AudioPlayer` model, add the following code. For more information on what it can do, go to **{NEED TO ADD THIS IN}**:
