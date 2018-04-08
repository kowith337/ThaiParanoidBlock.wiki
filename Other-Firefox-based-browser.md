To make sure every rules are supported, and for better privacy because the main [Mozilla Firefox](https://mozilla.org/firefox) is have a lots of unwanted things (such as Hello, Pocket, Telemetry, etc.) and able to phone home while using it.

### For Desktop
- [CyberFox](https://cyberfox.8pecxstudios.com)
- [GNU Icecat](https://directory.fsf.org/wiki/IceCat) _(Only Linux-based)_
- [Pale Moon](http://www.palemoon.org)
- [WaterFox](https://www.waterfoxproject.org/)

### For Mobile (Sorry, Android only.)
- ~~[Fennec F-droid](https://f-droid.org/packages/org.mozilla.fennec_fdroid/)~~ _(See **Note 2**)_
- [GNU IceCatMobile](https://directory.fsf.org/wiki/IceCatMobile)
- ~~[Pale Moon for Android](http://www.palemoon.org/palemoon-android.shtml)~~ _(Dropped support because it's very outdated)_
- [Waterfox](https://www.waterfoxproject.org/downloads) _(New + Recommended)_

#### Note:
Pale Moon for Android isn't based from Firefox version 27 or newer, the maximum version of uBO that can possibly to install is 1.11.4, consider to use two browsers above if you want to use newer version because...

- Some blocking rules will not work, such as wildcard domain like `||*adnow.com`
- Some hiding rules will not work, such as multiple procedure chaining with `:if`, `:if-not`, `:has` and `:has-text`
- Some new script injection will not available (e.g. `abort-current-inline-script.js`)

#### Note 2:
Start from version 55.0 after step out of archive repo, Fennec F-Droid was re-add the telemetry and health report feature, you can noticed after installed the version above or newer and then get notifications about data reporting.

#### Note 3:
Why Waterfox get recommended by me?

Because this fork of Firefox is still support XUL addons and have the great out-of-box experience that already cut away telemetry and crash report features, also none of **common top sites** that included in official release and many forks, this feel like you are start using this from scratch...

### Not recommended
- Tor Browser **OR** OrFox (Suggest to not install any extensions into this browser for more anonymity and privacy)