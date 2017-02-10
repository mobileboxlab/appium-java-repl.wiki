# Android Commands
___

Start an Appium session for an Andorid app
* ```android.start("device name", "udid", "app path", "appium server url","command timeout")```

		
| Parameter  | Type | Description | 
| ------------- | ------------- | ------------- |
| deviceName |	String | The kind of mobile device or emulator to use|
| udid | String | Unique device identifier of the connected physical device|
| app | String | The absolute local path or remote http URL to an .apk|
| server | String | The Appium server URL|
| timeout | String | How long (in seconds) Appium will wait for a new command from the client before assuming the client quit and ending the session.|

