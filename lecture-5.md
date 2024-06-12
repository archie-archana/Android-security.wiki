Reverse Engineering of Android App
APK TOOL

![image](https://github.com/archie-archana/Android-security/assets/140914702/47eb5e87-6f88-4d6e-88b9-befcafd9aedd)

Decomiplation: Trying to reach to Source Code From Executable File. Here .dex means Dalvik Executable Code Format

  apktool d .\sample.apk -o test
![image](https://github.com/archie-archana/Android-security/assets/140914702/8385d9f1-f492-46b0-9a7c-3e4ac1c37b77)

We observe that the testsample directory does not contain the classes.dex and resources.arsc files previously present in the ZIP file. We observe that there is a apktool.yml file created in the directory. We also observe that there is another AndroidManifest.xml in a new directory called original. We also observe that there is a new directory called smali which was decompiled from the classes.dex file present in the original APK ZIP archive.

![image](https://github.com/archie-archana/Android-security/assets/140914702/1f4807fd-e839-44a4-b4ce-0f8db24ff27c)

![image](https://github.com/archie-archana/Android-security/assets/140914702/4b437087-96c7-4b96-9db3-04a283b2b4db)
![image](https://github.com/archie-archana/Android-security/assets/140914702/d04ff0be-e083-47eb-8952-894597433f74)


Now Jadx Tool

jadx is a Dex to Java decompiler. It is a command line and GUI tools for producing Java source code from Android Dex and Apk files

![image](https://github.com/archie-archana/Android-security/assets/140914702/10c9fdd1-aae3-4ffc-bcba-01df7a20fbd3)

The decompiled JAVA source code is seen in the JADX window.
![image](https://github.com/archie-archana/Android-security/assets/140914702/ffac30e0-e9d8-45cb-a1a8-cd30242d3d16)