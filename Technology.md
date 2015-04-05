## Android running application

Android 5.0 (API 21) removed getRectentTask() and some other API, so we cannot use these API to get recent opend application.

However, `ActivityManager.getRunningAppProcesses()` can get the top running process and the package name. So we can know which application is opened. This API works with Android from API 3 to API 22 (latest).

* http://developer.android.com/intl/zh-cn/reference/android/app/ActivityManager.html#getRunningAppProcesses%28%29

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

## Predict algorithm

Short period and long period predict should have two predict model.

**Short period prediction**: decided by most recent opened applications. In a period of 30 minutes, users may switch between some specified application. We can statistics the top 90% applications, and then use KNN, or other methods, calculate the likelihood of next application.

**Long period prediction**: decided by scene. Time is a major factor. In the morning, noon, evening, users application choices are different. At the same time of different days, user may doing different things, such as taking on bus, working, stay home... the status of user will affect application usage results.

### APPM algorithm

* http://people.cs.umass.edu/~aparate/softwares.html
* http://people.cs.umass.edu/~aparate/appm.html

### Android Native Development Kits

Since APPM uses the C++ implementation of PPMd (PPMII), we need Android NDK to include it in Android application, which is written in Java.

Android NDK can compile one C++ libary into three major platforms: ARM, x86, MIPS. These .so files will be placed in different paths. When application is running, system will call the right libary for current CPU architecture of device. See https://software.intel.com/en-us/blogs/2014/07/03/how-to-set-up-an-ndk-project-to-compile-for-multiple-target-platforms

## Float icon

There is a library used to create float icon like Facebook chat:

* https://github.com/premnirmal/Magnet