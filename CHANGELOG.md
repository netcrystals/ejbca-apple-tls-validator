# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-06

### Added

- Certificate validator for EJBCA CE 9.3.x that enforces Apple's TLS server certificate
  requirements: maximum validity (825 days by default, configurable, e.g. 398 days),
  minimum RSA (2048 bit) and EC (256 bit) key size, SHA-2 signature (including RSASSA-PSS),
  DNS name in the Subject Alternative Name, Common Name contained in the SAN and
  Extended Key Usage serverAuth.
- Settings editable in the EJBCA Admin GUI; default issuance phase "Pre-Sign Certificate
  Validation".
- Persistence adapter `org.ejbca.plugins.netcrystals.validation.AppleTlsServerCertificateValidatorAdapter`
  so that saved validators pass EJBCA's `SecureXMLDecoder` class allow list.
- Self-test with generated certificates for every rule, including a save/load round trip
  through EJBCA's `ProfileData`.
- `build.sh`: builds inside the official EJBCA image or a running EJBCA container,
  optionally on a remote Docker host via SSH, and deploys into a running container.

[1.0.0]: https://github.com/netcrystals/ejbca-apple-tls-validator/releases/tag/v1.0.0
