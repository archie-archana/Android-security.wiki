
We install the APK to the emulator by typing the below command.

adb install diva-beta.apk
![image](https://github.com/archie-archana/Android-security/assets/140914702/d8c00285-6206-4de8-82e5-b8042b317a72)

![image](https://github.com/archie-archana/Android-security/assets/140914702/f12197e4-0036-49b8-8f07-3682d0383a74)

Insecure Logging We type adb logcat in the terminal window.
adb logcat | grep -i "credit card"
We click on the Insecure Logging button. We type a number in the EditText field and click on the Check Out button. We observe that An error occurred toast message is shown, and that the logcat has logged the input that was entered.
![image](https://github.com/archie-archana/Android-security/assets/140914702/f9a76127-ad7f-4db3-9801-0aec82da94c3)

We open JADX and open the diva-beta.apk file. We observe the decompiled source code and open the LogActivity in the JADX.

![image](https://github.com/archie-archana/Android-security/assets/140914702/ec3d876f-6d81-45c5-846b-80607e6c4f10)


Hardcoding Issues - Part 1 We observe the decompiled source code and open the HardcodeActivity in the JADX.
![image](https://github.com/archie-archana/Android-security/assets/140914702/2424e1f3-1e64-4a87-9211-1fb41e6fbb63)

We type the hardcoded vendor key in the EditText field.

![image](https://github.com/archie-archana/Android-security/assets/140914702/59c45061-18d2-4850-a67e-b98a5816939f)


Insecure Data Storage - Part 1 We explore the application by entering username and password in the EditText field.
image
![image](https://github.com/archie-archana/Android-security/assets/140914702/4fe01496-43ba-43fb-a379-825256ae8507)

We use adb shell to explore the file system used by the application.

![image](https://github.com/archie-archana/Android-security/assets/140914702/7558e383-f044-4285-ba61-19e1a8501b0c)


Inside the /data/data/jakhar.aseem.diva directory, we notice the databases and shared_prefs directory. We type cat shared_prefs/jakhar.aseem.diva_preferences.xml to see the username and password that were saved by the application

![image](https://github.com/archie-archana/Android-security/assets/140914702/5d42f7b1-f48b-4e81-95f9-48fff2059f0e)


We observe the decompiled source code and open the InsecureDataStorage1Activity in the JADX

![image](https://github.com/archie-archana/Android-security/assets/140914702/de5c9804-7231-4eee-a841-510311373674)


Insecure Data Storage - Part 2 We explore the application by entering username and password in the EditText field.
image

We use adb shell to explore the file system used by the application. Inside the /data/data/jakhar.aseem.diva directory, we notice the databases and shared_prefs directory. We observe that there is a new file inside the databases directory.
![image](https://github.com/archie-archana/Android-security/assets/140914702/f0301013-febc-42ad-9dee-ab59fb3fbc7f)

We open the ids2 database using the sqlite3 program, and enter select * from myuser; to view the saved username and password.
![image](https://github.com/archie-archana/Android-security/assets/140914702/102e827d-9334-48d1-a8b2-50c67a57e5f2)

We observe the decompiled source code and open the InsecureDataStorage2Activity in the JADX.

![image](https://github.com/archie-archana/Android-security/assets/140914702/26f0608e-93bf-458b-bfd8-6e2d00ecf7df)

Insecure Data Storage - Part 3 We explore the application by entering username and password in the EditText field.
image

We use adb shell to explore the file system used by the application. Inside the /data/data/jakhar.aseem.diva directory, we observe that there is a new file with the name uinfo-1455578291tmp. We display the contents of the file using the cat uinfo-1455578291tmp command.

![image](https://github.com/archie-archana/Android-security/assets/140914702/e8295f80-9363-4b33-bc1b-0394d91cfa6e)
We observe the decompiled source code and open the InsecureDataStorage3Activity in the JADX.
![image](https://github.com/archie-archana/Android-security/assets/140914702/8fc3925e-0c80-46da-a43e-0d74ef55ac85)

Insecure Data Storage - Part 4 We explore the application by entering username and password in the EditText field.
![image](https://github.com/archie-archana/Android-security/assets/140914702/ba82c616-66b9-40c1-8799-4bb13ffca7c7)We observe the decompiled source code and open the InsecureDataStorage4Activity in the JADX.
![image](https://github.com/archie-archana/Android-security/assets/140914702/5f97841e-1331-4073-94d0-b255b1a4c03c)


In the adb shell, we navigate to cd /sdcard and type the commands: ls -a and cat .uinfo.txt to view the contents of the file.

![image](https://github.com/archie-archana/Android-security/assets/140914702/196564c2-dafa-4075-8b18-52f5b495b383)