**note! This document is intended for developers to compile with source code. For content that is not understood in the documentation or if you encounter an error, be sure to use Google Search.**

***

## 1.download the latest source code

```
git clone https://github.com/qwe7002/telegram-sms.git telegram-sms
cd telegram-sms
git checkout develop
```

## 2.configure the compilation environment

You can compile this project by referring to the compiled script shown in `.gitlab-ci.yml`

Configure environment variables, be careful to modify `ANDROID_HOME` for your `Android SDK` directory

```
export ANDROID_HOME=<Android SDK>
export KEYSTORE_PASSWORD="PASSWD"
export ALIAS_PASSWORD="PASSWD"
export ALIAS="KEY"
```

Write the version information file and put it in `./app/version.gradle`

```
ext {
     appVersionCode = 1
     appVersionName = "test"
     }
```

## 3.run compile

```
./gradlew assembleDebug
```

Or use the following command to generate the `release` version

```
./gradlew assembleRelease
```

## 4.Android Studio

This project uses the `Beta` version of Android Studio as the development environment.