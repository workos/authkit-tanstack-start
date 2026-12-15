# Changelog

## [0.12.2](https://github.com/workos/authkit-tanstack-start/compare/v0.12.1...v0.12.2) (2026-12-15)


### Bug Fixes

* **client:** decode JWT claims as UTF-8 ([#141](https://github.com/workos/authkit-tanstack-start/issues/141)) ([ab820fe](https://github.com/workos/authkit-tanstack-start/commit/ab820feab11f816331613dcf4164a0ba71104164))
* **deps:** bump @workos/authkit-session to ^0.9.2 ([#142](https://github.com/workos/authkit-tanstack-start/issues/142)) ([0d887a2](https://github.com/workos/authkit-tanstack-start/commit/0d887a20fc2af241865f014c6d39ebfc468d0a14))
* **deps:** bump @workos/authkit-session to ^0.9.3 ([#152](https://github.com/workos/authkit-tanstack-start/issues/152)) ([1bd9983](https://github.com/workos/authkit-tanstack-start/commit/1bd9983f5a6980bbb3c51e4cd508b7d8ee3d2890))

## [0.12.1](https://github.com/workos/authkit-tanstack-start/compare/v0.12.0...v0.12.1) (2026-11-12)


### Bug Fixes

* **client:** bound stalled token requests with a timeout ([#137](https://github.com/workos/authkit-tanstack-start/issues/137)) ([69b3e14](https://github.com/workos/authkit-tanstack-start/commit/69b3e14c83475a2cf532aa94ac88a238c7ab02a8))
* **deps:** Bump @workos/authkit-session to ^0.9.1 ([#131](https://github.com/workos/authkit-tanstack-start/issues/131)) ([0e32c2d](https://github.com/workos/authkit-tanstack-start/commit/0e32c2da58700aeb3979ad1035e81b9ffc805d87))
* **deps:** support @workos-inc/node 12 ([#132](https://github.com/workos/authkit-tanstack-start/issues/132)) ([a862de9](https://github.com/workos/authkit-tanstack-start/commit/a862de953db218fb4e389f9bd2bff76d5fc8ede2))

## [0.12.0](https://github.com/workos/authkit-tanstack-start/compare/v0.11.1...v0.12.0) (2026-10-20)


### Features

* support keyless PKCE public clients ([#127](https://github.com/workos/authkit-tanstack-start/issues/127)) ([3222729](https://github.com/workos/authkit-tanstack-start/commit/3222729f9f44de55fc6e7fecdad7fabe5ce44505))


### Bug Fixes

* align Node engine with TanStack Start minimum ([#121](https://github.com/workos/authkit-tanstack-start/issues/121)) ([c19b44f](https://github.com/workos/authkit-tanstack-start/commit/c19b44fe8718f389105994bdd7095fd840054f43))
* **client:** stop the token refresh loop when the browser clock runs ahead ([#129](https://github.com/workos/authkit-tanstack-start/issues/129)) ([1321871](https://github.com/workos/authkit-tanstack-start/commit/1321871c46fd5d9104d688e0c368890359643fe7))

## [0.11.1](https://github.com/workos/authkit-tanstack-start/compare/v0.11.0...v0.11.1) (2026-09-15)


### Bug Fixes

* source client access tokens from the session ([#115](https://github.com/workos/authkit-tanstack-start/issues/115)) ([2bb84c2](https://github.com/workos/authkit-tanstack-start/commit/2bb84c202b2556b62895426e725dcc23679eacfb))

## [0.11.0](https://github.com/workos/authkit-tanstack-start/compare/v0.10.1...v0.11.0) (2026-06-28)


### Features

* add recent-auth checking (checkRecentAuth + useRecentAuth) ([#112](https://github.com/workos/authkit-tanstack-start/issues/112)) ([98a3b01](https://github.com/workos/authkit-tanstack-start/commit/98a3b01d6e4d7e242f3da17f2178fa6b8304b553))

## [0.10.1](https://github.com/workos/authkit-tanstack-start/compare/v0.10.0...v0.10.1) (2026-06-24)


### Bug Fixes

* update User test mocks for @workos-inc/node 10.4.0 (unblock publish) ([#110](https://github.com/workos/authkit-tanstack-start/issues/110)) ([4d91303](https://github.com/workos/authkit-tanstack-start/commit/4d913039ff207cb4bc6c3099faab6d2b6a51b275))

## [0.10.0](https://github.com/workos/authkit-tanstack-start/compare/v0.9.1...v0.10.0) (2026-06-24)


### ⚠ BREAKING CHANGES

* requires @workos-inc/node >=10.4.0 and Node >=22.11.

### Bug Fixes

* require @workos-inc/node &gt;=10.4.0 (eventemitter3 Vite dev crash [#106](https://github.com/workos/authkit-tanstack-start/issues/106)) ([#107](https://github.com/workos/authkit-tanstack-start/issues/107)) ([424a712](https://github.com/workos/authkit-tanstack-start/commit/424a71277e466f3c40e2bf8eabaa52fe65608244))
* scope getOrganization lookup to the authenticated session ([#108](https://github.com/workos/authkit-tanstack-start/issues/108)) ([61716ef](https://github.com/workos/authkit-tanstack-start/commit/61716ef3dec92119284f38920c2259e89a5cbe02))

## [0.9.1](https://github.com/workos/authkit-tanstack-start/compare/v0.9.0...v0.9.1) (2026-06-16)


### Bug Fixes

* evict stale PKCE verifier cookies to prevent HTTP 431 ([#76](https://github.com/workos/authkit-tanstack-start/issues/76)) ([#104](https://github.com/workos/authkit-tanstack-start/issues/104)) ([1c77259](https://github.com/workos/authkit-tanstack-start/commit/1c7725926085d70514ec29e27eb48c51fcb22f2d))
* lazy-import @workos/authkit-session in authkit-loader ([#93](https://github.com/workos/authkit-tanstack-start/issues/93)) ([c66a2bc](https://github.com/workos/authkit-tanstack-start/commit/c66a2bcdf3e071178e7d62efbae1644de9c8b4bb))

## [0.9.0](https://github.com/workos/authkit-tanstack-start/compare/v0.8.6...v0.9.0) (2026-06-15)


### ⚠ BREAKING CHANGES

* requires @tanstack/react-start >=1.168.25, where createServerFn().validator() exists. Consumers on older TanStack Start versions must upgrade.

### Bug Fixes

* use createServerFn().validator() instead of deprecated inputValidator ([#101](https://github.com/workos/authkit-tanstack-start/issues/101)) ([f74fb28](https://github.com/workos/authkit-tanstack-start/commit/f74fb283ed754793d2bb1f45683b87e93c9bcef1))

## [0.8.6](https://github.com/workos/authkit-tanstack-start/compare/v0.8.5...v0.8.6) (2026-06-11)


### Bug Fixes

* export getAuthKitContext as the public auth context accessor ([#98](https://github.com/workos/authkit-tanstack-start/issues/98)) ([ab38565](https://github.com/workos/authkit-tanstack-start/commit/ab3856527b5f916da985aaf3e8a7f2d485b703eb))

## [0.8.5](https://github.com/workos/authkit-tanstack-start/compare/v0.8.4...v0.8.5) (2026-06-04)


### Bug Fixes

* update to authkit-session@0.5.3 ([#96](https://github.com/workos/authkit-tanstack-start/issues/96)) ([d8acfc0](https://github.com/workos/authkit-tanstack-start/commit/d8acfc097698f1cc8ce787b75c5bd7c19095676c))

## [0.8.4](https://github.com/workos/authkit-tanstack-start/compare/v0.8.3...v0.8.4) (2026-06-02)


### Bug Fixes

* **client:** remove useNavigate from AuthKitProvider to avoid SSR warning ([#59](https://github.com/workos/authkit-tanstack-start/issues/59)) ([85a288e](https://github.com/workos/authkit-tanstack-start/commit/85a288ea631925b8d67d14a9ddfd384d913dd83e)), closes [#57](https://github.com/workos/authkit-tanstack-start/issues/57)

## [0.8.3](https://github.com/workos/authkit-tanstack-start/compare/v0.8.2...v0.8.3) (2026-05-15)


### Bug Fixes

* eliminate middleware bundle leak via lazy dynamic import ([#85](https://github.com/workos/authkit-tanstack-start/issues/85)) ([b9a9592](https://github.com/workos/authkit-tanstack-start/commit/b9a95926d20d486b6db3dda2d64a9ea4d8b22660))

## [0.8.2](https://github.com/workos/authkit-tanstack-start/compare/v0.8.1...v0.8.2) (2026-05-08)


### Bug Fixes

* align scheduled refresh buffer with isExpiring buffer ([#80](https://github.com/workos/authkit-tanstack-start/issues/80)) ([de3ea6e](https://github.com/workos/authkit-tanstack-start/commit/de3ea6e6c4430f58196a2382ebbf733c99630ca5))

## [0.8.1](https://github.com/workos/authkit-tanstack-start/compare/v0.8.0...v0.8.1) (2026-05-04)


### Bug Fixes

* add explicit types to implicit any params in server spec ([#78](https://github.com/workos/authkit-tanstack-start/issues/78)) ([92526e8](https://github.com/workos/authkit-tanstack-start/commit/92526e8a6ba4bea7e7c6f2ddc3e9b01aad570301))

## [0.8.0](https://github.com/workos/authkit-tanstack-start/compare/v0.7.0...v0.8.0) (2026-05-01)


### Features

* **callback:** centralize logging and add errorRedirectUrl option ([dcc9788](https://github.com/workos/authkit-tanstack-start/commit/dcc97882957fca41178d789e737f6ed987bebaef))


### Bug Fixes

* eliminate server-side bundle leak via lazy handler bodies ([#75](https://github.com/workos/authkit-tanstack-start/issues/75)) ([df41d22](https://github.com/workos/authkit-tanstack-start/commit/df41d221204e255f91838e6d33ee594a10abf8b6))

## [0.7.0](https://github.com/workos/authkit-tanstack-start/compare/v0.6.0...v0.7.0) (2026-04-24)


### ⚠ BREAKING CHANGES

* **pkce:** each OAuth flow now requires a per-flow verifier cookie set at sign-in time, bound to the URL `state` parameter. Flows that reach the callback without first passing through this adapter's sign-in route fail with PKCECookieMissingError (500).

### Features

* **pkce:** per-flow PKCE verifier cookies ([7716182](https://github.com/workos/authkit-tanstack-start/commit/771618240e57817ed295f8aa295ca549b06c32aa))


### Bug Fixes

* use WORKOS_REDIRECT_URI from env when option not provided ([#52](https://github.com/workos/authkit-tanstack-start/issues/52)) ([d249d00](https://github.com/workos/authkit-tanstack-start/commit/d249d0051426c29e19ec7dc89c8b7eb50afabdc0)), closes [#51](https://github.com/workos/authkit-tanstack-start/issues/51)

## [0.6.0](https://github.com/workos/authkit-tanstack-start/compare/v0.5.0...v0.6.0) (2026-04-09)


### Features

* add Impersonation component ([#54](https://github.com/workos/authkit-tanstack-start/issues/54)) ([c6a48b8](https://github.com/workos/authkit-tanstack-start/commit/c6a48b837486352a71254b891f9174294195560b))


### Bug Fixes

* **session:** use auth context refresh token instead of stale request cookie ([#55](https://github.com/workos/authkit-tanstack-start/issues/55)) ([b2f0397](https://github.com/workos/authkit-tanstack-start/commit/b2f0397e15966c43a602770e2bdbc4dfe19ebe71)), closes [#53](https://github.com/workos/authkit-tanstack-start/issues/53)
