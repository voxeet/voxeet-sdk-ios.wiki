We strongly advise developers to use our OAuth feature. The VoxeetSDK can then be initialized using:

```swift
VoxeetSDK.shared.initialize(accessToken: "YOUR_TOKEN", refreshTokenClosure: { closure in
    yourRefreshTokenMethod() { token in
        closure(token)
    }
})
```