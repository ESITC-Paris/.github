# ESITC Paris

Open-source work of the IT department of [ESITC Paris](https://www.esitc-paris.fr/),
a French engineering school. We publish the container images we run
ourselves: built from upstream source, signed, and rebuilt automatically when
upstream or a base image changes.

## Projects

### [unbound-distroless](https://github.com/ESITC-Paris/unbound-distroless)

The [Unbound](https://nlnetlabs.nl/projects/unbound/) DNS resolver on a
distroless base: no shell, no package manager, non-root, DNSSEC-validating.
Built for `linux/amd64` and `linux/arm64`, signed with cosign, shipped with an
SBOM and a provenance attestation. An optional sidecar, `unbound-autoupdate`,
keeps a running resolver on the latest verified image.

```bash
docker pull ghcr.io/esitc-paris/unbound-distroless
docker pull esitcparis/unbound-distroless
```

[Source](https://github.com/ESITC-Paris/unbound-distroless) ·
[Docker Hub](https://hub.docker.com/r/esitcparis/unbound-distroless) ·
[GHCR](https://github.com/ESITC-Paris/unbound-distroless/pkgs/container/unbound-distroless) ·
MIT

### [samba-ad-dc](https://github.com/ESITC-Paris/samba-ad-dc)

A Samba Active Directory Domain Controller image, built from verified
upstream source with Samba's bundled Heimdal Kerberos. Every supported
upstream stable branch is built, each image signed with an SBOM and a
provenance attestation. **Pre-release: no image is published yet.**

[Source](https://github.com/ESITC-Paris/samba-ad-dc) · Apache-2.0

## Security

Each repository has a `SECURITY.md` describing how to report a
vulnerability privately.
