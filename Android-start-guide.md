## Connect SDK to yor project
Add sdk .aar file to the **libs** folder of you app module.

In yor app module **build.gradle** in dependecies section add `implementation fileTree(dir: 'libs', include: ['*.aar'])`

## Init PSA SDk
In yor Application class in onCreate() call:

`PsaManager psaManager = PsaManager.init(this, T extends ExceptionLogger);
psaManager.setPssAddress(PSS_SERVER endpoint);`

## Permissions request
At first you should request necessary permissions from the System (and ask User if it necessary)
Collection of Required permissions you can receive by calling:
`PsaManager.getRequiredPermissions()`

## Enroll procedure.
After successfully granted permissions you should invoke enroll procedure:

`PsaManager.startEnrollmentActivity(activity Activity, data SpaEnrollData);`
activity - your activity that will receive enrollment result onActivityResult.
For example: 

`if (resultCode == Activity.RESULT_OK) {
            // you can navigate user to your app
        } else {
           // show error and/or try enroll again
        }`

