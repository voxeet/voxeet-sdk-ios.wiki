Following the process of creating a conference, joining a conference is really simple.

_Note that a conference must be created before joining it. You can propagate to your users the `conferenceID` obtained from the create success callback or you can `create` a conference with the same `conferenceAlias` to have the same conference pointer. The best practice being propagating the obtained `conferenceID`_

## Definition

### Joining

To join a conference, you must use the standard `join` method available in the `ConferenceService` of the SDK:

  - `conferenceID` **String** - Conference identifier retrieved from `create` success response.


## Usage

```swift
let conferenceID = "some-id-obtained-from-voxeet"
VoxeetSDK.shared.conference.join(conferenceID: conferenceID, success: { json in
}, fail: { error in
})
```


## Next

When the success callback is called, the user is in the conference and will have soon information of the other users and be connected with them.