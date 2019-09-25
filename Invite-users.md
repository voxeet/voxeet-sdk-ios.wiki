When the conference is created or joined, users can be invited (until the conference is destroyed), following the flows from the previous article, the steps are described below.

## Definition

### Creation

  - `conferenceID` **string** - The conferenceID of the conference, obtained from the `creation`.
  - `externalIDs` **[String]** - An array of external IDs for users to invite.
  - `completion` **((_ error: NSError?) -> Void)?** - A block object to be executed when the server connection sequence ends. This block has no return value and takes a single `NSError` argument that indicates whether the connection to the server succeeded.


## Usage

```swift
VoxeetSDK.shared.conference.invite(conferenceID: "some-conference-id", externalIDs: ["userID", ...], completion: { error in
})
```


## Next

When callback is called, the request has been made. Note that the current logged in user does not need to be hi·er·self in the conference, the only mandatory call must be done through the `create` method which will give a valid `conferenceID`.