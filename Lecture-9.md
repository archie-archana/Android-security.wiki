
11. Access Control Issues – Part 3

![image](https://github.com/archie-archana/Android-security/assets/140914702/b59e7cc6-fcea-4d81-82dc-b4a6df96e22e)
Let’s Create a PIN and Access the Private Notes via the Generated PIN.

![image](https://github.com/archie-archana/Android-security/assets/140914702/dfa5f190-1482-4c28-a9d4-775faf0c35c5)
![image](https://github.com/archie-archana/Android-security/assets/140914702/62cdc172-3c44-4dee-a4d4-b994666a4f4a)

Our Goal is to access the Private Notes without interacting with the application,

![image](https://github.com/archie-archana/Android-security/assets/140914702/b3b5c8df-d5d8-46d5-91e9-44520980ee4f)


2 Files has been logged while creating PIN and Viewing the Private Notes. Analyze the Source code in the JADX.
![image](https://github.com/archie-archana/Android-security/assets/140914702/ce8a792e-e71a-4e85-b95f-a46db7b82d63)
![image](https://github.com/archie-archana/Android-security/assets/140914702/8569df8c-7220-4c0b-9265-6989b5674c89)


AccessControl3Activity
In our AccessControl3Activity, we store our PIN using a SharedPreferences object. This PIN is used for authentication.

When the correct PIN is entered, it launches the AccessControl3NotesActivity activity. This activity validates the entered PIN before showing the notes via a query to NotesProvider.CONTENT_URI.

The NotesProvider is a content provider that dumps all of the notes.

To dump the content provided by NotesProvider, you can use the following command in your terminal:

adb shell content query --uri content://jakhar.aseem.diva.provider.notesprovider/notes/