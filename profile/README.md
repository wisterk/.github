<div align="center">

# Wisterk

**Building a secure, open digital ecosystem.**

[![Website](https://img.shields.io/badge/wisterk.me-8b5cf6?style=flat&logo=googlechrome&logoColor=white)](https://wisterk.me)
[![GitHub](https://img.shields.io/badge/Open%20Source-181717?style=flat&logo=github&logoColor=white)](https://github.com/wisterk)
[![Maven Central](https://img.shields.io/maven-central/v/me.wisterk/wipher?label=Maven%20Central&color=38bdf8)](https://central.sonatype.com/namespace/me.wisterk)

</div>

---

Wisterk is a growing ecosystem of interconnected services and open-source tools, built around a centralized identity layer and designed with privacy and security at its core.

## What we do

**Platform** — a workspace with centralized identity, music streaming, and more services coming. One account, all products, seamless SSO.

**Open Source** — production-ready libraries published to Maven Central, free to use in commercial and personal projects.

## Ecosystem

| Service | Description | Status |
|---|---|---|
| **[Wisterk ID](https://id.wisterk.me)** | Centralized identity provider — OAuth 2.0 / OpenID Connect, SSO, 2FA, external auth | Live |
| **[Wisterk Music](https://music.wisterk.me)** | Music streaming platform — playlists, charts, audio quality settings, artist pages | Live |
| **WID Admin** | Administration panel — user management, audit logs, system configuration | Live |

## Open Source Libraries

### Wipher

End-to-end encryption library for Java 21+. The same protocol model used by Signal and WhatsApp — as a simple, embeddable API.

```xml
<dependency>
    <groupId>me.wisterk</groupId>
    <artifactId>wipher</artifactId>
    <version>1.0.0</version>
</dependency>
```

X25519 key exchange, AES-256-GCM, HKDF key derivation, group sender keys, streaming encryption. Zero dependencies.

**[Repository](https://github.com/wisterk/wipher)** · **[Maven Central](https://central.sonatype.com/artifact/me.wisterk/wipher)**

## Tech Stack

Java 21, Spring Boot, PostgreSQL, Redis, MinIO (S3), Docker, vanilla JS.

## Links

- **Website:** [wisterk.me](https://wisterk.me)
- **Identity:** [id.wisterk.me](https://id.wisterk.me)
- **Music:** [music.wisterk.me](https://music.wisterk.me)
- **Maven Central:** [me.wisterk](https://central.sonatype.com/namespace/me.wisterk)
