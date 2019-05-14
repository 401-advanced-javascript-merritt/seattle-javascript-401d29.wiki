Updates:
* react native has 2 parts- the native code, the javascript code.
* OTA- over the air. Send an update out and the user downloads it, then the app updated.
  * use when changing assets, or underlying apis are the same.
  * shouldnt use to add new features.
* App store: larger updates, update through the app store.
  * use if apis change
  * addinng features
* Tools to use to help with updates:
  * OTA- codepush (microsoft)
  * Fastlane- automates rebuilding 
  * bitrise/circlecl - continuous integration.

Deployment:
* ios:
  * developer account & create app id on developer.apple.com
  * add icons & splash screen
  * select app id as bundle identifier
  * create dev & prod certificates & provisioning profiles
  * create app in itunes connect
  * upload and wait for review
* Android:
  * google play dev account & update package name of app
  * add icons and splash screen
  * generate signed prod apk
  * create app in google play console
  * upload