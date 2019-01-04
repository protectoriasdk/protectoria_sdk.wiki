## Connect SDK to yor project
Add sdk .aar file to the **libs** folder of you app module.

In yor app module **build.gradle** in dependecies section add `implementation fileTree(dir: 'libs', include: ['*.aar'])`

## Init PsaManager
In yor Application class in onCreate() call: