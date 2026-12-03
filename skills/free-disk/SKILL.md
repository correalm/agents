---
name: free-disk
description: Reclaim disk space from dev caches (Gradle, Xcode, Android SDK, simulators, npm, Docker). Use when a build fails with "No space left on device", when the user asks to free disk space, clean caches, or clean up dev dependencies.
---

# Free Disk

Report first, delete after approval. Every item below regenerates — but the user
decides which ones go.

## 1. Measure

```bash
df -h /System/Volumes/Data | tail -1
du -sh ~/.gradle/caches ~/Library/Caches ~/Library/Developer/Xcode/DerivedData \
  ~/Library/Developer/CoreSimulator ~/Library/Android/sdk ~/.npm \
  ~/Library/Containers/com.docker.docker 2>/dev/null | sort -rh
```

Then break down whatever is large: `du -sh <dir>/* | sort -rh | head`.

## 2. Delete without asking

Pure build output and browser/package caches. Nothing here is a decision:

```bash
rm -rf ~/Library/Developer/Xcode/DerivedData/*
rm -rf ~/Library/Caches/Google/* ~/Library/Caches/Homebrew/*
rm -rf <project>/android/app/build <project>/android/build
npm cache clean --force
```

If Gradle daemons held stale locks during the failed build, stop them:
`cd <project>/android && ./gradlew --stop`.

## 3. Report, then delete on approval

These depend on how the user works. Measure them, present sizes, and ask before
deleting.

**Android NDK / build-tools** — keep only what the project builds with. Resolve
the required versions before deleting anything:

```bash
ls ~/Library/Android/sdk/ndk ~/Library/Android/sdk/build-tools
grep -n "ndkVersion\|buildToolsVersion" <project>/android/build.gradle
# Expo projects inherit defaults from the plugin, not from build.gradle:
grep -rn "ndkVersion\|buildToolsVersion" \
  <project>/node_modules/expo-modules-autolinking/android/expo-gradle-plugin/expo-autolinking-plugin/src/main/kotlin/expo/modules/plugin/ExpoRootProjectPlugin.kt
```

**iOS simulators** — `~/Library/Developer/CoreSimulator/Devices`. Check whether
extra runtimes exist (`du -sh /Library/Developer/CoreSimulator/Images`) so the
reported number is right.

- Safe default: `xcrun simctl delete unavailable` (orphaned runtimes only).
- User does not use the simulator: `xcrun simctl delete all`.

**Android emulator** — `~/Library/Android/sdk/system-images`,
`~/Library/Android/sdk/emulator`, `~/.android/avd`. Only if the user runs on a
physical device. Check for AVDs first: `ls ~/.android/avd`.

**Docker** — `docker system prune -a` needs a running daemon; `docker info`
hangs for a couple of minutes when it is down, so test it in the background or
with a timeout. Never pass `--volumes` unless the user asks — it destroys
container data.

## Rules

- Never delete a source tree, `node_modules`, or `~/.gradle/caches/modules-2`
  (re-downloading dependencies costs more than the space it frees).
- Never delete an Android system image an existing AVD uses.
- Report free space before and after.
