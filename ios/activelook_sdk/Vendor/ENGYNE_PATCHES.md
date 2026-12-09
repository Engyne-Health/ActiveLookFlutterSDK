# Vendored ActiveLook ios-sdk v4.5.5 (Apache-2.0)

Local copy so we can patch crashes the vendor ships. Tests/playground removed.

Patches in Sources/Classes/Public/ActiveLookSDK.swift:
- `disconnectionCallback!()` -> `disconnectionCallback?()` (crash when Bluetooth powered off while glasses held with nil callback; Crashlytics 2026-12).
- Every `fatalError("cannot retrieve parent instance")` in CentralManagerDelegate -> `return`.

When bumping the vendor version, re-apply these.
