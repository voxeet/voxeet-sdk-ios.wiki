Disconnecting users will unregister push notifications and currently connected WebSockets to the servers dedicated to the Voxeet functionnalities.

## Definition

The SDK let you disconnect an user using directly the `close` method from the `session` service.

## Usage

```swift
VoxeetSDK.shared.session.close { error in }
```
