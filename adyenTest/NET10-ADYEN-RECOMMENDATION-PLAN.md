# .NET 10 Adyen 3DS2 Upgrade Recommendation Plan

## Purpose

This document summarizes the current findings from the isolated test projects and recommends a safe path forward for a production application blocked on the `.NET 10` upgrade.

## Executive Summary

- The main startup crash was reproduced and isolated to the Adyen 3DS2 native library `libd124.so`.
- The current `net10.0-android` test app can avoid the startup crash on incremental builds by excluding `libd124.so` from the packaged APK.
- That workaround is not production-safe:
  - it does not survive a clean rebuild
  - it is likely to break real 3DS2 challenge execution later, when the Adyen SDK expects to load the library
- The current `net10.0-android` test app launches, but it does not yet prove that Adyen 3DS2 works end-to-end.
- The current issue should be treated as unresolved for production use.

## Current Findings

### Confirmed

- The binding project can be built on `.NET 10`.
- The `net10.0-android` host app can be built.
- The original startup crash is triggered by `libd124.so` during app startup.
- The final Android manifest still includes Adyen 3DS2 manifest content, including the challenge activity.
- A build can be produced without `libd124.so` in the APK, and that avoids the immediate startup crash.

### Also Confirmed

- The current workaround is not stable on a clean build.
- A clean rebuild currently fails during APK packaging because the build still expects the removed native library.
- The current test app still does not perform a meaningful Adyen smoke test, so functional status is unverified.

## Working Diagnosis

The most likely diagnosis remains:

> There is a compatibility problem between `.NET Android` startup behavior and the Adyen 3DS2 native library packaging/loading model used by this binding integration.

More specifically:

- the Adyen 3DS2 native library appears to execute JNI registration work too early when packaged through the current `.NET Android` path
- removing the native library avoids the startup crash, which strongly suggests the crash is tied to native library loading behavior rather than ordinary MAUI app code
- removing that library is not a real fix, because the SDK is expected to need it when the actual 3DS2 flow runs

## Recommendation

### Short-Term Product Recommendation

Do not ship the current workaround in production.

Reason:

- it is build-fragile
- it changes runtime behavior by removing a vendor native library
- it avoids startup failure at the cost of likely breaking real 3DS2 execution later

If the Android upgrade is business-critical but 3DS2 is also business-critical, the safest short-term position is:

- keep Android on `.NET 9` until a production-safe `.NET 10` solution is proven

### Short-Term Engineering Recommendation

Run two tracks in parallel.

#### Track 1: Escalation Repro

Build a minimal reproduction that contains only:

- a minimal `net10.0-android` host
- the current binding
- the smallest possible code path that reproduces the startup behavior

Prefer a plain `.NET Android` repro in addition to the MAUI repro.

Goal:

- determine whether the problem is specific to `MAUI`
- or general to `.NET Android + this binding/native library combination`

Expected output:

- a small repro that can be shared internally and used for escalation with Microsoft

#### Track 2: Production-Safe Integration Spike

Prototype a thin native Android bridge around Adyen 3DS2 instead of relying on direct app-start packaging behavior for the full vendor SDK.

Recommended shape:

- keep the Adyen-specific implementation in native Android code
- expose only a small, explicit API surface back to .NET
- ensure native loading happens only at the time the 3DS2 flow is actually needed

Goal:

- preserve real 3DS2 functionality
- avoid startup-time native initialization failures
- reduce future risk from binding regeneration and obfuscated vendor internals

## Recommended Decision Framework

### Option A: Keep Direct Binding and Continue Debugging

Use only if:

- the team wants to invest more time in `.NET Android` packaging/runtime investigation
- the goal is to escalate or prove a framework issue

Pros:

- preserves the current architecture if it can be made to work

Cons:

- high uncertainty
- still blocked on vendor native loading behavior
- current workaround is not clean-build stable

### Option B: Native Android Bridge

Recommended production path if `.NET 10` is required soon.

Pros:

- safer long-term control over when and how native code loads
- less dependency on fragile generated binding surface for obfuscated internals
- better isolation of Android-only payment logic

Cons:

- requires native Android work
- introduces a custom integration layer to maintain

### Option C: Ship on `.NET 9` for Android While Other Platforms Move Forward

Recommended if the upgrade timeline is tight and 3DS2 is critical.

Pros:

- lowest product risk
- no need to ship an incomplete workaround

Cons:

- delays Android `.NET 10` adoption
- may require temporary platform divergence in release planning

## What Not To Do

- Do not treat "app launches without crash" as proof that Adyen works.
- Do not ship a solution that depends on deleting `libd124.so` from the APK.
- Do not assume a binding compile success means runtime compatibility is solved.
- Do not spend more time on random dependency swapping without a tighter repro and decision tree.

## Validation Required Before Declaring Success

Any candidate `.NET 10` solution should pass all of the following:

1. Clean build succeeds.
2. App starts without crash.
3. Adyen classes are reachable from the integration layer.
4. Adyen 3DS2 initialization succeeds.
5. A real challenge or equivalent end-to-end test path succeeds.
6. Release build behavior matches debug behavior.

## Suggested Next Actions

### This Week

1. Create a minimal plain `.NET Android` repro.
2. Capture a clean-build result and runtime log for that repro.
3. Open an issue with Microsoft using the minimal repro if the behavior reproduces.
4. Start a small native bridge spike in parallel.

### Decision Gate

After the repro and bridge spike:

- if the direct binding path becomes clean-build stable and passes real 3DS2 validation, continue with direct integration
- if not, move to the native bridge path and stop investing in the delete-the-native-library workaround

## Final Recommendation

The current evidence supports this conclusion:

> The investigation direction was technically useful, but the current workaround is not a production-ready solution.

The recommended production path is:

1. Keep Android on `.NET 9` until a real `.NET 10` fix is proven.
2. Build a minimal repro for Microsoft escalation.
3. In parallel, prototype a thin native Android bridge as the most feasible fallback if the direct binding path remains unstable.
