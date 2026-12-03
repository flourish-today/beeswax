<img src="images/banner-faq.webp" alt="FAQ" />

<details>
<summary>Does Beeswax work on my phone?</summary>

Beeswax supports Android 13 and newer and uses standard Android APIs.

</details>

<details>
<summary>Do I need a computer or a factory reset?</summary>

You need ADB during setup. You can use a computer with wireless debugging, USB debugging, or on your phone directly with Termux.

</details>

<details>
<summary>How do I allow or block an app later?</summary>

Open Beeswax, enter your lock code, tap Unlock and flip the app's switch. New apps are blocked when you install them, and you allow them the same way.

</details>

<details>
<summary>What if I forget my lock code?</summary>

To prevent losing access while preserving a strong lock, Beeswax offers a Lost code recovery feature that you can configure to reset your lock code after requesting to reset and waiting the configured amount of time.

Without your lock code, you can't access new apps you install and can't access apps you've blocked. You can still export all your data and access the apps you already have.

</details>

<details>
<summary>What doesn't work with Beeswax?</summary>

- You can't use Private Spaces.
- Links that would open in a browser don't open if you've blocked all browsers.
- Apps with a built-in browser, like a help link or an in-app browser, may still open websites. The vast majority of websites do not allow this bypass and this practice is recommended against by Android's security guidelines.

</details>

<details>
<summary>How do I remove Beeswax?</summary>

Enter your lock code, tap Unlock, then tap Deactivate and confirm.

</details>

<details>
<summary>Was Beeswax built with AI?</summary>

Yes. Beeswax was developed with frontier AI like Claude Opus 5.5 and GPT 6.2 Sol. It has been reviewed multiple times and all issues have been fixed or found inconsequential. Every release has its full functionality tested on real phones.

</details>

<details>
<summary>Is Beeswax secure?</summary>

Yes. Beeswax uses the intended way to restrict devices on Android. It's tiny and only does what it says. See more info in [Privacy and security](PRIVACY.md).

</details>

<details>
<summary>Is Beeswax privacy respecting?</summary>

Yes. There's absolutely no telemetry and no network access.

</details>

<details>
<summary>What are the risks?</summary>

One risk with Beeswax, and device-owner apps in general, is the amount of trust you have to put in them. Device-owner apps are given a huge number of abilities by Android. Beeswax uses only the few listed in [Privacy and security](PRIVACY.md#device-management-apis-used), and they are undone cleanly if you deactivate it. There's no prompt for them, unlike certain permissions in regular apps.

</details>

<details>
<summary>Will I always need ADB to activate Beeswax?</summary>

In the future, depending on GrapheneOS, Beeswax will be updated so you can install it and make it the device owner without ADB, through QR code provisioning during initial device setup ([issue](https://github.com/GrapheneOS/platform_packages_apps_SetupWizard2/issues/35) / [pull request](https://github.com/GrapheneOS/platform_packages_apps_SetupWizard2/pull/51)). You can add reactions to the issue to show support, but please only comment if you have something meaningful to add.

</details>

<details>
<summary>What if I have an iPhone or iPad?</summary>

You should use Apple Configurator ([guide1](https://redlib.catsarch.com/r/nosurf/comments/1731ozp/how_to_turn_your_your_iphone_into_dumb_phone/) / [guide2](https://stopa.io/post/297)) to manage your devices, remove the browser and prevent new app installs. A macOS device and a factory reset of your iPhone/iPad are required for the initial setup.

</details>
