Leaving a conference will make the current user to flush, free and leave the conference locally as well as from the various users in it.

## Definition

### Leaving

To leave a conference, you can use the standard `leave` method available in the `ConferenceService` of the SDK:

  - `completion` **((_ error: NSError?) -> Void)?** - A block object to be executed when the server connection sequence ends. This block has no return value and takes a single `NSError` argument that indicates whether the connection to the server succeeded.


## Usage

```swift
VoxeetSDK.shared.conference.leave { error in }
```


## Next

When the callback is called, the user is always disconnected from the call.