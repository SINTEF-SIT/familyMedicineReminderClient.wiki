#Getting Started

##Download and Install Android Studio and JDK 8

Android Studio is Google's IDE for Android development. Follow the link below in order
to download the IDE.

http://developer.android.com/tools/studio/index.html

If the Android Developer SDK is not installed, you will be asked to download this as well. This is done through the SDK Manager in Android Studio. In addition, Android Build Tools is required to make use of the Gradle build automation tool that is used to install dependencies.

The client also requires JDK 8 to run properly. It can be downloaded from the link below
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

##Fork the repository from GitHub

Go to: https://github.com/SINTEF-SIT/familyMedicineReminderClient and fork the repository.
Forking means that you are making a copy of the project for your own use.

How to fork a repository: https://help.github.com/articles/fork-a-repo/

##Import the project to Android Studio

Open Android Studio, select import project and locate the project for the client.
You need to do some slight modifications in order to run the application:

1. Navigate to `/familyMedicineReminderClient/app/src/main/java/com/example/sondrehj/familymedicinereminderclient/api/RestService.java`
2. Modify `private static final String BASE_URL = "http://serverIP:1337";` so that it matches the IP of the server.

Run the project on an Android mobile phone or in the virtual emulator provided by Android Studio. Before you run it, make sure you have followed the set-up guide for the [server](https://github.com/SINTEF-SIT/familyMedicineReminder/wiki).

##Running the Application
To run the application, press 'Run app' from the 'Run' menu. If you have a suitable Android device, select it from the list*. If you do not, you can use the built in Android emulator to run the application. To create an emulator, follow these steps.

1. Press 'Create New Emulator' in the window that appears. 
2. Select a suitable hardware profile, and press 'Next'. 
3. If no Android system images are installed, press the 'Download'-button next to the desired version. 
4. Let the download complete and press 'Finish'.
5. Select the system image you just downloaded, and press 'Next'.
6. Press 'Finish'.

There should now be an entry in the list of available emulators. Select this entry and press 'Ok'.
The emulator should now be booting up, and the application will start after a short wait.

\* You have to enable debugging in order to run the application on a physical device. 
Instructions can be found [here](https://developer.android.com/studio/run/device.html)

##Compatibility

The application is tested and developed for Android devices running API Level: 16 Android 4.1 (JELLY_BEAN) or higher.