# Remote notary check, Flutter version

Verifies signers before a remote notarization session. I put this together in Dart for Flutter.

Live selfie during the session, matched to the ID the signer uploaded earlier.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Things to know

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Fixes and questions are welcome. Open an issue if something breaks.
