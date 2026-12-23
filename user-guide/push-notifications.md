# Push notifications on your phone

Get a push notification on your iPhone or Android phone when an answer is ready, an approval or question is waiting for you or an alert arrives, and manage the phones that receive them.

## What it is

When you start a chat and leave, Agnes can tell your phone, an iPhone or an Android phone, the moment something needs you:

- **Answered** - your agent finished an answer.
- **Needs your approval** - the agent wants to run something that waits for your yes or no.
- **Needs your answer** - the agent asked you a question and is waiting.

It also tells you about each alert: something that waits on you and should not wait, for example an agent's question, a workflow that waits for your approval, a login an agent on your computer needs or a number you follow that moved. Each alert arrives once, with a sound. Messages, upkeep and activity (an agent's report, an admin queue, a comment reply, an artifact someone shared with you) never reach your phone; they stay in Agnes, in your Inbox. This part needs an app version that supports it; an older app keeps getting chat notifications only.

The push notification shows the agent's name and one of those lines, followed by the chat's title, for example "Needs your approval · Q3 revenue report". A long title is shortened, and a chat that has no title yet, or that read a Personal Knowledge Repository, shows the line alone. When no title could be generated for a chat, its title is the start of the first message you wrote, so the push notification can show part of what you asked. It never shows the agent's answers, its questions or the commands it wants to run; open the chat to read them.

On an app version that can answer approvals from a notification, a push notification about an approval names the action instead of the chat's title, for example "Remember a note" or the name of the tool. Agnes writes that line itself; the agent's reason and the details of the request, such as names and titles, are shown only in the app, after you open the approval.

The chat title, and what an approval asks for, is visible on the lock screen unless you hide it there. We recommend that in the iPhone's Settings, under Notifications, you set **Show Previews** to **When Unlocked** (the iPhone's default) or **Never** (for all apps, or for the Agnes app only). The lock screen then shows only that a notification arrived. The push notification itself is not kept in your Inbox, but an approval or question that waits on you is also listed in Needs you there until it is answered.

A push notification about an alert names the agent or the part of Agnes it comes from and one fixed line such as "Needs your approval". It shows the title of an artifact or workflow when you can open it at that moment, and otherwise a fixed sentence. It never shows the item's own text, a workflow step, a question or a finding.

## When you get one

- Only for chats you started or are driving, never for a chat you are only watching.
- Not while you have that chat open on a screen that can answer it. If you close the window before an approval or question is answered, the push notification follows a few seconds later.
- Several answers in the same chat within 30 seconds become one push notification.
- A push notification for an approval or question is dropped when that question times out.
- An alert is pushed once when it arrives and again if it comes back after it was handled or read. A change to an alert you have not read yet is not pushed again.
- When you read, handle or delete the alert anywhere, Agnes asks your phone to remove its push notification. This is best effort: a phone that is offline can keep it for a while.
- An alert that is already old when Agnes gets to it, for example after the server was down, stays in Agnes and is not pushed.
- When an agent sends another alert while an earlier one from it is still open, the push notification already on your phone is replaced quietly, for example by "Close agent · 2 things need you", with no new sound.
- When many alerts arrive at once, a phone gets the first five within a minute and then one summary such as "7 new notifications".
- Admin queues are upkeep: they are not pushed.
- Each phone can be set to **Everything** or **Only what needs me**. With the second, finished answers are not pushed to that phone; alerts reach it either way.
- Each approval or question gets its own push notification. Once it is answered anywhere, times out or is cancelled, Agnes asks your phone to remove its push notification. This is best effort: a phone that is offline, or an app version that does not support it, keeps the notification, and answering from it is then refused because the request is already closed.

## On your iPhone

Install the Agnes iPhone app from TestFlight, sign in to this instance
and allow notifications when the app asks. See
[The Agnes app for iPhone](iphone-app.md). The app asks once,
after your first sign-in; if you said no, turn notifications on for the app in
the iPhone's Settings.

- Tapping a push notification opens that chat, or the topic inside it, at the approval or question it is about; one about something else opens that item.
- A push notification about something that needs you has **Review** and **Remind me in 5 min** when you press and hold it. Neither answers anything. Opening it no longer asks for Face ID.
- A few kinds of approval have **Approve**, **Deny** and **Review** when you press and hold the push notification, on an app version that supports it: actions that stay inside Agnes and can be undone, such as creating a data app draft, remembering a personal note, following an artifact or indicator, snoozing a finding or marking a notification read. Agnes decides this on the server, from the full request. The phone must be unlocked, and the answer goes to the server that sent the notification without opening the app. When it cannot be sent, the phone shows **Open Agnes to check** and does not retry.
- Every other approval, for example sending mail or messages, sharing or making something public, deleting anything, spending from a wallet, changing an agent, running a shell command, changing files or using a tool from another service, and every question keep **Review** and **Remind me in 5 min**. Review opens the request in the app, where you see the agent's reason and the details; approving one there takes one tap only for Agnes's own actions that only read and for the reversible personal actions listed above; everything else, including anything that sends, shares, deletes or spends, a shell command, a change to files and a tool from another service (such as mail or a calendar connected through another provider), asks for Face ID, Touch ID or the passcode first.
- In **Account** (the person button), **Notifications** sets **Everything** or **Only what needs me** for that server.
- Each push notification sets the number on the app icon to how many new Needs you items in your Inbox ask something of you, even while the app is closed. For an admin, a single request in a queue counts; the row that sums up a whole queue does not.
- While you have that chat open in the app, no banner is shown for it.
- A push notification that does not belong to your current sign-in on the
  phone is ignored, so signing out or signing in as someone else never opens a
  chat of the previous account.
- If the chat is gone or closed by the time you tap, the app tells you so.
- If the instance has not set up push, the app works as before and shows no
  notifications.

## On your Android phone

Sign in to this instance in the Agnes Android app and allow notifications when it asks. The app registers the phone with a Firebase Cloud Messaging token, and **What it is** and **When you get one** above apply the same way, with the same **Everything** or **Only what needs me** choice. Approving or denying from the notification itself is on the iPhone only; on Android, tap the push notification and answer in the app. If the instance has not set up Android push, the app works as before and shows no notifications.

## Your phones

A phone is registered by the Agnes iPhone or Android app when you sign in. Each phone is tied to the sign-in that registered it: if you revoke that sign-in's personal access token, or an admin does, the phone stops receiving push notifications at once. An app version that signs in the way a browser does has no such token: its notifications stop when you sign out in the app or everywhere. You can have a limited number of phones registered at the same time.

List the phones that receive push notifications, or remove one:

```bash
agnes push-devices list
agnes push-devices remove <id>
```

## For admins

Push notifications to iPhones go through Apple's push service; to Android phones, through Google's Firebase Cloud Messaging. Both are switched by the same push notifications switch.

The iPhone setup:

Push notifications to an iPhone go through Apple's push service. They need an iPhone app build signed with the bundle ID you configure and an Apple push key of the Apple team that signs that build. A push key serves every instance that pushes to the same app, but each instance stores its own copy in its vault and has its own settings. Without them this feature is off, and the iPhone app receives no push notifications.

1. In the Apple Developer account, create a push key (Apple Push Notifications service), team scoped, and download the `.p8` file; note the team ID and the key ID. Either one key enabled for **Sandbox & Production** serves both environments, or you create one key per environment, which is what Apple offers by default for a new key. A key you already have for the same app works too.
2. Open Server config and set the push settings: the team ID, the bundle ID, and the key ID of each environment (the same key ID twice for a Sandbox & Production key).
3. Store the key of each environment in the server's vault, from your own terminal, reading it from the file (for a Sandbox & Production key, the same file twice). Release builds, which include TestFlight and App Store builds, use the production key; Debug builds use the sandbox key. You only need the environments your builds use:

*(Technical example omitted from the public copy.)*

The key has several lines, so the command reads it only from the file through `--value-stdin`; without that option it stops and shows this form. `status` shows `set` or `unset` for each environment. The key is never shown again.

4. Turn on the push notifications switch in the same settings (an instance setting).

The Apple App ID of the build needs only the Push Notifications capability; Broadcast Capability is not needed. Turning the capability on invalidates the app's existing provisioning profiles, and the next build with automatic signing creates new ones.

The switch, the team ID, the key IDs and the keys are read on every push notification, so a change to them applies at once. How old an Inbox item may be and still be pushed is an instance setting (30 minutes by default). The bundle ID is stored with each phone when it registers, so a changed bundle ID reaches a phone only once it registers again. A phone that signs in while push is off, or while the key of its environment is missing, is simply not registered, and the app does not try again until it is restarted or someone signs in again; after you finish the setup, quit and reopen the app.

### Android

Android push needs your own Firebase project and the Agnes Android app registered in it. Without the service-account key below, Android push is off and the Android app receives no push notifications.

1. In the Firebase console, open your project's settings, then Service accounts, and generate a private key for the Firebase Admin SDK. The key must belong to an account that may send messages (the Firebase Admin SDK account may), and the Firebase Cloud Messaging API must be on in that project. Download the JSON file.
2. Store it in the server's vault, from your own terminal, reading it from the file:

*(Technical example omitted from the public copy.)*

3. In Server config, the push section holds the Android package name (an instance setting, an instance setting by default). Turn on the push notifications switch (an instance setting); the same switch covers iPhone and Android.

The service account is read on every push notification, so a change applies at once, and the project is taken from the key itself. Android has no sandbox and production split. To let artifact links open in the Android app, set the SHA-256 fingerprints of the certificates that sign the app in an instance setting; Agnes then publishes `/.well-known/assetlinks.json` on the artifacts host, and without a fingerprint that file answers 404.

### Do they help?

`agnes admin cards report` shows, for the last 7 days (`--days` changes it), how many approvals and questions waited on a person, how they ended, how long people took to answer, which client the answer came from (iPhone, macOS, web, the command line or unknown), and how many push notifications were sent in that time and how many of those were opened. Push notifications are counted for at most 30 days and only for phones that are still registered; removing a phone removes its history. The time to answer a question can include the moment the agent's engine takes to confirm the answer. The `admin_cards_report` tool returns the same numbers. Agnes keeps only times, outcomes and the client for this, never what was asked or answered, for as long as it keeps the audit log. It needs a Postgres-backed instance.
