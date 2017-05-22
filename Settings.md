>This article is for SDK 1.0.0 only.

Implement the SDK to your project. To do so, unzip the SDK’s files and add all files inside the _Native Android SDK/jar_ folder to your Android Studio project.

Now you need to make some changes in your _AndroidManifest.xml_ file:
* Open _AndroidManifest.xml_ file inside _gow.android.plugin.example\app\src\main_ folder.

* Copy a text between  ```<!-- Required section begins -->``` and  ```<!-- Required section ends -->``` lines and paste it to your project’s _AndroidManifest.xml_ file.

* Edit the following parameters in your _AndroidManifest.xml_ file:

```<meta-data android:name="GOWGameKey" android:value="[Your GOW Game key]" />```

Change _[Your GOW Game key]_ text to your game key. You can find your game key on _Game Settings_ page of **Game of Whales**.

For example:

```C#
<meta-data android:name="GOWGameKey" android:value="abcdefXXXXXXXXXXXXabcdef" /> 
```

***

```<meta-data android:name="GOWGameId" android:value="\ [Firebase sender id]" />``` 

Change _[Firebase sender id]_ text to your Firebase sender ID. You can find this information in [Firebase console](https://console.firebase.google.com/).

> Warning: it’s important to save backslash (\) and space before the _Firebase sender ID_ value.

For example:
```C#
<meta-data android:name="GOWGameId" android:value="\ 111XXXXXXXXX1111" />
```

***

```<meta-data android:name="GOWPublicKey" android:value="[Android public key]" />```

Change _[Android public key]_ text to your Android public key. You can find this information in [Google Play Developer Console](https://play.google.com). 

For example:

```C#
<meta-data android:name="GOWPublicKey" android:value="MIIBIjANXXXXXXX…XXXXiQAB" />
```

***

```<category android:name="[Your App id]" />``` in \<receiver\> sections 

Change _[Your App id]_ text to your Android bundle identifier.

For example:

```C#
<category android:name="com.tst.tst" />
```
> Warning: You should change it in all \<receiver\> sections where this parameter exists.

Now we are ready to make small changes in the project code. Read the [[next|Initialization]] chapter to learn how to init the SDK.

***

[[NEXT &rarr;|Initialization]]