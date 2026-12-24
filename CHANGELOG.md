# Changelog

Every notable change to `@kuutti-ry/tunnistus-oidc`, newest first, in the shape of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html), `0.y.z` until the API has settled against Telia's production service. A release is the tag `vX.Y.Z` on this repository (`RELEASING.md`). The package is unofficial: written by Kuutti ry, not by Telia.

## [Unreleased]

## [0.1.3] - 2026-12-24

The library's code is 0.1.2's: `dist/` differs in one comment. What changes for a consumer is the releases it asks for.

### Changed

- `jose` `^6.3.1` instead of `^6.2.12`, and `openid-client` `^6.9.1` instead of `^6.8.8`.
- The repository builds and tests with TypeScript 7.1, Vitest 5.1.2, fast-check 4.11.1 and Biome 2.6.12.

### Security

- `zod` `^4.6.7` instead of `^4.6.5`: below 4.6.6 a large constrained collection could exhaust memory while it was validated ([GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5)). The kit validates the broker's discovery document with it.
- The optional `hono` peer, which only `@kuutti-ry/tunnistus-oidc/testing` needs, asks for `^4.13.26` instead of `^4.13.14`: the releases between them fix several advisories, the last of them [GHSA-fchq-xxfc-3c5m](https://github.com/advisories/GHSA-fchq-xxfc-3c5m).

### Fixed

- `check:tarball` digests the tarball right after `pnpm pack` and compares it once the consumer run has passed, in its own memory, and `publish.yml` holds the artifact and then the registry's `dist.integrity` to that digest. The consumer run installs the dependencies from the registry and runs them with the check's own file access, so a bad release among them could have put another file under the tarball's name before the publish job uploaded it by that name. Found by the security audit of 2026-11-06 ([kuutti-ry/kumpa-app#609](https://github.com/kuutti-ry/kumpa-app/issues/609)); nothing of the library changed.

## [0.1.2] - 2026-11-04

Nothing of the library changed: `dist/` is 0.1.1's, byte for byte, built from the same sources.

### Changed

- The optional `hono` peer dependency, which only `@kuutti-ry/tunnistus-oidc/testing` needs, asks for `^4.13.14` instead of `^4.13.13`.

### Fixed

- `publish.yml`: after publishing, the check that the version is on the registry waits for up to ten minutes and ends with a warning rather than a failure if the registry is slower, since `npm publish` has already printed the version it accepted; 0.1.1's job went red after a successful publish.
- The repository's pnpm is 12.16.1. 12.4.1 refused the command Dependabot runs for a transitive package, so a security alert on one could open no pull request.

## [0.1.1] - 2026-10-23

The first release published by the workflow (`RELEASING.md`): npm trusted publishing, with provenance naming this repository, `publish.yml` and the commit. 0.1.0 was published by hand, since npm registers a trusted publisher only on a package that exists. Nothing of the library changed: `dist/` is 0.1.0's, built from the same sources.

### Fixed

- `publish.yml`: after publishing, the check that the version is on the registry asks again for up to two minutes, since the registry can take a moment to show a version it has accepted; before, that could fail a job whose publish had succeeded.

## [0.1.0] - 2026-10-22

The first release: the client [Kuutti](https://github.com/kuutti-ry/kumpa-app) has run against Telia's pre-production bed since 2026-10-08, taken out of the application on that day (its ADR-017), hardened since, and given this repository of its own on 2026-10-22; the history came with it.

### Added

- `createTunnistusClient(options)`: the OpenID Connect client in Telia Tunnistus's dialect, as the integration guide v2.36 specifies it: a signed request object (RS256, `typ: JWT`, ten minutes, `acr_values` mandatory under Traficom 213/2023 S), `private_key_jwt` at the token endpoint with `aud` = the token endpoint, and an ID token that must arrive as a JWE (RSA-OAEP with A128CBC-HS256 or A128GCM) encrypted to the `enc` key, signed by Telia and verified against the issuer's JWKS, which is read by URL and never pinned, so a rotated key is picked up without a restart. `startLogin` takes `state`, `nonce`, `uiLocales` (sent as `ui_locales`) and `prompt`; `completeLogin` returns every FTN claim typed (`FtnIdentity`) and throws `TunnistusError` with a reason and nothing of the person. The `plain` dialect runs the same client against a local mock over http.
- Refusals before the broker is asked: the Telia dialect without both keys or without a level, a key that is not RSA of 2048 bits or more, Telia's host over http, on another port or in the plain dialect. Refusal of the broker's document: one on Telia's host that does not offer `private_key_jwt`. Refusals of the answer: an ID token in the clear, without `auth_time`, with another nonce or audience, signed by a key the JWKS does not hold, at a level other than the one asked for, or without the personal identity code.
- `discoverProvider(issuer)`: the provider metadata, validated, the issuer checked character for character.
- `keyIdOf(pem)` and `publicJwk(pem, use)`: the RFC 7638 thumbprint Telia names the `enc` key by in every JWE header, and the JWK to register.
- `@kuutti-ry/tunnistus-oidc/hetu`: the Finnish personal identity code: parse, every century sign of the 2023 reform, the check character, the reason a code is refused, age from year and month, and a generator for seeds and tests. It never derives legal sex.
- `@kuutti-ry/tunnistus-oidc/testing`: `fakeTelia()`, the broker as the guide describes it, in process, checking every requirement and able to misbehave on purpose. Needs `hono`.
