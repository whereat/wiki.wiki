## Setup

1. In case you don't have [grunt client](http://gruntjs.com/getting-started) installed globally, run `npm -g install grunt-cli`

1. In case you don't have [appium](http://appium.io/) installed globally, run `npm -g install appium`

## Running Unit tests

Run command `grunt unit-test` OR `grunt ut`

## Running End to End tests on Android

1. Open your favorite [android emulator](http://developer.android.com/tools/help/emulator.html)
1. Make sure that your packager is _not_ running
1. Run command `grunt android-functional-test` OR `grunt aft`

## Running All tests

Run command `grunt`

## Note on Xpaths

Both functional tests and unit tests of React components rely on knowledge of a component's Xpath to assert on it. To inpsect all the Xpaths in a given view, use the `uiautomatorviewer` command-line utility that comes bundled with the Android SDK.

 