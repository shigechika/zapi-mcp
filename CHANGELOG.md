# Changelog

## [0.15.1](https://github.com/shigechika/zapi-mcp/compare/v0.15.0...v0.15.1) (2026-12-02)


### Bug Fixes

* sync the smoke-test engine ([#102](https://github.com/shigechika/zapi-mcp/issues/102)) ([ea7b58a](https://github.com/shigechika/zapi-mcp/commit/ea7b58a2daf8b0b257e30f3d9b7a101d8a295830))

## [0.15.0](https://github.com/shigechika/zapi-mcp/compare/v0.14.0...v0.15.0) (2026-11-14)


### Features

* drop Python 3.10 (EOL) and add Python 3.15 support ([#96](https://github.com/shigechika/zapi-mcp/issues/96)) ([3ee763b](https://github.com/shigechika/zapi-mcp/commit/3ee763bd0a4194ef04dfa05fff75b2e5ef2690aa))

## [0.14.0](https://github.com/shigechika/zapi-mcp/compare/v0.13.0...v0.14.0) (2026-10-18)


### Features

* hide problems on disabled triggers, hosts and items, as the frontend does ([#91](https://github.com/shigechika/zapi-mcp/issues/91)) ([70f48af](https://github.com/shigechika/zapi-mcp/commit/70f48afe41f021a09d650b7b2ca0b3d28ca6905f))

## [0.13.0](https://github.com/shigechika/zapi-mcp/compare/v0.12.0...v0.13.0) (2026-10-14)


### Features

* accept ZABBIX_API_TOKEN instead of ZABBIX_USER/ZABBIX_PASSWORD ([#90](https://github.com/shigechika/zapi-mcp/issues/90)) ([06441fa](https://github.com/shigechika/zapi-mcp/commit/06441fa0b004e29f99ac44acb136e5579659009f))
* add ZABBIX_READ_ONLY and MCP tool annotations ([#88](https://github.com/shigechika/zapi-mcp/issues/88)) ([89a1e68](https://github.com/shigechika/zapi-mcp/commit/89a1e68a72a3f1efe6d19fd1102943185d3cf1f2))

## [0.12.0](https://github.com/shigechika/zapi-mcp/compare/v0.11.0...v0.12.0) (2026-09-29)


### Features

* require mcp 2.x (MCPServer) and drop 1.x support ([#82](https://github.com/shigechika/zapi-mcp/issues/82)) ([0702088](https://github.com/shigechika/zapi-mcp/commit/07020880d4199fa164fe4ba86c90111c8ed96200))

## [0.11.0](https://github.com/shigechika/zapi-mcp/compare/v0.10.0...v0.11.0) (2026-09-04)


### Features

* **server:** show host name in get_problems/daily_brief problem lines ([#78](https://github.com/shigechika/zapi-mcp/issues/78)) ([8ecab50](https://github.com/shigechika/zapi-mcp/commit/8ecab50ecbab88dab2948bf964f31d96067a8fba))

## [0.10.0](https://github.com/shigechika/zapi-mcp/compare/v0.9.2...v0.10.0) (2026-08-15)


### Features

* package the server as a Claude Code plugin ([#72](https://github.com/shigechika/zapi-mcp/issues/72)) ([97d55f0](https://github.com/shigechika/zapi-mcp/commit/97d55f0e048c7e132a41132166f8354c25b59469))

## [0.9.2](https://github.com/shigechika/zapi-mcp/compare/v0.9.1...v0.9.2) (2026-08-11)


### Bug Fixes

* add explicit workflow permissions to ci.yml and release.yml ([#66](https://github.com/shigechika/zapi-mcp/issues/66)) ([03e510c](https://github.com/shigechika/zapi-mcp/commit/03e510cd909e9f758be87b79c7d8f612c72b0230))

## [0.9.1](https://github.com/shigechika/zapi-mcp/compare/v0.9.0...v0.9.1) (2026-08-11)


### Bug Fixes

* bump cryptography to 50.0.0 (GHSA PKCS[#7](https://github.com/shigechika/zapi-mcp/issues/7) Bleichenbacher oracle) ([#68](https://github.com/shigechika/zapi-mcp/issues/68)) ([5e0a8da](https://github.com/shigechika/zapi-mcp/commit/5e0a8dad8435618611318f1f320eb7a07acd4e16))

## [0.9.0](https://github.com/shigechika/zapi-mcp/compare/v0.8.0...v0.9.0) (2026-08-11)


### Features

* add get_maintenance_windows tool and In Maintenance brief section ([#63](https://github.com/shigechika/zapi-mcp/issues/63)) ([628df0b](https://github.com/shigechika/zapi-mcp/commit/628df0b1aad8089d35163b86c26a71279be32699))

## [0.8.0](https://github.com/shigechika/zapi-mcp/compare/v0.7.0...v0.8.0) (2026-08-10)


### Features

* add set_maintenance tool (location tag or explicit host names) ([#57](https://github.com/shigechika/zapi-mcp/issues/57)) ([772c33a](https://github.com/shigechika/zapi-mcp/commit/772c33a5c2f8be4c229b0e04afc03b6421f4294e))

## [0.7.0](https://github.com/shigechika/zapi-mcp/compare/v0.6.3...v0.7.0) (2026-08-08)


### Features

* add pr-gate.yml admission control caller ([#55](https://github.com/shigechika/zapi-mcp/issues/55)) ([12674e7](https://github.com/shigechika/zapi-mcp/commit/12674e7c5289939c142679325e5ec68b9fcc8961))

## [0.6.3](https://github.com/shigechika/zapi-mcp/compare/v0.6.2...v0.6.3) (2026-08-06)


### Bug Fixes

* **deps:** ignore mcp major version updates in Dependabot ([#50](https://github.com/shigechika/zapi-mcp/issues/50)) ([a11c16b](https://github.com/shigechika/zapi-mcp/commit/a11c16b49557bc78b39cad51e1946a25bceeb1da))

## [0.6.2](https://github.com/shigechika/zapi-mcp/compare/v0.6.1...v0.6.2) (2026-07-31)


### Bug Fixes

* **deps:** cap the MCP SDK below v2 ([#45](https://github.com/shigechika/zapi-mcp/issues/45)) ([045a971](https://github.com/shigechika/zapi-mcp/commit/045a971ed5ade6eba40e0098004cc33d07367ada))

## [0.6.1](https://github.com/shigechika/zapi-mcp/compare/v0.6.0...v0.6.1) (2026-07-27)


### Bug Fixes

* **ci:** read AI-review guidance from the base revision, drop the checkout ([#43](https://github.com/shigechika/zapi-mcp/issues/43)) ([3d58111](https://github.com/shigechika/zapi-mcp/commit/3d5811147ba79b550848c2b2a434c52a63670a8d))
* sync the smoke-test engine ([#40](https://github.com/shigechika/zapi-mcp/issues/40)) ([22c7c1a](https://github.com/shigechika/zapi-mcp/commit/22c7c1a11a61b88db0b062a9f57c25b812efa4d1))

## [0.6.0](https://github.com/shigechika/zapi-mcp/compare/v0.5.2...v0.6.0) (2026-07-26)


### Features

* live smoke test that exercises every registered tool ([#35](https://github.com/shigechika/zapi-mcp/issues/35)) ([f9c410e](https://github.com/shigechika/zapi-mcp/commit/f9c410e96caad7b43f8f356758e401d6b7c92211))


### Bug Fixes

* sync the smoke-test engine and unwrap the --stdio result ([#38](https://github.com/shigechika/zapi-mcp/issues/38)) ([ba9cc15](https://github.com/shigechika/zapi-mcp/commit/ba9cc15ff3166d1a5d9a1b237a6c662e6a152000))

## [0.5.2](https://github.com/shigechika/zapi-mcp/compare/v0.5.1...v0.5.2) (2026-07-05)


### Bug Fixes

* exit cleanly on ^C instead of dumping an anyio teardown traceback ([#16](https://github.com/shigechika/zapi-mcp/issues/16)) ([338c73f](https://github.com/shigechika/zapi-mcp/commit/338c73fd79543f16fab064984b509c3aeeabe945))

## [0.5.1](https://github.com/shigechika/zapi-mcp/compare/v0.5.0...v0.5.1) (2026-07-05)


### Bug Fixes

* pin categories.ini reads to UTF-8 (fixes Windows CI failure) ([#15](https://github.com/shigechika/zapi-mcp/issues/15)) ([5c037d5](https://github.com/shigechika/zapi-mcp/commit/5c037d593d7823e41f4c081870d8a77fcd533bc0))
* pre-public cleanup (docs parity, error handling, LICENSE name order) ([#14](https://github.com/shigechika/zapi-mcp/issues/14)) ([d6a62f4](https://github.com/shigechika/zapi-mcp/commit/d6a62f4b8036cf7d724a768c2eca212514de4a98))

## [0.5.0](https://github.com/shigechika/zapi-mcp/compare/v0.4.0...v0.5.0) (2026-06-04)


### Features

* depend on zapi-lib for the Zabbix client ([#9](https://github.com/shigechika/zapi-mcp/issues/9)) ([73b6741](https://github.com/shigechika/zapi-mcp/commit/73b674148fea3aec0bdfeb8511896c0b1126184a))

## [0.4.0](https://github.com/shigechika/zapi-mcp/compare/v0.3.0...v0.4.0) (2026-06-04)


### Features

* support below-threshold flagging in daily_brief categories ([#7](https://github.com/shigechika/zapi-mcp/issues/7)) ([c9500c7](https://github.com/shigechika/zapi-mcp/commit/c9500c77600ecd4dce825cdd532dd4b31539ae88))

## [0.3.0](https://github.com/shigechika/zapi-mcp/compare/v0.2.0...v0.3.0) (2026-06-04)


### Features

* add health_check tool ([#4](https://github.com/shigechika/zapi-mcp/issues/4)) ([be1d685](https://github.com/shigechika/zapi-mcp/commit/be1d685ec04213242278929ba3f6809ed9b45c21))
* add ZapiClient.set_host_tag for upserting host tags ([#5](https://github.com/shigechika/zapi-mcp/issues/5)) ([396c68f](https://github.com/shigechika/zapi-mcp/commit/396c68ff001f59d85c0f03f3bd9a88479bbe0008))

## 0.2.0 (2026-06-01)

> Note: git history was reset before this repository was made public, so the
> per-commit and pull-request links from the original 0.2.0 entry no longer
> resolve and have been removed. The change summary below is unchanged.


### Features

* add --brief CLI flag (print daily_brief and exit)
* recency-focused, total-aware Active Problems in daily_brief
* recency-focused, total-aware get_problems + configurable fetch cap
* substring item-key matching, value rounding, brief item cap


### Bug Fixes

* address adversarial review findings
