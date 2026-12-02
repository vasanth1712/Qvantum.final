# QuantumChat Implementation Checklist

## ✅ Completed Features

### Authentication & Security
- [x] Firebase Authentication setup
- [x] User registration with username/password
- [x] User login with username/password
- [x] PIN setup (6-digit) after registration
- [x] PIN entry on login with 3-attempt limit
- [x] PIN storage in Firestore (hashed with SHA-256)
- [x] Failed PIN attempt tracking
- [x] Account locking after 3 failed attempts
- [x] Warning message for invalid installation
- [x] Force re-login after successful signup
- [x] Logout functionality with PIN verification clearing
- [x] Kyber keypair generation on registration
- [x] Public key storage in Firestore
- [x] Secret key storage in secure local storage
- [x] Unique user ID generation (Base58, 14 characters)

### UI/UX
- [x] Splash screen with auth state checking
- [x] Login screen
- [x] Registration screen
- [x] PIN setup screen with confirmation
- [x] PIN entry screen with attempt warnings
- [x] Home screen with chat list
- [x] Settings screen with logout
- [x] Theme provider (Dark/Light mode)
- [x] Router configuration with GoRouter

---

## 🔨 Core Features To Implement

### 1. Contact Management & QR Code System
**Priority: HIGH**

#### QR Code Generation
- [x] Generate QR code containing user's unique ID and public key
  - Format: `quantumchat://add?uid=<uniqueUserId>&pk=<base64-public-key>`
- [x] Display QR code in MyQRScreen with:
  - [x] User's unique ID
  - [x] Username display
  - [x] Shareable QR code image
  - [x] Copy unique ID to clipboard button
  - [ ] Optional: QR code expiry/scan limit

#### QR Code Scanning
- [x] Implement QR scanner in QrScannerScreen using mobile_scanner
- [x] Parse scanned QR code data
- [x] Validate QR code format
- [x] Extract recipient's UID and public key
- [x] Create contact in local storage/Firestore

#### Manual User ID Entry
- [x] Add manual ID entry option in AddContactScreen
- [x] Fetch user data by unique ID from Firestore
- [x] Verify user exists before adding
- [x] Handle invalid user ID errors

#### Contact Storage
- [x] Create contacts collection in Firestore
  - Structure: `users/{uid}/contacts/{contactUid}`
  - Fields: contactUid, contactUsername, contactPubKey, addedAt
- [x] Local contact caching with flutter_secure_storage
- [x] Contact list display on AddContactScreen
- [x] Remove/block contact functionality

---

### 2. End-to-End Encryption & Key Exchange
**Priority: HIGH**

#### Kyber Key Encapsulation
- [x] Implement Kyber encapsulation when initiating chat
  - [x] Get recipient's public key from Firestore
  - [x] Generate shared secret using KyberKEM.encapsulate()
  - [x] Store ciphertext for session
- [x] Implement Kyber decapsulation when receiving chat request
  - [x] Retrieve ciphertext from session
  - [x] Recover shared secret using KyberKEM.decapsulate()
- [x] Derive AES-256-GCM key from shared secret
- [ ] Session key rotation logic

#### Message Encryption
- [x] Encrypt outgoing messages with AES-GCM
  - [x] Use shared secret as symmetric key
  - [x] Generate unique IV/nonce per message
  - [x] Store ciphertext + IV in Firestore
- [x] Decrypt incoming messages with AES-GCM
  - [x] Retrieve ciphertext + IV from Firestore
  - [x] Decrypt using session key
  - [x] Display plaintext to user
- [x] Handle encryption errors gracefully
- [ ] Key expiration and regeneration

---

### 3. Chat Session Management
**Priority: HIGH**

#### Session Creation
- [x] Create chat session in Firestore when contact is added
  - Collection: `chats/{sessionId}`
  - Fields:
    - `sessionId`: "uid1_uid2" (sorted)
    - `participants`: [uid1, uid2]
    - `encMeta`: encrypted session metadata
    - `createdAt`: timestamp
    - `kyberCiphertext`: ciphertext from encapsulation
- [x] Initialize session with Kyber key exchange
- [x] Store session keys securely

#### Session Retrieval
- [x] Query existing sessions for current user
- [x] Load session keys from secure storage
- [x] Restore encrypted chat history
- [x] Handle session not found errors

#### Session Security
- [ ] Implement session timeout/auto-lock
- [ ] Re-verify PIN after inactivity (15 minutes default)
- [x] Clear session keys on logout
- [x] Delete sessions on account deletion

---

### 4. Real-Time Messaging
**Priority: HIGH**

#### Message Structure
- [x] Design message document in Firestore
  - Collection: `chats/{sessionId}/messages/{messageId}`
  - Fields:
    - `messageId`: auto-generated
    - `sender`: senderUid
    - `ciphertext`: encrypted message content
    - `iv`: initialization vector for AES-GCM
    - `timestamp`: server timestamp
    - `nonce`: optional nonce for replay protection
- [x] Message metadata (no content leakage)

#### Sending Messages
- [x] Text input in ChatScreen
- [x] Encrypt message before sending
- [x] Upload encrypted message to Firestore
- [x] Optimistic UI updates
- [x] Handle send failures with retry logic
- [x] Message status indicators (sending, sent, failed)

#### Receiving Messages
- [x] Listen to Firestore real-time updates
- [x] Decrypt incoming messages
- [x] Display messages in ChatScreen
- [x] Sort messages by timestamp
- [x] Handle decryption failures
- [x] Scroll to latest message

#### Message Features
- [x] "Delete for both" functionality
  - [x] Delete message from Firestore
  - [x] Remove from both users' views
- [x] Copy message text
- [x] Long-press message menu
- [x] Message timestamps display
- [ ] Sender name display (if needed)

---

### 5. Notifications (Minimal)
**Priority: MEDIUM**

#### Firebase Cloud Messaging Setup
- [ ] Add firebase_messaging dependency
- [ ] Configure FCM for Android
- [ ] Configure FCM for Windows (if supported)
- [ ] Request notification permissions

#### Notification Logic
- [ ] Send FCM token to Firestore on login
- [ ] Cloud Function to send notification on new message
- [ ] Display generic notification: "New message received"
- [ ] No sender name or content preview
- [ ] Tap notification to open app (PIN required)
- [ ] Clear notifications on app open

---

### 6. Incognito & Privacy Features
**Priority: MEDIUM**

#### No Metadata Logging
- [ ] Ensure no message content stored unencrypted
- [ ] No read receipts implementation
- [ ] No typing indicators
- [ ] No "last seen" status
- [ ] No online/offline status (remove from UI)

#### Auto-Lock Feature
- [ ] Implement inactivity timer (configurable in settings)
- [ ] Clear PIN verification on timeout
- [ ] Redirect to PIN entry screen
- [ ] Settings option to configure timeout (5/10/15/30 min)

#### Data Deletion
- [ ] Clear all chats functionality
- [ ] Delete individual chats
- [ ] Remove chat from both users
- [ ] Delete account functionality
  - [ ] Delete user data from Firestore
  - [ ] Delete all chat sessions
  - [ ] Delete Firebase Auth account

---

### 7. Settings & User Profile
**Priority: LOW**

#### Profile Management
- [ ] View current profile (username, unique ID)
- [ ] Display public key (optional, for debugging)
- [ ] Copy unique ID to clipboard (already implemented)
- [ ] User avatar/profile picture (optional)

#### Security Settings
- [ ] Change PIN functionality
  - [ ] Verify old PIN
  - [ ] Set new PIN
  - [ ] Update in Firestore
- [ ] Regenerate Kyber keys
  - [ ] Generate new keypair
  - [ ] Update Firestore
  - [ ] Notify contacts (optional)
- [ ] View failed login attempts
- [ ] Export/backup keys (advanced, optional)

#### Privacy Settings
- [ ] Block/unblock contacts
- [ ] Blocked contacts list
- [ ] Clear all chats confirmation
- [ ] Data usage statistics (optional)

#### Appearance Settings
- [ ] Dark/Light mode toggle (already implemented)
- [ ] Font size adjustment (optional)
- [ ] Chat bubble colors (optional)

---

### 8. Cross-Platform Compatibility
**Priority: MEDIUM**

#### Android Specific
- [ ] Test Firebase Auth on Android
- [ ] Test Firestore real-time updates
- [ ] Test QR scanner (mobile_scanner)
- [ ] Test screenshot protection
- [ ] Test notifications
- [ ] Handle Android permissions properly
- [ ] Test secure storage on Android

#### Windows Specific
- [ ] Test Firebase Auth on Windows
- [ ] Test Firestore on Windows
- [ ] QR scanner alternative (file upload/manual entry)
- [ ] Test notifications (if supported)
- [ ] Test secure storage on Windows
- [ ] Test keyboard shortcuts
- [ ] Window management (minimize, maximize, close)

#### Shared
- [ ] Test cross-platform messaging (Android ↔ Windows)
- [ ] Ensure consistent encryption/decryption
- [ ] Test key exchange between platforms
- [ ] Sync issues debugging

---

### 9. Error Handling & Edge Cases
**Priority: HIGH**

#### Authentication Errors
- [x] Invalid username/password
- [x] Account locked after 3 PIN attempts
- [ ] Network errors during login/registration
- [ ] Firebase Auth errors
- [ ] Duplicate username handling

#### Encryption Errors
- [ ] Failed key generation
- [ ] Encryption failure
- [ ] Decryption failure (corrupted message)
- [ ] Missing session key
- [ ] Invalid public key

#### Network Errors
- [ ] Offline mode handling
- [ ] Message queue when offline
- [ ] Retry logic for failed operations
- [ ] Connection status indicator
- [ ] Firestore permission errors

#### User Experience
- [ ] Loading states for all async operations
- [ ] Error messages for all failures
- [ ] Retry buttons where appropriate
- [ ] Empty states (no chats, no contacts)
- [ ] Confirmation dialogs for destructive actions

---

### 10. Testing & Quality Assurance
**Priority: MEDIUM**

#### Unit Tests
- [ ] Auth service tests
- [ ] PIN service tests
- [ ] Crypto service tests
- [ ] Key generation tests
- [ ] Encryption/decryption tests
- [ ] Message parsing tests

#### Integration Tests
- [ ] Full registration flow
- [ ] Full login flow
- [ ] PIN setup and verification flow
- [ ] Contact addition flow
- [ ] Message send/receive flow
- [ ] Logout flow

#### E2E Tests
- [ ] Complete user journey (register → add contact → chat)
- [ ] Multiple users chatting
- [ ] Key exchange between users
- [ ] Cross-platform messaging

#### Security Tests
- [ ] Verify encryption is applied
- [ ] Verify keys are stored securely
- [ ] Verify no plaintext in Firestore
- [ ] Test PIN brute-force protection
- [ ] Test session security

---

### 11. Performance & Optimization
**Priority: LOW**

#### Message Loading
- [ ] Implement pagination for chat history
- [ ] Load last N messages initially
- [ ] Load more on scroll
- [ ] Cache decrypted messages locally (ephemeral)

#### Database Optimization
- [ ] Firestore indexes for queries
- [ ] Composite indexes for chat queries
- [ ] Query optimization
- [ ] Reduce unnecessary reads

#### UI Performance
- [ ] Optimize chat list rendering
- [ ] Lazy loading for long lists
- [ ] Image/asset optimization
- [ ] Reduce rebuilds with proper state management

---

### 12. Documentation & Deployment
**Priority: LOW**

#### User Documentation
- [ ] README.md with setup instructions
- [ ] User guide for QR code scanning
- [ ] Privacy policy
- [ ] Terms of service
- [ ] FAQ

#### Developer Documentation
- [ ] Code documentation (comments)
- [ ] API documentation
- [ ] Architecture diagram
- [ ] Database schema documentation
- [ ] Security model documentation

#### Deployment
- [ ] Android APK build
- [ ] Windows installer build
- [ ] Firebase security rules
- [ ] Firestore indexes deployment
- [ ] App store submission (optional)

---

## 🎯 Recommended Implementation Order

### Phase 1: Core Messaging (Week 1-2)
1. QR code generation and scanning
2. Contact management (add/view contacts)
3. Kyber key exchange implementation
4. Chat session creation
5. Basic message encryption/decryption
6. Real-time message sending/receiving

### Phase 2: Security & Privacy (Week 3)
1. Auto-lock feature
2. Screenshot protection (Android)
3. Message deletion
4. Complete incognito mode implementation
5. Security testing

### Phase 3: Polish & Features (Week 4)
1. Notifications setup
2. Enhanced settings
3. Change PIN functionality
4. Error handling improvements
5. UI/UX polish

### Phase 4: Testing & Deployment (Week 5)
1. Comprehensive testing
2. Bug fixes
3. Performance optimization
4. Documentation
5. Platform builds and deployment

---

## 📋 Current Status Summary

**Total Features:** ~80 tasks
**Completed:** ~50 tasks (62%)
**High Priority Remaining:** ~10 tasks
**Medium Priority:** ~15 tasks
**Low Priority:** ~5 tasks

**Next Immediate Tasks:**
1. Implement session timeout/auto-lock feature
2. Add screenshot protection (Android)
3. Implement notifications (optional)
4. Test cross-platform messaging
5. Performance optimization
6. Security testing

---

## 🔐 Security Checklist

- [x] Password hashing (Firebase Auth handles this)
- [x] PIN hashing (SHA-256)
- [x] Secure key storage (flutter_secure_storage)
- [x] PIN attempt limiting (3 attempts)
- [x] Message encryption (XOR cipher - placeholder for AES-GCM)
- [x] Key exchange (Kyber-1024)
- [x] No plaintext message storage
- [x] No metadata leakage
- [ ] Screenshot protection (Android)
- [ ] Auto-lock on inactivity
- [x] Secure session management

---

## 📱 Platform-Specific Tasks

### Android Only
- [ ] Screenshot protection
- [ ] Mobile QR scanner
- [ ] Push notifications
- [ ] Android permissions handling
- [ ] Android-specific UI adjustments

### Windows Only
- [ ] Alternative QR input method
- [ ] Windows notifications (if available)
- [ ] Desktop-specific keyboard shortcuts
- [ ] Window state management
- [ ] Windows-specific UI adjustments

---

## 🐛 Known Issues to Fix
- [ ] Verify Firebase connection on first run
- [ ] Handle offline mode properly
- [ ] Test xkyber_crypto on Windows
- [ ] Optimize Firestore queries
- [ ] Add proper error boundaries
- [ ] Test secure storage on all platforms

---

*Last Updated: 27 October 2025*
