The VoxeetSDK let developers easily record conferences as well as replaying them.

# Overview

Any conferences that are created can be recorded during their lifecycle. This article will cover the two topics distinctly


# Recording

After a conference has been created and joined by any participants, anyone of them can start or stop a recording. Those two calls can be done using the `startRecording` and `stopRecording` method available in the `ConferenceService`.

The two methods take a callback as parameter:

```swift
VoxeetSDK.shared.conference.startRecording(completion: { error in })
VoxeetSDK.shared.conference.stopRecording(completion: { error in })
```


# Replay

Replaying a conference is as easy as creating one conference. Any conferences that has been at least partially recorded can be replayed. If multiple recorded part are available in a conference, they will get concatenated. For instance a conference which was 10min last and where the first and last 2min were recorded will create a 4min replay.

Like the `create` and `join` methods, the `replay` method is available in the `ConferenceService`, it takes any previously created and valid `conferenceID` (not a `conferenceAlias`) and the `offset`, the timestamp offset to where start the replay.

_Note: Replaying a conference will automatically join it. It's the only key differenciation from the `create`/`join` method calls_

```swift
VoxeetSDK.shared.conference.replay(conferenceID: "some-voxeet-id-conference-toreplay", offset: 0, completion: { error in })
```

