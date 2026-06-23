# Streets Privacy Policy

> **Disclaimer**: This is a template. Streets is a solo-developed project. These terms have been drafted to maximize liability protection but have not been reviewed by an attorney. For production-grade legal protection, have a licensed attorney review and customize these documents to your jurisdiction.

## Placeholders to fill in before publishing

- [ ] `{{OPERATOR_LEGAL_NAME}}` — your legal name or the legal entity operating Streets
- [ ] `{{OPERATOR_EMAIL}}` — general contact email (e.g. hello@streets-app.com)
- [ ] `{{PRIVACY_EMAIL}}` — privacy-specific contact (e.g. privacy@streets-app.com)
- [ ] `{{EFFECTIVE_DATE}}` — date this policy first becomes effective (e.g. 2026-07-01)
- [ ] `{{LAST_UPDATED}}` — most recent revision date
- [ ] Confirm hosting region(s) — currently stated as United States via Supabase
- [ ] Confirm third-party processors listed in Section 4 still match production integrations

---

**Effective date**: {{EFFECTIVE_DATE}}
**Last updated**: {{LAST_UPDATED}}

## 1. Introduction

Welcome to Streets ("Streets," "we," "us," or "our"), operated by {{OPERATOR_LEGAL_NAME}}. Streets is a mobile application that helps skateboarders discover, share, and review skate spots.

This Privacy Policy explains what information we collect, how we use it, who we share it with, and the choices you have. It applies to all use of the Streets mobile app and related services (together, the "Service").

By using Streets you agree to the practices described here. If you do not agree, please do not use the Service.

## 2. Data We Collect

We collect only what we need to operate Streets. Each category below explains what we collect and why.

### 2.1 Account information

- **What**: email address, display name, avatar image, authentication identifiers (e.g. Apple or Google sign-in subject ID).
- **Why**: to create and secure your account, identify your contributions to other users, and let you sign back in.

### 2.2 Content you create

- **What**: skate spots you submit (name, description, type, location coordinates), photos you upload, reviews, comments, favorites, "mark unskatable" reports, and any other content you post.
- **Why**: to provide the core function of the app — sharing spots with other skaters.

### 2.3 Device and location data

- **What**: approximate or precise device location, but only when you explicitly grant location permission, and only while you are using location-enabled features (e.g. "spots near me," submitting a new spot).
- **Why**: to show you nearby spots and to tag spots you submit. We do not track your location in the background.

### 2.4 Automatically collected data

- **What**: IP address, app version, device type and OS version, and basic request logs collected by our hosting provider (Supabase). We may also record anonymous error/crash events.
- **Why**: to debug, prevent abuse, and improve reliability.

### 2.5 What we do **not** collect

- We do not collect government IDs, payment card numbers (Streets is free), precise contact lists, browsing history outside the app, or biometric data.
- We do not use advertising SDKs or third-party analytics that build cross-app profiles.

## 3. How We Use Data

We use the data described above to:

- Provide, operate, and maintain the Service.
- Personalize what you see (e.g. spots near your current location).
- Communicate with you about the Service — **transactional messages only** (account verification, security notices, account deletion confirmations). We do not send marketing emails unless you explicitly opt in.
- Enforce our Terms of Service, investigate abuse, and respond to legal requests.
- Improve and debug the Service (e.g. diagnose crashes, fix bugs).

We do not use your data for automated decision-making with legal or similarly significant effects on you.

## 4. Sharing Your Data

We share data only with the service providers listed below, and only to the extent needed for them to do their job. We do **not** sell your data and we do **not** participate in ad-tech tracking.

| Provider | Purpose | Data shared | Region |
|---|---|---|---|
| **Supabase** | Database hosting, authentication, file/photo storage | All account and content data | United States |
| **Apple** | "Sign in with Apple" authentication | Apple-provided subject ID, optionally email | Per Apple's policy |
| **Google** | "Sign in with Google" authentication (if enabled) | Google-provided subject ID, optionally email | Per Google's policy |
| **Photon (Komoot)** | Address / place-name autocomplete when you submit a spot | The text you type into the search field | European Union |
| **OSRM (Open Source Routing Machine)** | Routing / directions between spots | Origin and destination coordinates only | Public service |

We may also disclose information if required by law (subpoena, court order, lawful government request), to enforce our Terms, to protect the safety of users or the public, or in connection with a sale or transfer of the Service (in which case the acquirer will be bound by this policy).

### 4.1 How some spot data is collected

Some spot data in Streets is extracted from publicly available sources (for example, public Instagram posts) using automated tools and large language models. This data is associated with the spot, not with you as a user. See our Terms of Service for limitations on the accuracy of AI-extracted content.

## 5. Data Retention

- **Active accounts**: we keep your account and content for as long as your account is active.
- **Deleted accounts**: when you delete your account via the in-app Delete Account feature, your personal data (email, display name, avatar, auth identifiers) is removed promptly. Public submissions (spots, photos, reviews) are anonymized — they remain visible to preserve the integrity of other users' favorites, reviews, and comments, but are no longer associated with you.
- **Backups**: encrypted backups containing residual personal data are purged within 30 days.
- **Legal holds**: we may retain data longer if required by law or to resolve a dispute.

## 6. Your Rights and Choices

You can:

- **Access and correct** your account information from within the app.
- **Delete your account** at any time using the in-app "Delete Account" feature (Settings → Profile). See Section 5 for what happens on deletion.
- **Export your data** by emailing {{PRIVACY_EMAIL}} (we will respond within 30 days).
- **Withdraw consent** for optional features (e.g. revoke location permission via your device settings).

### 6.1 EU / EEA / UK users (GDPR)

If you are in the European Economic Area or the United Kingdom, you have the following rights under the GDPR / UK GDPR:

- Right of access
- Right to rectification
- Right to erasure ("right to be forgotten")
- Right to restrict processing
- Right to data portability
- Right to object to processing
- Right to withdraw consent (where processing is based on consent)
- Right to lodge a complaint with your local data protection authority

The legal bases on which we rely are: (a) **performance of a contract** with you (to provide the Service); (b) **legitimate interests** in operating, securing, and improving the Service; and (c) **consent** for optional features like location access.

### 6.2 California users (CCPA / CPRA)

If you are a California resident, you have the right to:

- Know what personal information we collect and how it is used and shared.
- Delete personal information we have collected from you (subject to legal exceptions).
- Correct inaccurate personal information.
- Opt out of the "sale" or "sharing" of personal information — **we do not sell or share your personal information** as those terms are defined under the CCPA.
- Non-discrimination for exercising your rights.

To exercise any of these rights, contact {{PRIVACY_EMAIL}}.

## 7. Children

Streets is intended for users aged **13 and older**. We do not knowingly collect personal information from children under 13. If you believe a child under 13 has provided us personal information, contact {{PRIVACY_EMAIL}} and we will delete it.

Users under 18 should use Streets only with the involvement and consent of a parent or legal guardian.

## 8. Security

We use industry-standard safeguards through our hosting provider, including:

- Row-Level Security (RLS) on the database so that users can only access data they are authorized to see.
- Bcrypt-hashed passwords (we never store raw passwords).
- TLS encryption for all data in transit.
- Encryption at rest for the database and file storage.

No system is perfectly secure. You are responsible for keeping your account credentials safe.

## 9. International Data Transfers

Streets is operated from the United States and our primary hosting provider (Supabase) stores data in the United States. If you access Streets from outside the United States, your data will be transferred to and processed in the United States, which may have different data protection laws than your country.

Where required (e.g. for EEA/UK users), we rely on appropriate safeguards such as Standard Contractual Clauses.

## 10. Changes to This Policy

We may update this policy from time to time. When we do, we will update the "Last updated" date at the top. For material changes that affect your rights, we will notify you in-app or by email before the change takes effect.

Continued use of the Service after a change becomes effective constitutes acceptance of the updated policy.

## 11. Contact Us

If you have questions or want to exercise any of your rights:

- **Privacy questions**: {{PRIVACY_EMAIL}}
- **General contact**: {{OPERATOR_EMAIL}}
- **Operator**: {{OPERATOR_LEGAL_NAME}}
