# Android Commands

Start an Appium session for an Andorid app

**android.start("device name", "udid", "app path", "appium server url","command timeout")**	

| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| deviceName |	String | The kind of mobile device or emulator to use|
| udid | String | Unique device identifier of the connected physical device|
| app | String | The absolute local path or remote http URL to an .apk|
| server | String | The Appium server URL|
| timeout | String | How long (in seconds) Appium will wait for a new command from the client before assuming the client quit and ending the session.|

___

Find elements by text.

**android.byText("Text")**

| Parameter  | Type | Description | Return |
| ------------- | ------------- | ------------- | ------------- |
| text |	String | The visible text displayed in a widget (for example, the text label to launch an app).| A list of AndroidElement. This list is empty when no elements are found.|

___

Find elements by text that contains a given text.

**android.byTextContains("Text")**

| Parameter  | Type | Description | Return |
| ------------- | ------------- | ------------- | ------------- |
| text |	String | The visible text displayed in a widget (for example, the text label to launch an app). The text for the element must match exactly with the string in your input argument. Matching is case-sensitive.| A list of AndroidElement. This list is empty when no elements are found.|

___

Find elements by an UISelector expression. Chaining the search criteria on **new UiSelector()**

**android.byUISelector("className('android.widget.RelativeLayout').enabled(true).instance(0)")**

| Parameter  | Type | Description | Return |
| ------------- | ------------- | ------------- | ------------- |
| selector |	String | The visible text displayed in a widget (for example, the text label to launch an app). The text for the element must match exactly with the string in your input argument. Matching is case-sensitive.| A list of AndroidElement. This list is empty when no elements are found.|

___

Prints the current activity being run on the mobile device.

**android.getActivity()**

___

Retrieves an AndroidDeviceCommands instance.

**android.getDevice()**

___

Open the notification shade, on Android devices.

**android.openNotifications()**

___

Close the app which was provided in the capabilities at session creation.

**android.closeApp()**

___

Launch the app which was provided in the capabilities at session creation.

**android.launchApp()**

___

Close the app which was provided in the capabilities at session creation.

**android.closeApp()**

___

Prints detailed information about the application under test.

**android.getAppInfo()**
