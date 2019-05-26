To make sure every rules are supported, and for better privacy because the main [Mozilla Firefox](https://mozilla.org/firefox) is have a lots of unwanted things (such as Hello, Pocket, Telemetry, etc.) and able to phone home while using it.

### For Desktop
- [CyberFox](https://cyberfox.8pecxstudios.com)
- [GNU Icecat](https://directory.fsf.org/wiki/IceCat) _(Only Linux-based)_
- [Pale Moon](http://www.palemoon.org)
- [WaterFox](https://www.waterfoxproject.org/)

### For Mobile (Sorry, Android only.)
- [Abrowser](https://github.com/proninyaroslav/abrowser-android/releases)
- ~~[Fennec F-droid](https://f-droid.org/packages/org.mozilla.fennec_fdroid/)~~ _(See **Note 2**)_
- [GNU IceCatMobile](https://directory.fsf.org/wiki/IceCatMobile)
- ~~[Pale Moon for Android](http://www.palemoon.org/palemoon-android.shtml)~~ _(Dropped support because it's very outdated)_
- ~~[Waterfox](https://www.waterfoxproject.org/releases)~~ _(Android build removed)_

#### Note:
Pale Moon for Android isn't based from Firefox version 27 or newer, the maximum version of uBO that can possibly to install is 1.11.4, consider to use two browsers above if you want to use newer version because...

- Some blocking rules will not work, such as wildcard domain like `||*adnow.com`
- Some hiding rules will not work, such as multiple procedure chaining with `:if`, `:if-not`, `:has` and `:has-text`
- Some new script injection will not available (e.g. `abort-current-inline-script.js`)

#### Note 2:
Start from version 55.0 after step out of archive repo, Fennec F-Droid was re-add the telemetry and health report feature, you can noticed after installed the version above or newer that you get notifications about data reporting, also it's set to send data by default.

#### Note 3: 
~~For Waterfox v56.1, I've recently checked from [Exodus](https://reports.exodus-privacy.eu.org/reports/7840/) and found it use **Google Firebase Analytics** to collect user data, you need to avoid it if you are not tolerated to any tracking or wait until they release the F-Droid favor that they might remove this before get published on F-Droid.~~

Update: Waterfox v60 is now [clearly removed](https://reports.exodus-privacy.eu.org/reports/23037) `Google Firebase` tracking code, however, I heard about users faced major bug about text selection that cannot make text selection to cut/copy/paste, so the app might still buggy.

### Not recommended
- Tor Browser **OR** OrFox (Suggest to not install any extensions into this browser for more serious anonymity and privacy)