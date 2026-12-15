---
title: Requirements
taxonomy:
    category: docs
---

## Working with Firewalls
Hosted Mender endpoints are reachable over both IPv4 and IPv6 (dual-stack). Devices, APIs,
and browser clients can connect using either protocol; no configuration changes are required.

The following URLs and access types need outgoing permissions in firewalls in order for Mender to work correctly:

[ui-tabs position="top-left" active="0" theme="default" ]
[ui-tab title="Hosted Mender US"]

**Hosted Mender access**: Devices, APIs and browser access
* `https://hosted.mender.io`
* `https://*.hosted.mender.io`

**Artifact storage access**: Devices, APIs and browser access
* `https://s3.amazonaws.com/hosted-mender-artifacts`
* `https://hosted-mender-artifacts.s3.amazonaws.com`
* `https://c271964d41749feb10da762816c952ee.r2.cloudflarestorage.com`

[/ui-tab]
[ui-tab title="Hosted Mender EU"]

**Hosted Mender access**: Devices, APIs and browser access
* `https://eu.hosted.mender.io`
* `https://*.eu.hosted.mender.io`

**Artifact storage access**: Devices, APIs and browser access
* `https://mender.blob.core.windows.net/artifacts`
* `https://c271964d41749feb10da762816c952ee.r2.cloudflarestorage.com`

[/ui-tab]
[ui-tab title="on-premise installation"]

**Mender access**: Devices, APIs and browser access
* `https://mender.example.com` - Use the same address you specify it in the [Server Installation Section](../../10.Server-installation/)

**Artifact storage access**: Devices, APIs and browser access

[ui-tabs position="top-left" active="0" theme="default" ]
[ui-tab title="Amazon S3"]
Permit access to the following URLs:
* `https://s3.amazonaws.com/<my-example-artifact-storage>` - Amazon S3 Path-style request
* `https://<my-example-artifact-storage>.s3.amazonaws.com` - Amazon S3 Virtual-hosted-style request
[/ui-tab]
[ui-tab title="Storage Proxy"]
Permit access to your 
Storage proxy URL defined in [Storage Setup Section](../../10.Server-installation/04.Production-installation-with-kubernetes/02.Storage/docs.md)
* `https://artifacts.example.com` or simply:
* `https://mender.example.com`
[/ui-tab]
[/ui-tabs]

[/ui-tab]
[/ui-tabs]


## Amazon S3 IAM policies

!!! Only required for on-premise installation

A minimum policy set to use an Amazon S3 bucket to store Mender Artifacts is:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "s3:GetAccessPoint",
                "s3:ListAllMyBuckets"
            ],
            "Effect": "Allow",
            "Resource": "*"
        },
        {
            "Action": [
                "s3:*"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::BUCKET-NAME"
        },
        {
            "Action": [
                "s3:*"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::BUCKET-NAME/*"
        },
    ]
}
```

## Root CAs used in hosted Mender

The following are the Root Certificate Authorities (CAs) that currently trust
the certificates of hosted Mender servers:

!!! The Fallback Root CA is the root hosted Mender switches to if the primary
!!! certificate authority becomes unavailable. Devices that do not use the
!!! operating system's Root CA store, such as microcontrollers, must trust the
!!! Root CA and the Fallback Root CA of the hosted Mender server, and the Root
!!! CAs of the Artifact storage they download from. The storage provider, not
!!! Mender, chooses the Artifact storage certificate and can change its Root CA
!!! at renewal.

[ui-tabs position="top-left" active="0" theme="default" ]
[ui-tab title="Hosted Mender US"]

**Hosted Mender access**: Devices, APIs and browser access
* `https://hosted.mender.io`
    * Root CA: Amazon Root CA 1 - [provider's information](https://www.amazontrust.com/repository/) - [PEM](AmazonRootCA1.pem) - [DER](AmazonRootCA1.cer) - [sha256](AmazonRootCA1.sha256)
        * Not Before: `May 25 12:00:00 2015 GMT`
        * Not After: `Dec 31 01:00:00 2037 GMT`
    * Fallback Root CA: ISRG Root X2 - [provider's information](https://letsencrypt.org/certificates/) - [PEM](isrgrootx2.pem) - [DER](isrgrootx2.der) - [sha256](isrgrootx2.sha256)
        * Not Before: `Sep 04 00:00:00 2020 GMT`
        * Not After: `Sep 17 16:00:00 2040 GMT`

**Artifact storage access**: Devices, APIs and browser access
* `https://s3.amazonaws.com/hosted-mender-artifacts`
    * Root CA: Amazon Root CA 1 - [provider's information](https://www.amazontrust.com/repository/) - [PEM](AmazonRootCA1.pem) - [DER](AmazonRootCA1.cer) - [sha256](AmazonRootCA1.sha256)
        * Not Before: `May 25 12:00:00 2015 GMT`
        * Not After: `Dec 31 01:00:00 2037 GMT`
* `https://hosted-mender-artifacts.s3.amazonaws.com`
    * Root CA: Amazon Root CA 1 - [provider's information](https://www.amazontrust.com/repository/) - [PEM](AmazonRootCA1.pem) - [DER](AmazonRootCA1.cer) - [sha256](AmazonRootCA1.sha256)
        * Not Before: `May 25 12:00:00 2015 GMT`
        * Not After: `Dec 31 01:00:00 2037 GMT`
* `https://c271964d41749feb10da762816c952ee.r2.cloudflarestorage.com`
    * Root CA: GTS Root R4 - [provider's information](https://pki.goog/repository/) - [PEM](r4.pem) - [DER](r4.crt) - [sha256](r4.sha256)
        * Not Before: `Jun 22 00:00:00 2016 GMT`
        * Not After: `Jun 22 23:59:59 2036 GMT`
        * May change by January 15, 2027, see the warning below.


[/ui-tab]
[ui-tab title="Hosted Mender EU"]

**Hosted Mender access**: Devices, APIs and browser access
* `https://eu.hosted.mender.io`
    * Root CA: ISRG Root X1 - [provider's information](https://letsencrypt.org/certificates/) - [PEM](isrgrootx1.pem) - [DER](isrgrootx1.der) - [sha256](isrgrootx1.sha256)
        * Not Before: `Jun 04 00:00:00 2015 GMT`
        * Not After: `Jun 04 23:59:59 2035 GMT`
    * Fallback Root CA: ISRG Root X2 - [provider's information](https://letsencrypt.org/certificates/) - [PEM](isrgrootx2.pem) - [DER](isrgrootx2.der) - [sha256](isrgrootx2.sha256)
        * Not Before: `Sep 04 00:00:00 2020 GMT`
        * Not After: `Sep 17 16:00:00 2040 GMT`


**Artifact storage access**: Devices, APIs and browser access
* `https://mender.blob.core.windows.net/artifacts`
    * Root CA: DigiCert Global Root G2 - [provider's information](https://www.digicert.com/kb/digicert-root-certificates.htm) - [PEM](DigiCertGlobalRootG2.crt.pem) - [DER](DigiCertGlobalRootG2.crt) - [sha256](DigiCertGlobalRootG2.sha256)
        * Not Before: `Aug 01 00:00:00 2013 GMT`
        * Not After: `Jan 15 23:59:59 2038 GMT`
* `https://c271964d41749feb10da762816c952ee.r2.cloudflarestorage.com`
    * Root CA: GTS Root R4 - [provider's information](https://pki.goog/repository/) - [PEM](r4.pem) - [DER](r4.crt) - [sha256](r4.sha256)
        * Not Before: `Jun 22 00:00:00 2016 GMT`
        * Not After: `Jun 22 23:59:59 2036 GMT`
        * May change by January 15, 2027, see the warning below.

[/ui-tab]
[/ui-tabs]

! Warning: The CA Chains are subject to change from the provider without notice
! for security reasons (renewal, revokation). Please ensure that your devices
! are able to update their Root CA store.  

! Warning: Cloudflare will reissue certificates that have a P-256 CA key in
! their chain by January 15, 2027. This includes the current Cloudflare R2
! certificate, and the new one may chain to a different root CA, which
! Cloudflare has not announced yet. We will update this page when the new root
! CA is known. Devices that trust only GTS Root R4 for artifact downloads may
! fail at that point.

!! We don't recommend pinning the Root CA in your devices.  

!!!! We do recommend using the Root CA store of the device's OS and keeping it up-to-date.

## TLS versions and cipher suites in hosted Mender

Hosted Mender accepts TLS 1.2 and TLS 1.3 only. SSL 2.0, SSL 3.0, TLS 1.0
and TLS 1.1 are disabled. Devices, APIs and browser clients must support
TLS 1.2 or later and at least one of the cipher suites listed below.

[ui-tabs position="top-left" active="0" theme="default" ]
[ui-tab title="Hosted Mender US"]

**Hosted Mender access**: `https://hosted.mender.io`

* Server certificate key: RSA 2048 bit
* TLS 1.3 cipher suites:
  * `TLS_AES_128_GCM_SHA256`
  * `TLS_AES_256_GCM_SHA384`
  * `TLS_CHACHA20_POLY1305_SHA256`
* TLS 1.2 cipher suites:
  * `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`
  * `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`
* Key exchange groups: `x25519`, `secp256r1`, `secp384r1`, `secp521r1`

[/ui-tab]
[ui-tab title="Hosted Mender EU"]

**Hosted Mender access**: `https://eu.hosted.mender.io`

* Server certificate key: RSA 2048 bit
* TLS 1.3 cipher suites:
  * `TLS_AES_128_GCM_SHA256`
  * `TLS_AES_256_GCM_SHA384`
  * `TLS_CHACHA20_POLY1305_SHA256`
* TLS 1.2 cipher suites:
  * `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`
  * `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`
  * `TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256`
  * `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA`
  * `TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA`
* Key exchange groups: `x25519`, `secp256r1`, `secp384r1`, `secp521r1`

[/ui-tab]
[/ui-tabs]

The storage provider (Amazon S3, Azure Blob Storage or Cloudflare R2)
controls the TLS versions and cipher suites of the artifact storage URLs,
not Mender.

! Warning: The accepted cipher suites can change for security reasons.
! Make sure your devices support TLS 1.3, or TLS 1.2 with an AES-GCM or
! ChaCha20-Poly1305 cipher suite.

