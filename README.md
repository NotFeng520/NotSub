# W-Sub build

Unsigned IPA build of [WuBarlynn/W-Sub](https://github.com/WuBarlynn/W-Sub)
(native Swift subscription manager, encrypted local vault file, no account/server).

- Source archive: `wsub-source.zip` (upstream source as-is, LICENSE retained;
  screenshots removed to keep the archive small)
- The app is already Simplified Chinese with CNY (人民币) as the default
  primary currency and first in the currency catalog, so no localization
  changes were needed.
- Workflow `.github/workflows/build-ipa.yml` builds on macos-26 with
  `xcodebuild -scheme WSubscription`, code signing disabled, and uploads
  `W-Sub-unsigned.ipa` as the `W-Sub-unsigned-ipa` artifact (30 days).
- The IPA is unsigned: sign it yourself (AltStore / SideStore / etc.) before
  installing. iOS 18+.
