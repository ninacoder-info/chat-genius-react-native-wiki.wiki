## Changing the iOS Bundle ID:

When developing iOS apps, it is essential to ensure that each bundle ID is unique within your app bundle. This means that if your app bundle includes a helper app, it must have a different bundle ID than your main app.

Follow these steps to change the bundle ID prefix and the bundle ID in the General and Info panes of the project editor:

1. In the project navigator, select the project and target that you want to modify to open the project editor.
1. Click on the "General" tab and, if necessary, click the disclosure triangle next to "Identity" to reveal the settings.
1. Enter the bundle ID prefix in the "Bundle Identifier" field.
1. Click on the "Info" tab and find the "Bundle identifier" row.
1. Enter the bundle ID in the "Value" column of the "Bundle identifier" row.
1. For more detailed information on this process, please refer to Apple's APP Distribution Guide.

Also, when building your app for production, make sure to follow the steps outlined in the React Native documentation: https://facebook.github.io/react-native/docs/running-on-device.html#building-your-app-for-production

## Changing the Android Package Name:

When changing the package name for an Android app, it is important to note that the application may not function correctly until all services are re-configured according to the new project package name. It is strongly recommended that you create a new branch before making any changes.

To change the package name for Android, you will need to follow these steps:

1. Open the file /android/app/BUCK and change the package name from com.inspireui.mstore to your own package name in both the android_build_config() and android_resource() sections.

1. Open the file android/app/src/main/java/com/inspireui/mstore/MainActivity.java and change the package name from com.inspireui.mstore to your own package name.

1. Open the file android/app/src/main/AndroidManifest.xml and change the package name from com.inspireui.mstore to your own package name.

1. Open the file android/app/build.gradle and change the package name from com.inspireui.mstore to your own package name.

Create a new folder structure based on your new package name and move all the files from the old folder to the new one. For example, if your new package name is com.your-package.app-name, move all the files from android/app/src/main/java/com/inspireui/mstore to android/app/src/main/java/com/your-package/app-name.

Delete the old, now-empty folder.

By following these steps, you should be able to change the package name for your Android app without any issues.