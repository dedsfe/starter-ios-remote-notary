# Remote Notary Identity Verification using FaceOnLive SDK iOS Swift

> Verify signers before a remote notarization session.

**Engine:** On-device engine (framework)  
**Deployment:** Offline on device  
**Language:** Swift  
**SDK repo:** [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS)

## About the use case

Notaries must confirm identity and presence. Keep the session recording and the verification result together.

## Files

- `App/CheckView.swift`
- `App/FaceVerifier.swift`
- `App/Info.plist`

## Run it

1. Open the folder in Xcode 15 or newer.
2. Add `facerecognitionsdk.framework` as Embed & Sign.
3. Set your license key in `Verifier.swift`.
4. Run on a physical iPhone.

## How it works

```
Camera  ->  App (Swift)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
