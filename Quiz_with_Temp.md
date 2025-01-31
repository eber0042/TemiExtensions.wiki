# Setup Quiz with Temp

This section will outline the process needed to set up Bluetooth Low Energy (BLE) to work using Android Studio. For the purposes of this section, it is assumed that the goal is to connect to an Ada Blue Fruit. It is further assumed that Ada Blue Fruit is connected to an Arduino Uno. While it is possible to use this section as a guide for similar projects, there will most likely be some differences. These should be kept in mind when progressing through. 

![first](https://github.com/user-attachments/assets/34807fc6-31b3-4fc5-9f2c-5a7392385285)

For general understanding, the Arduino Uno is a microcontroller board that allows for connecting and programming different actuators and sensors. The Ada Blue Fruit is a module that can be connected to the Arduino Uno. This module is a system that allows BLE connectivity between the Arduino and other devices. An example of the connection between the two devices can be seen in Figure 11. For this set up, a Micro Servo is also connected to the Arduino Uno. The goal of this project is to get an application set up on the Temi that has the ability to connect to the Ada Blue Fruit. From there, the Temi will have a button that allows the application to send a signal to the Ada Blue Fruit to move the Micro Servo.

There are two different main steps to getting this system set up. The first is developing the android application and the second is developing the Arduino Uno Software. Out of these two different steps, the easiest to complete first is the Arduino Uno Software. This will be looked at first.

### Set Up Quiz with Temi

1. **Connect Arduino to Temi:**
   - Ensure that the programmed Arduino is connected to the Temi. Since the system works over BLE, it does not need to be connected to the Temi for communication, but only for power. 

![IMG20250131171243](https://github.com/user-attachments/assets/9282bd31-feda-42b7-849c-cb663b2ecd2a)

![IMG20250131171326](https://github.com/user-attachments/assets/90844b74-27f8-4b2f-bbdf-cffba6661667)


2. **Verify Power:**
   - You will know the system is powered when the Ada Blue Fruit has a flashing red LED.

![IMG20250131171412](https://github.com/user-attachments/assets/1752bb70-5ed6-4a8c-813b-af5e63b764f6)


3. **Open Quiz Application:**
   - Open up the quiz application on Temi.

![IMG20250131171543](https://github.com/user-attachments/assets/cff28b23-b991-422a-9a39-a0d09137dbcb)


4. **Select BLE:**
   - Select the BLE option at the bottom left corner of the application.

5. **Enter Password:**
   - Enter the default password ‘1234’ when prompted.

![IMG20250131171548](https://github.com/user-attachments/assets/3edf47f2-e530-4009-942a-2025c54101f3)


6. **Allow Permissions:**
   - If the application is uploaded for the first time, you will be prompted by a button to allow required permissions. Press the button and a menu will pop up. Allow all permissions for the app to work.

![IMG20250131171603](https://github.com/user-attachments/assets/30cb60e7-7bb0-4514-ac5d-ca5e51fea5c5)


7. **Exit Permissions Menu:**
   - Once all permissions are given, exit the menu. You will be taken back to the application.

![IMG20250131171614](https://github.com/user-attachments/assets/e89a12f8-7664-4281-957e-4b085f01f3ac)

![IMG20250131171625](https://github.com/user-attachments/assets/94801423-ef6f-4bb2-8982-d94846ce7276)


8. **Scan for Ada Blue Fruit:**
   - Press the button to scan for the Ada Blue Fruit and wait for a few seconds before pressing again. If you do not see the Ada Blue Fruit connection, repeat the process until it is present.

![IMG20250131171631](https://github.com/user-attachments/assets/e6b66975-9372-44b3-a453-8076aee031e8)

![IMG20250131171649](https://github.com/user-attachments/assets/af8ed90e-4b51-4675-89cd-0c09429d6578)

9. **Connect to Ada Blue Fruit:**
   - Press the name of the Ada Blue Fruit and check to see if the module has a blue LED. If this is the case, your module is connected.

![IMG20250131171657](https://github.com/user-attachments/assets/7a457b1d-9c40-45e1-b55b-0bd1188a52e3)

10. **Test Servo Motor:**
    - To test the servo motor, press the move servo button and you will see it move if everything is set up correctly.


![IMG20250131171702](https://github.com/user-attachments/assets/b328eee5-e42b-4566-a5e9-a8ca70ce5d7e)


By following these steps, you will be able to set up BLE connectivity with the Ada Blue Fruit module and control the Micro Servo via the Temi application.
