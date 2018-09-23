<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [API keys](#api-keys)
  - [1. Get API key from Google API console](#1-get-api-key-from-google-api-console)
  - [2. Save your app's SHA-1 fingerprint and package name to Google API console](#2-save-your-apps-sha-1-fingerprint-and-package-name-to-google-api-console)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# API keys

## 1. Get API key from Google API console
Create a new project and get an API key for Places API.
- [Google API Console](https://console.developers.google.com/flows/enableapi?apiid=placesandroid&reusekey=true)
    - Create a new key for your project (new or existing)
    - Copy the key and paste it in `strings.xml` in the `places_api_key` resource

## 2. Save your app's SHA-1 fingerprint and package name to Google API console
Bind this APK with the project in Google APIs console by creating an Android
restriction (this type of API key is required by Places API).

- You will need:
    - Package name, in this case: `com.google.api.places.places_api_poc`
    - SHA1 fingerprint from your keystore, eg: `BB:0D:...:44:5D:75`

⚠️ Make sure to repeat this step on every machine that you generate an APK from. For every
laptop or workstation that has a `~/.android` folder, you have to whitelist the
SHA1 code for that machine's keystore. If you don't do this, then Google Play Services
will throw an error like [this](http://tinyurl.com/y8hwnegt).
