# Installation
## Manually
1. Open Project general tab.
2. Add PSA and PSACommon frameworks to embedded binaries section

# Usage
## Note
To use PSA SDK you should enable push notifications for your app.
For example we will use test endpoint, that will send push notifications after click on button.

## Enroll
When you enable push notifications and receive device token you should register it in sdk 
`PSA.updateDeviceToken(deviceToken: String!)`

You're ready for enrolling 

`        if PSA.isReadyForEnrollment() {
            PSA.startEnrollment(withHost: host, installationId: installationId, pubPssBase64: pubPssBase64) { status in
            }
        }`
In test app we use configured demo host www.testlala.com
If enrollment status is Success you're ready to receive notification

## Authorisation

For authorisation you need next parameters from push notification
`let pss = notification.request.content.userInfo["pss"] as? [String: Any],
 let data = pss["data"] as? [String: Any],
 let sessionId = data["sessionId"] as? NSNumber`

Almost done, after your app receive push notification and parse sessionId from it, call
`PSA.startAuthorization(with: PSATheme?, sessionId:NSNumber?) { isCancelled, status in
        //Handle authorisation result
        }`