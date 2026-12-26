# VRP Cryptographic Signing and Evidence Integrity

Author and Architect: Vitalijus Riabovas

## Signing Identity

Algorithm: SSH Ed25519

Public verification key: VRP-SIGNING.pub

Expected fingerprint:

SHA256:nTtJHj7nsFZ1CIDsnIB5aoBi/41wf3GPPatCK8l56E0

The private signing key is not distributed.

## Document Integrity

IP-MANIFEST.sha256 contains SHA-256 digests of selected
public intellectual property, security, and provenance
documents.

IP-MANIFEST.sha256.sig authenticates the manifest
using the SSH signature namespace vrp-public-ip.

Verify file integrity:

    sha256sum -c IP-MANIFEST.sha256

Verify the public key fingerprint:

    ssh-keygen -lf VRP-SIGNING.pub

Create an allowed-signers file outside the repository:

    printf 'vrp-signing %s\n' "$(cat VRP-SIGNING.pub)" > /tmp/vrp-allowed-signers

Verify the manifest signature:

    ssh-keygen -Y verify \
      -f /tmp/vrp-allowed-signers \
      -I vrp-signing \
      -n vrp-public-ip \
      -s IP-MANIFEST.sha256.sig \
      < IP-MANIFEST.sha256

Use a private writable temporary directory instead of
/tmp where required by the operating environment.

## Trust Boundary

Obtain the expected signing fingerprint through an
independently trusted channel before relying on signatures.

A key published alongside a signature is not, by itself,
an independent proof of the signer's legal identity.

## Git History

New commits may be cryptographically signed.

Historical unsigned commits remain unchanged.

GitHub verification status must be established separately
for each applicable signed commit.

## Limitations

Cryptographic signatures authenticate signed content
relative to a trusted key.

SHA-256 manifests support integrity verification.

Neither independently proves legal ownership, priority,
trusted publication time, protocol correctness, or the
truth of every technical claim.

See PROVENANCE.md and LEGAL_NOTICE.md.
