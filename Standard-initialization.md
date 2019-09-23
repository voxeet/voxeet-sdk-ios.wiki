_Note : this article is only about integrating the `voxeet-ios-sdk` into your app. If you are using UI components, please head to the `UXKit`._

Before any use of the SDK into your project, please head to the [developer portal](https://developer.voxeet.com) to create your account or login and retrieve your api keys.

The consumer key and the consumer secret will let you use the SDK and to bring Video and Audio features to your users.


# Add the SDK into your project


## Project setup

Enable **background mode** (go to your target settings -> 'Capabilities' -> 'Background Modes')
- Turn on 'Audio, AirPlay and Picture in Picture'  
- Turn on 'Voice over IP'

If you want to support CallKit (receiving incoming call when application is killed) with VoIP push notification, enable 'Push Notifications' (you will need to upload your [VoIP push certificate](https://developer.apple.com/account/ios/certificate/) to the [Voxeet developer portal](https://developer.voxeet.com)).

<p align="center">
<img src="http://cdn.voxeet.com/images/VoxeetConferenceKitCapabilitiesXCode2.png" alt="Capabilities" title="Capabilities" width="500"/>
</p>


## Permissions

Add those permissions right into your app's `Info.plist` file:

- NSMicrophoneUsageDescription
- NSCameraUsageDescription


## Adding the SDK into your app

### Carthage
[Carthage](https://github.com/Carthage/Carthage) is a decentralized dependency manager that builds your dependencies and provides you with binary frameworks.

You can install Carthage with [Homebrew](http://brew.sh/) using the following command:

```bash
$ brew update
$ brew install carthage
```

To integrate [VoxeetSDK](https://github.com/voxeet/voxeet-ios-sdk) into your Xcode project using Carthage, specify it in your `Cartfile`:

```ogdl
github "voxeet/voxeet-ios-sdk" ~> 1.0
```

Run `carthage update` to build the frameworks and drag `VoxeetSDK.framework` and `WebRTC.framework` into your Xcode project. More information at [https://github.com/Carthage/Carthage#if-youre-building-for-ios-tvos-or-watchos](https://github.com/Carthage/Carthage#if-youre-building-for-ios-tvos-or-watchos).

### Manually
Download the lastest release zip:

**VoxeetSDK:** https://github.com/voxeet/voxeet-ios-sdk/releases

Unzip and drag and drop frameworks into your project, select 'Copy items if needed' with the right target. Then in the general tab of your target, add the `VoxeetConferenceKit.framework`, `VoxeetSDK.framework` and `WebRTC.framework` into **'Embedded Binaries'**.


## Initializing the SDK into the app

The SDK as 2 main initialization mode. We will focus on the fastest one but an other article will guide into our OAuth feature.

To finish the SDK initialization, you simply need to use the static `initialize` method available in the `VoxeetSdk` class.

```
VoxeetSdk.initialize(SampleApplication.this,
  YOUR_CONSUMER_KEY,
  YOUR_CONSUMER_SECRET);
```
But we strongly advise developers to use our OAuth feature. The VoxeetSdk can then be initialized using

```
VoxeetSdk.initialize(anAlreadyAvailableAccessToken, new RefreshTokenCallback() {
  public void onRequired(TokenCallback callback) {
    ...async retrieving logic
    callback.ok(aNewAccessToken);
    //or callback.error(throwable);
  }
});
```

And that's it, from this point, any SDK methods will be available and ready to go.

## To continue

We have articles that will cover every feature you need : 
  - creating and authenticating users into your app
  - creating and joining audio or video conferences
  - adding push notification to manage incoming calls
  - record conferences
  - utility methods to set default features
  - using the UI and UX toolkit