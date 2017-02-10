# Android and iOS Commands

Start an Appium session from **appium.txt** file. You can specify the necessary configurations of your app through some capabilities by storing them in a file called **${user.home}/appium.txt** (this gets resolved by **'user.home'** system property).

**android.start() ios.start()**

Here's what **appium.txt** looks like for **Android**:

```ini
platform.name=android
device.name=S5Mini 
command.timeout=9000
udid=3204a5a5f0d691efsd
app=/Applications/ApiDemos-debug.apk
appium.server=http://127.0.0.1:4723/wd/hub
```

And here's what appium.txt looks like for **iOS**:
```ini
platform.name=ios
device.name=iPhoneSimulator
command.timeout=9000
udid=123dsftr546frgdf
app=/path/to/UICatalog.app
appium.server=http://127.0.0.1:4723/wd/hub
```

Appium Java REPL does support **"hot reload"** for **appium.txt** file, this mean that automatically reload the appium.txt file if it is modified on the filesystem.

___

Find elements by ID

**android.byId("id") ios.byId("id")**