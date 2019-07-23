React Native Deployments
* Two parts:
   * Native
	* Objective-C(iOS) or Java(Android)
   * JavaScript
* How to Update
   * Over-the-Air(OTA)
	* Send an update out, the user downloads it and the app updates
	* A strong point of React Native
	* Can send out a new JavaScript bundle and when the user downloads it they have the updated login
   * App Store
	* Use iTunes Connect or Google Play Developer Console to upload a new .ipa or .apk
	* Re-compiling the native code and re-building the JavaScript
		*Shipping all new code and have to go through the review process and waiting period
* When to Update
    * OTA
	* Modifying only JavaScript logic or image assets
	* DO NOT want to make significant changes that changes functionality. Will get in trouble with Google or Apple
    * App Store
	* When a significant change is made to the app
	* Make changes to the native app, ios and android directories
	* When in doubt go through the app/google store
    * Tools
	* OTA Updates = CodePush
	      * CodePush was developed by Microsoft to quickly and easily update your production React Native JavaScript bundles
	* Native Updates = Fastlane
	       * Helps automate many repetitive tasks that come with building a native app
	* Continuous Integration - Bitrise/CircleCI
		* Allows to automate the build and deployment process of the native app


* Platform Specific Code
    * Platform.OS will be ios when running on iOS and android when running on Android
    * Platform.select an object, where the keys are either ios or android
    * Platform.Version can detect on Android phones which version is being used
	*For iOS Platform.Version is a string with the current version operating system