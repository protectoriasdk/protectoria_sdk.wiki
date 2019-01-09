## Connect SDK to yor project

Add sdk .aar file to the **libs** folder of you app module.

In your app module **build.gradle** in dependecies section add 
```java
implementation fileTree(dir: 'libs', include: ['*.aar'])
```

## Init PSA SDK
In your Application class in onCreate() call:

```java
PsaManager psaManager = PsaManager.init(this, T extends ExceptionLogger);
psaManager.setPssAddress(PSS_SERVER endpoint);
```
You can implement your ExceptionLogger, and PSA will used it for logging exceptions

## Permissions request
At first you should request required permissions from the System (and ask User if it is necessary)

You can receive collection of Required permissions by calling:
```java
PsaManager.getRequiredPermissions()
```
## Push notification
In your app you should configure receiver for the Firebase Cloud Messages.

You should save Firebase instanceId for later usage - that will be your **appPNS**.

PSS (it must be properly configured to send push notifications) will send push notification to your app, when User authorization scenario would be launched.

## Enroll procedure
After successfully granted permissions you should invoke enroll procedure:

```java
PsaManager.startEnrollmentActivity(activity Activity, data SpaEnrollData);
```
**activity** - your activity that will receive enrollment result onActivityResult.

For example: 

```java
if (requestCode == PsaConstants.ACTIVITY_REQUEST_CODE_PSA_ENROLL
                && resultCode == Activity.RESULT_OK) {
    // you can navigate user to your app
} else {
    // show error and/or try enroll again
}
```
**SpaEnrollData** contains:
*  String appPns - Firebase instanceId
*  String pubPss - should be the same on both app and server.
*  String installationId - should be the same on both app and server.
*  PsaType psaType - use PsaType.OKAY

**pubPss** and **installationId** - You can request this parameters from the Protectoria Secure Server administrator

## Push notification Parsing
From FCM you receive push notification as a RemoteMessage object. 

From this remoteMessage you can extract notificationData
```java
Map<String, String> notificationData = remoteMessage.getData();
String type = notificationData.get("type");
String data = notificationData.get("data");
```
If "type" equals 10 then it is a "WakeUpNotification" and it's data - JSON, that contain two fields:
```java
Long tenantId;
Long sessionId;
```

## Authorization

Now you can start authorization request to SDK by two ways:

1. With Activity
```java
PsaManager.startAuthorizationActivity(Activity activity, SpaAuthorizationData authorizationData)
```
in that case you can receive result in 
```java
activity.onActivityResult()
```
for example:
```java
if (requestCode == PsaConstants.ACTIVITY_REQUEST_CODE_PSA_AUTHORIZATION) {
    if (resultCode == Activity.RESULT_OK
                || resultCode == AuthorizationActivity.RESULT_OK_CONSUMED_PUSH) {
        yourResultListener.onPsaAuthorizationSuccess(resultCode);
    } else {
        yourResultListener.onPsaAuthorizationFailed(intent);
    }
}

```
or by _LocalBroadcastReceiver_ with
```java
intent filter action = PsaConstants.ACTION_AUTHORIZATION_RESULT_EVENT
```

2. With Context
```java
PsaManager.startAuthorizationActivity(Context context, SpaAuthorizationData authorizationData)
```
 in this case 
you will receive result only by _LocalBroadcastReceiver_

### SpaAuthorizationData:
When you create SpaAuthorizationData you should provide:
* Long _sessionId_ - from the push notification
* String _appPNS_ - Firebase instanceID
* PageTheme _pageTheme_ - can be used for the Authorization UI customization [Documentation](https://github.com/protectoriasdk/protectoria_sdk/wiki/PSATheme)
* PsaType _psaType_ - Use PsaType.OKAY