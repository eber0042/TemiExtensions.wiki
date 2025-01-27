# Linux: Download and Install Android Studio

## Download Android Studio

1. Open any web browser and navigate to the [Android Studio download page](https://developer.android.com/studio).
   - This is the Android Developers website, where you can download Android Studio. The page automatically detects your operating system.
   
2. Click **Download Android Studio**. The Terms and Conditions page with the Android Studio License Agreement opens.

3. Read the License Agreement.

4. At the bottom of the page, if you agree with the terms and conditions, select the **I have read and agree with the above terms and conditions** checkbox.

5. Click **Download Android Studio** to start the download.

6. When prompted, save the file to a location where you can easily locate it, such as the Downloads folder.

7. Wait for the download to complete. This may take a while and may be a good moment to enjoy some tea!

# Install Android Studio on Linux
![setup_android_icon_8](https://github.com/user-attachments/assets/4b81b8b9-b4e6-4c8b-a1fe-6f4f1b691431)

Open the **Downloads** folder in the terminal.

1. Extract the archive with the `tar` command:
   ```sh
   tar -xzvf android-studio-2022.2.1.20-linux.tar.gz
2. Open the terminal and navigate to the `android-studio/bin` directory:
   ```sh
   cd android-studio/bin
3. Run `studio.sh`:
   ```sh
   ./studio.sh

4. Keep **Do not import settings** selected and click **OK** on the prompt.

![setup_android_icon_9](https://github.com/user-attachments/assets/aa9ff287-a8db-43e4-a2f7-f46fc42f8ec1)

5. Choose whether or not to share usage data with Google.
![setup_android_icon_10](https://github.com/user-attachments/assets/3b01891f-96e8-4c22-841a-199bea77a1ce)

6. Keep **Standard** as the selected install type. Click **Next** to continue.
![setup_android_icon_11](https://github.com/user-attachments/assets/d6bfbe77-72bf-4acd-b07f-5faf6c4f4af5)

7. Choose your preference of **light** or **dark** theme. Screenshots in this course use the light theme, but choose whichever one you prefer. You can always change this later.
![setup_android_icon_12](https://github.com/user-attachments/assets/4d51699d-23eb-4cb3-a319-0fd65f322ea1)

8. Accept all the default settings and click **Next**.
![setup_android_icon_13](https://github.com/user-attachments/assets/ffbcdee3-1e1e-4042-b0a8-7a0b267d0886)

9. Read and agree to the License Agreement for the Android SDK and Android NDK, and click **Next**.
![setup_android_icon_14](https://github.com/user-attachments/assets/f3cff43f-1e43-4e49-9ae3-9e488672139c)

10. You may also see some additional information about hardware acceleration and the Android emulator. Click **Finish**.
![setup_android_icon_15](https://github.com/user-attachments/assets/c0ff4061-1e72-47ca-b02f-e52389f84cc4)


11. During the installation, the setup wizard downloads and installs additional components and tools needed for Android app development.

![setup_android_icon_16](https://github.com/user-attachments/assets/a41d893c-ff47-48ad-9531-ade18ed43e11).

When the installation is complete, click **Finish**.
![setup_android_icon_17](https://github.com/user-attachments/assets/60fa7c3d-230f-4e2f-9e1c-5d238c9b1c9a)

12. The **Welcome to Android Studio** dialog displays, and you're ready to start creating apps!
![Uploading setup_android_icon_18.png…]()


---

### **NOTE**

All development for Temi is done on Android by creating an Android application and importing Temi's SDK. 
- Temi V2's tablet runs on Android 6.0.1 (SDK level 23).
- Temi V3's tablet is running on Android 11 (SDK level 30).
Always use the **Sample app** as a reference.

![v2_v3_compare](https://github.com/user-attachments/assets/4c4fc730-0553-4f68-8726-910d9d131c6c "Left image: Temi V2, Right image: Temi V3")
