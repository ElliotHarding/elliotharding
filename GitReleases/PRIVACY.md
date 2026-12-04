# Notify-i privacy note

_Last updated: 4 December 2026_

Notify-i shows when your notifications arrive and lets you choose when they reach you. It works entirely on your phone. It has no accounts, servers, analytics or ads.

## It cannot go online

Notify-i does not have Android's internet permission, so it has no way to send anything off your phone. You can confirm this with any APK inspection tool.

## Why it needs notification access

To see notifications as they arrive, and to hold or dismiss them by your rules, Notify-i needs Android's notification access. Android then passes it every notification in full, including titles and message text.

Notify-i uses only what it needs to apply your rules and draw your schedule. It **never stores notification titles or text**.

## What it stores

For each notification:

- which app sent it
- when it arrived
- its category, such as message, email or reminder
- what Notify-i did with it: allowed, held until a set time, or dismissed

While a notification is showing or held, Notify-i also keeps a scrambled fingerprint of Android's identifier for it, so it can tell an update or a returning notification from a new one. The fingerprint can't be turned back into the identifier, and it's deleted once the notification is gone.

Notify-i also stores the settings you choose: each app's rule, your delivery times and quiet hours. To show the list of apps, it reads the names and icons of your installed apps, saves the names of apps that send notifications, and keeps small copies of app icons on your phone. None of this leaves your phone.

## How long it keeps it

- History older than 60 days is deleted automatically.
- You can clear all history at any time in Settings.
- Uninstalling Notify-i deletes everything it stored.

Notify-i turns off Android's app backup, so its data isn't included in Google's cloud backups of your phone.

## What it does to your notifications

Notify-i only acts on a notification when you have set a rule for that app. It never holds or dismisses calls, alarms, navigation, media controls, ongoing notifications, or anything from your phone and clock apps. If anything goes wrong, it lets the notification through.

## Turning it off

You can withdraw access at any time in Android's settings under **Notification access**. Notify-i then stops seeing new notifications.

## Contact

Questions about this note: [your contact details]
