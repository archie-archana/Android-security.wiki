
7. Input Validation Issues- Part 1
We explore the application by entering values in the search EditText field
![image](https://github.com/archie-archana/Android-security/assets/140914702/33411ae8-4774-4a61-90d9-cc271edc8c06)

We observe the decompiled source code in the JADX.

![image](https://github.com/archie-archana/Android-security/assets/140914702/14b552f6-941a-45e1-91c3-95570fb437bd)

We understand that for this Task an activity called SQLInjectionActivity is used.
![image](https://github.com/archie-archana/Android-security/assets/140914702/1ed1418c-c0d8-445e-ac5c-4395ba272cf6)

We enter 1' OR 1=1-- so that the above SQL query becomes

SELECT * FROM sqliuser WHERE user ='1' OR 1=1--' 
The WHERE clause condition gets evaluated to FALSE or TRUE which is equivalent to TRUE, hence all the records in the database are displayed in the Toast message.

![image](https://github.com/archie-archana/Android-security/assets/140914702/1787d992-2856-493a-865f-6ddf3eea004d)
![image](https://github.com/archie-archana/Android-security/assets/140914702/09c84153-bf6b-40d5-ad5f-bab277675cbc)

8. Input Validation Issues- Part 2
We explore the application by entering values in the URL EditText field.

![image](https://github.com/archie-archana/Android-security/assets/140914702/6f8fac4a-1f40-4f15-af24-0c4e3dce45f1)

We enter a sensitive path like file:///data/data/jakhar.aseem.diva/shared_prefs/jakhar.aseem.diva_preferences.xml

which only the application has access to and normal user of the device does not have access to. We observe that the file contents are displayed in the WebView.

![image](https://github.com/archie-archana/Android-security/assets/140914702/5a4fadfb-578d-4b63-a0ac-2b5307d72589)

We observe the decompiled source code and open the InputValidation2URISchemeActivity in the JADX.

We observe that the user input value in the EditText field is used directly to load in the WebView without any sanitization or validation.

![image](https://github.com/archie-archana/Android-security/assets/140914702/8b3a379a-555a-40f0-97d3-afe3225c9e7e)