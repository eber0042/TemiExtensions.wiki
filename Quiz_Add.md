# How to Add New Quizzes into the Quiz Application

## **NOTE**
At this point, there is no way to access the code for the Temi Quiz Application. In the future, a GitHub repository will be created where the files can be downloaded. This manual is currently in development.

## **Instructions**
This section outlines the steps required to add a new quiz to the Temi Quiz Application. The process has been designed to require only basic computer literacy and minimal programming knowledge.

### **Step 1: Opening the Project in Android Studio**

1. **Launch Android Studio** on your computer.
2. The quiz application project is saved under the name **"Temi"**.
3. To confirm you have the correct project open, check the **top-left corner** of Android Studio.
4. If the project name is not **"Temi"**, follow these steps:
   - Click on the **icon with four horizontal grey lines**.

![quizq](https://github.com/user-attachments/assets/fab0c308-103c-4e74-baca-ae3b076b3752)

   - This will open a drop-down menu.
   - Select **"Open"**.

![quizq1](https://github.com/user-attachments/assets/d544c221-5b53-4b75-b888-8a553e2ea601)

   - A file selection prompt will appear.

![quizq2](https://github.com/user-attachments/assets/b7a30fd5-142d-4e42-80f2-949b59a3f624)

   - Navigate to the **"Temi"** project folder.
   - If installed on another PC, check the **Downloads folder** or where the project was moved.
   - Select the **"Temi"** project and click **"OK"**.

### **Step 2: Locating the Quiz File**


1. With the project open, locate the **Project Icon** on the **top-right** of the screen.
![quizq3](https://github.com/user-attachments/assets/866983ee-9a63-4ec5-9e24-92fc1b8b968d)


2. Click on the **Project Icon** to open the file explorer.
3. Navigate through the following folders in order:
   ```
   app -> res -> raw -> quizen.txt
   ```
4. If successful, a text file will open in the main work area where quiz questions can be added.

### **Step 3: Understanding Quiz Files**

- The **"quizen.txt"** file is for **English quiz questions**.
- The **"quizjp.txt"** file is for **Japanese quiz questions**.
- If the quiz needs only an **English version**, you can ignore **"quizjp.txt"**.
- The quiz will function as long as the **language setting is in English**.

### **Step 4: Adding Quiz Questions**

1. **Clear any existing text** in "quizen.txt" before adding new questions.
2. **Follow the format** below for each question:
```
<Quiz1>
text:-> Single Answer: Which planet is known as the Red Planet?
image:-> R.drawable.image4
background:-> R.drawable.image3
textQuestion:-> true
imageQuestion:-> true
singleOn:-> true
OnCorrect:-> false
surveyOn:-> false
columnLength:-> 3
scoreType:-> s
texts:->
* Mars ; true
* Venus ; false
* Jupiter ; false
* Saturn ; false
* Earth ; false
* Neptune ; false
<end>
   ```
3. To add multiple questions, repeat the format.

### **Step 5: Adding Images to the Quiz**

1. Navigate to the following folder:
   ```
   app -> res -> drawable
   ```
2. Drag and drop the image you want to add into this folder.

### **Step 6: Clearing Previous Quiz Results**

- If you do not want **previous scores** to interfere with the new quiz, clear the previous results before running the application.

By following these steps, you can successfully add new quizzes to the Temi Quiz Application. More updates and access to the GitHub repository will be provided in the future.

