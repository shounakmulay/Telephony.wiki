|:exclamation: Requires `SEND_SMS` permission.|
|------|

Add the following permission in your `AndroidManifest.xml`
```xml
<uses-permission android:name="android.permission.SEND_SMS"/>
```

***

### sendSms()

| Parameters | Type | Description | Optional | Default Value |
| :---: | --- | --- | :---: | :---: |
| to | `String` | Number to send SMS to | ❌ | `-` |
| message | `String` | Message to send | ❌ | `-` |
| isMultipart | `bool` | If the body of the message is longer than the standard SMS length limit of `160 characters`, you can send a multipart SMS by setting the `isMultipart` flag. | ✔️ | `false` |
| statusListener | [`SmsSendStatusListener`](#smssendstatuslistener) | Receives SMS sent and delivered events | ✔️ | `null` |


```dart
Telephony telephony = Telephony.instance;

telephony.sendSms(
	to: "1234567890",
	message: "May the force be with you!"
	);
```
If you want to listen to the status of the message being sent, provide[`SmsSendStatusListener`](#smssendstatuslistener) to the `sendSms` function.
```dart
final SmsSendStatusListener listener = (SendStatus status) {
	// Handle the status
	};
	
telephony.sendSms(
	to: "1234567890",
	message: "May the force be with you!",
	statusListener: listener
	);
```


***

### sendSmsByDefaultApp()
| Parameters | Type | Description | Optional |
| :---: | --- | --- | :---: |
| to | `String` | Number to send SMS to | ❌ |
| message | `String` | Message to send | ❌ |

Opens the default SMS app with the number and the message passed to the function.

```dart
telephony.sendSmsByDefaultApp(to: "1234567890", message: "May the force be with you!");
```

***

### SmsSendStatusListener

Receives [`SendStatus`](#sendstatus) when SMS is `sent` and `delivered`.

```dart
SmsSendStatusListener listener = (SendStatus status) {
	// Handle the status
	};
```

***

### SendStatus

| Type | Values |
| ---  | ---  |
| Enum | `SENT`, `DELIVERED` |

***
