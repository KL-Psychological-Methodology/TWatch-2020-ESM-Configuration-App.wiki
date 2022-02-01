To configure multiplication times on a questionnaire, first select it and then select the _Alarms_ tab. To add a notification time definition, click the _Add Alarm_ button. You can create multiple notification times. If you want to delete one, you can click the delete button at its top right.

The following properties define a notification time:

| Property | Description |
| :------- | :---------- |
| **Start Time** | The start time has two inputs, with the first one representing the hour and the second the minute of the notification time. Depending on the value of **Duration** this represents either the exact trigger time or the start of the interval in which the notification will randomly elicited.
| **Duration** | The duration of the randomization time interval (in minutes). If set to more than 0, then the notification will be elicited at a ramdom time between _Start Time_ and _Start Time_ + _Duration_. This randomization will be different each day.
| **Expiry** | The time the notification will be available to respond to (in minutes). If the device's display is deactivated (e.g., due to inactivity) while an active notification is present, and then reactivated before that notification has expired, the notification will be shown again. This means that this sets the time frame participants have to respond to the notification.
| **Repeats** | This sets the number of times an unanswered notification will be reelicited as a reminder (thus repeating the vibration signal). Repeats will always trigger after the expiry time, resetting this expiry timer. E.g., a notification with _Expiry_ set to 5, and _Repeats_ set to 2 will elicit up to three notifications (the initial one plus two repeats, unless the participant reacts to one of the earlyer two), in intervals of five minutes. The associated questionnaire would thus be available for a total of 15 minutes. Note that the initial notification will be logged as "signal", while the reminder will be logged as "repeat", making thim identifiable in the logfiles. |

The last line in a notification time difinition panel will give a summary of how this timer will behave.