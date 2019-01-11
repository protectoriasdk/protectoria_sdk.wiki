# Installation
## Manually
1. Open the project’s General Tab.
2. Add PSA and PSACommon frameworks to embedded binaries section.

# Usage
## Note
SDK working only on a real device.

To use PSA SDK you should enable push notifications for your app. 
In this example we will use a test endpoint that will send push notifications after clicking the button.

## Enroll
When you enable push notifications and receive the device token, you can now register it in SDK by:
 
```swift
PSA.updateDeviceToken(deviceToken: String!)
```

Now you’re ready for enrolling.

```swift
if PSA.isReadyForEnrollment() {
    PSA.startEnrollment(withHost: host, installationId: installationId, pubPssBase64: pubPssBase64) { status in
        //Handle enrollment status
    }
}
```

**installationId** and **pubPssBase64** should be the same on both app and server.
You can request these parameters from Protectoria Secure Server.

**installationId** is used for identifier application. 

**pubPssBase64** is a key for encryption request headers.


If enrollment was successful, then you’re ready to receive notifications.

To check if the app is already enrolled, use this call:

```swift
PSA.isEnrolled() -> Bool
```

## Authorization

For authorization you need the next parameter from push notification:

```swift
let pss = notification.request.content.userInfo["pss"] as? [String: Any],
let data = pss["data"] as? [String: Any],
let sessionId = data["sessionId"] as? NSNumber
```

Now check if authorization is available with:

```swift 
PSA.isReadyForAuthorization() -> Bool
```

We’re almost done, after your app receives a push notification, parse the sessionId from it with this call:

```swift
PSA.startAuthorization(with: PSATheme?, sessionId:NSNumber?) { isCancelled, status in
    //Handle authorisation result
}
```

**[PSATheme](https://github.com/protectoriasdk/protectoria_sdk/wiki/PSATheme)** describes colors and fonts on authorization screen.