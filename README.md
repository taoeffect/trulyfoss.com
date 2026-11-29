Apple has decided to become the villian in its own 1984 commercial.

The one Steve Jobs smashed with a sledge hammer in his 1984 commercial:

<p align="center">
  <a href="https://www.youtube.com/watch?v=VtvjbmoDx-I"><img src="assets/bigbrother.jpg" alt="Apple's 1984 commercial on YouTube" width="640"></a>
  <br>
  <a href="https://www.youtube.com/watch?v=VtvjbmoDx-I">Watch on YouTube</a>
</p>

It is impossible today for developers to write software for macOS without both paying protection money for permission and handing over their personal private information to Apple for KYC purposes.

Apple now decides who is allowed to write software for their computers. And it doesn't matter the reason, if you simply said something that [ruffled](https://techcrunch.com/2010/12/20/apple-removes-wikileaks-app-from-app-store/) management's feathers, [poof](https://techcrunch.com/2018/09/08/alex-jones-infowars-gets-banned-from-apples-app-store/)
[you're](https://www.theverge.com/2019/10/9/20907228/apple-quartz-app-store-china-removal-hong-kong-protests-censorship) [gone](https://www.macrumors.com/2021/01/09/apple-suspends-parler-from-app-store/).

Developers are slowly moving to alternative operating systems. But some of us have not completely abandoned the OS - yet.

This is a list of apps whose developers are straddling a middle-ground by chosing to not pay Apple's yearly tribute for the privilege of increasing the value of their increasingly locked-down ecosystem.

The hurdles that Apple has imposed on us, we are now forced to pass on to our users.

Instead of our apps opening with a simple double-click, users will now have to brave scary dialogs that warn them that our software is a second-class citizen and could be malware.

That's in spite of Apple's documented history of approving and distributing malware through their app stores:

- 2012: [Find and Call](https://arstechnica.com/gadgets/2012/07/find-and-call-app-becomes-first-trojan-to-appear-on-ios-app-store/) - The first trojan in the App Store. It uploaded the user's address book and sent spam texts to every contact in the user's name
- 2015: [XcodeGhost](https://arstechnica.com/information-technology/2015/09/apple-scrambles-after-40-malicious-xcodeghost-apps-haunt-app-store/) - Apple approved dozens of apps built with a counterfeit Xcode that turned them into trojans
- 2015: [Youmi](https://arstechnica.com/information-technology/2015/10/researchers-find-256-ios-apps-that-collect-users-personal-info/) - 256 apps with about 1 million downloads used banned private APIs to collect Apple ID emails, serial numbers and lists of installed apps, and sent them to a server in China
- 2015: [InstaAgent](https://www.theguardian.com/technology/2015/nov/11/top-ranking-free-app-stole-instagram-passwords) - A top free app in several countries sent Instagram usernames and passwords to its developer's server and posted to accounts without permission
- 2016: [AceDeceiver](https://unit42.paloaltonetworks.com/acedeceiver-first-ios-trojan-exploiting-apple-drm-design-flaws-to-infect-any-ios-device/) - Three "wallpaper" apps passed App Review at least seven times. A Windows tool then used them to install malware on iPhones that were not jailbroken and to steal Apple IDs
- 2018: [Adware Doctor](https://www.wired.com/story/adware-doctor-mac-app-store-spyware/) - The #4 paid app in the Mac App Store secretly sent users' browser history to a server in China. Apple removed it only after the press reported it, weeks after researchers warned Apple
- 2020: [SourMint](https://snyk.io/blog/sourmint-malicious-code-ad-fraud-and-data-leak-in-ios/) - Snyk found that an ad SDK in more than 1,200 App Store apps spied on users' link clicks, stole ad revenue and hid a remote-code-execution backdoor
- 2021: [Fake Trezor](https://www.macrumors.com/2021/03/30/bitcoin-scam-app-costs-iphone-user-life-savings/) - Approved as a password tool, it became a fake crypto wallet after review. One man lost 17.1 bitcoin, then worth about $600,000
- 2022: [Facebook login stealers](https://about.fb.com/news/2022/10/protecting-people-from-malicious-account-compromise-apps/) - Meta found more than 400 apps, dozens of them in Apple's App Store, that posed as photo editors, VPNs and business tools to steal Facebook logins
- 2024: [Fake Rabby Wallet](https://cointelegraph.com/magazine/rabby-scammer-konpyl-crypto-ceo-mountain-victims) - Apple approved a fake wallet before the real Rabby app. It stayed up for days after users reported thefts, and an investigation traced about $1.6 million in losses
- 2025: [SparkCat](https://www.bleepingcomputer.com/news/mobile/crypto-stealing-apps-found-in-apple-app-store-for-the-first-time/) - The first App Store malware to read users' photos with OCR. It searched screenshots for crypto recovery phrases and uploaded them. Apple removed 11 apps
- 2025: [Fake Sparrow Wallet](https://www.bleepingcomputer.com/news/apple/apple-sued-over-fake-app-store-crypto-wallet-app-stealing-18m-in-bitcoin/) - Drained about $1.8 million in bitcoin. Victims say Apple put it in curated crypto collections, after the real developer had reported fakes for more than a year
- 2026: [Fake Ledger Live](https://www.bleepingcomputer.com/news/security/fake-ledger-live-app-on-apples-app-store-stole-95m-in-crypto/) - A fake Mac App Store app stole about $9.5 million from 50 people in a few days
- 2026: [FakeWallet](https://www.securityweek.com/dozens-of-malicious-crypto-apps-land-in-apple-app-store/) - 26 apps copied Coinbase, MetaMask, Ledger, Trust Wallet and others, then pushed trojanized wallets that stole recovery phrases and private keys
- 2026: [FomoPeek](https://cointelegraph.com/news/fomopeek-ios-app-580k-crypto-theft) - Signed App Store updates to a crypto app hid iOS kernel exploits. They escaped the sandbox to read the Keychain and data from wallet apps and Apple Notes. Linked to about $580,000 in stolen crypto
- [And so many more...](https://github.com/taoeffect/trulyfoss.com/tree/master/appstore-malware)

## Truly Free Open Source Apps

This website keeps a list of all Truly Free Open Source Apps that refuse to take part in Apple's attempt to place all of computing under their lock and key.

<p align="center">
  <img src="assets/tfoss.svg" alt="Truly Free Open Source (TFOSS) badge" width="150">
</p>

If yours is missing, [please send a PR]() to add your name to the end of the list. First-come first-serve, auditing is expensive so not all accepted (and if Apple can't do it don't expect volunteers to be perfect. Do your own due diligence, whether for apps on the app store or here. I can only vouch for Dez because it's mine):

1. [Dez](https://github.com/taoeffect/dez/) - The best way to use AI. A plain text editor that doubles as a fully-featured AI multimedia studio.
2. [NearDrop](https://github.com/grishka/NearDrop) - Receive files from Android phones with Google's Quick Share, right from the Mac menu bar.
3. [AeroSpace](https://github.com/nikitabobko/AeroSpace) - An i3-like tiling window manager that arranges your windows for you, driven from the keyboard.
4. [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) - Uses AI to split any song into vocals, drums, bass and other stems.
5. [Boring Notch](https://github.com/TheBoredTeam/boring.notch) - Turns the MacBook notch into a Dynamic Island-style hub for music, calendar and files.
6. [Kaset](https://github.com/sozercan/kaset) - A fast, native YouTube Music player for the Mac.
7. [CompressO](https://github.com/codeforreal1/compressO) - Shrink large videos, images and audio files to a fraction of their size in a few clicks.
8. [AppPorts](https://github.com/wzh4869/AppPorts) - Move large apps and their data to an external or network drive to free up space on your Mac.
9. [Keyviz](https://github.com/mulaRahul/keyviz) - Shows your keystrokes and mouse clicks on screen for tutorials and screen recordings.
10. [Flameshot](https://github.com/flameshot-org/flameshot) - Take screenshots and mark them up with arrows, text, blur and highlights before you share them.
11. [batt](https://github.com/charlie0129/batt) - Set a maximum charge level on Apple Silicon MacBooks to make the battery last longer.
12. [OpenEmu](https://github.com/OpenEmu/OpenEmu) - A beautiful, easy home for classic console games from dozens of systems.
13. [Stretchly](https://github.com/hovancik/stretchly) - Reminds you to take short breaks from the screen.
14. [MarkText](https://github.com/marktext/marktext) - A clean Markdown editor that shows your formatting as you type.
15. [RPCS3](https://github.com/RPCS3/rpcs3) - Play PlayStation 3 games on your Mac.
16. [ExifCleaner](https://github.com/szTheory/exifcleaner) - Drag and drop photos and files to remove hidden metadata such as GPS location.
17. [YTDownloader](https://github.com/aandrew-me/ytDownloader) - Download video and audio from YouTube and hundreds of other sites.
18. [Glance](https://github.com/chamburr/glance) - One Quick Look plugin that previews source code, Markdown, archives and Jupyter notebooks in Finder.
19. [X Minecraft Launcher](https://github.com/Voxelum/x-minecraft-launcher) - A Minecraft launcher that installs and manages mods, modpacks and game versions.
20. [Scrcpy GUI](https://github.com/SimonAKing/scrcpy-gui) - Mirror and control your Android phone from your Mac, over USB or Wi-Fi.
21. [Picocrypt NG](https://github.com/Picocrypt-NG/Picocrypt-NG) - A small, simple and very secure tool to encrypt files and folders.

## TFOSS Badges

"Truly Free Software" or "TFOSS" is software that is "truly free" in the sense of "freedom" and "free will".

It is software published as OSS in an ecosystem that respects the developer's freedom. Requiring developers to (1) pay a fee to publish software and (2) submit themselves to privacy-invading KYC creates a non-free locked-down computing platform that is entirely subject to the will and whims of the platform owners - not that of the developers. Such software cannot be considered TFOSS.

Projects that meet this definition can show one of these badges in their README, on their website, or anywhere else they promote their software:

<p align="center">
  <a href="assets/tfoss.svg"><img src="assets/tfoss.svg" alt="TFOSS badge (SVG)" width="120"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="assets/tfoss.png"><img src="assets/tfoss.png" alt="TFOSS badge (PNG)" width="120"></a>
</p>

<p align="center">
  <a href="assets/tfoss.svg">SVG</a> · <a href="assets/tfoss.png">PNG (1024 × 1024)</a>
</p>

For a GitHub README, use one of these smaller badges:

<p align="center">
  <a href="assets/tfoss-badge.svg"><img src="assets/tfoss-badge.svg" alt="TFOSS: truly free open source"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="assets/tfoss-badge-flat.svg"><img src="assets/tfoss-badge-flat.svg" alt="TFOSS: truly free open source"></a>
</p>

`tfoss-badge.svg`:

```markdown
[![TFOSS: truly free open source](https://raw.githubusercontent.com/taoeffect/trulyfoss.com/master/assets/tfoss-badge.svg)](https://github.com/taoeffect/trulyfoss.com)
```

`tfoss-badge-flat.svg`:

```markdown
[![TFOSS: truly free open source](https://raw.githubusercontent.com/taoeffect/trulyfoss.com/master/assets/tfoss-badge-flat.svg)](https://github.com/taoeffect/trulyfoss.com)
```
