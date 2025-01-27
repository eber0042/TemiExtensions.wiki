# Creating a New Application for the Temi

This section will guide you through developing your first application on a Temi robot using Android Studio. It is assumed that:  
- You have installed and set up Android Studio on your device.  
- You have downloaded the necessary files for starting an Android Debug Bridge (ADB).  
- You know how to connect a Temi and PC successfully.  

The developed code is intended for use on **version 3** of the Temi robot.

---

### Steps to Create a New Application
1. **Create a New Application**  
   - Use the **Phone and Tablets format** and select **Empty Activity**.  
   - Click **Next** in the bottom-right corner (second button from the left).  

![new_application](https://github.com/user-attachments/assets/69a5b62e-ac39-4d3b-a3c7-b16ebd87de20)

2. **Set Application Details**  
   - **Name your application**: For this demonstration, name it "Demo Temi".  
   - **Set the SDK version**:  
     - The minimum version needed to run the application on version 2 of the Temi robot is **API 23**.  
     - The default for version 3 is **API 24**.  
     - Note that the API level can be changed in `build.gradle.kts (Module: app)`.  
   - Click the **Finish** button (last button on the right).  

![new_application1](https://github.com/user-attachments/assets/f5641cfa-9aae-4776-b33e-ecd793d60d25)

3. **Wait for Gradle Project Sync**  
   - The Gradle Project will sync automatically.  
   - **Note**: If you are using the NYP school network, syncing the Gradle file may fail. To resolve this:  
     - Switch to a non-school network and sync the files.  
     - Once the files have synced, you can return to the school network.

![new_application2](https://github.com/user-attachments/assets/b668dcf9-8a44-4229-8b16-8065d4a1e6b7)

---

### Testing Your Application
1. **Upload the Application to Temi**  
   - Run the application by pressing the **blue play button** at the top middle of the screen.  
   - This uploads the application to the Temi.  
   - Once uploaded, you should see a white screen on the Temi with the text **"Hello Android!"** in the top-left corner.  

![new_application3](https://github.com/user-attachments/assets/eceabfae-1612-433b-991d-44a2da0e100b)

---

### Troubleshooting
If you encounter issues when running the application, follow these steps:
![new_application4](https://github.com/user-attachments/assets/e78f0ffb-e737-410e-b11b-50a8a2445892)

#### Common Error: API Level Mismatch
1. **Open the Project Files**  

   - Click the **project icon** (a file icon) near the top left to expand the project files.


2. **Modify the Build File**  
   - Expand the **“Gradle Scripts”** section.  
   - Double-click on `build.gradle.kts (Module: app)` to open the build file.  

![new_application5](https://github.com/user-attachments/assets/e6055ca6-d7cd-4936-b2d9-a97744fd2876)

3. **Update SDK Levels**  
   - Press **CTRL + F** to open the search window.  
   - Search for `compileSdk` and `targetSdk`, then replace the value `34` with `35`.  
   - To support API 23 (for version 2 Temi robots), search for `minSdk` and replace the value `24` with `23`.

![new_application6](https://github.com/user-attachments/assets/6e05b20b-7a85-45d1-adac-bf451129e92a)

4. **Sync the Gradle**  
   - Save the changes and sync the Gradle.  

![new_application7](https://github.com/user-attachments/assets/72676c23-7074-4cc8-b3f0-8886e25f3cca)

You should now be able to download your application onto the Temi.

---

### Additional Notes
- When creating a new application, the **default API level is 24**.  
- For version 2 Temi robots, ensure that the `minSdk` level is set to `23`.

By following these steps, you should have a functional application ready for your Temi robot.
