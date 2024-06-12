1.Installing Mobsf Tool in Kali Linux VM


git clone https://github.com/MobSF/Mobile-Security-Framework-MobSF.git

![image](https://github.com/archie-archana/Android-security/assets/140914702/85596d35-0069-4cf1-88aa-7ad2180d4d46)

Goto directory and create a python virtual enviroment using the command

python3 -m venv venv

Then run ./setup.sh to install all the dependencies before that activate the enviroment using the command

source venv/bin/activate

![image](https://github.com/archie-archana/Android-security/assets/140914702/dba55552-cf16-4655-b185-e8b42b06ed91)

![image](https://github.com/archie-archana/Android-security/assets/140914702/c6b5580a-2579-4a3e-9477-6ce74fa0a729)

The installation is succesful use the command

./run.sh
To run mobsf tool

![image](https://github.com/archie-archana/Android-security/assets/140914702/761ceb01-8e68-42a2-a800-d0e60111d826)

The mobsf tool will be running on 127.0.0.1:8000

![image](https://github.com/archie-archana/Android-security/assets/140914702/e0d31dbe-d2c9-43e4-8318-0ee92f5db0e2)

![image](https://github.com/archie-archana/Android-security/assets/140914702/915b1864-398d-4902-a6c7-65482d394b02)

Now we can upload the apk to analyze

![image](https://github.com/archie-archana/Android-security/assets/140914702/85e083ce-5b39-4fb4-ab0b-e1ab41954a71)

We can see that various permisions that are used

![image](https://github.com/archie-archana/Android-security/assets/140914702/49554eb9-7ece-428d-bd04-6c3e9fd5241f)

We can see the list of activities
![image](https://github.com/archie-archana/Android-security/assets/140914702/95dfb0e4-5dd9-4d18-a2aa-bffce793ea7e)

We can also analyze the shared libaries
![image](https://github.com/archie-archana/Android-security/assets/140914702/5f8b44f4-36aa-404b-bdd8-e02930d0f284)

Manifest Analysis (Android): Analyzes the Android manifest file for permissions, activities, services, and other components to identify potential security misconfigurations.

![image](https://github.com/archie-archana/Android-security/assets/140914702/75309d54-f48e-41b9-8ddb-48885135d124)

Code analysis :

![image](https://github.com/archie-archana/Android-security/assets/140914702/891d7133-bb03-44f7-be8c-328ee0e816ae)

We can how much mobsf given the mark to this application

![image](https://github.com/archie-archana/Android-security/assets/140914702/6330f641-effb-426f-b7ac-87f2d7f675b2)