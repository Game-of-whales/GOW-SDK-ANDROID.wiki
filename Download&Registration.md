### Download

Download the latest version of SDK from our server.

[[[img/download.png]]](https://github.com/Game-of-whales/GOW-SDK-ANDROID/blob/master/GOW/gow_android_1_0_0.zip)

The previous SDK's versions are available in our [repository](https://github.com/Game-of-whales/GOW-SDK-ANDROID).

### Registration

* SDK uses [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/) to sending push notifications to users. So, you should register your project in the [_Firebase console_](https://console.firebase.google.com). It's necessary for correct work of push notifications.

* Add your app to [Google Play Developer Console](https://play.google.com/).


* Add your app to **Game of Whales**. For this visit our [website](http://gameofwhales.com/#/), create [an account](http://gameofwhales.com/#/documentation/account), [register](http://gameofwhales.com/#/documentation/game) your app and set its parameters.

[[img/newGame.png]]

| Field | Description | How to get |
| ----- |---- | --- |
| Game Key | Your game's security key | It's generated automatically when you add you game to **Game of Whales**.|
| Special Offer Payload Key | Used for the verification of purchases that made through special offers which were registered in **Game of Whales.** | It's generated automatically when you add you game to **Game of Whales**. |
| Firebase Sender ID | _Sender ID_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/). <br>Add your app to that project (add different apps for _Android_ and _iOS_). <br>Open your app's settings and go to the _CLOUD MESSAGING_ tab. <br>Copy _Sender ID_ and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page.|
| Firebase Server Key | _Server Key_ in [Firebase console](https://console.firebase.google.com/) | Create a Firebase project in the [Firebase console](https://console.firebase.google.com/). <br>Add your app to that project (add different apps for _Android_ and _iOS_). <br> Open your app's settings and go to the _CLOUD MESSAGING_ tab. <br>Copy _Server Key_ and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page.|
| Android Public License Key | _License Key_ in [Google Play Developer Console](https://play.google.com) | Add your game to the [Google Play Developer Console](https://play.google.com). <br> Copy YOUR LICENCE KEY FOR THIS APPLICATION and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page. |
| Android Bundle Identifier | Bundle identifier for your game| Add your game into the [Google Play Developer Console](https://play.google.com). <br> Copy the information under the game title in the console and paste it into the appropriate field on the [Game Settings](http://gameofwhales.com/#/documentation/game) page. |
| Android Notification Icon | Icon's title, which will be added to push notifications from **Game of Whales**. |In _Unity Editor_ add (or replace existing file) your game icon to the following folder: **Plugins** >> **Android** >> **res** >> _drawable_. Enter the name of this icon to appropriate field on  [Game Settings](http://gameofwhales.com/#/documentation/game) page. |
| iOS Bundle Identifier | Bundle Identifier in **iOS Developer Center**|Sign in to the **iOS Developer Center**. Click on the _Certificates, Identifiers, and Profiles_. Choose _Identifiers_ from _iOS Apps_ list. Click on the _App IDs_ tab, select your game and copy _iOS Bundle Identifier_. Paste it into the appropriate field on [Game Settings](http://gameofwhales.com/#/documentation/game) page. |


[[NEXT &rarr;|Settings]]

