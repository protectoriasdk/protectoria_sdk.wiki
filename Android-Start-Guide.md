## Connect SDK to Your Project

Add SDK .aar file to the **libs** folder of your app module.

In your app module **build.gradle** in dependencies section add: 
```java
implementation fileTree(dir: 'libs', include: ['*.aar'])
```

## Init PSA SDK
In your Application class in onCreate() call:

```java
PsaManager psaManager = PsaManager.init(this, T extends ExceptionLogger);
psaManager.setPssAddress(PSS_SERVER endpoint);
```
You can implement your **ExceptionLogger** and PSA will use it for logging exceptions.

## Permissions Request
At first your should request the required permissions from the System.

You can receive a collection of the required permissions by calling:
```java
PsaManager.getRequiredPermissions()
```
## Push Notification
In your app, you should configre the receiver for the Firebase Cloud Messages.

You should save Firebase **instanceId** for later usage - that will be your **appPNS**.

PSS will send push notifications to your app when User authorization scenario would be launched. PSS it must be properly configured to send push notifications.

## Enroll procedure
After successfully being granted permissions, you should invoke the enroll procedure by:

```java
PsaManager.startEnrollmentActivity(activity Activity, data SpaEnrollData);
```
**activity** - Your activity that will receive enrollment result **onActivityResult**.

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
*  String pubPss - Should be the same on both app and server.
*  String installationId - Should be the same on both app and server.
*  PsaType psaType - Use PsaType.OKAY

**pubPss** and **installationId** - You can request this parameters from the Protectoria Secure Server administrator.

## Push Notification Parsing
From **FCM** you can receive push notification as a **RemoteMessage** object. 

From this **remoteMessage** you can extract **notificationData**:
```java
Map<String, String> notificationData = remoteMessage.getData();
String type = notificationData.get("type");
String data = notificationData.get("data");
```
If "type" equals 10 then it is a "WakeUpNotification" and it's data JSON containing two fields:
```java
Long tenantId;
Long sessionId;
```

## Authorization

Now you can start authorization request to the SDK by two ways:

1. With activity
```java
PsaManager.startAuthorizationActivity(Activity activity, SpaAuthorizationData authorizationData)
```
In which you will receive:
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
or by **LocalBroadcastReceiver** with:
```java
intent filter action = PsaConstants.ACTION_AUTHORIZATION_RESULT_EVENT
```

2. With context
```java
PsaManager.startAuthorizationActivity(Context context, SpaAuthorizationData authorizationData)
```
In which you will receive results only from **LocalBroadcastReceiver**.

### SpaAuthorizationData:
When you create **SpaAuthorizationData** you should provide:
* Long _sessionId_ - From the push notification.
* String _appPNS_ - Firebase instanceID
* PageTheme _pageTheme_ - Can be used for the Authorization UI customization [Documentation](https://github.com/protectoriasdk/protectoria_sdk/wiki/PSATheme)
* PsaType _psaType_ - Use PsaType.OKAY