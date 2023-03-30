## Setup Prerequisites:
In order to proceed, it is necessary to install Node.js 14.x, which can be downloaded from the following link: https://nodejs.org/dist/latest-v10.x.

Additionally, it is important to have successfully installed and run the simulator in accordance with the instructions provided in the React Native documentation (https://facebook.github.io/react-native/docs/getting-started.html). 


## Instructions for Setting Up the Project:

Extract the project source code into your workspace, and navigate to the root folder of the App.

If you're on a Mac OS, open the command prompt and execute the following commands (these work for both the Expo and Pro versions):
* a. Install Yarn from https://yarnpkg.com/ by running the command 'yarn install'
* b. Start the server using 'yarn start'
* c. Open a new Terminal window and run 'yarn ios'
* d. If your pod library is outdated, navigate to the ios folder and run 'pod repo update' followed by 'pod install'.
* e. Finally, run 'yarn start' again as described in the previous step.

For the Android setup in the Pro version, use the following command prompt:
* a. Install Yarn from https://yarnpkg.com/ by running 'yarn install'
* b. Start the server using 'yarn start'
* c. Open your simulator using Genymotion or Android Studio (refer to the Requisite setup for detailed instructions)
* d. To check whether the Android device is ready, run: 'adb devices'
* e. Open a new Terminal window and run 'yarn android'

Note: If you experience any issues, try downgrading your Node version to 14.