# Passkey (WebAuthn) Authentication

This guide explains how Passkey/WebAuthn authentication works in Mulm, providing passwordless, phishing-resistant authentication.

## Overview

Mulm supports **Passkeys** (WebAuthn) as a third authentication method alongside email/password and Google OAuth.

**What are Passkeys?**
- **Passwordless authentication** using biometrics (Face ID, Touch ID, Windows Hello) or security keys
- **Phishing-resistant** - Cryptographic authentication bound to specific domains
- **Industry standard** - W3C WebAuthn / FIDO2 specification
- **Device-bound** - Private keys never leave the user's device
- **Multi-device sync** - Passkeys can sync via iCloud Keychain, Google Password Manager, etc.

**Benefits:**
- 🔒 **More Secure** - Resistant to phishing, credential stuffing, and password reuse
- ⚡ **Faster Login** - One tap with biometrics instead of typing passwords
- 🎯 **Better UX** - No password to remember or reset
- 🌐 **Standards-Based** - Widely supported across modern browsers (96%+ coverage)

**Implementation:**
- Library: [`@simplewebauthn/server`](https://simplewebauthn.dev/) (TypeScript-first, minimal dependencies)
- Zero Breaking Changes: Password and OAuth flows remain unchanged
- Progressive Enhancement: Users can opt-in to passkeys

---

## Table of Contents

1. [How WebAuthn Works](#how-webauthn-works)
2. [Registration Flow](#registration-flow)
3. [Authentication Flow](#authentication-flow)
4. [Database Schema](#database-schema)
5. [Implementation Details](#implementation-details)
6. [Configuration](#configuration)
7. [User Experience](#user-experience)
8. [Security Considerations](#security-considerations)
9. [Browser Support](#browser-support)
10. [Troubleshooting](#troubleshooting)

---

## How WebAuthn Works

### Public Key Cryptography

WebAuthn uses **asymmetric cryptography** (public/private key pairs):

```
┌─────────────────────────────────────────────────────────────┐
│                    REGISTRATION PHASE                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Device (Authenticator)              Server (Mulm)         │
│  ┌──────────────────┐               ┌──────────────────┐   │
│  │ Generate keypair │               │ Store public key │   │
│  │                  │               │                  │   │
│  │ Private Key 🔑   │──Public Key──▶│ Public Key 🔑    │   │
│  │ (stays on device)│               │ (in database)    │   │
│  └──────────────────┘               └──────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  AUTHENTICATION PHASE                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Device                              Server                │
│  ┌──────────────────┐               ┌──────────────────┐   │
│  │ Sign challenge   │               │ Verify signature │   │
│  │ with private key │               │ with public key  │   │
│  │                  │               │                  │   │
│  │ Private Key 🔑   │──Signature───▶│ Public Key 🔑    │   │
│  │ (proves identity)│               │ ✓ Verified!      │   │
│  └──────────────────┘               └──────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Key Concepts:**

- **Relying Party (RP)**: The website (Mulm) that wants to authenticate users
- **Authenticator**: The device/platform that creates and stores passkeys (e.g., iPhone, YubiKey)
- **Challenge**: Random data sent by server to prevent replay attacks
- **Credential ID**: Unique identifier for each passkey
- **Counter**: Incremental value to detect cloned authenticators

---

## Registration Flow

### Adding a Passkey to Your Account

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant App
    participant Authenticator
    participant DB

    User->>Browser: Navigate to Account Settings
    Browser->>App: GET /account
    App-->>Browser: Render account page

    User->>Browser: Click "Add Passkey"
    Browser->>App: POST /auth/passkey/register/options
    App->>App: Generate random challenge
    App->>DB: Store challenge (5min TTL)
    App-->>Browser: Return registration options

    Browser->>Authenticator: navigator.credentials.create()
    Authenticator-->>User: Prompt for biometric/PIN
    User->>Authenticator: Authenticate (Touch ID, etc.)
    Authenticator->>Authenticator: Generate key pair
    Authenticator-->>Browser: Return credential

    Browser->>App: POST /auth/passkey/register/verify
    App->>App: Verify challenge & signature
    App->>DB: Store public key + credential ID
    App->>DB: Delete used challenge
    App-->>Browser: Success
    Browser-->>User: "Passkey added successfully"
```

### Step-by-Step Breakdown

**Step 1: Request Registration Options**

```typescript
// Client-side JavaScript
async function registerPasskey() {
  // 1. Request options from server
  const optionsRes = await fetch('/auth/passkey/register/options', {
    method: 'POST',
    credentials: 'include'
  });
  const options = await optionsRes.json();

  // Response looks like:
  // {
  //   challenge: "random-base64-string",
  //   rp: { name: "BAS BAP Portal", id: "bap.basny.org" },
  //   user: { id: "123", name: "user@example.com", displayName: "John Doe" },
  //   pubKeyCredParams: [{ alg: -7, type: "public-key" }, ...],
  //   timeout: 60000,
  //   attestation: "none"
  // }
}
```

**Step 2: Invoke Browser WebAuthn API**

```typescript
// 2. Create credential using browser API
const credential = await navigator.credentials.create({
  publicKey: options
});

// Browser shows platform-specific UI:
// - macOS: "Use Touch ID to create a passkey"
// - iOS: Face ID prompt
// - Windows: Windows Hello prompt
// - Android: Fingerprint/Face Unlock

// credential contains:
// - id: Credential ID (base64url)
// - rawId: Credential ID (ArrayBuffer)
// - response.attestationObject: Authenticator data
// - response.clientDataJSON: Client data
// - type: "public-key"
```

**Step 3: Verify and Store Credential**

```typescript
// 3. Send credential to server for verification
const verifyRes = await fetch('/auth/passkey/register/verify', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(credential)
});

if (verifyRes.ok) {
  alert('Passkey added successfully!');
}
```

**Server-side verification** (using SimpleWebAuthn):

```typescript
import { verifyRegistrationResponse } from '@simplewebauthn/server';

export const passkeyRegisterVerify = async (req: MulmRequest, res: Response) => {
  // 1. Get stored challenge
  const expectedChallenge = await getChallenge(req.body.response.clientDataJSON);

  // 2. Verify the credential
  const verification = await verifyRegistrationResponse({
    response: req.body,
    expectedChallenge: expectedChallenge.challenge,
    expectedOrigin: config.origin,
    expectedRPID: config.rpID
  });

  if (!verification.verified) {
    return res.status(400).json({ error: 'Verification failed' });
  }

  // 3. Store credential in database
  await saveCredential({
    member_id: req.viewer!.id,
    credential_id: verification.registrationInfo!.credentialID,
    public_key: verification.registrationInfo!.credentialPublicKey,
    counter: verification.registrationInfo!.counter,
    transports: req.body.response.transports
  });

  // 4. Clean up challenge
  await deleteChallenge(expectedChallenge.challenge);

  res.json({ success: true });
};
```

---

## Authentication Flow

### Logging In with a Passkey

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant App
    participant Authenticator
    participant DB

    User->>Browser: Navigate to Sign In
    Browser->>App: GET /auth/signin
    App-->>Browser: Render signin page

    User->>Browser: Click "Sign in with Passkey"
    Browser->>App: POST /auth/passkey/login/options
    App->>App: Generate random challenge
    App->>DB: Store challenge (5min TTL)
    App-->>Browser: Return authentication options

    Browser->>Authenticator: navigator.credentials.get()
    Authenticator-->>Browser: Show available passkeys
    User->>Authenticator: Select passkey & authenticate
    Authenticator->>Authenticator: Sign challenge with private key
    Authenticator-->>Browser: Return signed assertion

    Browser->>App: POST /auth/passkey/login/verify
    App->>DB: Lookup credential by ID
    App->>App: Verify signature with public key
    App->>App: Validate counter (prevent replay)
    App->>DB: Update counter & last_used_on
    App->>DB: Create session
    App-->>Browser: Set session cookie
    Browser-->>User: Redirect to homepage (logged in)
```

### Step-by-Step Breakdown

**Step 1: Request Authentication Options**

```typescript
// Client-side JavaScript
async function loginWithPasskey() {
  // 1. Request options from server
  const optionsRes = await fetch('/auth/passkey/login/options', {
    method: 'POST'
  });
  const options = await optionsRes.json();

  // Response looks like:
  // {
  //   challenge: "random-base64-string",
  //   rpId: "bap.basny.org",
  //   timeout: 60000,
  //   userVerification: "preferred"
  // }
  // Note: No allowCredentials list - allows any passkey for this domain
}
```

**Step 2: Get Credential from Authenticator**

```typescript
// 2. Request credential from browser
const credential = await navigator.credentials.get({
  publicKey: options
});

// Browser shows:
// - List of available passkeys for this domain
// - "Touch ID to sign in to bap.basny.org"
// - User authenticates with biometric/PIN

// credential contains:
// - id: Credential ID (identifies which key was used)
// - rawId: Credential ID (ArrayBuffer)
// - response.authenticatorData: Authenticator data (includes counter)
// - response.signature: Cryptographic signature
// - response.clientDataJSON: Client data
```

**Step 3: Verify Signature and Create Session**

```typescript
// 3. Send credential to server for verification
const verifyRes = await fetch('/auth/passkey/login/verify', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(credential)
});

if (verifyRes.ok) {
  // Redirect handled by server (HX-Redirect header)
  window.location.href = '/';
}
```

**Server-side verification**:

```typescript
import { verifyAuthenticationResponse } from '@simplewebauthn/server';

export const passkeyLoginVerify = async (req: MulmRequest, res: Response) => {
  // 1. Lookup credential in database
  const credential = await getCredentialByCredentialId(req.body.id);

  if (!credential) {
    return res.status(400).json({ error: 'Credential not found' });
  }

  // 2. Get stored challenge
  const expectedChallenge = await getChallenge(/* extract from clientDataJSON */);

  // 3. Verify the authentication
  const verification = await verifyAuthenticationResponse({
    response: req.body,
    expectedChallenge: expectedChallenge.challenge,
    expectedOrigin: config.origin,
    expectedRPID: config.rpID,
    authenticator: {
      credentialID: credential.credential_id,
      credentialPublicKey: credential.public_key,
      counter: credential.counter
    }
  });

  if (!verification.verified) {
    return res.status(401).json({ error: 'Verification failed' });
  }

  // 4. Validate counter (detect cloned authenticators)
  const { newCounter } = verification.authenticationInfo;
  if (newCounter <= credential.counter) {
    logger.warn('Counter did not increase - possible cloned authenticator');
    return res.status(401).json({ error: 'Invalid authenticator' });
  }

  // 5. Update counter and last used time
  await updateCredentialCounter(credential.credential_id, newCounter);
  await updateCredentialLastUsed(credential.credential_id);

  // 6. Create session
  await createUserSession(req, res, credential.member_id);

  // 7. Delete used challenge
  await deleteChallenge(expectedChallenge.challenge);

  res.set('HX-Redirect', '/').json({ success: true });
};
```

---

## Database Schema

### Tables Created by Migration 032

**`webauthn_credentials` - Stores registered passkeys**

```sql
CREATE TABLE webauthn_credentials (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    member_id INTEGER NOT NULL
        REFERENCES members(id)
        ON DELETE CASCADE,
    credential_id TEXT NOT NULL UNIQUE,   -- Base64url-encoded credential ID
    public_key BLOB NOT NULL,             -- DER-encoded public key
    counter INTEGER NOT NULL DEFAULT 0,   -- Signature counter for replay detection
    transports TEXT,                      -- JSON array: ["internal", "usb", "nfc", "ble"]
    device_name TEXT,                     -- User-friendly name (optional)
    created_on DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_used_on DATETIME                 -- Updated on each authentication
);

CREATE INDEX idx_webauthn_member_id ON webauthn_credentials (member_id);
CREATE INDEX idx_webauthn_credential_id ON webauthn_credentials (credential_id);
```

**`webauthn_challenges` - Temporary challenge storage**

```sql
CREATE TABLE webauthn_challenges (
    challenge TEXT PRIMARY KEY,           -- Random base64url string
    member_id INTEGER,                    -- NULL for authentication, present for registration
    purpose TEXT NOT NULL CHECK (purpose IN ('registration', 'authentication')),
    expires_on DATETIME NOT NULL          -- 5 minute expiration
);

CREATE INDEX idx_webauthn_challenges_expires ON webauthn_challenges (expires_on);
```

### Field Explanations

| Field | Type | Purpose |
|-------|------|---------|
| `credential_id` | TEXT | Unique identifier for this passkey (base64url-encoded). Used to look up the credential during authentication. |
| `public_key` | BLOB | The public key stored in DER format. Used to verify signatures during authentication. |
| `counter` | INTEGER | Incremental counter to detect cloned authenticators. Must increase with each authentication. |
| `transports` | TEXT | JSON array of supported transports (e.g., `["internal"]` for platform authenticator, `["usb","nfc"]` for security key). Helps browser decide which UI to show. |
| `device_name` | TEXT | Optional user-friendly name (e.g., "iPhone 15", "YubiKey"). Helps users manage multiple passkeys. |
| `last_used_on` | DATETIME | Tracks when this passkey was last used. Useful for showing activity and cleaning up stale credentials. |

### Database Queries

**Save a new credential:**

```typescript
await saveCredential({
  member_id: 123,
  credential_id: 'base64url-credential-id',
  public_key: Buffer.from([...]),  // DER-encoded public key
  counter: 0,
  transports: ['internal'],
  device_name: 'iPhone 15'
});
```

**Get all passkeys for a member:**

```typescript
const credentials = await getCredentialsByMember(memberId);
// Returns array of WebAuthnCredential objects
```

**Look up credential during authentication:**

```typescript
const credential = await getCredentialByCredentialId(credentialId);
// Returns credential with public key for verification
```

**Update counter after successful authentication:**

```typescript
await updateCredentialCounter(credentialId, newCounter);
await updateCredentialLastUsed(credentialId);
```

---

## Implementation Details

### Project Structure

```
src/
├── auth/
│   └── webauthn.ts              # Core WebAuthn logic (SimpleWebAuthn wrapper)
├── db/
│   └── webauthn.ts              # Database queries for credentials/challenges
├── routes/
│   └── auth.ts                  # Route handlers (added passkey endpoints)
└── views/
    ├── account/
    │   ├── signin.pug           # Added "Sign in with Passkey" button
    │   └── settings.pug         # Added passkey management section
    └── partials/
        └── passkey-list.pug     # Reusable passkey list component
```

### Core WebAuthn Module

**`src/auth/webauthn.ts`** - Wraps SimpleWebAuthn library:

```typescript
import {
  generateRegistrationOptions,
  verifyRegistrationResponse,
  generateAuthenticationOptions,
  verifyAuthenticationResponse,
  VerifiedRegistrationResponse,
  VerifiedAuthenticationResponse
} from '@simplewebauthn/server';
import config from '../config.json';

// Configuration
const rpName = config.rpName;         // "BAS BAP Portal"
const rpID = config.rpID;             // "bap.basny.org" (or "localhost")
const origin = config.origin;         // "https://bap.basny.org"

/**
 * Generate registration options for a logged-in member adding a passkey
 */
export async function generateRegistrationOptionsForMember(
  memberId: number,
  email: string,
  displayName: string
): Promise<PublicKeyCredentialCreationOptionsJSON> {
  const options = await generateRegistrationOptions({
    rpName,
    rpID,
    userID: memberId.toString(),
    userName: email,
    userDisplayName: displayName,
    attestationType: 'none',  // Don't require attestation
    authenticatorSelection: {
      residentKey: 'preferred',     // Allow discoverable credentials
      userVerification: 'preferred' // Prefer biometrics but allow PIN
    },
    supportedAlgorithmIDs: [-7, -257]  // ES256 and RS256
  });

  // Store challenge in database
  await saveChallenge(options.challenge, 'registration', memberId);

  return options;
}

/**
 * Verify registration response and extract credential data
 */
export async function verifyAndSaveCredential(
  response: RegistrationResponseJSON,
  expectedChallenge: string,
  memberId: number
): Promise<void> {
  const verification = await verifyRegistrationResponse({
    response,
    expectedChallenge,
    expectedOrigin: origin,
    expectedRPID: rpID
  });

  if (!verification.verified || !verification.registrationInfo) {
    throw new Error('Registration verification failed');
  }

  const { credentialID, credentialPublicKey, counter } = verification.registrationInfo;

  // Save to database
  await saveCredential({
    member_id: memberId,
    credential_id: Buffer.from(credentialID).toString('base64url'),
    public_key: Buffer.from(credentialPublicKey),
    counter,
    transports: response.response.transports
  });
}

/**
 * Generate authentication options for login
 */
export async function generateAuthenticationOptionsForLogin(): Promise<PublicKeyCredentialRequestOptionsJSON> {
  const options = await generateAuthenticationOptions({
    rpID,
    userVerification: 'preferred',
    timeout: 60000
    // No allowCredentials - allow any passkey for this domain
  });

  // Store challenge in database
  await saveChallenge(options.challenge, 'authentication');

  return options;
}

/**
 * Verify authentication response and return member ID
 */
export async function verifyCredentialAndAuthenticate(
  response: AuthenticationResponseJSON,
  expectedChallenge: string
): Promise<number> {
  // 1. Lookup credential
  const credential = await getCredentialByCredentialId(response.id);

  if (!credential) {
    throw new Error('Credential not found');
  }

  // 2. Verify signature
  const verification = await verifyAuthenticationResponse({
    response,
    expectedChallenge,
    expectedOrigin: origin,
    expectedRPID: rpID,
    authenticator: {
      credentialID: Buffer.from(credential.credential_id, 'base64url'),
      credentialPublicKey: credential.public_key,
      counter: credential.counter
    }
  });

  if (!verification.verified) {
    throw new Error('Authentication verification failed');
  }

  // 3. Validate counter
  const { newCounter } = verification.authenticationInfo;
  if (newCounter <= credential.counter) {
    logger.warn(`Counter did not increase for credential ${credential.id}`);
    throw new Error('Invalid authenticator counter');
  }

  // 4. Update credential
  await updateCredentialCounter(credential.credential_id, newCounter);
  await updateCredentialLastUsed(credential.credential_id);

  return credential.member_id;
}
```

### Route Handlers

**`src/routes/auth.ts`** - Added four new endpoints:

```typescript
/**
 * POST /auth/passkey/register/options
 * Generate options for registering a new passkey
 * Requires: User must be logged in
 */
export const passkeyRegisterOptions = async (req: MulmRequest, res: Response) => {
  if (!req.viewer) {
    return res.status(401).json({ error: 'Not authenticated' });
  }

  try {
    const options = await generateRegistrationOptionsForMember(
      req.viewer.id,
      req.viewer.contact_email,
      req.viewer.display_name
    );
    res.json(options);
  } catch (error) {
    logger.error('Failed to generate registration options', error);
    res.status(500).json({ error: 'Failed to generate options' });
  }
};

/**
 * POST /auth/passkey/register/verify
 * Verify and save a new passkey credential
 * Requires: User must be logged in
 */
export const passkeyRegisterVerify = async (req: MulmRequest, res: Response) => {
  if (!req.viewer) {
    return res.status(401).json({ error: 'Not authenticated' });
  }

  try {
    // Extract challenge from response
    const clientDataJSON = Buffer.from(req.body.response.clientDataJSON, 'base64');
    const clientData = JSON.parse(clientDataJSON.toString());
    const challenge = clientData.challenge;

    // Verify challenge exists and belongs to this user
    const storedChallenge = await getChallenge(challenge);
    if (!storedChallenge || storedChallenge.member_id !== req.viewer.id) {
      return res.status(400).json({ error: 'Invalid challenge' });
    }

    // Verify and save credential
    await verifyAndSaveCredential(req.body, challenge, req.viewer.id);

    // Clean up challenge
    await deleteChallenge(challenge);

    res.json({ success: true });
  } catch (error) {
    logger.error('Failed to verify registration', error);
    res.status(400).json({ error: 'Verification failed' });
  }
};

/**
 * POST /auth/passkey/login/options
 * Generate options for passkey authentication
 * Public endpoint - no login required
 */
export const passkeyLoginOptions = async (req: MulmRequest, res: Response) => {
  try {
    const options = await generateAuthenticationOptionsForLogin();
    res.json(options);
  } catch (error) {
    logger.error('Failed to generate authentication options', error);
    res.status(500).json({ error: 'Failed to generate options' });
  }
};

/**
 * POST /auth/passkey/login/verify
 * Verify passkey authentication and create session
 * Public endpoint - no login required
 */
export const passkeyLoginVerify = async (req: MulmRequest, res: Response) => {
  try {
    // Extract challenge from response
    const clientDataJSON = Buffer.from(req.body.response.clientDataJSON, 'base64');
    const clientData = JSON.parse(clientDataJSON.toString());
    const challenge = clientData.challenge;

    // Verify challenge exists
    const storedChallenge = await getChallenge(challenge);
    if (!storedChallenge) {
      return res.status(400).json({ error: 'Invalid challenge' });
    }

    // Verify credential and get member ID
    const memberId = await verifyCredentialAndAuthenticate(req.body, challenge);

    // Create session
    await createUserSession(req, res, memberId);

    // Clean up challenge
    await deleteChallenge(challenge);

    // Redirect to homepage
    res.set('HX-Redirect', '/').json({ success: true });
  } catch (error) {
    logger.error('Failed to verify authentication', error);
    res.status(401).json({ error: 'Authentication failed' });
  }
};
```

### Routes Registration

**`src/index.ts`** - Register the new routes:

```typescript
// Passkey registration (requires login)
router.post("/auth/passkey/register/options", requireLogin, auth.passkeyRegisterOptions);
router.post("/auth/passkey/register/verify", requireLogin, auth.passkeyRegisterVerify);

// Passkey authentication (public)
router.post("/auth/passkey/login/options", loginRateLimiter, auth.passkeyLoginOptions);
router.post("/auth/passkey/login/verify", loginRateLimiter, auth.passkeyLoginVerify);

// Passkey management
router.delete("/auth/passkey/:id", requireLogin, auth.deletePasskey);
router.patch("/auth/passkey/:id/name", requireLogin, auth.renamePasskey);
```

---

## Configuration

### Development Configuration

**`src/config.json`** (development):

```json
{
  "rpName": "BAS BAP Portal",
  "rpID": "localhost",
  "origin": "http://localhost:4200",
  "databaseFile": "./local.db"
}
```

**Key Points:**
- `rpID` must match the hostname (no protocol, no port)
- `origin` must match exactly (includes protocol and port)
- Passkeys are bound to the `rpID` - development passkeys won't work in production

### Production Configuration

**`/mnt/basny-data/app/config/config.production.json`**:

```json
{
  "rpName": "BAS BAP Portal",
  "rpID": "bap.basny.org",
  "origin": "https://bap.basny.org",
  "databaseFile": "/mnt/basny-data/db/basny.db"
}
```

**Important:**
- `rpID` should match your domain (can be subdomain or root domain)
- `origin` must use HTTPS in production (browsers require secure context)
- Users must register separate passkeys for dev and production

---

## User Experience

### Adding a Passkey (Existing Users)

**Flow:**
1. User logs in with password or Google OAuth
2. Navigates to **Account Settings**
3. Scrolls to **"Passkeys"** section
4. Clicks **"Add New Passkey"** button
5. Browser prompts: **"Use Touch ID to create a passkey for bap.basny.org"**
6. User authenticates with biometric/PIN
7. Success message: **"Passkey added successfully"**
8. Passkey appears in list with device name (e.g., "iPhone 15")

### Logging In with a Passkey

**Flow:**
1. User visits sign-in page
2. Clicks **"Sign in with Passkey"** button (🔑 icon)
3. Browser shows: **"Choose a passkey for bap.basny.org"**
4. List of available passkeys (e.g., "John's iPhone", "Work Laptop")
5. User selects a passkey
6. Browser prompts: **"Touch ID to sign in to bap.basny.org"**
7. User authenticates
8. **Instantly logged in** (redirected to homepage)

**Total time: ~2-3 seconds** (vs. 10-15 seconds for password login)

### Managing Passkeys

**Account Settings UI:**

```
┌─────────────────────────────────────────────────────────┐
│ Passkeys                                                │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ Manage your passwordless authentication methods        │
│                                                         │
│ 🔑 iPhone 15                                            │
│    Added: Oct 13, 2025                                  │
│    Last used: 2 hours ago                               │
│    [Rename] [Remove]                                    │
│                                                         │
│ 🔑 Work MacBook Pro                                     │
│    Added: Oct 10, 2025                                  │
│    Last used: 3 days ago                                │
│    [Rename] [Remove]                                    │
│                                                         │
│ [➕ Add New Passkey]                                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Features:**
- See all registered passkeys
- Rename passkeys for easy identification
- See when each was last used
- Remove passkeys you no longer use or trust

### Multi-Device Support

**Scenario: User has iPhone and MacBook**

1. **Register passkey on iPhone**: Syncs to iCloud Keychain
2. **Login from MacBook**: iCloud synced passkey available
3. **Result**: Single passkey works across all Apple devices

**Cross-Platform Sync:**
- **Apple**: iCloud Keychain (iPhone, iPad, Mac)
- **Google**: Google Password Manager (Android, Chrome)
- **Microsoft**: Windows Hello (Windows devices)

**Security Keys** (YubiKey, etc.):
- Physical keys don't sync (by design)
- Must use the specific key you registered
- Useful for high-security accounts

---

## Security Considerations

### Phishing Resistance

**Why Passkeys Can't Be Phished:**

```
Traditional Password Login (vulnerable):
  Real site: bap.basny.org
  Fake site: bap-basny.org (typo)

  User enters password → Attacker captures it ❌
  Attacker uses password on real site ❌

Passkey Login (phishing-resistant):
  Real site: bap.basny.org
  Fake site: bap-basny.org

  Browser checks origin → Doesn't match ✓
  Passkey won't work on fake site ✓
  Attacker gets nothing ✓
```

**Key Properties:**
- Passkeys are cryptographically bound to the origin (domain)
- Browser verifies origin before prompting for authentication
- Private key never leaves the device
- No secrets transmitted over the network

### Replay Attack Prevention

**Challenge-Response Protocol:**

```typescript
// Each authentication uses a unique challenge
const options = await generateAuthenticationOptions({
  rpID: 'bap.basny.org',
  challenge: generateRandomChallenge()  // Fresh random data
});

// Challenge is included in the signed data
// Old signatures won't work with new challenges
```

**How it works:**
1. Server generates random challenge
2. Server stores challenge with 5-minute expiration
3. Client signs challenge with private key
4. Server verifies signature includes expected challenge
5. Server deletes challenge (single-use)

**Result:** Captured authentication responses are useless

### Cloned Authenticator Detection

**Signature Counter:**

```typescript
// Each successful authentication increments the counter
const credential = {
  counter: 42  // Last known counter value
};

// New authentication must have higher counter
const newCounter = 43;

if (newCounter <= credential.counter) {
  // Possible cloned authenticator!
  logger.warn('Counter did not increase');
  return res.status(401).json({ error: 'Invalid authenticator' });
}

// Update stored counter
await updateCredentialCounter(credentialId, newCounter);
```

**What this detects:**
- Cloned security keys
- Exported/copied authenticators
- Software authenticator backup/restore

**Limitations:**
- Platform authenticators (Touch ID) may not increment counter reliably
- Some authenticators always return counter=0

### User Verification

**Biometric/PIN Requirement:**

```typescript
const options = await generateAuthenticationOptions({
  userVerification: 'preferred'  // Prefer but don't require
});
```

**Levels:**
- `required` - Must use biometric/PIN (high security)
- `preferred` - Use biometric/PIN if available (recommended)
- `discouraged` - Allow presence-only (just tap key)

**Mulm uses `preferred`** - Good balance of security and UX

### Credential Storage Security

**What's stored in database:**
- ✅ Public key (safe to store)
- ✅ Credential ID (safe to store)
- ✅ Counter (safe to store)
- ❌ Private key (NEVER leaves device)

**Database compromise impact:**
- Attacker cannot impersonate users (needs private key)
- Attacker cannot decrypt existing data (public keys only)
- Passkeys remain secure
- Consider revoking passkeys out of caution

**Defense in depth:**
- Database encrypted at rest
- Backups encrypted
- Access logs monitored

---

## Browser Support

### Supported Platforms

| Platform | Browser | Support | Notes |
|----------|---------|---------|-------|
| **macOS** | Safari 16+ | ✅ Full | Touch ID, iCloud Keychain sync |
| **macOS** | Chrome 108+ | ✅ Full | Touch ID, Google Password Manager |
| **macOS** | Firefox 122+ | ✅ Full | Touch ID |
| **iOS/iPadOS** | Safari 16+ | ✅ Full | Face ID/Touch ID, iCloud sync |
| **iOS/iPadOS** | Chrome | ✅ Full | Uses system authenticator |
| **Windows 11** | Edge | ✅ Full | Windows Hello |
| **Windows 11** | Chrome | ✅ Full | Windows Hello |
| **Windows 11** | Firefox | ✅ Full | Windows Hello |
| **Android** | Chrome 108+ | ✅ Full | Fingerprint, Google sync |
| **Linux** | Chrome/Firefox | ⚠️ Limited | Security keys only (no platform authenticator) |

**Overall:** 96%+ of users on modern browsers

### Feature Detection

**Client-side check:**

```javascript
if (window.PublicKeyCredential) {
  // WebAuthn supported
  document.getElementById('passkeyButton').style.display = 'block';
} else {
  // Not supported - hide passkey button
  console.log('WebAuthn not supported');
}
```

**Graceful Degradation:**
- Passkey button only shown if supported
- Password/OAuth always available as fallback
- No breaking changes for unsupported browsers

### Known Limitations

**Security Keys on Mobile:**
- USB keys require adapter (USB-C/Lightning)
- NFC keys work but require proximity
- Platform authenticators (Face ID/Touch ID) are more convenient

**Incognito/Private Mode:**
- Some browsers disable platform authenticators
- Security keys still work
- Fallback to password/OAuth recommended

**Older Browsers:**
- IE 11: Not supported
- Safari < 16: Not supported
- Chrome < 67: Not supported
- Solution: Show "Update your browser" message

---

## Troubleshooting

### Common Issues

**Issue: "This passkey cannot be used"**

```
Cause: Passkey is bound to different domain
Solution:
  - Check config.rpID matches current domain
  - Development passkeys don't work in production
  - Register new passkey on current domain
```

**Issue: "The operation either timed out or was not allowed"**

```
Cause: User cancelled or timeout expired
Solution:
  - User can try again
  - Default timeout is 60 seconds
  - Check if browser prompt was blocked
```

**Issue: "Verification failed"**

```
Cause: Challenge mismatch or origin mismatch
Solution:
  - Check config.origin matches exactly (including protocol)
  - Ensure HTTPS in production
  - Check challenge hasn't expired (5min TTL)
  - Verify challenge was stored correctly
```

**Issue: Counter did not increase**

```
Cause: Authenticator was cloned or counter bug
Solution:
  - Log warning (potential security issue)
  - Reject authentication
  - Contact user to re-register passkey
```

### Debugging Tips

**Enable Verbose Logging:**

```typescript
// src/auth/webauthn.ts
import { logger } from '@/utils/logger';

logger.info('Registration options generated', {
  challenge: options.challenge,
  rpID: options.rp.id
});

logger.info('Verification result', {
  verified: verification.verified,
  counter: verification.authenticationInfo?.counter
});
```

**Check Challenge Storage:**

```typescript
// Verify challenge was saved
const challenge = await getChallenge(expectedChallenge);
console.log('Stored challenge:', challenge);

// Check expiration
const now = new Date();
const expires = new Date(challenge.expires_on);
console.log('Expired?', now > expires);
```

**Browser DevTools:**

```javascript
// Check if WebAuthn is available
console.log('WebAuthn support:', !!window.PublicKeyCredential);

// Check if platform authenticator is available
PublicKeyCredential.isUserVerifyingPlatformAuthenticatorAvailable()
  .then(available => console.log('Platform auth available:', available));

// Monitor console for errors during credential creation
navigator.credentials.create({ publicKey: options })
  .then(cred => console.log('Credential created:', cred))
  .catch(err => console.error('Creation failed:', err));
```

### Testing in Development

**localhost works out of the box:**

```json
{
  "rpID": "localhost",
  "origin": "http://localhost:4200"
}
```

**Port must match origin:**
- ✅ `http://localhost:4200`
- ❌ `http://localhost` (when running on :4200)

**Using ngrok/tunnels:**
- Configure rpID and origin to match tunnel URL
- Must use HTTPS tunnel (WebAuthn requires secure context)
- Passkeys won't transfer to production (different rpID)

---

## Maintenance & Operations

### Cleaning Up Expired Challenges

**Scheduled task** (runs daily):

```typescript
// src/scheduled/cleanup.ts
import { deleteExpiredChallenges } from '@/db/webauthn';

export async function cleanupExpiredChallenges() {
  const cutoff = new Date(Date.now() - 6 * 60 * 60 * 1000);  // 6 hours ago
  await deleteExpiredChallenges(cutoff);
  logger.info('Cleaned up expired WebAuthn challenges');
}

// Run daily at 3 AM
schedule.scheduleJob('0 3 * * *', cleanupExpiredChallenges);
```

### Monitoring

**Metrics to track:**

```typescript
// Registration success rate
const registrationAttempts = await query(`
  SELECT COUNT(*) FROM webauthn_challenges
  WHERE purpose = 'registration'
`);

const activeCredentials = await query(`
  SELECT COUNT(*) FROM webauthn_credentials
  WHERE created_on > datetime('now', '-1 day')
`);

// Authentication success rate
const loginAttempts = await query(`
  SELECT COUNT(*) FROM webauthn_challenges
  WHERE purpose = 'authentication'
`);

const recentLogins = await query(`
  SELECT COUNT(*) FROM webauthn_credentials
  WHERE last_used_on > datetime('now', '-1 day')
`);
```

**Alerts:**
- Spike in failed authentications (possible attack)
- Counter violations (cloned authenticators)
- Old credentials never used (encourage users to remove)

### Revoking Passkeys

**Admin capability to revoke compromised passkeys:**

```typescript
// Admin route
router.delete('/admin/member/:memberId/passkey/:credentialId', requireAdmin, async (req, res) => {
  const { memberId, credentialId } = req.params;

  // Verify credential belongs to member
  const credential = await getCredentialByCredentialId(credentialId);
  if (credential.member_id !== parseInt(memberId)) {
    return res.status(403).send('Forbidden');
  }

  await deleteCredential(credential.id);

  logger.info(`Admin ${req.viewer.id} revoked passkey ${credentialId} for member ${memberId}`);
  res.json({ success: true });
});
```

---

## Related Documentation

- [Authentication & Authorization](./Authentication-Authorization) - Password and OAuth authentication
- [Security Best Practices](./Security-Best-Practices) - General security guidelines
- [Database Schema](./Database-Schema) - Complete database structure
- [API Documentation](./API-Documentation) - API endpoint reference

---

## External Resources

- [SimpleWebAuthn Documentation](https://simplewebauthn.dev/) - Library we use
- [W3C WebAuthn Specification](https://www.w3.org/TR/webauthn-2/) - Official standard
- [FIDO Alliance](https://fidoalliance.org/) - Industry alliance behind passkeys
- [Web.dev WebAuthn Guide](https://web.dev/passkey-registration/) - Google's guide
- [Can I Use WebAuthn](https://caniuse.com/webauthn) - Browser support table

---

**Last Updated:** October 2025
