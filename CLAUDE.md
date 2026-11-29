# DIAL

**DIAL** (Direct Interface for Agents and LLMs) is a fork of the official Telegram app for Android, reshaped around
talking to personal AI assistants and bots. It stays a normal Telegram client: the same accounts, the same API, the
same chats. What changes is what the interface puts first.

The name is written in capitals, is not translated, and never appears next to the word "Telegram" as if it were the
official app.

Forked from [DrKLO/Telegram](https://github.com/DrKLO/Telegram) at `21f7d109` (version 13.2.2, build 7303).
The licence is GPL v2 or later, as upstream: whatever is distributed must have its source published.

**Status: the launcher label is DIAL; nothing else of ours is written yet. A debug build succeeded on Windows; it was not run on a device.**

## Where things are

- `TMessagesProj/`: the library that holds nearly all the code. The Java is in `src/main/java/org/telegram/`:
  `messenger/` (controllers, storage, notifications), `tgnet/` (the API layer), `ui/` (every screen).
- `TMessagesProj/src/main/java/org/telegram/ui/bots/`: bot keyboards, the command menu, Mini App web views. Start
  reading here.
- `TMessagesProj/jni/`: the native code, built with CMake. The heavy dependencies come prebuilt in
  `jni/prebuild/lib/`; the scripts that rebuild them (`jni/prebuild/*.sh`) are bash only.
- `TMessagesProj_App/` and `TMessagesProj_AppStandalone/`: the application modules (Google Play and direct download).
  `TMessagesProj_AppHuawei/` and `TMessagesProj_AppHockeyApp/` are upstream targets this project does not ship.
- `buildSrc/`: Gradle plugins that generate code during the build.

Some upstream files are enormous (`ui/ChatActivity.java` is 2.6 MB). Search them; do not read them whole.

## Branches and remotes

- `origin` is the fork. `upstream` is DrKLO/Telegram, fetch only: its push address is disabled on purpose.
- `master` mirrors upstream and never receives a commit of ours. `main` is the product.
- To take a new upstream release:
  `git fetch upstream`, `git checkout master`, `git merge --ff-only upstream/master`, `git checkout main`,
  `git merge master`.
- The clone is partial (`--filter=blob:none`): the whole history is here, old file contents are fetched when asked
  for. Submodules are shallow. After a fresh clone: `git submodule update --init --recursive --depth=1`.
- `core.autocrlf` is `false` in this repository, so files keep upstream's line endings on Windows too.

## Rules

- **Stay mergeable.** Upstream publishes each release as one commit that touches thousands of files. Put our code in
  new files and our own package, and keep each edit to an upstream file small: a call into our code, not a rewrite
  in place. Do not reformat, rename or reorder upstream code.
- **Nothing secret is committed.** The repository ships upstream's `api_id`, keystore and `google-services.json` so
  that their builds are reproducible. Ours (the API hash, the signing key, the Firebase file, any model or service
  key) stay out of git.
- **English** for code, comments, documents and commit messages.
- Say only what was run. A build or a feature that was not tried on a device is "not confirmed".

## Building

From the upstream README and `Dockerfile`: JDK 17, Gradle 8.13 (the wrapper), Android Gradle Plugin 8.13.2,
Android SDK 36, build-tools 36.0.0, NDK 27.2.12479018, CMake 3.22.1. Open the folder in Android Studio ("open", not
"import"). There is no `gradlew.bat` in the repository.

On the Windows PC (2026-11-29) the debug build ran with Temurin JDK 17, calling the wrapper jar directly:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot"
& "$env:JAVA_HOME\bin\java.exe" -classpath gradle\wrapper\gradle-wrapper.jar org.gradle.wrapper.GradleWrapperMain :TMessagesProj_App:assembleAfatDebug -Pandroid.injected.build.abi=x86_64
```

The first build took 26 minutes and left about 5 GB in `TMessagesProj/.cxx` and the `build` folders. The APK is
`TMessagesProj_App/build/intermediates/apk/afat/debug/app.apk` (69 MB, package `org.telegram.messenger.beta`, label
"DIAL Beta"). It still lists all four ABIs as native code.

## Before anyone else installs a build

The [Telegram API terms](https://core.telegram.org/api/terms) ask every third-party client for:

1. Its own `api_id` and `api_hash` from <https://my.telegram.org> (`messenger/BuildVars.java` holds upstream's).
2. A name without the word "Telegram", and an icon that is not the paper plane. The launcher label (`AppName` and
   `AppNameBeta` in every `res/values*/strings.xml`) already says DIAL; the icons and the other strings that say
   "Telegram" are still upstream's.
3. Its own package name (`APP_PACKAGE` in `gradle.properties`), signing key (`TMessagesProj/config/`) and Firebase
   project (`google-services.json` in each application module).
4. A store description and intro that say the app uses the Telegram API.
5. `SUPPORTS_PASSKEYS` off in `BuildVars.java`: upstream notes it works only with the official application ids.

The same terms bind API use to Telegram's rules on content licensing and AI scraping. Read them before any feature
sends chat content to a model.

## Not confirmed

- That the name is free to use. EPAM publishes an open-source AI platform called
  [AI DIAL](https://github.com/epam/ai-dial), with a chat interface named DIAL Chat, and Google Play lists a
  messenger called Dial-X. No trademark or store search was done.
- That the debug APK installs and runs: it was built, never installed on the emulator or a phone.
- Release builds, and building inside Android Studio rather than from the command line.
- That the push notifications, sign-in by SMS and in-app purchases of upstream work under another package name.
