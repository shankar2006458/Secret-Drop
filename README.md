# SecretDrop

A single-file, zero-knowledge web app for sending encrypted, self-destructing secrets. No account, no tracking, no plaintext ever leaves your browser.

---

## What it does

Write a message → set a password → get a shareable access code. The recipient enters the code + password to unlock it. The message self-destructs after a set number of views or by expiry. You can revoke it any time — first softly (kills the code), then permanently (deletes it from the server).

Everything is encrypted **in the browser** using AES-256-GCM before anything touches the network. The server only ever sees ciphertext.

---

## Features

- **End-to-end encryption** — AES-256-GCM, key derived locally via PBKDF2-SHA256 (210,000 iterations)
- **Zero knowledge** — password is never transmitted; the server cannot decrypt your message
- **Self-destructing** — configurable view limit (1/3/5/10/∞) and expiry (1h – 30d or never)
- **Two-stage delete** — revoke instantly, permanently delete later
- **QR poster** — generate a branded PNG with the access code for easy sharing
- **Works offline in Local Mode** — falls back to `localStorage` when Firebase isn't configured
- **Live sync** — Firestore listeners keep History and Share screens up to date
- **No account, no email, no analytics**
- **Mobile-first dark UI** with optional reduce-motion

---

## Threat model

**Protects against**
- Server compromise — only ciphertext stored
- Password interception — never transmitted
- Lost code alone — still needs the password
- Recovery after expiry / revoke — data is wiped

**Cannot protect against**
- Screenshots or photos by the recipient
- Weak passwords — use a long passphrase
- Compromised devices (keyloggers, malware)
- Lost access codes — unrecoverable by design

---

## Known limitations

- **`deleteToken` is stored in `localStorage`** — if the creator clears browser data before revoking, they lose the ability to delete their secret. Setting the "Delete everything" button (which revokes first) mitigates this.
- **No authentication** — Firestore rules enforce *state*-based checks (e.g. `status == 'deleted'` for delete), not *owner*-based checks. Anyone with the code + password can consume a view; only the creator's browser holds the `deleteToken` for revocation.
- **Public read** — `allow read: if true` is required for the unlock flow. It means ciphertext is publicly readable *if you know the document ID*. Since the code is hashed and lookups go through `accessCodeHash`, brute force is impractical but not impossible for very short lifespans.
- **Rate limiting** — client-side only (5 failed unlocks → 30 s lockout). Server-side rate limiting would require a callable function or App Check.

---

## Settings & data

- **Creation defaults** — pre-selected expiry and view limit for new secrets
- **Security** — auto-clear unlock code, remember code across reloads
- **Appearance** — reduce motion
- **Export** — JSON backup of local records + preferences
- **Delete everything** — revokes all secrets on the server and wipes local data

---

## License

MIT — do whatever you want. Attribution appreciated but not required.

---

## Credits

Built by **Shankar Prasad Pyke**.

Uses [Tailwind CSS](https://tailwindcss.com), [Lucide](https://lucide.dev), [qrcodejs](https://github.com/davidshimjs/qrcodejs), and [Firebase](https://firebase.google.com).
