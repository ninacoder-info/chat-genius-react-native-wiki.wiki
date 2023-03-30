Changing the iOS Bundle ID:

When developing iOS apps, it is essential to ensure that each bundle ID is unique within your app bundle. This means that if your app bundle includes a helper app, it must have a different bundle ID than your main app.

Follow these steps to change the bundle ID prefix and the bundle ID in the General and Info panes of the project editor:

1. In the project navigator, select the project and target that you want to modify to open the project editor.
1. Click on the "General" tab and, if necessary, click the disclosure triangle next to "Identity" to reveal the settings.
1. Enter the bundle ID prefix in the "Bundle Identifier" field.
1. Click on the "Info" tab and find the "Bundle identifier" row.
1. Enter the bundle ID in the "Value" column of the "Bundle identifier" row.
1. For more detailed information on this process, please refer to Apple's APP Distribution Guide.

Also, when building your app for production, make sure to follow the steps outlined in the React Native documentation: https://facebook.github.io/react-native/docs/running-on-device.html#building-your-app-for-production