# Setup

* Create a Bintray account. JCenter is better than Maven Central.
* Get added to the Whereat organization on Bintray.
  * Current organization members:
    * Alex Jablonski (ajablonski)
    * Brad Menchl (brmenchl)
* Add the following entries to your local.properties file
  * bintray.user=YOUR_BINTRAY_USERNAME
  * bintray.apikey=YOUR_BINTRAY_APIKEY
    * To get your Bintray API Key:
      * On your account page, go to the Edit menu
      * On the sidebar, click API Key
* Confirm that the version in build.gradle (version = "0.0.X") reflects the newer version

# Testing configuration

* Comment out `userOrg = "whereat"` in the build.gradle file`
* Change `repo = “libraries”` to `repo = “maven”`
* Run ./gradlew bintrayUpload
* In your Bintray account’s Maven repository, confirm that the package you just uploaded is present with the correct version and that the file structure is as expected
* Delete the package after you’ve confirmed that everything looks all right

# Publishing

* Check out the original build.gradle file, if you tested your configuration.
* run `./gradlew bintrayUpload`
* Check if anything went wrong (it’s been known to happen (JCenter is better than Maven Central))
* Ask for the version to be published
* On the packge for the just uploaded version, hover over “Maven Central” and click “Click here to get it included” to upload the package to JCenter:

![screenshot](https://lh6.googleusercontent.com/1DzglbL8Fc29Y5psgnFbQWdcPgqAxfl75QtipeS20b6gtypvVEFeNtpgOtzj06TPgs1Bsmuoqz4mGbkGr_J1_3JFJYMesHc3tCM6FLykqwwV0RWzYDh2iqvyz-Qi7ZD3ASZeSTPQ)
    Screen Shot 2016-02-09 at 10.32.37 AM.png

# TODO:

* Connect Whereat Github to Bintray Whereat organization.
* Fill in descriptive information for the package and organization on Bintray.