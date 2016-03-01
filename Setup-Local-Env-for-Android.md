# Setup Local Environment for Android
These are instructions for setting up your local environment to contribute to the where@ Android codebase.

## IDE Setup
1. Follow the initial setup in the [whereat-bash repo](https://github.com/whereat/whereat-bash) so that you have all the code.
1. Download and install the latest version of [Android Studio](http://developer.android.com/sdk/index.html), which includes the Android Studio IDE, Android SDK, Android Platform, and Android Emulator.
* Note: Android Studio requires the [Java JDK](https://www.java.com/en/download/).
1. Follow [directions to get React Native running](https://facebook.github.io/react-native/docs/getting-started.html) and [setting up android development environment](https://facebook.github.io/react-native/docs/android-setup.html)
1. In your terminal, navigate to whereat-native and run npm install
1. Set up Android native code as a project in Android Studio
   1. Import project, navigate to the build.gradle file for whereat-native/android
1. Set up React native code as a project in your favorite javascript IDE

## Running App on Android Emulator
1. In the Android Studio menu bar select Tools>Android>AVD Manager. This will open a client for selecting an emulator
1. Go through the wizard for configuring an emulator, the defaults should be fine.
1. Select the play button next to the emulator that you just configured.
1. In your command line, navigate to $WHEREAT_ROOT/whereat-native and run `react-native run-android`. This will start up where@ and deploy it to your emulator.
1. In your emulator, open the where@ app (if it's not opened automatically) and play around!