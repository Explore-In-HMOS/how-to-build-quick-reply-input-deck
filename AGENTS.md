# How to Build Quick Reply Input Deck

HarmonyOS smart watch codelab with two screens in one page. A `PatternLock` screen unlocks the deck when a pattern of at least five dots is drawn (no pattern is stored, so any long enough pattern passes). The deck shows a two-color "Quick Reply" title made with `MutableStyledString`, a small status dot drawn with `drawing.Brush` on a `DrawingRenderingContext` canvas, a channel `Select` (Message App, SMS), a `SegmentButton` that switches between a searchable list of three canned replies and an emoji row, a `TextArea` with the selected reply, an urgency `Slider` that turns red above 70 with haptic feedback, and Send/Lock actions that return to the lock screen. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`, struct `QuickReplyInputDeck`) |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`PatternLock`, `SegmentButton`, `MutableStyledString`, `Select`, `Search`, `TextArea`, `Slider`), ArkGraphics 2D (`drawing`) |
| Permissions | `ohos.permission.VIBRATE` (slider `enableHapticFeedback`) |
| Bundle | `com.hmosdemos.wearable.how_to_build_quick_reply_input_deck` |
| Tested on | Huawei Watch 4 and Watch 5 series (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole app: `currentScreen` state (`LOCK`/`DECK`), lock screen, deck controls |
| `entry/src/main/resources/base/media/chat.svg`, `sms.svg` | Icons of the channel `Select` options |
| `entry/src/main/module.json5` | Wearable module, `VIBRATE` permission |

## How the screens work

- `onPatternComplete` only checks length (`input.length < 5` is wrong); add stored-pattern comparison if the sample should verify a real pattern.
- The title styles are applied in `onAppear` of the `Text` through `TextController.setStyledString`; ranges are 0..5 ("Quick") and 6..11 ("Reply").
- Send does not deliver anything; it only switches back to the lock screen.
- The status canvas is 10 x 10 vp while the circle is drawn at (12, 12) with radius 8, so most of it falls outside the canvas.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (SDK 5.1.1(19)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep font sizes and touch targets sized for a round watch screen (the page uses 9 to 14 fp text and percentage widths).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
