# Sign in to the phone app

Sign in to the app on your iPhone or Android phone, see the devices you are signed in on and sign one out.

## Sign in by typing the address

1. Open the Agnes app on your iPhone or Android phone.
2. Type the address of this server: `https://your-agnes.example.com`.
3. Press **Sign in** and approve the request in the browser that opens.

[Agnes for iPhone](iphone-app.md) says how to install the app and
what it can do.

The phone has the same access as you, for 90 days. An app version that signs in the
way a browser does, on a server that offers it, stays signed in for 30 days from its
last use instead.

## See your devices and sign one out

**Signed-in devices** in Settings, Profile lists where you are signed in: phones, and
the browsers and desktop apps this server keeps a list of. Each row says when the
device signed in and when it was last used, to the day.

To sign out a phone you lost or no longer use, press **Sign out** next to it. It
stops working there and gets no more notifications. Your other devices stay signed in.

**Sign out everywhere** under the list ends all of them at once, including the browser
you press it in. Personal access tokens of scripts and the CLI keep working.

A phone that signed in long ago can be missing. Then find it under
**Personal access tokens** in API & CLI and revoke it.
