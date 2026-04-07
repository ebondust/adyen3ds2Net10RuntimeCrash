# Adyen 3DS2 Binding Runtime Crash Summary

## Scope

This document summarizes the investigation into the Android startup crash seen after the Adyen 3DS2 binding library was made to compile successfully.

Environment during investigation:

- App project: `C:\Users\Sebastian\source\repos\Adyen\adyenTest`
- Binding project: `C:\Users\Sebastian\source\repos\Adyen\adyen3ds2`
- Device tested: Android Emulator `pixel_7_-_api_34`
- Date of investigation: April 1, 2026

## Current Status

- The binding library compiles.
- The MAUI Android app compiles.
- The app crashes on startup, on the splash screen, before app code runs.
- The same crash still occurs in `Release`.
- The upstream Adyen native example app works on the same emulator.

## What Was Fixed First

### 1. Binding project compile failures

The original binding build failures were caused by the binding project recursively including all `*.aar` and `*.jar` files from the whole project tree, which pulled stale extracted artifacts back from `obj` and `bin`.

Fix applied in:

- `C:\Users\Sebastian\source\repos\Adyen\adyen3ds2\adyen3ds2.csproj`

Change:

- narrowed:
  - `**\*.aar`
  - `**\*.jar`
- to:
  - `jars\**\*.aar`
  - `jars\**\*.jar`

This stopped broken `lp/...jar` and `.flata` references from being reintroduced into the build.

### 2. Binding metadata cleanup

Binding generation also produced invalid or unstable projections from internal/obfuscated Java APIs.

Fixes were applied in:

- `C:\Users\Sebastian\source\repos\Adyen\adyen3ds2\Transforms\Metadata.xml`

The metadata changes removed or adjusted problematic generated surface, including:

- obfuscated/internal packages from generated binding API
- invalid `Parcelable.Creator<T>` interface projections
- internal helper types producing invalid C# signatures
- several internal interface implementations on `Adyen3DS2Component`

### 3. Android minimum SDK

The MAUI app min SDK was increased to satisfy resolved AndroidX requirements.

Updated file:

- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\adyenTest.csproj`

Change:

- `SupportedOSPlatformVersion` from `21.0` to `24.0`

## Build Verification Completed

The following builds succeeded:

```powershell
dotnet build ..\adyen3ds2\adyen3ds2.csproj -v minimal
dotnet build .\adyenTest.csproj -f net10.0-android -v minimal
dotnet build .\adyenTest.csproj -f net10.0-android -c Release -v minimal
```

## The Actual Runtime Crash

The launcher log messages initially shown were unrelated noise from the emulator launcher.

The real crash from the app process is:

```text
java.lang.ClassNotFoundException: Didn't find class "atd.az.ChallengeResultErrorA17678"
JNI DETECTED ERROR IN APPLICATION: JNI RegisterNatives called with pending exception
```

Critical context from logcat:

- process: `com.companyname.adyentest`
- crash point: `mono.MonoRuntimeProvider.attachInfo`
- native library involved: `libd124.so`

This means the process aborts during Mono/.NET Android runtime initialization, before MAUI finishes bootstrapping and before app UI logic runs.

## What Was Investigated

### 1. MAUI host startup code

Checked:

- `MauiProgram.cs`
- `App.xaml.cs`
- `Platforms/Android/MainActivity.cs`
- `Platforms/Android/MainApplication.cs`

Result:

- startup code is effectively default MAUI template code
- no app-level startup logic was responsible for the crash

### 2. Final merged Android manifest

Checked:

- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\obj\Debug\net10.0-android\android\manifest\AndroidManifest.xml`

Result:

- Adyen 3DS2 activity is present:
  - `com.adyen.threeds2.internal.ui.activity.ChallengeActivity`
- the binding payload is definitely being merged into the app

### 3. Raw AAR inspection

Checked vendor artifacts in:

- `C:\Users\Sebastian\source\repos\Adyen\adyen3ds2\jars`

Important artifacts:

- `3ds2-5.17.0.aar`
- `adyen-3ds2-2.2.26.aar`
- `checkout-core-5.17.0.aar`
- `components-core-5.17.0.aar`
- `ui-core-5.17.0.aar`

Confirmed:

- `adyen-3ds2-2.2.26.aar` contains native libraries:
  - `jni/arm64-v8a/libd124.so`
  - `jni/armeabi-v7a/libd124.so`
  - `jni/x86/libd124.so`
  - `jni/x86_64/libd124.so`
- the app packaging step includes these native libs

### 4. App library-project payload

The Adyen 3DS2 AAR ended up in the MAUI app build under:

- `obj\Debug\net10.0-android\lp\171\jl\...`

Confirmed there:

- `classes.jar`
- `proguard.txt`
- `dexguard.txt`
- `jni/.../libd124.so`
- `ChallengeActivity`

### 5. ProGuard/keep rules

The Adyen 3DS2 AAR ships keep rules for:

- `com.adyen.threeds2.**`
- `atd.**`

So this did not look like a simple "R8 stripped a needed class" problem.

### 6. Final APK content comparison

A local working Adyen example APK was found here:

- `C:\Users\Sebastian\Downloads\adyen-android-5.17.0\adyen-android-5.17.0\example-app\build\outputs\apk\debug\example-app-debug.apk`

That example app works on the same emulator.

Comparison findings:

- the MAUI APK includes Adyen classes and native payload
- the example APK also includes Adyen classes and native payload
- both builds expose the same general `atd.*` obfuscated class family and `com.adyen.threeds2.*` classes

This ruled out the earlier suspicion that the problem was simply "missing Maven dependencies" or "wrong AAR set".

## What Has Been Ruled Out

The investigation ruled out these explanations:

- not a MAUI page or splash screen bug
- not caused by `MainPage`, `App`, or `MauiProgram`
- not caused by missing manifest merge for Adyen activity
- not caused by the original binding compile errors
- not caused by manually downloading the wrong dependency list from Maven, after the same AAR set was validated against the working example app
- not fixed by building the app in `Release`

## Most Likely Root Cause

The remaining working diagnosis is:

> The Adyen 3DS2 native library does not behave correctly when packaged and initialized through the current .NET Android / MAUI binding path, even though the same underlying Android SDK works in a native Gradle app.

More specifically:

- the crash happens during `mono.MonoRuntimeProvider.attachInfo`
- the app dies before app code runs
- the same vendor payload works in the native example app

So this now looks like a runtime compatibility issue between:

- .NET Android / Mono startup
- the bound Adyen 3DS2 native library initialization path

and not a normal dependency-resolution issue.

## Important Conclusion

At this point, continuing to swap AARs or JARs is unlikely to solve the problem.

The problem is no longer "missing package X".

The problem is that the Adyen 3DS2 native library appears to be incompatible with the current direct Xamarin/.NET Android binding consumption path in this app.

## Proposed Next Steps

### Option 1. Create a minimal non-MAUI `.NET Android` repro

Build a tiny `net10.0-android` app, without MAUI, referencing the same binding.

Goal:

- confirm whether the crash is caused by `.NET Android + Adyen 3DS2` in general
- or specifically by `MAUI + .NET Android + Adyen 3DS2`

If that repro also crashes in `MonoRuntimeProvider`, the issue is effectively isolated to the runtime/binding model.

### Option 2. Stop direct binding of Adyen 3DS2 and move to a native Android bridge

This is the most practical fallback if the minimal repro confirms the issue.

Approach:

- keep the Adyen 3DS2 integration in a native Android module or native Android app layer
- expose only a small Android-specific bridge to .NET
- call that bridge from the MAUI app instead of binding the whole SDK directly

This avoids relying on direct bound startup behavior for the Adyen native library.

### Option 3. Escalate with a reproducible case

If a minimal repro is created, it can be used to:

- open an issue with Microsoft/.NET Android
- or ask Adyen whether their native 3DS2 startup is known to be unsupported in Xamarin/.NET Android binding scenarios

That repro would be much more useful than the current full MAUI app when escalating.

## Recommendation

Recommended path:

1. Build a minimal non-MAUI `net10.0-android` repro using the same binding.
2. If it reproduces the same startup abort, stop spending time on dependency changes.
3. Move to a native Android bridge approach for Adyen 3DS2 instead of a full direct binding consumption model.

## Files Most Relevant To This Investigation

App project:

- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\adyenTest.csproj`
- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\MauiProgram.cs`
- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\App.xaml.cs`
- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\Platforms\Android\MainActivity.cs`
- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\Platforms\Android\MainApplication.cs`
- `C:\Users\Sebastian\source\repos\Adyen\adyenTest\obj\Debug\net10.0-android\android\manifest\AndroidManifest.xml`

Binding project:

- `C:\Users\Sebastian\source\repos\Adyen\adyen3ds2\adyen3ds2.csproj`
- `C:\Users\Sebastian\source\repos\Adyen\adyen3ds2\Transforms\Metadata.xml`

## Final Note

The current state should be treated as:

- compile problem solved
- runtime compatibility problem still unresolved

The next useful work is diagnostic isolation or architecture change, not more dependency swapping.
