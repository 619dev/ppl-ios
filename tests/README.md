# Validation: security, localization, and iOS layout

Run from the iOS repository root after `npm ci`:

```bash
npm run test:session
npm run test:security
npm run test:i18n
npm run test:media-cache
npm run build
npx cap sync ios
```

Shared regressions track PaperPhoneLite 3.2.0 (upstream `9779241`).

- `sessionGate.test.cjs`: slow local crypto restoration renders a loading page without navigation; checks ready, signed-out, and account-switch states. Prevents the iOS history replacement limit that previously caused a blank screen after login.
- `authenticatedMessaging.test.cjs`: signed messages, tampering, mutual identity verification, replay protection, identity replacement and trust invalidation.
- `signedGroups.test.cjs`: signed key distribution using server-published member keys, operation without private identity verification, membership changes, key rotation, offline history across epochs and account isolation.
- `sync.test.cjs`: complete pagination, deduplication, cache-before-cursor persistence, failures and account changes.
- `mediaCache.test.cjs`: persistent cache, deduplication, reconnect reuse, offline reads and account isolation.
- `securityI18n.test.cjs`: security, inactivity and recovery keys across eight languages, placeholders, duplicate keys and locale changes.

The cryptographic suites use real sodium, X25519, PBKDF2 and AES-GCM with in-memory adapters for network and secret storage. They do not exercise native Keychain, Tor, WebView lifecycle or live server interoperability; those require device testing against a compatible 3.2.0 server.

## 3.2.0 (62) integration checks

`test:security` includes `groupAttachments.test.cjs` for encrypted uploads, origin and size checks and tamper rejection, plus `identityRepair.test.cjs` for staged key recovery, device matching and account isolation.

- Use disposable accounts on a 3.2.0 server. Reset one identity, verify session revocation and sign in again with two-factor authentication. Check Keychain persistence after relaunch.
- Exchange encrypted group media and documents, test the 64 MiB limit, save a decrypted copy through the iOS share sheet, and reopen cached media offline.
- Check the emoji picker, dismissal of the Message Privacy reminder, manual unlock, and the `PaperPhoneLite v3.2.0` footer.

## 3.1.8 (61) integration checks

- Confirm the Profile footer reads `PaperPhoneLite v3.1.8` and the language picker renders the shared icon.
- Verify contact identity and signed group indicators. Exercise the lock for pending keys and warning for failed verification, including messages cached on 3.1.7.
- Open the chat emoji picker, send an emoji, confirm it appears in Recent, and send a sticker. Check the QR scanner and Tor connection controls.

## 3.1.7 (60) integration checks

- On a disposable 3.1.7 server account, save and reopen each inactivity period. Verify successful sign-in renews the deadline and server cleanup removes an expired account.
- Reset a 2FA-enabled account from the login screen using an authenticator code. Check the new password, old session revocation and code replay rejection.
- Verify avatars and attachments after reopening the app offline, then reconnect and clear the cache in Profile. Repeat with a second account on the same device.
- Verify the Profile footer shows 3.1.7 and that only Lite navigation is available.

## 3.1.5 (59) integration checks

- With two clients on the 3.1.5 server, verify that a historical one-sided friendship is repaired with the original auto-delete setting. Remove the friendship, send a new request and accept it. Check the friend list and pending requests across WebSocket reconnects.
- Verify that members who have never completed private identity verification can send signed group messages, even with the text appearance password locked. Check leave/removal key rotation, reconnect and old password-protected history.
- Follow the [screen and device checklist](ios-device-compatibility.md).

## Historical verification: 3.1.2 (58)

On 2026-10-20, the adaptation passed `test:security`, `test:i18n`, the production frontend build, Capacitor iOS sync, property-list validation, and an unsigned Xcode 27.1 simulator build. The Duo outer-display login launched and was inspected in a screenshot. See [iPhone 17 / Duo acceptance notes](ios-device-compatibility.md) for pending inner-display, folding, keyboard, signed-in, and physical-device checks.

## Historical verification: 3.1.0 (56)

On 2026-10-17, `test:security`, `test:i18n`, the production frontend build, Capacitor iOS sync, and unsigned `iphoneos` compilation of the app and Share Extension passed. Simulator validation was blocked by a local CoreSimulator/Xcode version mismatch. These results do not establish live-device or live-server interoperability.

For native setup and the workspace build command, see the [project guide](../README_EN.md) / [中文说明](../README.md). Capacitor CLI 8 requires Node.js 22 or newer. The native build uses both SPM for Capacitor plugins and CocoaPods for Tor/IPtProxy.
