# FireKey

**Your identity. Your key. Your choice.**

Can the phone you already carry be the key to your online accounts, without requiring a fingerprint or a face scan?

FireKey is a Fire It Up Software proposal under Operation Digital Independence. We’re exploring everyday sign-in across participating services, with a PIN or passcode path and a way to recover access if a phone is lost. This is an early design for public review. Google account and Google Play compatibility remain unverified.

## How it could work

- **Enroll.** While signed in to an account, register a public-key credential with that service. The authenticator holds the private key, subject to its device and sync policies.
- **Sign in.** The service sends a fresh challenge. After local verification using a supported method such as a PIN or passcode, the authenticator signs the challenge. The service verifies the response against the registered credential and checks that it is bound to the expected site and challenge.
- **Recover.** Enroll a separate backup authenticator before a device is lost. Use it to regain access and revoke the lost credential. Recovery policy needs review because it can determine whether the account stays protected after a device is stolen.

A phone number or carrier account can indicate control of a subscription. FireKey’s design would rely on cryptographic proof tied to an enrolled credential. Account authentication and legal identity proofing are separate tasks.

## What we’d like reviewers to challenge

1. Where do existing passkeys already meet this goal, and where could FireKey improve the experience?
2. Which platforms reliably offer a non-biometric verification path? What could a service actually verify about the unlock method?
3. How should the design handle stolen unlocked phones, SIM swaps, number porting, and compromised credential-sync accounts?
4. What recovery and revocation options would you trust for someone who loses their only phone?

We welcome feedback from authentication, mobile security, accessibility, and account recovery practitioners. Use [GitHub Issues](https://github.com/bootsandstetson-alt/firekey/issues) to share a design concern, platform limitation, or standards reference. Keep credentials and private account details out of public reports.

## Technical references

- [W3C Web Authentication](https://www.w3.org/TR/webauthn-3/)
- [NIST SP 800-63B-4, Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
