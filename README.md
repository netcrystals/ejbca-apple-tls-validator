# Apple TLS Server Certificate Validator for EJBCA

A certificate validator plugin for [EJBCA Community Edition](https://github.com/Keyfactor/ejbca-ce)
that checks every TLS server certificate **before it is signed** against Apple's requirements
for trusted certificates. If a certificate would be rejected by iPhones, iPads or Macs, EJBCA
refuses to issue it and tells you why.

Typical use: a private CA (home lab, company PKI) whose server certificates must work in
Safari and in apps on iOS 13+, iPadOS 13+ and macOS 10.15+.

> **Status:** tested with EJBCA CE **9.3.7** (Docker image `keyfactor/ejbca-ce`, Java 17,
> WildFly 35). Other 9.x versions are likely to work but are untested - the self-test in the
> build tells you if the EJBCA API has changed.

## Contents

- [What is checked](#what-is-checked)
- [Requirements](#requirements)
- [Getting the plugin](#getting-the-plugin)
- [Installation](#installation)
  - [A. Docker with a bind mount (recommended)](#a-docker-with-a-bind-mount-recommended)
  - [B. Docker, copy into a running container](#b-docker-copy-into-a-running-container)
  - [C. EJBCA built from source (ant)](#c-ejbca-built-from-source-ant)
  - [Verify the installation](#verify-the-installation)
- [Configuration in EJBCA](#configuration-in-ejbca)
- [What happens when a certificate violates a rule](#what-happens-when-a-certificate-violates-a-rule)
- [Building from source](#building-from-source)
- [Upgrading and uninstalling](#upgrading-and-uninstalling)
- [Troubleshooting](#troubleshooting)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Authorship](#authorship)
- [License](#license)

## What is checked

Sources: Apple Support, [Requirements for trusted certificates in iOS 13 and macOS 10.15](https://support.apple.com/103769)
and [About upcoming limits on trusted certificates](https://support.apple.com/102028).

| Rule | Default | Setting in the Admin GUI |
|---|---|---|
| Validity period at most *N* days (Apple: 825 for private CAs, 398 for publicly trusted CAs) | 825 | `APPLE_MAX_VALIDITY_DAYS` |
| RSA key at least *N* bit | 2048 | `APPLE_MIN_RSA_KEY_SIZE` |
| EC key at least *N* bit | 256 | `APPLE_MIN_EC_KEY_SIZE` |
| Signature with SHA-256/384/512 (also RSASSA-PSS); SHA-1 and MD5 are rejected | on | `APPLE_REQUIRE_SHA2_SIGNATURE` |
| Server name as `dNSName` in the Subject Alternative Name (Apple ignores the Common Name) | on | `APPLE_REQUIRE_SAN_DNS_NAME` |
| An IP address in the SAN is accepted instead of a DNS name | on | `APPLE_ALLOW_SAN_IP_ADDRESS` |
| Every Common Name must also be contained in the SAN | on | `APPLE_REQUIRE_CN_IN_SAN` |
| Extended Key Usage contains `id-kp-serverAuth` (1.3.6.1.5.5.7.3.1) | on | `APPLE_REQUIRE_EKU_SERVER_AUTH` |
| Only check certificates with serverAuth EKU, skip all others | off | `APPLE_ONLY_TLS_SERVER_CERTIFICATES` |

Further details:

- CA certificates are never checked (the rules apply to end-entity certificates only).
- The validity is counted inclusively as defined in RFC 5280 (from `notBefore` up to and
  including `notAfter`), so a certificate with exactly 825 days passes and one with 826 fails.
- Other key types than RSA and EC (e.g. Ed25519, DSA) are rejected, because Apple does not
  accept them for TLS server certificates.
- The setting names appear upper-cased in the Admin GUI, because EJBCA has no translations
  for plugin fields.

## Requirements

- EJBCA Community Edition 9.3.x (tested: 9.3.7) with access to the Admin GUI as an
  administrator who may edit validators and CAs.
- For installation: access to the Docker host running EJBCA, or to the EJBCA source
  installation (`$EJBCA_HOME`).
- For building from source: Docker (locally or on a host reachable via SSH) and Bash.
  No local JDK and no EJBCA source tree are needed - the build runs inside the official
  EJBCA image.

## Getting the plugin

Either download `apple-tls-validator-<version>.jar` from the
[Releases](../../releases) page of this repository, or build it yourself
(see [Building from source](#building-from-source)):

```bash
git clone https://github.com/netcrystals/ejbca-apple-tls-validator.git
cd ejbca-apple-tls-validator
EJBCA_IMAGE=keyfactor/ejbca-ce:9.3.7 ./build.sh     # result: dist/apple-tls-validator-1.0.0.jar
```

Use the image tag of the EJBCA version you actually run.

## Installation

EJBCA finds validators through Java's `ServiceLoader` in the libraries of its application
archive (`ejbca.ear/lib`). Installing the plugin therefore means: put the jar into
`ejbca.ear/lib` and restart EJBCA.

> **Before restarting EJBCA:** crypto tokens without auto-activation are offline after a
> restart and must be activated again with their PIN (*CA Functions → Crypto Tokens →
> Activate*). Until then the affected CA cannot issue certificates.

### A. Docker with a bind mount (recommended)

The official image contains the application archive as an unpacked directory at
`/opt/keyfactor/ejbca/dist/ejbca.ear`. Mounting the jar into its `lib` directory keeps the
plugin across container re-creation and image updates.

1. Copy the jar to the directory of your `docker-compose.yml`, e.g. into `./plugins/`:

   ```bash
   mkdir -p plugins
   cp apple-tls-validator-1.0.0.jar plugins/
   ```

2. Add a read-only volume to the EJBCA service in `docker-compose.yml`:

   ```yaml
   services:
     ejbca:
       image: keyfactor/ejbca-ce:9.3.7
       volumes:
         # ... your existing volumes ...
         - ./plugins/apple-tls-validator-1.0.0.jar:/opt/keyfactor/ejbca/dist/ejbca.ear/lib/apple-tls-validator-1.0.0.jar:ro
   ```

   Without Compose, add the same mapping to `docker run`:
   `-v "$PWD/plugins/apple-tls-validator-1.0.0.jar:/opt/keyfactor/ejbca/dist/ejbca.ear/lib/apple-tls-validator-1.0.0.jar:ro"`

3. Re-create the container so the new volume becomes active:

   ```bash
   docker compose up -d ejbca
   ```

4. Wait until EJBCA has started (a few minutes; `docker compose ps` shows `healthy`), then
   [verify the installation](#verify-the-installation).

The file must be readable by the container user (uid 10001 in the official image):
`chmod 644 plugins/apple-tls-validator-1.0.0.jar`.

### B. Docker, copy into a running container

Quick, but the plugin is **lost when the container is re-created** (e.g. after an image
update) and has to be copied again.

```bash
docker cp apple-tls-validator-1.0.0.jar ejbca:/opt/keyfactor/ejbca/dist/ejbca.ear/lib/
docker restart -t 120 ejbca
```

Replace `ejbca` with the name of your container. `build.sh deploy` does the same
automatically (see [Building from source](#building-from-source)).

### C. EJBCA built from source (ant)

For installations built with `ant` from the EJBCA source distribution, EJBCA's plugin
mechanism includes external jars in the application archive
(see Keyfactor's documentation [Creating Plugins](https://docs.keyfactor.com/ejbca/9.5/creating-plugins)).
This path follows that documentation and has not been tested by the authors.

1. Put the jar into a directory of its own, e.g. `/opt/ejbca-plugins/apple-tls-validator/`.
2. Create `$EJBCA_HOME/conf/plugins/apple-tls-validator.properties`
   (or `ejbca-custom/conf/plugins/...` if you use an external configuration directory):

   ```properties
   # Directory with the plugin jar; its jars are added to ejbca.ear/lib
   plugin.ejbca.lib.dir=/opt/ejbca-plugins/apple-tls-validator/
   ```

3. Rebuild and redeploy the application archive, then restart the application server:

   ```bash
   cd $EJBCA_HOME
   ant build
   ant deployear
   ```

4. [Verify the installation](#verify-the-installation).

### Verify the installation

1. Admin GUI → *CA Functions → Validators* → enter a name → *Add* → *Edit*.
2. The drop-down *Validator Type* must contain **Apple TLS Server Certificate Validator**.

If the type is missing, see [Troubleshooting](#troubleshooting).

## Configuration in EJBCA

1. **Create the validator:** *CA Functions → Validators* → name, e.g. `Apple TLS` → *Add* →
   *Edit* → *Validator Type*: **Apple TLS Server Certificate Validator**.
2. **Issuance Phase:** keep **Pre-Sign Certificate Validation** (default). EJBCA then checks
   a copy of the certificate signed with a throw-away key, so a violation stops the issuance
   before the CA key signs anything. (*Pre-Certificate Validation* is only executed when
   Certificate Transparency is used.)
3. **Apply for Certificate Profiles:** select only the profiles for TLS server certificates.
   Alternatively choose *All* and enable `APPLE_ONLY_TLS_SERVER_CERTIFICATES`, so that
   certificates without serverAuth EKU (client, e-mail, code signing) are skipped.
4. **Action if validation failed:** **Abort certificate issuance** (recommended) - or
   *Log* variants to try the validator without blocking anything.
5. **Plugin settings:** adjust the `APPLE_*` fields if needed (see
   [What is checked](#what-is-checked)); for a publicly trusted CA set
   `APPLE_MAX_VALIDITY_DAYS` to `398`.
6. **Save.**
7. **Assign it to the CA:** *CA Functions → Certificate Authorities* → select the CA →
   *Edit CA* → *Validators* → add `Apple TLS` → *Save*. A validator only runs for CAs it is
   assigned to.

## What happens when a certificate violates a rule

With *Abort certificate issuance*, EJBCA refuses the request. The RA web, REST, SCEP etc.
return an error, and the EJBCA server log contains one message per violated rule, e.g.:

```text
Apple: validity of 826 days (...) exceeds the maximum of 825 days.
Apple: the Subject Alternative Name must contain the server's DNS name (or IP address), the Common Name is not trusted.
Apple: Extended Key Usage must contain id-kp-serverAuth (1.3.6.1.5.5.7.3.1), found [1.3.6.1.5.5.7.3.2].
```

Fix the certificate profile or the request (validity, key size, SAN, EKU) and request again.

## Building from source

`build.sh` compiles the plugin inside an EJBCA container (JDK 17 and all EJBCA libraries in
the right version are included there), runs the self-test and writes the jar to `dist/`.
The build fails - and produces no jar - if a single test case fails.

```bash
./build.sh --help                                   # all options
EJBCA_IMAGE=keyfactor/ejbca-ce:9.3.7 ./build.sh     # build in a temporary container of the image
EJBCA_CONTAINER=ejbca ./build.sh                    # build inside your running EJBCA container
EJBCA_CONTAINER=ejbca ./build.sh deploy             # build, copy to ear/lib and restart the container
```

Settings (environment variables or a private file `build.local.env`, see
[`build.local.env.example`](build.local.env.example); environment variables win):

| Variable | Meaning | Default |
|---|---|---|
| `EJBCA_IMAGE` | Image for builds without a running container - pin your EJBCA version | `keyfactor/ejbca-ce:latest` |
| `EJBCA_CONTAINER` | Running EJBCA container: build inside it, enables `deploy` | *(empty)* |
| `DOCKER_SSH` | Run all Docker commands on a remote host (`user@host`, key-based SSH) | *(empty = local)* |
| `DOCKER` | Docker command; with `DOCKER_SSH` a command string for the remote shell | `docker` |
| `EAR_LIB` | `ejbca.ear/lib` inside the container | `/opt/keyfactor/ejbca/dist/ejbca.ear/lib` |

The self-test (`src/test/java/.../AppleTlsServerCertificateValidatorTest.java`) generates
certificates for every rule and also saves and reloads the validator exactly like the Admin
GUI does (through EJBCA's `ProfileData`), so problems with EJBCA's persistence are found
before deployment.

Building without Docker is possible with any JDK 17 and the jars of an EJBCA installation
(`ejbca.ear/lib`) on the classpath: compile `src/main/java` with `--release 17`, add
`src/main/resources`, and package everything as a jar.

## Upgrading and uninstalling

- **Upgrade:** replace the jar (same steps as the installation) and restart EJBCA. Saved
  validators and their settings are kept.
- **EJBCA upgrade:** rebuild the plugin with the new image
  (`EJBCA_IMAGE=keyfactor/ejbca-ce:<new version> ./build.sh`); a failing self-test means the
  validator API has changed.
- **Uninstall:** first remove the validator from all CAs and delete it under
  *CA Functions → Validators*, **then** remove the jar and restart EJBCA. Validators saved in
  the database cannot be loaded without the plugin and cause errors in the validator list.

## Troubleshooting

| Symptom | Cause and solution |
|---|---|
| Validator type is not offered | The jar is not in `ejbca.ear/lib` or EJBCA was not restarted. Check with `docker exec ejbca ls /opt/keyfactor/ejbca/dist/ejbca.ear/lib \| grep apple` and restart. For bind mounts: was the container re-created (`docker compose up -d`)? Is the file readable for uid 10001? |
| `Unauthorized class was decoded from XML: ...` | A validator was saved with a class name that EJBCA does not allow (e.g. a self-built variant with a renamed adapter class). Never rename the adapter class; see [How it works](#how-it-works). |
| Certificates are issued although they violate a rule | The validator is not assigned to the CA, the certificate profile is not selected, the issuance phase is *Pre-Certificate Validation* without Certificate Transparency, or the failed action is a *Log* variant. |
| CA cannot issue anything after the restart | Its crypto token has no auto-activation - activate it under *CA Functions → Crypto Tokens*. |
| Health check returns `EJBCANOTOK` after the restart | Usually the same: an offline crypto token. |

The EJBCA server log (`docker logs ejbca`) contains the details. With log level DEBUG for
`at.netcrystals`, every checked certificate and the result are logged.

## How it works

- `AppleTlsServerCertificateValidator` extends EJBCA's `CertificateValidatorBase` and
  implements `CertificateValidator` (the check) and `DynamicUiModelAware` (the settings in
  the Admin GUI). EJBCA calls `validate(Certificate)` in the configured issuance phase; every
  returned message is a violation.
- EJBCA stores each validator as an XML-encoded map in the database table `ProfileData`,
  including the Java class (`profile.type`). When loading, EJBCA's `SecureXMLDecoder` only
  accepts classes whose names start with `org.ejbca.`, `org.cesecore.` or `org.signserver.`
  (hard-coded). Therefore the logic lives in `at.netcrystals.ejbca.validation`, and only an
  empty adapter class in `org.ejbca.plugins.netcrystals.validation` is registered and stored.
- **Never rename or move** the adapter class or change the type identifier
  `APPLE_TLS_SERVER_CERTIFICATE_VALIDATOR`: both are stored with every saved validator.

## Project structure

```text
.
├── build.sh                          build, self-test and deployment script
├── build.local.env.example           template for private build settings
├── scripts/
│   └── compile-in-container.sh       compile step executed inside the EJBCA container
├── src/main/java/at/netcrystals/ejbca/validation/
│   └── AppleTlsServerCertificateValidator.java          all validation logic
├── src/main/java/org/ejbca/plugins/netcrystals/validation/
│   └── AppleTlsServerCertificateValidatorAdapter.java   class EJBCA registers and stores
├── src/main/resources/META-INF/services/
│   └── org.cesecore.keys.validation.Validator           ServiceLoader registration
├── src/test/java/at/netcrystals/ejbca/validation/
│   └── AppleTlsServerCertificateValidatorTest.java      self-test
├── CHANGELOG.md
├── LICENSE                           Apache License 2.0
└── NOTICE                            attribution and trademarks
```

## Authorship

The code and documentation were generated by **Claude Opus 5.5** (AI model
`claude-opus-5-5`, Anthropic). **Klaus Martinschitz** commissioned, reviewed, tested and
validated them as co-author.

## License

Licensed under the [Apache License, Version 2.0](LICENSE); see also [NOTICE](NOTICE).

Apple, iOS, iPadOS and macOS are trademarks of Apple Inc. EJBCA and Keyfactor are trademarks
of Keyfactor, Inc. This project is not affiliated with, endorsed by or sponsored by Apple Inc.
or Keyfactor, Inc.
