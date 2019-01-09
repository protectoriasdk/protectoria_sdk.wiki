# Installation
## Manually
1. Open Project general tab.
2. Add PSA and PSACommon frameworks to embedded binaries section

# Usage
## Note
SDK working only on a real device.
To use PSA SDK you should enable push notifications for your app.
In this example we will use test endpoint, that will send push notifications after click on the button.

## Enroll
When you enable push notifications and receive device token you should register it in SDK
 
```swift
PSA.updateDeviceToken(deviceToken: String!)
```

You're ready for enrolling. 

```swift
if PSA.isReadyForEnrollment() {
    PSA.startEnrollment(withHost: host, installationId: installationId, pubPssBase64: pubPssBase64) { status in
        //Handle enrollment status
    }
}
```

InstallationId and pubPssBase64 should be the same on both app and server.
You can request this parameters from Protectoria Secure Server.

InstallationId used for identifier application, pubPssBase64 is a key for encryption request headers.

If enrollment status is Success you're ready to receive notification.

To check if the app is already enrolled call

```swift
PSA.isEnrolled() -> Bool
```

## Authorization

For authorization you need next parameter from push notification

```swift
let pss = notification.request.content.userInfo["pss"] as? [String: Any],
let data = pss["data"] as? [String: Any],
let sessionId = data["sessionId"] as? NSNumber
```

Check if authorization is available.

```swift 
PSA.isReadyForAuthorization() -> Bool
```

Almost done, after your app receive push notification and parse sessionId from it, call

```swift
PSA.startAuthorization(with: PSATheme?, sessionId:NSNumber?) { isCancelled, status in
    //Handle authorisation result
}
```

[PSATheme](https://github.com/protectoriasdk/protectoria_sdk/wiki/PSATheme) describes colors and fonts on authorization screen.
