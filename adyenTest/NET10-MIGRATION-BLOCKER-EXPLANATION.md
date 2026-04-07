# Why Adyen 3DS2 Is Currently Blocking the `.NET 10` Migration

## Overview

We have identified the main issue preventing a safe migration of the Android payment flow to `.NET 10`.

For the MAUI issue repro, the project should stay in the crashing baseline state:

- the active repro pair is `adyenTestNet10` plus `bindings/3ds2Net10`
- `libd124.so` is packaged normally from the Adyen AARs
- the temporary `libd124.so` stripping targets are not part of the repro project state

In short:

- the Adyen 3DS2 integration depends on a native Android library called `libd124.so`
- that library behaves differently when packaged through the current `.NET 10 Android` path
- on `.NET 10`, it causes the application to fail before normal app startup completes
- a temporary workaround can avoid the startup crash, but that workaround is not safe enough for production because it is unstable and likely breaks the actual 3DS2 flow later

This means the upgrade is currently blocked not by ordinary application code, but by the interaction between `.NET 10 Android` and the native part of the Adyen 3DS2 SDK.

## What `libd124.so` Is

`libd124.so` is a native Android shared library shipped by the Adyen 3DS2 SDK.

At a high level:

- Java/Kotlin code is the normal Android application layer
- `.so` files are native compiled libraries used for lower-level functionality
- the Adyen 3DS2 SDK uses both Java/Kotlin code and this native library together

So `libd124.so` is not an optional helper file. It is part of how the Adyen 3DS2 SDK implements its runtime behavior.

## Why This Matters

When the app is packaged for Android, native libraries are included in the APK.

In our case, the important behavior is this:

- when `libd124.so` is present in the `.NET 10` Android package, the app crashes during startup
- when we try to remove it to avoid the crash, the build becomes unstable and the actual 3DS2 functionality is unlikely to work correctly

So the problem is not simply "one bad file in the APK".

The real problem is:

> the application currently cannot both package the Adyen native library safely and keep a stable, working `.NET 10` Android build.

## What Actually Happens on `.NET 10`

The startup failure happens very early in the Android process, before normal MAUI application logic has a chance to run.

The native Adyen library performs JNI registration during startup.

JNI is the mechanism Android uses for communication between Java/Kotlin code and native `.so` libraries.

During that startup registration, the native library tries to connect itself to Java classes that are part of the Adyen SDK's internal implementation.

On `.NET 10`, that startup path fails with a class lookup error, which then aborts the process.

In practical terms:

- the app starts
- Android begins loading the managed and native runtime pieces
- `libd124.so` initializes too early
- its JNI registration fails
- the process terminates before the payment flow can even be exercised

## Why This Blocks Migration

This blocks migration for two reasons.

### 1. Runtime Failure

With the native library packaged normally, the app fails during startup.

That means the Android app is not safe to upgrade, because the payment-enabled build does not launch successfully in the required configuration.

### 2. Workaround Failure

We can avoid the immediate startup crash by stripping `libd124.so` out of the final Android package.

However, that creates two new problems:

- clean builds become unstable because the Android packaging process still expects the file to exist
- even if the app starts, the real Adyen 3DS2 flow is not trustworthy because the SDK expects that native library to be available when a challenge is executed

So the workaround improves startup behavior, but does not produce a production-ready solution.

## Why It Worked on `.NET 9` but Not on `.NET 10`

The important observed fact is:

- the same overall integration path was verified without the startup crash on `.NET 9`
- the failure appears after moving to `.NET 10`

The most likely explanation is that `.NET 10 Android` changed enough in one or more of these areas to expose a compatibility problem that did not surface on `.NET 9`:

- Android binding generation
- Android packaging behavior
- native library handling during startup
- ordering and timing of runtime initialization

What we can say with confidence:

- this is not caused by ordinary business logic in the app
- this is not a normal UI issue
- this is not just a missing NuGet dependency
- the issue appears specifically in the `.NET 10 Android` integration path

What we cannot yet say with full certainty:

- the exact internal framework change between `.NET 9` and `.NET 10` that introduced the behavioral difference

So the correct wording is:

> `.NET 10` exposes a compatibility issue in the current Adyen 3DS2 binding/native integration path that was not observed on `.NET 9`.

## Why This Is Harder Than a Normal SDK Upgrade

This issue is harder than a typical package upgrade because the failing part is:

- inside a vendor SDK
- partly implemented in native code
- obfuscated internally
- triggered during a low-level startup phase

That makes it much harder than problems such as:

- a missing assembly reference
- a renamed API
- a straightforward manifest issue

It also means there is less room for a small application-level fix.

## Why Removing `libd124.so` Is Not a Real Fix

Removing the native library helps prove where the crash comes from, but it does not solve the underlying compatibility problem.

For that reason, the active repro project used for issue submission should not include the stripping workaround. The repro is more useful when it demonstrates the unmodified packaging path and the resulting startup crash directly.

It is best understood as a diagnostic workaround, not a final implementation.

It is not a real fix because:

- the build is not stable on a clean rebuild
- the SDK is designed to use that native library
- the real 3DS2 challenge path is expected to need it later

In other words:

- keeping the file causes startup failure
- removing the file avoids startup failure but undermines correct SDK behavior

That is why the migration is still considered blocked.

## Current Conclusion

The migration to `.NET 10` is currently blocked by a native-library compatibility issue in the Adyen 3DS2 integration.

The current state should be understood as:

- compile-time progress has been made
- the startup crash has been isolated
- the temporary workaround is useful for diagnosis
- the actual production-safe `.NET 10` solution is still not available

## What This Means for Planning

Until a proper solution is proven, the Android payment flow should not be considered safe for a full `.NET 10` migration.

Because Adyen 3DS2 is a central part of the Android payment functionality, there is no acceptable migration path that simply removes or bypasses this library in production.

The realistic options are:

1. Keep the Android payment integration on `.NET 9` for now.
2. Build a minimal reproduction and escalate it to Microsoft as a `.NET Android` issue.
3. In parallel, investigate a thinner native Android bridge around Adyen 3DS2 instead of relying on the current direct binding path.

## Plain-Language Summary

The blocker is not that Adyen "does not compile" on `.NET 10`.

The blocker is that the Adyen 3DS2 SDK includes a native Android library that currently does not cooperate safely with the `.NET 10 Android` integration path we are using.

That native library is required by the SDK, and when it is packaged normally on `.NET 10`, it crashes the app during startup. If we remove it to stop the crash, the build becomes unstable and the actual 3DS2 functionality is no longer trustworthy.

That is why the migration is currently blocked.
