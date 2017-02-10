# Android and iOS Commands

Start an Appium session from **appium.txt** file. You can specify the necessary configurations of your app through some capabilities by storing them in a file called **${user.home}/appium.txt** (this gets resolved by **'user.home'** system property).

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

**android.byId("id")**

**ios.byId("id")**

| Parameter  | Type | Description | Return |
| ------------- | ------------- | ------------- | ------------- |
| id |	String | The element id.| A list of AndroidElement. This list is empty when no elements are found.|

___

Find elements by class name

**android.byClassName("className")**

**ios.byClassName("className")**

| Parameter  | Type | Description | Return |
| ------------- | ------------- | ------------- | ------------- |
| className |	String | The class property (for example, 'android.widget.Button').| A list of AndroidElement. This list is empty when no elements are found.|

___

Find elements by Xpath

**android.byXapth("xpath")**

**ios.byXapth("xpath") **

| Parameter  | Type | Description | Return |
| ------------- | ------------- | ------------- | ------------- |
| xpath |	String | A Xpath expression.| A list of AndroidElement. This list is empty when no elements are found.|

___

Move back

**android.back()**

**ios.back()**

___

Prints the current orientation of a mobile devices desktop.

**android.getOrientation()**

**ios.getOrientation()**

___

Prints the capabilities of the current driver.

**android.getCapabilities()**

**ios.getCapabilities()**

___

Retrieves a XML view of the current screen.

**android.getSource()** 

**ios.getSource()**

___

Terminates the driver instance.

**android.quit()** 

**ios.quit()**

___

Prints the ID of this session.

**android.getSessionId()**

**ios.getSessionId()**

___

Prints all defined Strings from an app for the default language.

**android.getAppStringMap()**

**ios.getAppStringMap()**

___

Prints the device date and time for both iOS and Android devices.

**android.getDeviceTime()**

**ios.getDeviceTime()**

___

Hides the keyboard if it is showing.

**android.hideKeyboard()**

**ios.hideKeyboard()**

___

Prints the current context.

**android.getContext()**

**ios.getContext()**

___

Prints the available contexts.

**android.getContextHandles()** 

**ios.getContextHandles()**

___
