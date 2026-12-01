# Package catalog

Tiers:
- **safe**: bloat or telemetry; most users notice nothing when it is off.
- **optional**: a real feature. Offer it only after saying what goes away.
- **keep**: never offer. Disabling these can break calls, the lock screen, updates or boot.

Anything not listed is treated as **keep** unless it is clearly a carrier/OEM ad app, and then only presented as optional with an explanation.

Verified on a Galaxy Tab S6 Lite (SM-P615, Android 13, One UI 5.1). Other entries are well-known packages; confirm they are installed before offering.

## Samsung (One UI)

| package | tier | what it is / what you lose |
|---|---|---|
| com.samsung.android.app.spage | safe | Samsung Free / Samsung News panel (left of the home screen). Uses ~190 MB of RAM |
| com.samsung.android.app.tips | safe | Tips app |
| com.samsung.android.livestickers | safe | Live stickers |
| com.samsung.android.stickercenter | safe | Sticker center |
| com.samsung.android.ardrawing | safe | AR Doodle |
| com.samsung.android.arzone | safe | AR Zone |
| com.samsung.android.aremoji | safe | AR Emoji |
| com.samsung.android.rubin.app | safe | Customization Service (usage profiling) |
| com.samsung.android.da.daagent | safe | Dual Messenger agent |
| com.samsung.android.kidsinstaller | safe | Samsung Kids installer |
| com.samsung.android.mapsagent | safe | Samsung maps agent |
| com.samsung.android.beaconmanager | safe | Beacon manager |
| com.samsung.android.dqagent | safe | Device quality telemetry |
| com.sec.android.diagmonagent | safe | Diagnostics telemetry |
| com.samsung.android.knox.analytics.uploader | safe | Knox analytics upload |
| com.samsung.storyservice | safe | Gallery "Stories" generation |
| com.samsung.android.widget.pictureframe | safe | Picture frame widget |
| com.samsung.gpuwatchapp | safe | GPUWatch (developer overlay) |
| com.sec.android.easyMover | safe | Smart Switch (phone-to-phone transfer). Re-enable when migrating |
| com.sec.android.easyMover.Agent | safe | Smart Switch agent |
| com.samsung.android.smartswitchassistant | safe | Smart Switch assistant |
| com.samsung.android.app.watchmanagerstub | safe | Galaxy Wearable stub (only if no Galaxy watch/buds) |
| com.samsung.android.svoiceime | safe | Samsung voice input |
| com.samsung.android.service.peoplestripe | safe | People edge |
| com.samsung.android.game.gamehome | safe | Game Launcher |
| com.samsung.android.game.gametools | safe | Game Booster overlay |
| com.samsung.android.privateshare | safe | Private Share |
| com.sec.android.app.billing | safe | Samsung billing |
| com.samsung.android.bixby.service | optional | Bixby |
| com.samsung.android.bixby.wakeup | optional | "Hi Bixby" wake word |
| com.samsung.android.bixby.agent | optional | Bixby voice |
| com.samsung.android.app.settings.bixby | optional | Bixby settings |
| com.samsung.android.visionintelligence | optional | Bixby Vision |
| com.samsung.android.bixbyvision.framework | optional | Bixby Vision framework; the Camera also uses it for scene and text recognition. Offer only if the user does not use those |
| com.samsung.android.sm.devicesecurity | optional | Device protection (McAfee scanner, ~180 MB of RAM). Uninstall-for-user is fine |
| com.samsung.android.forest | optional | Digital Wellbeing / screen time |
| com.samsung.android.smartsuggestions | optional | Smart suggestions |
| com.samsung.android.app.cocktailbarservice | optional | Edge panels |
| com.samsung.android.app.appsedge | optional | Apps edge |
| com.samsung.android.app.taskedge | optional | Tasks edge |
| com.samsung.android.app.clipboardedge | optional | Clipboard edge |
| com.sec.android.app.vepreload | optional | Samsung video editor |
| com.sec.android.app.ve.vebgm | optional | Video editor music |
| com.samsung.app.newtrim | optional | Video trimmer (Gallery "edit video") |
| com.samsung.android.app.galaxyfinder | optional | Finder (search in apps menu) |
| com.samsung.android.mdx | optional | Link to Windows / Phone Link |
| com.samsung.android.mdx.kit | optional | Link to Windows kit |
| com.samsung.android.mdx.quickboard | optional | Media and devices panel (quick settings) |
| com.samsung.android.smartmirroring | optional | Smart View (screen casting) |
| com.samsung.android.app.sharelive | optional | Quick Share |
| com.samsung.android.app.routines | optional | Modes and Routines |
| com.samsung.android.dynamiclock | optional | **Dynamic lock screen wallpapers.** Off = the lock-screen wallpaper set disappears. Ask explicitly |
| com.sec.android.app.samsungapps | optional | Galaxy Store (needed to update Samsung apps) |
| com.samsung.android.scloud | optional | Samsung Cloud backup |
| com.samsung.android.sdk.handwriting | keep | S Pen handwriting |
| com.samsung.android.service.aircommand | keep | S Pen Air command |
| com.samsung.android.honeyboard | keep | Samsung Keyboard |
| com.sec.android.app.launcher | keep | Home screen |
| com.samsung.android.kgclient | keep | Knox Guard; disabling can lock the device |
| com.samsung.android.knox.containercore | keep | Knox core (Secure Folder, work profile) |
| com.samsung.android.lool | keep | Device care / battery |
| com.samsung.android.app.dressroom | keep | Wallpaper and style |
| com.samsung.android.wallpaper.res | keep | Wallpaper resources |
| com.sec.android.app.SecSetupWizard | keep | Setup wizard |
| com.sec.imsservice | keep | IMS (VoLTE/calls) |
| com.sec.epdg | keep | Wi-Fi calling |
| com.samsung.android.mtp | keep | USB file transfer (needed for ADB over USB in practice) |
| com.samsung.android.providers.media | keep | Media storage |
| com.sec.android.app.desktoplauncher | keep | DeX launcher (system UI depends on it on some builds) |
| com.sec.android.dexsystemui | keep | DeX system UI |
| com.samsung.cmh | keep | Gallery media hub |
| com.samsung.android.game.gos | keep | Game Optimizing Service; disabling it breaks performance profiles on some builds |

## Google

| package | tier | what it is / what you lose |
|---|---|---|
| com.google.android.apps.tachyon | safe | Google Meet (ex-Duo) |
| com.google.android.projection.gearhead | safe | Android Auto (only if the user does not use it in a car) |
| com.google.ar.core | safe | ARCore |
| com.google.android.feedback | safe | Feedback sender |
| com.google.android.printservice.recommendation | safe | Print service recommendations |
| com.android.hotwordenrollment.okgoogle | safe | "Ok Google" enrollment |
| com.android.hotwordenrollment.xgoogle | safe | "Ok Google" enrollment |
| com.google.android.apps.turbo | optional | Device Health Services (adaptive battery estimates) |
| com.google.android.youtube | optional | YouTube |
| com.google.android.apps.youtube.music | optional | YouTube Music |
| com.google.android.videos | optional | Google TV |
| com.google.android.apps.photos | optional | Google Photos |
| com.google.android.apps.maps | optional | Maps |
| com.google.android.googlequicksearchbox | optional | Google app / Assistant / Discover feed |
| com.google.android.apps.subscriptions.red | safe | Google One promo |
| com.google.android.gms | keep | Play services |
| com.google.android.gsf | keep | Google services framework |
| com.android.vending | keep | Play Store |
| com.google.android.webview | keep | WebView |
| com.google.android.permissioncontroller | keep | Permissions |
| com.google.android.packageinstaller | keep | Package installer |
| com.google.android.setupwizard | keep | Setup wizard |
| com.google.android.ext.services | keep | Core services |
| com.google.android.networkstack | keep | Networking |
| com.google.android.providers.media.module | keep | Media storage |

## Xiaomi / Redmi / POCO (MIUI, HyperOS)

| package | tier | what it is / what you lose |
|---|---|---|
| com.miui.analytics | safe | Analytics |
| com.miui.msa.global | safe | System ads (MSA) |
| com.xiaomi.glgm | safe | Games center |
| com.miui.bugreport | safe | Bug report |
| com.miui.hybrid | safe | Quick apps |
| com.xiaomi.mipicks | safe | GetApps store ads |
| com.mi.globalbrowser | optional | Mi Browser |
| com.miui.videoplayer | optional | Mi Video |
| com.miui.player | optional | Mi Music |
| com.miui.weather2 | optional | Weather |
| com.xiaomi.midrop | optional | ShareMe |
| com.miui.cleanmaster | optional | Cleaner |
| com.miui.securitycenter | keep | Security / permissions / battery |
| com.miui.home | keep | Home screen |
| com.android.thememanager | keep | Themes and wallpapers |

## Motorola

| package | tier | what it is / what you lose |
|---|---|---|
| com.motorola.help | safe | Help app |
| com.motorola.demo | safe | Store demo |
| com.motorola.genie | safe | Help & feedback |
| com.motorola.moto | optional | Moto app (gestures, Peek display) |
| com.motorola.launcher3 | keep | Home screen |

## Third-party preloads

| package | tier | what it is / what you lose |
|---|---|---|
| com.facebook.appmanager | safe | Facebook app manager (preload) |
| com.facebook.services | safe | Facebook services (preload) |
| com.facebook.system | safe | Facebook installer (preload) |
| com.netflix.partner.activation | safe | Netflix preload activation |
| com.hiya.star | safe | Hiya caller ID |
| com.microsoft.appmanager | optional | Link to Windows (Microsoft side) |
| com.linkedin.android | optional | LinkedIn preload |
| com.netflix.mediaclient | optional | Netflix preload |
| com.spotify.music | optional | Spotify preload |

## Carriers (Brazil and others)

Packages from carriers (e.g. names containing `claro`, `tim`, `vivo`, `oi`, `tmobile`, `verizon`, `att`) that are ad/store apps are **optional**. Keep anything named `carrierconfig`, `ims`, `epdg`, `wfc` or `cellbroadcast`: those handle calls, Wi-Fi calling and emergency alerts.

## Never touch (any vendor)

`android`, `com.android.systemui`, `com.android.settings`, `com.android.phone`, `com.android.providers.*`, `com.android.shell`, `com.android.bluetooth`, `com.android.nfc`, `com.android.networkstack*`, `com.android.permissioncontroller`, `com.android.packageinstaller`, `com.android.inputmethod.*`, `*.cellbroadcast*` (emergency alerts), the active launcher and keyboard.
