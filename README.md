<div align="center"><img src="docs/images/icon.svg" alt="Beeswax icon" width="128" /></div>

<h1 align="center">Beeswax</h1>

<h3 align="center">Create a dumbphone on Android</h3>

<p align="center">Beeswax blocks web browsers, newly installed apps and any app you pick until you enter your lock code. Give the code to someone you trust, or put it somewhere inconvenient.</p>

<p align="center">
  <a href="docs/PRIVACY.md"><img alt="No network access" src="https://img.shields.io/badge/network-none-2EA043?style=for-the-badge&labelColor=1F4D2B" /></a>
  <a href="app/src/main/AndroidManifest.xml"><img alt="1 permission" src="https://img.shields.io/badge/permissions-1-2EA043?style=for-the-badge&labelColor=1F4D2B" /></a>
  <a href="docs/PRIVACY.md#reproducible-builds"><img alt="Reproducible builds" src="https://img.shields.io/badge/builds-reproducible-2EA043?style=for-the-badge&labelColor=1F4D2B" /></a>
</p>

<p align="center"><a href="#download"><b>Download</b></a> · <a href="docs/SETUP.md"><b>Setup guide</b></a></p>

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/before-after-dark.webp" />
  <img src="docs/images/before-after.webp" width="520" alt="Before: the app drawer with Brave, Instagram, Vanadium and YouTube. After locking: the same drawer without them." />
</picture></p>

## Screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/steps-dark.webp" />
  <img src="docs/images/steps.webp" alt="1. Pick what to block: Beeswax's app list with Brave, Instagram, Vanadium and YouTube under Blocked. 2. Save your lock code: the new code, shown once. 3. Lock it: Beeswax asks for the lock code. 4. Later, you install a game: Aurora Store downloading Subway Surfers. 5. It's blocked until you enter your code: Subway Surfers is already under Blocked." />
</picture>

## Features

- **Block any app**<br />Pick any app, like Instagram or YouTube, and it disappears from your phone.
- **Block browsers**<br />Block any browser, even the built-in one that can't be uninstalled.
- **Block new apps**<br />Every app you install after locking is blocked to prevent bypassing.
- **No easy bypass**<br />Access requires the lock code, a factory reset, or a recovery wait you enabled beforehand.

[More features](docs/FEATURES.md)

## Privacy and security

Beeswax collects and shares no personal data.

[Privacy and security](docs/PRIVACY.md)

## Setup

You'll need ADB on a computer or on the phone itself, and no accounts or users on the phone while you set the device owner.

1. Install Beeswax and make it device owner with one ADB command.
2. Lock Beeswax and keep the lock code somewhere you can't easily reach.
3. Use the code whenever you want to change which apps are blocked.

[Full Setup guide](docs/SETUP.md)

## FAQ

<details>
<summary>Does Beeswax work on my phone?</summary>

Beeswax supports Android 13 and newer and uses standard Android APIs.

</details>

<details>
<summary>Do I need a computer or a factory reset?</summary>

You need ADB during setup. You can use a computer with wireless debugging, USB debugging, or on your phone directly with Termux. Android only lets Beeswax manage a phone with no accounts, no other user profiles and no Private Spaces, so you remove those first.

</details>

<details>
<summary>What if I forget my lock code?</summary>

To prevent losing access while preserving a strong lock, Beeswax offers a Lost code recovery feature that you can configure to reset your lock code after requesting to reset and waiting the configured amount of time.

Without your lock code, you can't access new apps you install and can't access apps you've blocked. You can still export all your data and access the apps you already have.

</details>

<details>
<summary>What doesn't work with Beeswax?</summary>

- You can't use Private Spaces.
- Links that would open in a browser don't open while Beeswax is locked, unless you've allowed a browser.
- Apps with a built-in browser, like a help link or an in-app browser, may still open websites. Choose the apps you keep with that in mind.

</details>

<details>
<summary>How do I remove Beeswax?</summary>

Enter your lock code, tap Unlock, then tap Deactivate and confirm.

</details>

<details>
<summary>What if I have an iPhone or iPad?</summary>

You should use Apple Configurator ([guide1](https://reddit.com/r/nosurf/comments/1731ozp/how_to_turn_your_your_iphone_into_dumb_phone/) / [guide2](https://stopa.io/post/297)) to manage your devices, remove the browser and prevent new app installs. A macOS device and a factory reset of your iPhone/iPad are required for the initial setup.

</details>

[Full FAQ](docs/FAQ.md)

## Download

<div align="center">
  <a href="https://github.com/flourish-today/Beeswax/releases/latest"><img src="docs/images/badge_github.png" alt="Get it on GitHub" height="80" /></a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/flourish-today/beeswax/releases"><img src="docs/images/badge_obtainium.png" alt="Get it on Obtainium" height="80" /></a>
</div>

Verify your download with an [app verifier](https://github.com/soupslurpr/AppVerifier):

```
org.getflourish.beeswax
F5:37:A3:91:23:40:95:AC:42:53:85:D4:9E:B0:AA:43:C8:ED:84:4D:FC:84:15:F2:1C:C4:BF:63:52:86:34:54
```

## Learn more

- [Website](https://beeswax.getflourish.org)
- [Setup guide](docs/SETUP.md)
- [FAQ](docs/FAQ.md)
- [Privacy and security](docs/PRIVACY.md)
- [Human Blog](https://beeswax.getflourish.org/blog/)

## Contact

- [flourish.today@protonmail.com](mailto:flourish.today@protonmail.com)
- [SimpleX](https://smp17.simplex.im/a#OYNzLgLMY-vsrI69LroxLrhc4xkyLGpT2Q5ygNvoaAc)
- [GitHub](https://github.com/flourish-today)

## Support

[Donate with Monero](https://beeswax.getflourish.org/monero/)

```
82omZG3aUU7gqJhR6dZGSReYvKD7kHFuxj5MGKMAGiJdcSYLnMb9Nky9UBxeuadSSzCNYpwfUueQBdQPEaTXmLH4Tkmbv39
```

## Public domain

Beeswax is dedicated to the public domain under the [CC0 1.0](LICENSE).
