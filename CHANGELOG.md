# Changelog

## [0.6.6](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.6.5...v0.6.6) (2026-12-29)


### Bug Fixes

* **deps:** update rust crate jsonschema to 0.67 ([#26](https://github.com/baprx/zed-yaml-multi-schema/issues/26)) ([42fffc2](https://github.com/baprx/zed-yaml-multi-schema/commit/42fffc283e2ded2b17796057093f37604de2c802))

## [0.6.5](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.6.4...v0.6.5) (2026-12-12)


### Bug Fixes

* **deps:** update rust crate jsonschema to 0.63 ([#16](https://github.com/baprx/zed-yaml-multi-schema/issues/16)) ([bca7ffa](https://github.com/baprx/zed-yaml-multi-schema/commit/bca7ffa0d878949903ccc1886e995a2bba82bfb8))
* **deps:** update rust crate jsonschema to 0.64 ([#22](https://github.com/baprx/zed-yaml-multi-schema/issues/22)) ([ab79637](https://github.com/baprx/zed-yaml-multi-schema/commit/ab796377665a71c911ab0f45ea6b8a5c983c4725))

## [0.6.4](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.6.3...v0.6.4) (2026-10-05)


### Bug Fixes

* **deps:** update rust crate jsonschema to 0.52 ([#5](https://github.com/baprx/zed-yaml-multi-schema/issues/5)) ([6ba4eca](https://github.com/baprx/zed-yaml-multi-schema/commit/6ba4eca661848d807ba63357d224d71226c50671))
* **deps:** update rust crate jsonschema to 0.58 ([#8](https://github.com/baprx/zed-yaml-multi-schema/issues/8)) ([2d83987](https://github.com/baprx/zed-yaml-multi-schema/commit/2d83987d31ebe11155d78e8a644720c1e4842d5d))

## [0.6.3](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.6.2...v0.6.3) (2026-08-30)


### Bug Fixes

* make the comment marker more precise to avoid matching $schema anywhere in a comment ([b84845b](https://github.com/baprx/zed-yaml-multi-schema/commit/b84845b5593f8e58e7b26f61fa0fd15d2875934d))

## [0.6.2](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.6.1...v0.6.2) (2026-08-29)


### Bug Fixes

* replace deprecated crate serde_yaml with yaml_serde ([80730a4](https://github.com/baprx/zed-yaml-multi-schema/commit/80730a438193b4aa9cf597fb125f640f1d1d04ea))
* resolve nested external $refs in schemas via custom retriever ([68e61a5](https://github.com/baprx/zed-yaml-multi-schema/commit/68e61a5ed0ac0e670021c9016421e18c2f367af7))


### Performance Improvements

* cache compiled Validator per schema reference ([ecd0457](https://github.com/baprx/zed-yaml-multi-schema/commit/ecd045797eee79fcd82835ad1d0d2cae8f426ce1))

## [0.6.1](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.6.0...v0.6.1) (2026-08-28)


### Bug Fixes

* **deps:** update rust crate jsonschema to 0.50 ([3d43c29](https://github.com/baprx/zed-yaml-multi-schema/commit/3d43c295fb10d23cf344dbd12d0649ab841615fb))
* **deps:** update rust crate ureq to v3 ([24f3a0e](https://github.com/baprx/zed-yaml-multi-schema/commit/24f3a0eeb52a005013ca33a4e49829dfce12e4ac))
* **lsp:** adapt remote fetch to ureq 3 body API ([433064b](https://github.com/baprx/zed-yaml-multi-schema/commit/433064b07f853b889b64439543dd31867ae85dd0))
* **validator:** adapt to jsonschema 0.50 instance_path API change ([eae8dc6](https://github.com/baprx/zed-yaml-multi-schema/commit/eae8dc60e818a7bd5d6798070608a12138a6c6e9))

## [0.6.0](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.4.0...v0.6.0) (2026-08-28)


### Features

* auto-install LSP binary and restore dev extension build ([8ae4dde](https://github.com/baprx/zed-yaml-multi-schema/commit/8ae4dde3245d2387ffc3da25b5f0fe3ded18fd21))

## [0.4.0](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.3.0...v0.4.0) (2026-08-27)


### Features

* auto-trigger completions while typing YAML keys ([3989203](https://github.com/baprx/zed-yaml-multi-schema/commit/398920376a8d8952f54a03cba4255bc8656f820e))

## [0.3.0](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.2.2...v0.3.0) (2026-08-27)


### Features

* auto-trigger completions while typing YAML keys ([4e536b4](https://github.com/baprx/zed-yaml-multi-schema/commit/4e536b4777335f17d3564091a44f9cc5bb8dfbbb))

## [0.2.2](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.2.1...v0.2.2) (2026-08-26)


### Features

* filter already-present keys from completions to avoid duplicates ([6f427f5](https://github.com/baprx/zed-yaml-multi-schema/commit/6f427f5c9e5d25508b68f0c98da77a97392e6b6c))

## [0.2.1](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.2.0...v0.2.1) (2026-08-26)


### Bug Fixes

* underline full diagnostic line and drop trailing blank line from structure snippet ([da15754](https://github.com/baprx/zed-yaml-multi-schema/commit/da15754368b6e77a5d24950249a23774d1d9ef85))

## [0.2.0](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.1.1...v0.2.0) (2026-08-26)


### Features

* seed object structure via snippets, line-level diagnostics, and fix completion after sibling keys ([f305d86](https://github.com/baprx/zed-yaml-multi-schema/commit/f305d866d503facc7c6d82d8850891f5a9a9dee2))


### Bug Fixes

* emit valid LSP messages for diagnostics and completion kinds ([d8b9cdf](https://github.com/baprx/zed-yaml-multi-schema/commit/d8b9cdf0bba3a50f9e5b9431ae80334f91862d60))
* include jsonrpc 2.0 in LSP messages so Zed can deserialize them ([434b0f1](https://github.com/baprx/zed-yaml-multi-schema/commit/434b0f182bb3aef65b2715df30665d7ae58d6fc5))
* revalidate on textDocument/didChange so type errors appear while editing ([76ee698](https://github.com/baprx/zed-yaml-multi-schema/commit/76ee69818617d5540bbceb0a5789fff60a41f1f1))

## [0.1.1](https://github.com/baprx/zed-yaml-multi-schema/compare/v0.1.0...v0.1.1) (2026-08-26)


### Bug Fixes

* compile Zed extension for wasm32-wasip2 ([0090913](https://github.com/baprx/zed-yaml-multi-schema/commit/0090913bef34eca77eca556cbf68fbcf8f6963bb))
* retry failed schema references on change and add SC-001 coverage ([7097032](https://github.com/baprx/zed-yaml-multi-schema/commit/7097032aa5f769b89dee6cbe88bbf0c59743fe15))

## 0.1.0 (2026-08-26)


### Features

* add multi-schema YAML validation for Helm umbrella charts ([abc0973](https://github.com/baprx/zed-yaml-multi-schema/commit/abc09737d067b6c78c8e20442fa16ebbc67c6204))
