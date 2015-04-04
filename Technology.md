## Service

We need to create 2 service, both of them are always running:
1. AppLogService: log application usage and save it in a file
2. AppPredictService: predict next applications, based on trainning data read from log file. It contains 2 model, one for short period predict, the other for long period predict.

Create a service/process:
* http://developer.android.com/intl/zh-cn/reference/android/app/Service.html

Prevent service being killed by system
* http://stackoverflow.com/questions/9696861/how-can-we-prevent-service-from-killing-by-os-in-android
* http://developer.android.com/intl/zh-cn/reference/android/app/Service.html#startForeground%28int,%20android.app.Notification%29

## Save data

We only need one log file. Every line contains:
1. the time of opening the application
2. the package name application
3. the length of use time
4. the time of leaving the application

Note: for time, we ignore the timezone. Usually the behaviours of users are only related to local time.

Example:

    2015-04-01 12:22:14, org.mozilla.firefox, 720, 2015-04-01 12:34:14
    2015-04-01 12:34:14, org.wikimedia.wikipedia, 720, 2015-04-01 12:46:14
    2015-04-01 12:46:14, org.telegram.messenger, 720, 2015-04-01 12:58:14

Android's file storage methods:

* http://developer.android.com/intl/zh-cn/training/basics/data-storage/files.html
* http://developer.android.com/training/basics/data-storage/index.html

Java file IO:

* http://www.tutorialspoint.com/java/java_files_io.htm
* http://docs.oracle.com/javase/7/docs/api/java/io/File.html