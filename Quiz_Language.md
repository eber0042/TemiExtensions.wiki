# How to Add a New Language into the Quiz Application

If you have not used the Quiz Application yet, there is an important feature in it that allows the changing of the language. In this section, you will learn how to add a new language setting into the Quiz Application and understand how it is done. By the end of this, you should have the knowledge to add as many languages as you want to the application and to be able to replicate this system in another application.  

![lang](https://github.com/user-attachments/assets/dbfd9580-0344-4f20-b452-a3f20f9a708a)


## Understanding the System

Before going into how to add a new language, it is important to understand how the system works. If you are not interested in this, go to the subsection **“Adding in a new Language”** below.

In the Quiz Application Code, there is a section under Stuff which shows the function `LocalManager`. The `LocalManager` is what allows the switching between the different language modes. In the Project Files (found on the left, first icon on the vertical bar that looks like a file. Press **Alt + 1** to open) under `app->res->values`, you will find the `string.xml` file that contains all the strings that have been extracted for all supported languages.




Note the two letters in brackets for the `string.xml`, these are essentially the ID codes to reference those languages. The `(ja)` stands for Japanese and the `(ba)` stands for German Bavarian. The one `string.xml` without the brackets with the two letters is the default language of English and can be seen as having `(en)` as its ID. This ID is what is passed to the `LocalManager` function to inform the system which language to switch to.

The exact two letters used for the ID are not important, but only two lowercase letters can be used for the ID. If this is not followed, it will cause an error in the application when run. The name of the ID will need to be changed before the system will function again. Fixing this will be addressed in the next section.

---

## Adding in a New Language

### Steps:

1. Press **Alt + 1** to open up the project file. Go to `app->res->values`.  

![lang1](https://github.com/user-attachments/assets/d2fa2f9c-c4e9-4173-b869-b11ad1342f14)

2. Right-click on `values`, then click on **New** and then **Sample Data Directory**.  ![lang2](https://github.com/user-attachments/assets/f93a6d1f-5884-4ff6-a776-385aea33c934)


3. Within the new prompt page, go to **File name** and add `strings.xml`. In the **Directory name**, keep `values` and add `-##`. The `##` should be replaced with the ID you will be using. Please see **Naming Rules** for more information on how to name files as well as what to use for the ID. Once done, click **OK**. A new resource should appear in the `strings` folder.

![lang3](https://github.com/user-attachments/assets/599d1b4d-f408-4031-8928-e608b87943cb)


4. Go to `app->res->raw` and copy and paste `quizen.txt` in the same section. When done, a prompt will appear. In the section **New name**, change the name from `quizen.txt` to `quiz##.txt` where `##` is the ID that you chose in step 3. Once done, click **OK**.

![lang4](https://github.com/user-attachments/assets/28cfc58c-7d9d-4f75-85f2-502249341a49)


5. Within the code, look for the function `DropdownMenuSample`. A quick way to do this is to press **Ctrl + F**. This will allow you to use Android Studio’s search system. By inputting `DropdownMenuSample` into the search bar, it will highlight all instances of this name in the code. Use the arrows in the search bar to navigate through instances.

![lang5](https://github.com/user-attachments/assets/bb61d0bf-bc4d-44cf-8101-3fa314e1c123)


6. Scroll down until you reach the bottom of the function.  

![lang6](https://github.com/user-attachments/assets/59d04823-7e56-4e0e-96fe-1d83823e48b6)

7. Highlight the nested function `DropdownMenuItem` and copy and paste it below the previous `DropdownMenuItem`.  

![lang7](https://github.com/user-attachments/assets/449ee174-fac5-40ed-ab43-df49648fcb38)

8. In the new `DropdownMenuItem` that was just created, go to the **text** property and replace the string parameter with your language name.  

![lang8](https://github.com/user-attachments/assets/73a6a984-5bd4-40bf-85f5-ed440ba18ca7)

9. Highlight the string parameter that you just added, click the **lightbulb icon**, then select **Extract string resource**.  

![lang9](https://github.com/user-attachments/assets/171a8743-21f9-4db5-b2c4-7a7181d2ad6d)

10. In the prompt that opens up, if needed, change the **Resource name**. Note that the resource name must be all lowercase. If not, there will be an error. In the **Create the resource in directories** section, select all options available. Once done, click **OK**.  

![lang10](https://github.com/user-attachments/assets/a0adf9a4-e182-40ad-8f32-44876df9843d)

11. In the property **OnClick**, change the property `selectedOption` from `R.string.[current name]` to `R.string.[your name]`.  

![lang11](https://github.com/user-attachments/assets/2e480585-e180-4e0e-8493-9f4b66dc708d)

12. Next, go to `RescourceManager.setResource(R.raw.quiz[current ID])` and change it to `RescourceManager.setResource(R.raw.quiz[your ID])`.  

![lang12](https://github.com/user-attachments/assets/f0961e73-de6f-4b2f-85fc-0cebb03f8b1f)

13. Next, go to `LocaleManager.setLocale(context, [current ID])` and change it to `LocaleManager.setLocale(context, [your ID])`.  

![lang13](https://github.com/user-attachments/assets/0cd0af5b-725b-40fa-b291-d1e5498702d6)

14. Press **Alt + 1** to go to the **Project File**, then go to `app->res->raw` and double-click on all `quiz##.txt` files. Then go to `app->res->values->strings` and double-click on all `strings.xml` files. This should open up the files in the coding area. Within these files, add translations as needed.

![lang14](https://github.com/user-attachments/assets/72e83ed0-a1c0-4b15-af7a-dfe5b2d05ef9)


---

By following these steps, you will have successfully added a new language to the Quiz Application!

