# How to Add Images to Android Studio

Step gained from: [Android Studio Developing First App](https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app#0)

## Step 1: Open the Resource Manager
1. In Android Studio, click **View > Tool Windows > Resource Manager** or click the **Resource Manager** tab next to the **Project** window.
   

![imageShow](https://github.com/user-attachments/assets/ee8858a7-c969-469a-b8f8-0a4dc7fae153)

   
<img width="372" alt="imageShow1" src="https://github.com/user-attachments/assets/86dba332-4940-468e-ad1e-eac6511af19a" />


   **Note:** The **Resource Manager** is a tool window that lets you import, create, manage, and use resources in your app.

## Step 2: Import Drawables
2. Click **+ (Add resources to the module) > Import Drawables**.
   
   

<img width="365" alt="imageShow2" src="https://github.com/user-attachments/assets/e85aa1e4-b4a0-4b0d-a9c8-2f36acea71ce" />


## Step 3: Select the Image File
3. In the file browser, select the image file that you downloaded and then click **Open**.
   
   This action opens the **Import Drawables** dialog.
   
   
![imageShow3](https://github.com/user-attachments/assets/62cb09ea-6ca9-43cc-92c6-9d012f9d3b79)



## Step 4: Adjust Density Settings
4. Android Studio shows you a preview of the image. Select **Density** from the **QUALIFIER TYPE** drop-down list.
   
   
![imageShow4](https://github.com/user-attachments/assets/98ee24a0-dc14-4422-b94b-b57ac4b2a8a5)



5. Select **No Density** from the **VALUE** list.
   
  
![imageShow5](https://github.com/user-attachments/assets/2842ad2f-2faa-4027-ae4c-b70379200e93)



### Understanding Pixel Density
Android devices come in different screen sizes (phones, tablets, and TVs, for example), and their screens also have different pixel densities. For example:
   - One device might have **160 pixels per square inch**.
   - Another device might have **480 pixels per square inch**.
   
If you don't account for these variations, the system may scale your images, potentially causing:
   - Blurry images
   - Large images that consume excessive memory
   - Improperly sized images
   
For **photographs and background images**, such as the current example **androidparty.png**, it is best to place them in the **drawable-nodpi** folder. This prevents automatic resizing by the system.

For more details, refer to [Support different pixel densities](https://developer.android.com/training/multiscreen/screendensities).

## Step 5: Finalizing the Import
6. Click **Next**.
7. Android Studio will show you the folder structure where the image will be placed. Notice the **drawable-nodpi** folder.
8. Click **Import (C)**.
   
   
![imageShow6](https://github.com/user-attachments/assets/8c7d7a8f-9cba-4dc9-8f25-d60d83918113)



## Step 6: Verifying the Imported Image
9. Android Studio will create a **drawable-nodpi** folder and place your image in it. In the **Android Studio project view**, the resource name will be displayed as **androidparty.png (nodpi)**.
   
   
![imageShow7](https://github.com/user-attachments/assets/35e7f197-da4f-4321-8eb1-5bbdfd35b964)



10. If the image is imported successfully, Android Studio will add it to the list under the **Drawable** tab. This list includes all images and icons used in the app.
   
    
<img width="476" alt="imageShow8" src="https://github.com/user-attachments/assets/d10fecd5-fc50-4685-b87e-8a2e270b1066" />



## Step 7: Confirm the Image is in the Drawable Folder
11. Switch back to the **Project view** by clicking **View > Tool Windows > Project** or clicking the **Project** tab on the far left.
12. Navigate to **app > res > drawable** to confirm that the image is present.
   
<img width="485" alt="imageShow9" src="https://github.com/user-attachments/assets/d64533a6-149b-4447-8362-167d79ed09c6" />

