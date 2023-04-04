### Setting up Google AdMob[#](https://docs.page/invertase/react-native-google-mobile-ads#setting-up-google-admob)

Before you are able to display ads to your users, you must have a [Google AdMob account](https://apps.admob.com/). Under the "Apps" menu item, create or choose an existing Android/iOS app. Each app platform exposes a unique account ID which needs to be added to the project.

> Attempting to build your app without a valid App ID in `app.json` will cause the app to crash on start or fail to build.

Under the "App settings" menu item, you can find the "App ID":

![Google AdMob App ID](https://prismic-io.s3.amazonaws.com/invertase%2F52dd6900-108c-47a6-accb-699fde963b99_new+project+%2813%29.jpg)

Within the root of your React Native project, open the `app.json` file and add the `android_app_id` & `ios_app_id` keys with the IDs from the Google AdMob console:

Copy

    // <project-root>/app.json
    {
      "react-native-google-mobile-ads": {
        "android_app_id": "ca-app-pub-xxxxxxxx~xxxxxxxx",
        "ios_app_id": "ca-app-pub-xxxxxxxx~xxxxxxxx"
      }
    }