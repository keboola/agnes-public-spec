# Link a phone

Sign in to the app on your iPhone or Android phone by scanning a code on your computer, or by typing the address of this server.

## Sign in by typing the address

1. Open the Agnes app on your iPhone or Android phone.
2. Type the address of this server: `https://your-agnes.example.com`.
3. Press **Sign in** and approve the request in the browser that opens.

[Agnes for iPhone](iphone-app.md) says how to install the app and
what it can do.

The phone has the same access as you, for 90 days. To sign it out sooner, find it
under **Personal access tokens** in API & CLI and revoke it.

An app version that signs in the way a browser does, on a server that offers it,
stays signed in for 30 days from its last use instead. It is not among your
personal access tokens: sign out in the app, or, without the phone, sign out in a
browser, which signs you out everywhere.

## Linking by QR code

You type no address and no password on the phone. You need a computer where you
are signed in to Agnes in a browser, and a version of the app whose sign-in screen
offers **Scan the code on your computer**.

1. On the computer, open the menu with your name and choose
   Link a phone. It is also in **Settings**, under **Profile**. If you do not see it there,
   this server cannot link phones by a code: type the address instead.
2. In the app, press **Scan the code on your computer** and point the camera at the
   code. You can also scan it with the phone's own camera and press **Open in the app** on the page
   that opens.
3. The app shows the address of the server. Check it and press **Link**. Nothing is
   sent before that.
4. The app shows four digits. Type them on the computer and press **Link this phone**.
5. The phone is signed in. If you were already signed in to this server with the same account,
   nothing saved on the phone is lost. If it was another account, the app asks first
   whether to replace it.

The code changes every half a minute and works once. If it expired, if you typed a wrong number
three times or if you stopped the linking on the computer, the app says so: scan the
code again.

If the app opens but does not ask whether to link the phone, it is too old: update it, then scan
the code again.

If the app cannot use the camera, allow it in the phone's settings, or type the
address.

Whenever a page asks for the number a phone shows, type only the one you see on
the phone in your own hand. Never type a number that somebody sends you or reads
to you.
