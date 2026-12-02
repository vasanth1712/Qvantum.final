# 🧩 QuantumChat — Product Requirements Document (PRD)

**Version:** 1.0
**Platforms:** Android & Windows (Flutter Desktop)
**Database:** Firebase
**Encryption:** Kyber (Post-Quantum) + AES-GCM

---

## 1. 🧭 Product Overview

**QuantumChat** is a **cross-platform, text-only, secure messaging app** designed for complete user privacy.
It implements **post-quantum encryption (Kyber)** for key exchange and **AES-GCM** for content encryption.

Authentication uses a **username + password** system, reinforced by a **local 6-digit PIN**.
All user activity is **incognito** — no metadata, logs, or message previews are stored anywhere.

Users can initiate chats securely via **QR code** or **unique user ID exchange**, removing the need for searchable directories or phone numbers.

---

## 2. 💡 Core Features

* 🔐 **Username + Password + PIN Authentication**

  * Firebase Authentication for login
  * Local 6-digit PIN required to unlock app

* 🧠 **End-to-End Encryption (E2E)**

  * Uses **Kyber512/768** for key exchange
  * Uses **AES-256-GCM** for message encryption
  * Message keys regenerated per session

* 💬 **Private Text Chats**

  * One-to-one conversations only (no groups in MVP)
  * Simple chat UI with timestamps
  * “Delete for both” message option

* 🕶️ **Incognito Mode**

  * No message logs or metadata
  * No read receipts, typing status, or last seen
  * Screenshots blocked on Android

* 🧾 **Anonymous Contact Discovery**

  * Exchange **QR codes** or **unique user IDs**
  * No searchable directory or public contact list
  * Secure session established on scan

* 🔄 **Cross-Device Sync**

  * Encrypted data synced via Firestore
  * Messages always stored as ciphertext

* 🔔 **Minimal Notifications**

  * Only display “New message received”
  * No sender or content preview

* ⚙️ **Session Handling**

  * Temporary session tokens
  * Kyber keys regenerated on login

* 💣 **Auto-Lock**

  * Idle timeout + PIN re-entry for reactivation

---

## 3. 📱 QR / User ID Contact Flow

### User ID Generation

* On registration, app generates:

  * A **unique 12–16 character Base58 ID**
  * A **Kyber public key**
* Both are stored locally and in Firebase.

### QR Code Creation

Each user’s QR encodes:

```
quantumchat://add?uid=xyz123&pk=<base64-public-key>
```

* Optional expiry after limited scans.

### Connection Establishment

1. User A scans User B’s QR (or enters ID).
2. App extracts recipient’s public key.
3. Kyber encapsulation generates a shared secret.
4. A chat session is created in Firestore.
5. Both devices derive an AES-GCM key and begin encrypted messaging.

### Privacy

* No global directory or contact discovery.
* No personal data in QR.
* Each connection is peer-initiated and isolated.

---

## 4. 🧱 Architecture

### Frontend (Flutter)

* **Platforms:** Android, Windows Desktop
* **Packages:**

  * `flutter_secure_storage` – key storage
  * `qr_flutter`, `mobile_scanner` – QR handling
  * `cloud_firestore`, `firebase_auth` – backend integration
* **Optional:** local SQLite cache (ephemeral)

### Backend (Firebase)

* **Firebase Authentication:** username-password login
* **Cloud Firestore:** encrypted message relay
* **Cloud Functions:** message delivery + cleanup tasks
* **Kyber Layer:** Dart package or FFI bridge for key exchange

### Encryption Layer

* **Kyber512/768** – Post-quantum key encapsulation
* **AES-256-GCM** – Message encryption
* **SHA3-512** – Integrity + hashing

---

## 5. 🔄 Data Flow

1. User logs in → local Kyber keypair generated.
2. Public key uploaded to Firebase.
3. Sender retrieves recipient’s public key.
4. Kyber encapsulation → shared secret.
5. Message encrypted with AES-GCM → sent to Firestore.
6. Recipient decapsulates → decrypts locally.

---

## 6. 🧾 Data Model

### Users Collection

```json
{
  "uid": "xyz123",
  "pubKey": "<Kyber public key>",
  "createdAt": 1735163543
}
```

### Chats Collection

```json
{
  "sessionId": "u123_u456",
  "participants": ["u123", "u456"],
  "encMeta": "<encrypted session info>"
}
```

### Messages Collection

```json
{
  "sender": "u123",
  "ciphertext": "<AES-GCM blob>",
  "timestamp": 1735163743
}
```

---

## 7. 🛡️ Security Model

| Layer                  | Method                                     | Description                         |
| ---------------------- | ------------------------------------------ | ----------------------------------- |
| **Key Exchange**       | Kyber512                                   | Post-quantum secure shared secret   |
| **Message Encryption** | AES-256-GCM                                | Ensures confidentiality + integrity |
| **Authentication**     | Firebase + PIN                             | Two-level access control            |
| **Metadata**           | None                                       | No read receipts or typing info     |
| **Local Storage**      | `flutter_secure_storage`                   | Encrypted key storage               |
| **Transport**          | TLS 1.3                                    | Secure communication to Firebase    |
| **Device Protection**  | Screenshot blocking (Android), auto logout | Prevents data leaks                 |

---

## 8. 🚀 MVP Deliverables

* Secure QR/ID-based contact exchange
* Kyber-based end-to-end key exchange
* Encrypted Firestore message sync
* Firebase Authentication with PIN lock
* Flutter UI (chat, login, PIN, QR scan)
* Incognito operation (no logs, no metadata)
* Android + Windows builds tested with same backend

---

## 9. 🔮 Future Enhancements

* Group chats with multi-party key derivation
* Ephemeral messages (auto-delete timers)
* Voice note encryption
* Browser/WebAssembly port
* Post-quantum secure key rotation
* Optional decentralized contact directory
* Cloud backup with quantum-safe key wrapping

---

## 10. 🧩 Summary

QuantumChat establishes a **foundation for privacy-respecting, quantum-resistant communication**.
Its design ensures that even in a post-quantum world, **message confidentiality, identity protection, and user control remain intact** — without compromising usability or cross-platform accessibility.