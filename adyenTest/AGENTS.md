# AGENTS.md

## Project Summary

This project is a `.NET MAUI` app targeting `.NET 10`.

Its main purpose is to act as a test harness for integrating the Adyen Android SDK through a Xamarin/.NET Android binding library. The MAUI app is the host application used to verify that the binding works correctly inside a real Android app flow.

## Current Scope

- Primary target: `net10.0-android`
- Secondary targets exist for template completeness: `net10.0-ios`, `net10.0-maccatalyst`, `net10.0-windows10.0.19041.0`
- The app currently uses the default MAUI shell/template structure and should stay simple unless test scenarios require more UI
- The Android binding library is referenced only for Android builds

## Binding Library Dependency

The MAUI project conditionally references:

- `..\adyen3ds2\adyen3ds2.csproj`

Rules:

- Do not remove or broaden this reference outside Android unless there is a clear reason
- Treat the binding project as the source of native Adyen Android types
- Keep Adyen-specific usage isolated so shared MAUI code does not accidentally depend on Android-only APIs
- If a change requires edits in the binding library, note that clearly because that project is outside this app folder

## Repository Layout

- `adyenTest.csproj`: multi-target MAUI project file, Android binding project reference
- `MauiProgram.cs`: DI/service registration entry point
- `App.xaml`, `AppShell.xaml`: app bootstrap and navigation shell
- `MainPage.xaml`, `MainPage.xaml.cs`: current test UI surface
- `Platforms/Android/`: Android app entry points, manifest, Android-specific setup
- `Resources/`: images, fonts, splash screen, styles

## Agent Priorities

When working in this repo:

1. Prefer Android-first changes that help validate the Adyen binding integration
2. Keep the test app easy to run, inspect, and debug
3. Avoid unnecessary architectural complexity
4. Preserve MAUI multi-targeting unless the user explicitly wants to narrow the project to Android only

## Implementation Guidelines

- Put Android-specific Adyen calls behind platform-specific files, compiler directives, or service abstractions
- Prefer small diagnostic UI over polished product UI
- Surface useful state in the app when testing:
  - initialization success/failure
  - available Adyen types or configuration status
  - exception details suitable for debugging
- Register integration services in `MauiProgram.cs`
- Keep `MainPage` or a dedicated test page focused on exercising the binding, not on generic sample-counter behavior
- If you add permissions, activities, intent filters, metadata, or manifest changes, document them in code comments or in the change summary

## Android-Specific Guidance

- Expect most meaningful work to happen under `Platforms/Android/` and Android-conditional code paths
- Be careful with lifecycle-sensitive SDK initialization
- If the binding requires custom activities, application setup, ProGuard/R8 rules, or resource merges, make those changes explicitly and minimally
- Do not assume an API is safe to call from shared code just because the project compiles for multiple targets

## Build And Validation

Prefer validating Android changes with:

```powershell
dotnet build .\adyenTest.csproj -f net10.0-android
```

If broader validation is needed:

```powershell
dotnet build .\adyenTest.csproj
```

If the Android binding project changes are relevant, verify both the binding project and this MAUI app compile together.

## Local AI Tooling

This project includes project-local MCP configuration for both Codex and OpenCode so Rider tooling is available consistently inside this repo.

- Codex config: `.codex/config.toml`
- OpenCode config: `opencode.json`
- Configured MCP server: `rider`

Assumptions:

- JetBrains Rider is installed at `C:\Program Files\JetBrains\JetBrains Rider 2025.1.2`
- The Rider MCP frontend JAR and dependent JARs are available in that installation
- Rider MCP server port is `64342`

If Rider is upgraded or installed in a different path, update both config files together.

## Safety Rules

- Do not add real Adyen API keys, checkout credentials, client keys, or merchant secrets to this repository
- Use placeholders, local configuration, or user-provided test values only
- Do not replace the Android-only binding integration with a direct NuGet/package approach unless the user asks for that change
- Avoid editing generated `bin/` or `obj/` outputs

## Good Change Examples

- Replacing the default counter page with a simple Adyen binding smoke-test page
- Adding a small service abstraction that calls into the Android binding implementation
- Wiring Android manifest or activity requirements needed by the Adyen SDK
- Logging binding initialization and error details for test runs

## Avoid By Default

- Large UI refactors unrelated to Adyen testing
- Broad cross-platform abstractions that hide important Android integration details
- Renaming the project or reorganizing the MAUI template without a clear benefit
- Introducing secrets or environment-specific hardcoded values

## Notes For Future Agents

- This app is not the binding library itself; it is the consumer used to validate the binding
- The most important question for changes here is: "Does this make Adyen Android binding integration easier to test and debug?"
