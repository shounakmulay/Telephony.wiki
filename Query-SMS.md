|:exclamation: Requires `READ_SMS` permission.|
|----|

Add the following permission in your `AndroidManifest.xml`
```xml
<uses-permission android:name="android.permission.READ_SMS"/>
```

***

### getInboxSms()

|Parameters|Type|Description| Optional | Default Value |
| :---: | --- | --- | :---: | --- |
|  Columns | List of [`SmsColumn`](#smscolumn) | Columns to be returned by the query | ✔️ | [ `SmsColumn.ID`, `SmsColumn.ADDRESS`, `SmsColumn.BODY`, `SmsColumn.DATE` ] |
| Filter | [`SmsFilter`](#smsfilter) | Filters the result by given constraints. Works like `SQL WHERE` clause. | ✔️ | `null` |
| sortOrder | List of [`OrderBy`](#orderby) | Sorts the result prioritized by order of declaration. | ✔️ | `null` |

If not explicitly specified, defaults to `[
  SmsColumn.ID,
  SmsColumn.ADDRESS,
  SmsColumn.BODY,
  SmsColumn.DATE
]`

Provide a `SmsFilter` to filter the results of the query. Functions like a `SQL WHERE` clause.

Provide a list of `OrderBy` objects to sort the results. The level of importance is determined by the position of `OrderBy` in the list.

All paramaters are optional.
```dart
List<SmsMessage> messages = await telephony.getInboxSms(
		columns: [SmsColumn.ADDRESS, SmsColumn.BODY],
		filter: SmsFilter.where(SmsColumn.ADDRESS)
				 .equals("1234567890")
				 .and(SmsColumn.BODY)
				 .like("starwars"),
		sortOrder: [OrderBy(SmsColumn.ADDRESS, sort: Sort.ASC),
			    OrderBy(SmsColumn.BODY)]
		);
```