LECTURE 2
Android Debug Bridge (adb) is a versatile command-line tool that enables communication with an Android device. The adb command facilitates a variety of device actions, such as installing and debugging apps. It also provides access to a Unix shell that you can use to run a variety of commands on a device.

adb is a client-server program that includes three components:

Client: Sends commands from your development machine. You can invoke a client from a command-line terminal by issuing an adb command.
Daemon (adbd): Runs commands on a device as a background process. The daemon on the Android device connects with the server on the host PC over USB or TCP, which connects to the client used by the end-user over TCP.
Server: Manages communication between the client and the daemon. The server runs as a background process on your development machine and uses the default port number 5037.
adb devices
The adb devices command is used to list all connected Android devices and emulators that are recognized by the adb server. When you run this command, it outputs a list of device identifiers along with their connection status. This command is helpful for verifying that your device is properly connected and recognized by adb.
![image](https://github.com/archie-archana/Android-security/assets/140914702/24832ec1-2b47-49cf-8716-d3e3cf28f359)

 emulator -list-avds
![image](https://github.com/archie-archana/Android-security/assets/140914702/901ad4a0-1e56-4a80-8960-503105134121)

When we run this command it list the emulators that are running

Basic ADB Commands
 adb devices
 adb -s emulator-5554 shell
![image](https://github.com/archie-archana/Android-security/assets/140914702/e37b31e8-b0b8-437b-be9b-dda4e81e48a3)

	id
![image](https://github.com/archie-archana/Android-security/assets/140914702/af2c917f-9b85-4d49-b6ed-3b35bf662360)

	ls
![image](https://github.com/archie-archana/Android-security/assets/140914702/2f675745-7fdd-47a1-9add-aac93bf174ec)

 cd sdcard
![image](https://github.com/archie-archana/Android-security/assets/140914702/ff1c1ca8-0e32-4f2e-8286-2d36e3956a0d)


pm list packages
pm (Package Manager) is an utility program for retrieving various kinds of information related to the application packages that are currently installed on the device.

![image](https://github.com/archie-archana/Android-security/assets/140914702/cdb15dbf-f8a4-4f5c-8aad-05aaa6cc416f)
![image](https://github.com/archie-archana/Android-security/assets/140914702/b74612f8-153f-425a-a854-d574613c7400)


pm list packages -3
So this command list the all the 3 party packages

ps -A | grep myapplication 
![image](https://github.com/archie-archana/Android-security/assets/140914702/b7a479e8-18a7-4cc0-959c-962cb1bd547d)

This command will give the process id of the specified 3rd party application

pm path com.example.myapplication

![image](https://github.com/archie-archana/Android-security/assets/140914702/26255b81-e989-4548-b0e8-f65e8812b437)

![image](https://github.com/archie-archana/Android-security/assets/140914702/5b377b81-2156-4fe7-a16b-5de0747234c2)

![image](https://github.com/archie-archana/Android-security/assets/140914702/e00d6c98-bd33-4052-97e1-0ce5b42ea334)


This command will give the path where the apk is installed

Screenshot 2024-05-27 214248

adb pull "/data/app/com.example.myapplication-zlEH9mpwrqoT4DWZ4iBFVw==/base.apk" .
So this command can be used get the app apk and we can save it