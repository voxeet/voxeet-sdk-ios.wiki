The conference management in the Voxeet SDK is one of the simplest available. Here is the standard workflow:

- The conference is created from the server or the user
- In parallel:
  - The initiator can join the conference
  - The other users can be invited into the conference
- Users join the conference
- Users interact in the conference
- Users leave the conference
- Conference is automatically destroyed

## Definition

### Creation

Creates a conference. If conferenceAlias is empty, an id will be auto-generated. If the conference already exists, the current conference id is returned. To create a conference, you can use the standard `create` method available in the `ConferenceService` in the SDK:

  - `parameters` **[String: Any]?** - Option for passing some parameters when you create a conference, such as `conferenceAlias` (e.g., `["conferenceAlias": "myCustomConferenceAlias", "metadata": ["stats": false, "liveRecording": false], "params": ["videoCodec": "VP8"/"H264"]]`)
  - `success` **((_ json: [String: Any]?) -> Void)?** - A block object to be executed when the server connection sequence ends. This block has no return value and takes a `[String: Any]` argument that corresponds to a JSON dictionary object.
  - `fail` **((_ error: NSError) -> Void)?** - A block object to be executed when the server connection sequence ends. This block has no return value and takes a single `NSError` argument that indicates whether the connection to the server succeeded.


## Usage

```swift
VoxeetSDK.shared.conference.create(parameters: ["conferenceAlias": "myCustomConferenceAlias", "metadata": ...], success: { json in
    guard let confID = json?["conferenceId"] as? String,
          let confAlias = json?["conferenceAlias"] as? String else {
        return
    }
}, fail: { error in
})
```
