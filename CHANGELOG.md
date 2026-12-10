# Changelog

## [2.0.1](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v2.0.0...v2.0.1) (2026-12-08)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#166](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/166)) ([41995fd](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/41995fd935f59d6f3962cab4943a1b9c394999f5))
* **deps:** bump the org-actions group with 7 updates ([#167](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/167)) ([d19f89c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/d19f89c3cb685d324e14906e403f3e61023f1607))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/375)) ([#162](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/162)) ([40872d4](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/40872d4ac7c8055c0dfc22a06990a96549980f9f))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.2.4...v2.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* global_tags and regional_tags are removed; pass tags instead. Terraform 1.16.6 and azurerm 5.10 are now required.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#159](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/159)) ([a0e473b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a0e473b0b58f8b2764f20773f2b9eb2db1faaf5a))

## [1.2.4](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.2.3...v1.2.4) (2026-10-20)


### Miscellaneous

* **deps:** bump the org-actions group with 7 updates ([#157](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/157)) ([bb4b7a9](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/bb4b7a9baa370e53c441a05dd46b5e5d158e5e9b))

## [1.2.3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.2.2...v1.2.3) (2026-10-20)


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([c1bb8c8](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/c1bb8c8b057cac13c8ca7a736119ab76a4a5f68b))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#139](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/139)) ([c9e0910](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/c9e09102f7bf6b1afd21b8f66e18557d40a8894b))
* **deps:** bump the org-actions group across 1 directory with 7 updates ([#151](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/151)) ([8d71f0d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/8d71f0d013ddc566b530daac794b2f280f0a3e9e))
* **deps:** bump the org-actions group with 7 updates ([#140](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/140)) ([5f95223](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/5f95223b2cbafe851938aab6e7c2e20f28c65ea8))
* **deps:** bump the org-actions group with 7 updates ([#146](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/146)) ([ea9435d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/ea9435da4a9dfeb8379e07f63b6920f5f57d2023))
* **deps:** bump the org-actions group with 7 updates ([#156](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/156)) ([9d54579](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9d54579802751da25e058014b1e891029d8fbd58))
* **deps:** bump the org-actions group with 8 updates ([#141](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/141)) ([1768d30](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1768d30d7f5616840e7424baa27c351f6e364882))
* **deps:** bump the org-actions group with 8 updates ([#142](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/142)) ([2c36f1f](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2c36f1f314992a5c7c1b6fffcf8eb571b92413c9))
* **deps:** bump the org-actions group with 8 updates ([#143](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/143)) ([1388444](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1388444fa69c2e1e021f18d4fafc4e967558cc56))
* **docs:** generate README from _header.md and _footer.md ([#149](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/149)) ([50bdcfb](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/50bdcfb7a8eca97aa9b8e32e78e1116136ed794e))
* refresh PR template ([#148](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/148)) ([9d262b9](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9d262b97bba215e977b2b6bb582be259f75c9d9a))
* retire org-tree-readme ([#144](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/144)) ([ed78f55](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/ed78f5503dd4a77ff112e264297df459809cb350))

## [1.2.2](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.2.1...v1.2.2) (2026-07-06)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide — ADR-0017, Actions[#130](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/130)) ([#121](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/121)) ([b5a5ffe](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/b5a5ffeff203b10bb5b3ee5c4997584166fa4ccc))
* tf validate workflow ([31b0359](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/31b0359aff40e0bac22916832c0133d105bee7da))
* tf validate workflow ([24d8e1d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/24d8e1d3eed3739bb1b61f9086ef51accf438bfd))
* update license year to 2026 ([#39](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/39)) ([f901eed](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f901eed7bb33d7317312877416d79462941054f6))
* use correct CoalForge team slug ([20ff1c4](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/20ff1c45b64c1a640db064cbb6226c9c4c71c218))


### Miscellaneous

* **ci:** re-pin org workflows to Actions v0.8.1 + dependabot auto-merge ([#122](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/122)) ([e19d990](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e19d990cdf584de4cb0562b550a5e7a50f5bfbc8))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([3fb7a34](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/3fb7a34b30c26844579d2b752629a7cc94dfede8))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([52c3e4e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/52c3e4e834aea1b416694cb265684d4a6187cf0c))
* **deps:** bump actions/github-script from 8 to 9 ([#115](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/115)) ([73032f8](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/73032f83c5af03b6f67a39ab335e01aff6047792))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([91f6598](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/91f659814baf489fe6bf991a6b8446c40005d14e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([9b63277](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9b632773b0146ba8609ed2c495b1b198c06ccbbe))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([de84913](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/de849135fddd68a7af18f8bd010b1e7ac51e268e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([7761ab7](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7761ab706f28176f3ff0de51b7818b34840e4bfb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([e8ec852](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e8ec8526e6a3910e7d53d2a7dd431ef51f27718f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([acc38ed](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/acc38ed40ce27e69c0a2e20903272f43ff6804e9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([69408f8](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/69408f8968fb4c38e7e39ff6dc438497911c4677))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([9f43d36](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9f43d36ee4b82955387e881bd82e283d93504866))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([997082a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/997082ab3822cd83acf0a1b4a1ae2d6ff94de7c5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.0 to 0.1.1 ([bcf534a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/bcf534aabc43a511459ad37b234b9bc7092d4e54))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.1 to 0.2.1 ([1155273](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/115527335d5b1c8cdcc2ced3d9247b0487c73360))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.1 to 0.2.2 ([495640e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/495640e9060b606f2a5957862751aee785efdb1e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.2 to 0.2.4 ([953e612](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/953e612eb75cada81d583e0ccb91258d540e867d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.4 to 0.3.0 ([425f175](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/425f17547cf81bdb2f625c56a731edcdf4b283b2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.0 to 0.3.1 ([8671983](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/86719832efa9dbc220d2a8c0011dde5766f2c0d3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.1 to 0.3.2 ([3bd1347](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/3bd1347b3832abb9d47a798752cf25c20df4e55d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.2 to 0.4.1 ([42bef7a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/42bef7a4388dc6e52056e4f627719665f3146a28))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.1 to 0.5.1 ([7173533](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7173533cffb2c173f50c808783f53268b1607096))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#130](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/130)) ([0fc65ea](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/0fc65ead813405e9b3fc2d5de41686422c01e308))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([bba5a95](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/bba5a95402a8cad92349c5fc3fb3494cb5844e64))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([e88efee](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e88efeec97ebf4414269fe1facf6bf7052f5e1a8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([50acb4b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/50acb4b0f9c1a9aeda8274689398db62397bccb1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([c2dc49e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/c2dc49ea40ed34f05b55010bcbc06ece283ebf35))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([4911911](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/49119114a73fe47600e8f206e8534afd6ba833f6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([dc4b708](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/dc4b7089ae5c4f6f72549dc0092f26fc0072f351))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([68f0ba0](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/68f0ba0c4ab1876bc7ffc9ee270d98911e1e8c3b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([6c57513](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/6c57513ffdb3a9353f4d92084c4a0e0df33c4b13))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([2ca65d7](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2ca65d7e6a6b2d8f8710746b8adcea43decd45a6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#125](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/125)) ([1fa8964](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1fa8964b9b81fcb1342835fe3bfe8d953cbb7475))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.0 to 0.1.1 ([84d5017](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/84d501735ceb3df008ecea0cc43417c712a7c0ba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.1 to 0.2.1 ([af12cf7](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/af12cf72969dfa2dc65d16198912a40e05a9f38a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.1 to 0.2.2 ([4e91a76](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/4e91a7642db5f20f3ff47e578b98cf0f3d8f14e9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.2 to 0.2.4 ([937033a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/937033a15d717dc93c102511951da7de7b0f979d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.4 to 0.3.0 ([db90ce2](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/db90ce240f683db502e161e88d48af151bb65af4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.0 to 0.3.1 ([a265774](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a265774da3672c52150d0fc42a3958cbf287e03e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.1 to 0.3.2 ([0999991](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/0999991c3e8f2f13f755389d0e1330f933d94bbb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.2 to 0.4.1 ([bedca62](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/bedca62baab5eaf2050e16449cd11df1e04f1310))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.1 to 0.5.1 ([781d8a3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/781d8a385e7bbb3223531ecc937f7830719923a6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([de9bcf9](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/de9bcf9efa6ac0854307b800f23431bec701185a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([2100dbf](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2100dbf532296d2ebeb547d4f6ff50972c6697a2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([110132d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/110132dfae986e42fd90644104730aa096b4d6a3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([316189b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/316189b259f75147fb2ad0a47041f7ffdc2ee16f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([c034a8f](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/c034a8f72393a318959503131797990127840347))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([2af507c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2af507cb226b7d0bf034f87991a1add667d51efd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([223977a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/223977a5d2866398e1224d6deb39400220845168))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#127](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/127)) ([5561dc1](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/5561dc126f9c7e41da368f27bf821bff36944ea6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.0 to 0.1.1 ([15de11d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/15de11daaab6f3f5295458a5254c64dd5849803f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.1 to 0.2.1 ([fb8f5b3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/fb8f5b364e2ad09d4faf9d29430aefef3a3bab15))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.1 to 0.2.4 ([148944d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/148944d460d44b3c50aba3722d116d6279fbd414))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.4 to 0.3.1 ([92015eb](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/92015eb5d2ec292387af4dd3b6d49d8b872e2c91))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.1 to 0.3.2 ([e7438ca](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e7438caf9b5d0ee2c84a3f9de182b5c7ed882bd2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.2 to 0.4.1 ([1944d42](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1944d42c6ddd7498225b193eb4ef2288a0f17329))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.1 to 0.5.1 ([2cf5db6](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2cf5db6a2057aad7741f4f31bebbd834833e1305))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([67f95eb](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/67f95eb5bd0f52498b68f116a67348d1e21b1952))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([6ac7e54](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/6ac7e54af32478bff87ad6b8cb722acc2f895dfd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([3c615ab](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/3c615abb2b2f7f2b9b1231b5aea4cc7327c69610))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([f3189bf](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f3189bff2bf49d37df34374a0c2f088f75a04091))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([cc3e279](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/cc3e279b1051c0122aadd6a2c587f5cd5c270668))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([9ce34b5](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9ce34b5d02e0975b7e6be88964a79689bf7418bf))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([5e47c74](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/5e47c743241f67d14072b1210ad88e055a6041d6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([e9d4a4c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e9d4a4c87d9e6c01a7033d262a34dcc1e836bd02))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#131](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/131)) ([15a1d26](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/15a1d261405f282348e6405abd6192cfdeb36011))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.1.0 to 0.1.1 ([25ff64b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/25ff64b6f21889b792c741812d6a559204d9bc7f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.4 ([7f34b44](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7f34b446befc06d671f3b535d1f9a81ffd58c418))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.0 ([e6bf321](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e6bf3215a6f6bd9de52db6931bdb67185ee79748))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.0 to 0.3.1 ([e0cb6c1](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e0cb6c16c0be08f328eb2179a9de5166409010d8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([0a3748c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/0a3748c218816a6104d771ed43028bd9ff56aee8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.0 ([277b10d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/277b10d53d3c3418af5b6b36752b051d7fdc5937))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.0 to 0.4.1 ([581aa4f](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/581aa4f653d2a20a7e5ea0e357d5a28a201d8144))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([81eea9f](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/81eea9f226e8d7eb53727fe84646da0fa0bb5b11))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([1ceb813](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1ceb813f9f1e57aaa03ef7f44c4851ae955f8d9e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([5d0a1ea](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/5d0a1eae8974cb0634f215a228aa6990e5bd5dd4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([7e4a71b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7e4a71b85fb75da14fb3ba2257b8e42c50275cb9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([8ef4751](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/8ef4751c068dacdbfe514701eb09bfb9c25d6349))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([0dde66d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/0dde66db23f7a5d582f117513952ed1baab64f30))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([834ab77](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/834ab778a17ecc29bd784036a5928c4378d3fb29))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([7b6c0f0](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7b6c0f0a1707c8bdb37720a412586c18b14b4ead))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([9fc12b3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9fc12b317f0bfda73def37fb6577c1e760ba511e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#126](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/126)) ([cd9dcdb](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/cd9dcdb94ced88d3e66174d8c950661b2ae49a8c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#43](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/43)) ([b8ddcd9](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/b8ddcd9f00fd894bc5b03f043acf5cbf9655d96f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.1 to 0.2.1 ([c2cb3d3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/c2cb3d3cef625a9df4b9c1244bbd879199dc14b0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.1 to 0.2.4 ([d273959](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/d273959d20729d02218539a2c7c8d063fe59aa4d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.4 to 0.3.0 ([fec58cd](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/fec58cdcde1c0baf29c646f36fc01bcfa8d65a63))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.0 to 0.3.1 ([387a786](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/387a78645a96a8093daf0ddd081dd5c21ac8ec30))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.1 to 0.3.2 ([1e61ccd](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1e61ccd71753cdf0c43b538e9d7d396017a7e475))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.2 to 0.4.0 ([4f07aa0](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/4f07aa01840449621162aff04abd25563a399af1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.0 to 0.4.1 ([325305b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/325305b5b01c5368b9ee7384adf143cc2e4a30ec))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.1 to 0.5.1 ([7d1b44b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7d1b44bede48ff90b84f9aa173cfa99d35549977))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([84fe1fd](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/84fe1fdf3cea9d966ebfffcf10d9c0c674a4047d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([30390a2](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/30390a2ab554c2e4109fb570871c6a0f88664cef))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([5e4eddc](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/5e4eddc101e540cda24cab1ca001cf8ce991860a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([1486f2e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1486f2e7b0603148862b6272316dfaf2aed82fba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([58153f8](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/58153f863ddd40896c29ad3517d5aacb33cb618a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.0 ([bee1273](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/bee1273369a633eefa2e51bd509d5a5bbf4c684d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.0 to 0.4.1 ([7ff999a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7ff999a3605eb37d72c13f9071b4a1719cdf440b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([a6cdd40](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a6cdd40981f8b2e008519a824e6919bf9116c5c1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([9655860](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/96558609405787a43f1eb14331a468e6fefd9ff9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([b5d0b7e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/b5d0b7ef283066fe8d30e8a015014749e42d2a18))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([e3d307b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e3d307b63387a88e341ff064b311057407a9935a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([838824a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/838824aa677635756e3b9c28f236662d266f42a2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([6a12aba](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/6a12aba3cca491589a371a163e2b91b69ce183d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([a1f72c6](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a1f72c655e445d0344be47a12a28fe794d1db08e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#123](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/123)) ([a3af56c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a3af56c821abad6f4c0be710ef99e3bfee7158ae))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([292ead5](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/292ead5143e627af96bec5819082c06342252ab3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.1 ([3396478](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/339647830a636c640ba096fe04f1504c615d5a83))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([0e192a3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/0e192a32009b98e9510375304699c86d4cb23f88))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.0 ([e5b451f](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e5b451fba929cf904e401fb69ce886398cf6ba34))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.0 to 0.4.1 ([526c5db](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/526c5db5f38f5d1cf3d545d584ee61f2a32cd46a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([a3a7560](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a3a75606cbb19eaec7d32e5791e7488dc9fde57f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([77fb48b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/77fb48ba628b058d5a9cf25d7d1bb550d8db9b39))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([949fa86](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/949fa868be07d7f9da8ed96cf3604cb5de731c68))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([ff88881](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/ff888816843b816b89d3cd1b78315a862f535c2f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([3d9061b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/3d9061babc1adfd3a701c72c1b1828317a99ef65))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([eaf4bd3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/eaf4bd3a4095b58fc85a0195e6f0f1da60c20073))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([a3a5a99](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a3a5a990911427587e3b997588de4b25ebd76f28))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([32ea3fe](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/32ea3fe8077c8c8b03c17f9d4d1f6a85d329c1f2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([6aaa268](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/6aaa268a9114efd8e3403992c1d9570243df76ad))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([#114](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/114)) ([b2a856f](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/b2a856f26b393e94f8e96ff6b7cb298881c4e997))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([#132](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/132)) ([d3c05fe](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/d3c05fe313f50e53fd2c016d31a71309dd3ca9b3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.0 to 0.1.1 ([76d4aa1](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/76d4aa1d1fec211e216bad3aa8d5060cb07898b9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.1 to 0.2.1 ([f846e32](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f846e32216a959cf8a43f81f1f1d8a0c2f81f407))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.1 to 0.2.4 ([f95d93d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f95d93dd9a16afc3be6864b32c062a935a9f422b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.4 to 0.3.0 ([394832b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/394832b64ec4adf98147b73c473969f3c1637fc2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.0 to 0.3.1 ([d76e093](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/d76e093b3a7b6caf45b2dc2dcda7d7aa5bcd70a9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.1 to 0.3.2 ([2195104](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2195104369270956bfae6e8045c2e60ea265fe7d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.2 to 0.4.0 ([2e379b3](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2e379b343ac6db0902dd029dcdf2ca90fa99e388))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.0 to 0.4.1 ([fe72567](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/fe7256797aae1175565995b6854db851c2c66d08))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.8.1 to 0.8.2 ([#124](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/124)) ([2f4825a](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2f4825a810e3a6649125b445bd6abf36ddf58dd3))
* mass update push by coalforge ([d66130c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/d66130cf63fa9c33d97dedcc16574bba57722c4e))
* migrate org-terraform-fmt.yml to shared workflow ([2924a40](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/2924a4035794d2f72ae63cc296e13e9726127b55))
* migrate org-terraform-fmt.yml to shared workflow ([f0c7a8b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f0c7a8bd2c1001637728d3ae488f85603b7c1826))
* update CODEOWNERS ([7012b63](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7012b630c53fca6019947d27668026362ab38178))
* update CODEOWNERS ([f8fe82b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f8fe82bb3b82f98d0ab5a958da0baaf4e307d6c1))
* update org-release.yml to v0.2.1 ([#44](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/issues/44)) ([e3c2b10](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/e3c2b10442b60b756fd9b6e3fc11e2a4f98ef91d))
* update PR template ([1bfa42e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1bfa42e2b563e850dfd6614d91cf1e1a71c49b47))

## [1.2.1](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.2.0...v1.2.1) (2025-12-12)


### Bug Fixes

* resource name ([f59cd9e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f59cd9ea8e14be8f928b14163edffed10c437bdb))

## [1.2.0](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.1.0...v1.2.0) (2025-12-12)


### Features

* sentinel upgrade ([0f725a2](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/0f725a2553d433197dc1653de4ad59e68d941e6a))


### Miscellaneous

* **deps:** bump actions/checkout from 5 to 6 ([b226691](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/b22669150df5993e9d8be1e23bf7fee5df181204))
* **deps:** bump actions/checkout from 5 to 6 ([543980b](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/543980b6bcae7a32d6bba0f5fda7a32e6c9b6a0e))
* remove obsolete update-readme-tree.sh script ([d60591e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/d60591e5158d7c5d1c7bbade8f05390725c41c5d))
* remove obsolete update-readme-tree.sh script ([f1a1bde](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/f1a1bdea87a2ed6925fb7d0db8be3be99a70262b))
* remove old LICENSE file ([3a1416e](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/3a1416ebbb0fdedf3493d8ad9246098167d64b50))
* remove old LICENSE file ([21b2144](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/21b21449d6656dcc093cbde1ce248ce979c7b962))
* update README tree ([836d037](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/836d0371f6b56c0f16d5da6cddb6a913eb42f9e7))
* update README tree ([1256365](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/1256365c3d55d7bc2e7b28d6bb56130c77a884b9))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/compare/v1.0.0...v1.1.0) (2025-11-07)


### Features

* initialize dependabot (coalforge) ([5652aaf](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/5652aaff9fe5186a6b8597ae4e39000f0a8ce73f))
* initialize dependabot (coalforge) ([66cf9e8](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/66cf9e8c65883c7986b24f3fe372c9e6f3390437))
* initialize release-please (coalforge) ([7e9cf11](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/7e9cf11dfef6c9b574ffe8bee1e0d51b546afc85))
* initialize release-please (coalforge) ([266e47c](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/266e47c0e4012bc6ad96210ca39a93d2652c38b2))


### Miscellaneous

* refresh dependabot.yml & TF sources ([9eb7f6d](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/9eb7f6d00a0790e077626366281f1a226ee681e8))
* Sync template files ([163a189](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/163a189a61820f2f78a80bca7df83afb016fe590))
* Sync template files from Coalfire-CF/CS-ToolingTemplate ([a4c2a09](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/a4c2a0919d8d0d0bca3612d0aef0fe5476a34942))
* update README tree ([b172cb8](https://github.com/Coalfire-CF/terraform-azurerm-sentinel/commit/b172cb883abd2300fb5239db446b5617327cdf42))
