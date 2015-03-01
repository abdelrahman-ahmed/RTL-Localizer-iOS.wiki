##  Welcome to the RTL-Localizer-iOS wiki!

This tutorial helps you support right to left languages in your iOS applications in an efficient way.

###  Follow the steps below
1. Open xCode and create new project "Localizer"
   now you have created the project with empty storyboard and launch screen that contains the project 
   name and your company copyright.

2. click "+" sign to add a language
3. click the project to show the project properties and check in "Use Base Internationalization"

   ![](https://cloud.githubusercontent.com/assets/8409822/6431377/9cb3279c-c036-11e4-8f2c-73281d6d0607.png)
  
  after check in "Use Base Internationalization" xCode will ask you to select the files you want as shown below 
  in the next snapshot localize.
  select the files Main.storyboard and LaunchScreen.xib and click Finish.

    ![](https://cloud.githubusercontent.com/assets/8409822/6431378/9cd32790-c036-11e4-898d-96cd3d96bfb8.png)

4. You will see two Strings files are generated for Main.storyboard one for Arabic and the other for English,
   two files for LaunchScreen.xib as well.
    ![](https://cloud.githubusercontent.com/assets/8409822/6431379/9ce5eaba-c036-11e4-9916-7feeb33ffba2.png)

5. Under LaunchScreen.xib click on "LaunchScreen.strings (Arabic)" 
   You will see generated key(object ID) and content for each string in LaunchScreen.xib
   delete the english text and type in the corresponding Arabic translation. 
   
   Don't change the key ,if you do the it will not work.

   ![](https://cloud.githubusercontent.com/assets/8409822/6431380/9d8c7e52-c036-11e4-82e8-8293a5811ce2.png)
  
   ![](https://cloud.githubusercontent.com/assets/8409822/6431381/9ffacd60-c036-11e4-96d2-425b73eeba3d.png)

6. show Assistant Editor to preview the UI

   ![](https://cloud.githubusercontent.com/assets/8409822/6431382/a053ee54-c036-11e4-8d3a-cd6e91aa3e12.png)
 
   ![](https://cloud.githubusercontent.com/assets/8409822/6431383/a0a9fb46-c036-11e4-9823-d771d00f6bf7.png)

   ![](https://cloud.githubusercontent.com/assets/8409822/6431384/a0c0995a-c036-11e4-9fea-64384e88ff4c.png)

7. Build the user Interface as shown below

  ![](https://cloud.githubusercontent.com/assets/8409822/6431385/a1b5d244-c036-11e4-8f62-12948152c960.png)

8. the most important step adding constrains using auto layout
   
   Do not use horizontal constrains for the views you them to be mirrored in RTL languages instead use 
   trailing    and leading constrains    
   ![](https://cloud.githubusercontent.com/assets/8409822/6431386/a264063e-c036-11e4-978a-002016fdbd3a.png)

   ![](https://cloud.githubusercontent.com/assets/8409822/6431387/a3b5b56e-c036-11e4-94b9-8d19a96134f5.png)

9. Translate the english text into Arabic

   ![](https://cloud.githubusercontent.com/assets/8409822/6431390/a471e8ba-c036-11e4-9cc6-1c58fa031e9f.png)

   ![](https://cloud.githubusercontent.com/assets/8409822/6431389/a471bea8-c036-11e4-923d-d85a693a69ef.png)

10. Run the project on a real device (not on the simulator will not work)
    
    ![](https://cloud.githubusercontent.com/assets/8409822/6431428/2fc635e6-c038-11e4-9b39-8e1af145ba74.PNG)
    
    note that in Arabic iOS used the Arabic text and mirrors the views automatically, but unfortunately this 
    is not work for all view such as TableView  and ToolBar, in the next tutorial we are going to handle 
    such case.
    

 
    