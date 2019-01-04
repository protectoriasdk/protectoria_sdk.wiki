## Connect SDK to yor project
Add sdk .aar file to the **libs** folder of you app module.

In yor app module **build.gradle** in dependecies section add `implementation fileTree(dir: 'libs', include: ['*.aar'])`

## Init PSA SDk
In yor Application class in onCreate() call:

`PsaManager psaManager = PsaManager.init(this, T extends ExceptionLogger);
psaManager.setPssAddress(PSS_SERVER endpoint);`

## Enroll procedure.
