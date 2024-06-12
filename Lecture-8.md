
9.ACCESS CONTROL ISSUES - PART 1
We explore the application by entering values in the search EditText field
![image](https://github.com/archie-archana/Android-security/assets/140914702/b56f88fa-9e2b-471d-89c9-7cc55378d23f)



by pressing view API CREDENTIALS

![image](https://github.com/archie-archana/Android-security/assets/140914702/5ee92f0e-0321-414c-92e0-93ced8e7cac7)


Our aim is without any userinteraction we need acces that API CREDENTIALS

When we open the adb logcat and click on the button, we can find the activity name. Command

logcat | grep -i “APICredActivity”
![image](https://github.com/archie-archana/Android-security/assets/140914702/f70f8660-f498-461b-8beb-669330bba81a)

So we run the following command:

adb shell am start –n jakhar.aseem.diva/.APICredsActivity
and confirm that when we run the following command with the device on the screen with the button.And it automatically shows the screen with the credentials without restrictions, like we had pressed the button.