When User's information is created alongside the SDK use, those information are only set in memory (the classes only hold in-memory information)


## Definition

The SDK let you connect an user using directly using the `open` method from the `session` service.

## Usage

```swift
let user = VTUser(externalID: "1234", name: "Username", avatarURL: "https://voxeet.com/logo.jpg")
VoxeetSDK.shared.session.open(user: user) { error in }
```