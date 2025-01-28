# How to set up Android Debug Bridge (ADB) on Microsoft Windows

Note that [this link](https://www.xda-developers.com/install-adb-windows-macos-linux/) provides the original instructions for this section. The files needed can be found [here](https://github.com/eber0042/TemiExtensions/tree/main/platform-tools) which can also be obtained from the previous link.

1. Ensure the PC and Temi Robot are on the same network.

2. On the Temi Robot, go to **Settings**.

3. Scroll to the bottom of the menu and select **‘Developer Tools’**.

4. Select **‘ADB Connection to Temi’**.

5. Press the **‘OPEN PORT’** button that appears at the bottom center of the screen (it should change to **‘CLOSE PORT’**).

6. You can now create and implement applications on the Temi Robot.

7. Download the **Android SDK Platform Tools ZIP file** for Windows.

8. Extract the contents of this ZIP file into an easily accessible folder (such as `C:\platform-tools`).

9. Open **File Explorer** and browse to where you extracted the contents of this ZIP file.

10. Right-click an empty area of the File Explorer window and choose **Open in Terminal**. 
    - If you have an older version of Windows without Windows Terminal, hold **Shift** on the keyboard while right-clicking, then choose **Open PowerShell window here**.

![adb](https://github.com/user-attachments/assets/d36a06bb-8bd1-4c86-94b7-d04af84fb4d5)

11. In the terminal, type:
    ```sh
    ./adb connect ###.###.#.# 
    ```
(Replace `###.###.#.#` with the IP address shown on the Temi Robot.  
    To find the IP address:  
    - Go to **Settings** -> **Developer Tools** -> **ADB Connection to Temi**.  
    - The IP address is displayed in green text on this page.  
    **Notes:**  
    - Ensure that the port on the Temi is open, which can be checked on the same page as the IP address.  
    - Verify that the Temi Robot and the PC being used to start ADB are on the same Wi-Fi network.)


![adb_1](https://github.com/user-attachments/assets/bfb92e38-31dd-42fe-86c5-5353a66ee2c3)


12. Check the terminal for a confirmation message indicating a successful connection. If there are any issues and the Temi does not connect, check to see if both the PC and Temi are on the same Wifi network and the port is open on Temi.

![adb_2](https://github.com/user-attachments/assets/f466eb1a-0447-48e0-ad83-c8dcfc5e93ce)

**Troubleshooting:**
- If there are any issues and the Temi does not connect:  
  - Check to see if both the PC and Temi are on the same Wi-Fi network.  
  - Confirm that the port is open on the Temi.

13. The Temi Robot should now appear in the **Device Manager** of Android Studio. At this point, you should be ready to download your application onto Temi.
